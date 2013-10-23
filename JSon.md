#JSon

# Introduction
Tizra has adopted the use of JSon data formats for the transmission of information in our APIs. We lose a little bit in terms of XML tooling (most significantly the several XML schema languages that could be used). The tradeoff makes good sense given the overall gain in the simplicity of the programming at both ends, the widespread adoption of JSon in many places, as well as its inherent integration with browser technology.

Tizra's Json protocols are intended to be RESTful in a relatively serious way. They use HTTP mechanisms and verbs (including `GET`, `POST`, `DELETE`, etc.). Tizra's REST URLs frequently include query parameters. HTTP status codes are used to indicate the success of operations and whether they can be retried or not. Administrative operations (most often `POST` or `PATCH`) either return an immediate status, or create a resource to represent the request. Such request resources can be polled to determine status, although callbacks are strongly preferred to polling when a notification of a completion status is required.


## API Versions and undocumented features
A documented version of a Tizra JSon interface establishes a contract about information that is guaranteed to be provided or accepted (depending on the verb).A Tizra interface may provide additional fields or information, or accept additional options or information. Clients should not treat the delivery of extra information as an error, and may make use of it in any way. If your application *depends* on undocumented fields or operational options, you should make sure that the features in question will persist, and Tizra will commit to support of that feature by documenting the additional protocol elements.

Sometimes additional information or command options result from the use of a  standard representation of a Tizra object in multiple parts of the protocol -- at other times such fields may support Tizra-internal functions. Further development may at any time remove such additional information.

## [[Tizra-data-records]]

## [[HTTP-status-conventions]] 

# Server names (Live, Staging, Content management)

Every Tizra site has a published state with a custom hostname, like (http://abedemo.tizrapublisher.com/). Each site also has some system generated hostnames that are permanently available (indeed the public hostname is implemented by a `CNAME` DNS entry to one of these).

Each of these names is currently constructed by the system in a regular way, and using them with the JSon Query interface will allow access to the metadata published to that variant of the site:

+ **Live site:** `s<some number>.tizrapublisher.com` _e.g._ (http://s26475054.tizrapublisher.com/) 
+ **Testing site:** `s<some number>-test.tizrapublisher.com` _e.g._ (http://s26475054-test.tizrapublisher.com/). Accesses to the test site must be made by a user logged into an administrative account, but that account is not granted any special access privileges.
+ **Staging site:** `s<some number>-preview.tizrapublisher.com` _e.g._ (http://s26475054-preview.tizrapublisher.com/). Access to this requires an administrative login, and all access is granted, although offers are displayed, as on the live site.
+ **CMS site:** `s<some number>-cms.tizrapublisher.com` _e.g._ (http://s26475054-cms.tizrapublisher.com/). This is not guaranteed to be a complete and consistent site when accessed in a browser (since derived objects like Pages are created only on publication of a document), but resources and metadata fetched under this hostname reflect the unpublished content in the administration interface.

For instance 
`http://s26475054-cms.tizrapublisher.com/api/query?tizra-id=2s22` would return information on the content-management state of an object, while 'http://s26475054.tizrapublisher.com/api/query?tizra-id=2s22' would return information on the live state of that object, _if and only if_ it is published to live.

# HTTP methods supported

The REST approach defines, to a large extent, the appropriate HTTP methods to be used for different content management operations, and so the following protocol discussion is organized by methods. In all the following discussions the work __server__ will indicate the target of an HTTP operation, and the word __client__ will indicate the machine performing an operation. This should ensure clarity even though many of the these operations will be unattended interactions between systems that _are servers_ in the simple sense. 

## `GET` (Server): Regular query access (for site implementation)

The current use of the `GET` method for JSon data exchange is via a [JSon query interface](/Tizra/Tizra-Customer-Tracker/wiki/JSon-Query-Interface). The client can issue queries for specific information about the live, staging, or content-management versions of a Tizra site, by means of the site-specific hostnames. They were originally designed for use by JavaScripts to render dynamic content on public sites.

## `GET` (Server): Administrative access (via the `/admin-api/site-id/query` version of the query interface)

The administrative version of the query interface produces a significant amount of additional information, including information about the MetaSource files that make up a document's content and attachments. These fields are "read-only," since source file information is updated separately.

A document record with these additional fields would look like this:

```
{
	"meta-type": "Book",
	"published-staging": true,
	"name": "10.1.1.157.7899.pdf",
	"props": {
		"BypassToC": "false",
		"Abstract": "",
		"Filename": "",
		"Authors": "",
		"AdminTags": "",
		"UserSetVisibility": "",
		"Keywords": "",
		"AllowPDFDownload": "false",
		"Title": "10.1.1.157.7899.pdf"
	},
	"published-live": true,
	"staging-date": "2013-05-22 16:47:27.046",
	"live-date": "2013-05-22 16:47:27.046",
	"tizra-id": "13mq4",
	"has-unpublished-changes": true,
	"sources": [{
		"name": "PdfSource",
		"is-breakable": true,
		"files": [{
			"size": 243114,
			"name": "10.1.1.157.7899.pdf",
			"content-type": "application\/pdf",
			"url": "\/2009%E2%80%932010\/~~PdfSource\/10.1.1.157.7899.pdf",
			"props": {
				"DisplayName": ""
			},
			"number-of-pages": 20,
			"date-uploaded": "2012-09-28 18:54:09.392"
		}]
	}, {
		"name": "FreeAttachments",
		"is-breakable": false,
		"files": []
	}, {
		"name": "Attachments",
		"is-breakable": false,
		"files": []
	}],
	"url-id": "2009%E2%80%932010"
}
```

Extra information in this result includes the Sources in the document, along with information about each of the files in each source, the publishing status and relevant dates of the document. It will include an Entity-ID at some point.

This example document has a custom URL containg a Unicode character `–` (which is %-encoded in UTF-8 as `%E2%80%93`).

## Resource Creation (Server) `POST` to base URL for content

The Tizra server responds to `POST` messages, encoded in JSon, to create new documents. These are directed to the root of the object tree for the server, at a relative url of `objects`. Thus for an admin-api URL based at: `https://secure.agilepdf.com/admin-api/3h5u1u/`, `POST` requests to create a new object would be made to the URL `https://secure.agilepdf.com/admin-api/3h5u1u/objects`.

`POST` requests can also be used to update a document, when the final document to be updated may need to be matched for identity. The common case is where there is a field like ISBN or DOI that is a unique identifier for a Book, and a POST request should update the attributes of an existing document with that identifier, or create a new one.

A post request specifies content to be updated, as well as information about how the content should be processed.

A `POST` request contains the following fields:

+ **`operation`** specifies what kind of resource creation request is desired:
     + `update-only` specifies that the object should already exist, and it will be updated, or an error will be returned.
     + `update-add` specifies that an existing matching document should be updated, and if none exists, one should be created,
     + `id-update` specifies that the object should already exist, as in the `update-only` case, and that matching will be done on the `tizra-id`. This last operation is essentially the same as a `PUT` to the unique resource for an object.
+ **`match-props`** for any of the update operations, specifies that the object should be the _unique_ object that matches the values specified for a list of property names ("props" subfields).
+ **`delete-duplicate-limit`**  specifies a limit on the number of duplicate entries that should be removed if the match is not unique. If there is more than one match, and the number of matches exceeds this number the request will return an error and no update will be performed. If the number of duplicates is below this number all but one of them will deleted. The only time that the choice of which duplicate will survive is deterministic is when there is a tizra-id specified in the request record, and one of the results has that tizra-id.
+ **`data`** holds a Tizra resource record (as described below), or a list of such records.
+ **`status-callback-url`** If this request contains many items in its "data" field, a synchronous response may not be sensible. If a synchronous response cannot be provided, this URL will be used by the Server to post a completion result. If this is not provided, the requestor will not be directly notified of completion, though polling via the query interface will still be possible.

So an example operation would be:

```
{
	"operation": "update-add",
	"match-props": [],
	"data": {
		"meta-type": "Book",
		"props": {
			"CoverImage": "\/King_Richard_III\/~~Attachments\/cover.jpg",
			"Authors": "William Shakespeare",
			"AdminTags": "drama",
			"AllowPDFDownload": "true",
			"Title": "King Richard III"
		}
	}
}
```
This would cause the creation of a document in the Tizra system, regardless of whether another similar book might exist.


An operation like this would request that a new book be created with a DOI, or an existing book with that DOI be updated. The presence of duplicate DOI values in the system, would lead to an error return, and no cleanup would be performed.

```
{
	"operation": "update-add",
	"match-props": [DOI],
	"data": {
		"meta-type": "Book",
		"props": {
			"CoverImage": "~~Attachments\/cover.jpg",
			"Authors": "William Shakespeare",
			"AdminTags": "drama",
			"AllowPDFDownload": "true",
			"Title": "King Richard III",
			"DOI": "doi:something.numbers"
		}
	}
}
```

An example of a list operation would be something like this:

```
{
	"operation": "update-add",
	"match-props": [DOI],
	"data": [
		 {
			"meta-type": "Book",
			"props": {
				"CoverImage": "~~Attachments\/cover.jpg",
				"Authors": "William Shakespeare",
				"AdminTags": "drama",
				"AllowPDFDownload": "true",
				"Title": "King Richard III",
				"DOI": "doi:something.numbers"
			}
		},
		{
			"meta-type": "Book",
			"props": {
				"CoverImage": "~~Attachments\/cover.jpg",
				"Authors": "William Shakespeare",
				"AdminTags": "drama",
				"AllowPDFDownload": "true",
				"Title": "Hamlet",
				"DOI": "doi:something.numbers"
			}
		}
	]
}
```
This would create two documents. In the case of a multiple document operation, the result might not be returned synchronously.
### `POST` document creation result records:

The result of successfully creating or updating a document is a JSon Record:

```
{
	"status": 200,
	"message": "Success",
	"location": "\/admin-api\/9p2\/objects\/1u20h",
	"webdav-url": "\/~dav\/9p2\/Documents\/1u20h"
}
```
The `status` field duplicates the HTTP status.

The `message` is a human-readable indication of the status.

The `location` field duplicates the HTTP `Location:`
header, and indicates the URL path representing the newly created document. It serves as the base for administering the new object, as well. A `GET` from this path will return a metadata record for the object.

The `web-dav` URL is the URL for the accessing the file content of the resource via WebDAV; alternate methods are described later in this document.

## Resource Operatons (`POST` to a specfic resource URL returned on resource creation)

Publishing or unpublishing a document is done by posting to the specific control URL for that document. All `POST`s to an object have an "operation" field, which specifies the operation to be performed, as follows:

+ **`operation`** = "live". The resource in question will be published to the live site and the staging site.
+ **`operation`** = "staging". The resource in question will be published to the staging site only.
+ **`operation`** = "unpublish" The document will be unpublished from the live and staging versions of the site.
+ **`update-publish-date`** this boolean parameter specifies if the publishing dates should be updated when the publication takes place. Defaults to true if omitted.
+ **`metadata-only`** this boolean parameter specifies whether the publishing process should only include metadata, leaving all file and full-text content untouched. Allows for fast update of metadata without reprocessing and indexing an entire document. Defaults to false if omitted.

This means that publishing a document with a tizra-id of 11ax, could be done via a `POST` operation to a URL like: `https://secure.agilepdf.com/admin-api/3h5u1u/objects/11ax`, with a payload:

```
{
	"operation": "live"
}
```

or:

```
{
	"operation": "live",
        "metadata-only": true
}
```


## Access to Source information for a document (via `GET`)

Given the `API URL` for a resource, the MetaSources in that object can be access by appending the name of that source as a path-component to the object URL. So, for instance, the `PdfSource` content for an object with a management URL like this: `https://secure.agilepdf.com/admin-api/3h5u1u/objects/11ax` could be accessed at URLs based on `https://secure.agilepdf.com/admin-api/3h5u1u/objects/11ax/PdfSource`.

A `GET` operation on a source management URL like the one described above will return a record describing that source and its contents:

```
{
	"name": "PdfSource",
	"is-breakable": true,
	"files": [{
		"size": 4544013,
		"name": "AC!.pdf",
		"content-type": "application\/pdf",
		"url": "\/AC\/~~PdfSource\/AC!.pdf",
		"props": {
			"DisplayName": ""
		},
		"number-of-pages": 568,
		"date-uploaded": "2011-11-15 17:56:17.239"
	}]
}
```

or:

```
{
	"name": "Attachments",
	"is-breakable": false,
	"files": [{
		"size": 15397,
		"name": "images\/bkgrd_blue.png",
		"content-type": "image\/png",
		"url": "\/AC\/~~Attachments\/images\/bkgrd_blue.png",
		"props": {
			"isVisible": "true",
			"DisplayName": "bkgrd_blue.png",
			"isDownload": "false"
		},
		"number-of-pages": 1,
		"date-uploaded": "2012-10-16 12:41:09.565"
	}]
}
```

Attachments have several properties (values in the `props` structure) that are managed in the administrative interfaces and which are used in rendering links to the file or controlling HTTP properties of the response when the file is requested (for instance whether Attachment properties are set on the file so that browsers will download it rather than attempt to display it inline).

+ The `is-breakable` property of a file indicates whether it can be paginated to produce multiple files on publication. For attachments it is always false. Attachments are given a nominal "page count" of one, for administrative purposes.
+ `DisplayName` (if present and not blank) is the name that will be used as the content of a link anchor in the downloads list for a site rather than the filename.
+ `isDownload` determines whether attachment headers will be added to HTTP results for the delivery of a file, causing browsers to download it rather than to display in in a browser if possible.

## `PUT` / `GET`: Access to Source contents (PDF files or attachments)

Files within a source are keyed by their names. The name of a file can include `/` characters, so that packages of files corresponding to a portion of a web site can be put in place, with their relative URLs continuing to work properly. These slashes do _not_ correspond to directories on the server side, and it is not possible to get any kind of directory listings based on the internal slashes within file names.

An HTTP `PUT` will create a file with a given name, or update its contents if it already exists. The Content-Type associated with that file can be set by the header on the put request. If one is not supplied, the filename will be used to guess an appropriate content-type.

For instance, if `https://secure.agilepdf.com/admin-api/3h5u1u/objects/3no1u8` were the management URL for a document, PDF document content for processing would be accessed via URLs based at `https://secure.agilepdf.com/admin-api/3h5u1u/objects/3no1u8/PdfSource`.

A file called test.pdf could be created by a `PUT` to  `https://secure.agilepdf.com/admin-api/3h5u1u/objects/3no1u8/PdfSource/test.pdf`. The contents of that file could later be accessed via a `GET` to the same URL.

Note that a URL consisting of a Source base url and a trailing slash is the URL of a file with an empty name.

As background, note that on a Tizra web site, Source files are accessed at URLs based at the URL of the object, but the name of the source is preceded by the string `~~`. WebDAV also provides access to sources and files, but the source name is distinguished by a prefixing single `~`.

## `POST`: Updating Source information
### File metadata

Updates to the metadata associated with a file can be made by a JSon requests via `POST` to the management URL for the file. The URL for a file consists of the management URL for the source, followed by the filename (just the same as is used for a `GET`.

A JSon update record for a file looks like the record describing a file, with an operation field. The following values are allowed for `operation`:

+ **`update`** This value signifies that the information about the file should be updated.
+ **`contents`** This value signifies that the metadata information about this file should be returned as a JSon record.

An example JSon record including values for all fields that can currently be set would look like this:
```
{
        "operation": "update",
        "name": "newname.pdf",
        "props": {
                "test-prop": "test-value"
        },
        "content-type": "content-test/weird",
        "pagination-info": {
                "logical-pages": ["I", "ii", "iii", "iv", "1", "7", "8", "9"],
                "toc-entries": [{
                        "level": 0,
                        "page-number": 1,
                        "props": {},
                        "proc-props": {},
                        "logical-page": "I",
                        "title": "Dumb bookmark 1",
                        "is-displayed": true
                }, {
                        "level": 1,
                        "page-number": 7,
                        "props": {},
                        "proc-props": {},
                        "logical-page": "8",
                        "title": "Stupid bookmark 2",
                        "is-displayed": true
                }]
        }
}

```

The operation field is mandatory.

**All other** fields and subfields are **optional**.

+ **`name`** The filename of this file. If this name is changed the URL for subsequent updates will have to reflect the new name. The name will not be changed on any error return.
+ **`content-type`** sets the content type associated with the file, and that will be used when delivering it via HTTP.
+ **`sort-field`** set a value to be used in sorting the list of files. Files without a value for this field appear earlier in the list, and all files with a value for this are sorted by the unicode value of the string. Sort values may be discarded once the files have been reordered, as administrative users can manually rearrange file order -- however, even if the sort value is discarded the resulting file order will be preserved unless overriden.

#### Props values for source files

There are several properties defined on source files that affect system behavior:

+ `isDownload` the value "true" specifies that the file should be delivered to a browser with the `Content-Disposition: attachment` header set. This requests that the file to be downloaded, rather than displayed in the browser directly. False will not specify the attachment option to `Content-disposition:`, but will still set the filename attribute on the `Content-Disposion:` header, which will ensure that a meaningful name is available to a browser performing a "save as".
+ `DisplayName` the value of this is a string name that should be used in displaying links to this attachment in the Tizra reader interface.
+ `isVisible` if "true" this file will be displayed in reader download lists; if "false", it will not.
+ `isUrlName` if "true" The filename of this file will be rendered as a URL in the reader. With proper URL %-escaping, this URL can be an absolute URL for another site. While it is currently possible to store file content in a "URL file" this may not be supported in the future. ** check with Tizra before setting this value, as this mechanism make change.**

File metadata updates can, however re-order files within a source (thus changing the rendering of the document by reordering pages in multiple PDF files). The default behavior stores files in chronological order of creation. Using `PUT` to update the contents of a file does not affect file ordering once a file has been created.
### Pagination-info

This sub-record includes information about pagination and tables of contents. This information initially determined automatically based on the contents of a PDF file, but can be explicitly managed after a file is created. It contains two parts:

#### The `logical-pages` array

This array of strings contains the logical page identifier for each page in the document. The logical pages specified in a PDF files will be used to initialize this array on initial file upload. Updates can be made, and will be used in all Tizra operations subsequently. The logical page numbers on table of contents entries are in fact redundant with this array, and they will probably be phased out over time.

#### The `toc-entries` array
This array lists the table of contents entries for pages in this file. The fields of a toc record are as follows:

+ **`level`** Level of this toc entry within the toc hierarchy. 0-based. The system does not require that levels be contiguous (you can have a level 2 without a level 1), but this may lead to anomalies in automatic generation of Excerpts or premature cut-off of levels in short table of contents blocks.
+ **`page-number`** The 1-based page number of this toc-entry in the book. It is not required that the order of pages match the order of ToC entries -- this can be useful to create ToC subsections to index Illustrations, and the like. However automatic Excerpt generation for such ToC entries may produce unusual results.
+ **`logical-page`** The logical page identifier for the page this indexes. Redundant with the logical-pages array, and perhaps to be phased out over time.
+ **`title`** The text for this ToC entry. May be any UTF-8 text. This can include HTML, and is rendered without HTML/XML escaping in page templates, so that characters like & should be properly escaped, if present.
+ **`is-displayed`** Whether this table of contents entry will be displayed to users, or is just to be tracked by the system.
+ **`props`** Properties for this table of contents entry. Properties are used as general metadata.
+ **`proc-props`** Processing Properties for this table of contents entry. Processing properties are used to determine how a bookmark is processed. Often this takes the form of declaring a persistent relationship to another object in the system, like a Excerpt created based on the data in this bookmark.

#### `proc-props` for toc entries

The proc-props hash specifies aspects of how a bookmark is processed by the system. In particular, these properties can be used to control the creation and properties of Excerpts, based on metadata associated with the bookmark. Linkage of a toc-entry to an Excerpt is by means of an identifying property which must have an identical value on the Excerpt and the bookmark. Matching against an Excerpt property, or setting a value on an Excerpt will have no effect unless the property has been defined for the Excerpt metatype in the administrative UI.

 The following values can  be set in the `proc-props` map: 

+ **`match-prop`** This string-valued property gives the name of the property that should be used to match this bookmark against Excerpts in the system. Most sites will have one property that they will use in all cases (holding some form of chapter ID). It is possible for different toc entries to match against Excerpts on different properties, but the need for this is likely to be uncommon.

     The match is made against any Excerpts for the containing document, and is an exact string match. Tizra generally trims leading and trailing spaces, and these should not be used. The value matched is determined by the props value for that name. For instance a `match-prop=foo` for a bookmark with `props={"foo": "bar"}` would match to any Excerpts on the document with the value `bar` for its `foo` property.

     If more than one matching Excerpt is found for a toc-entry being processed, the request will fail. If there is no matching entry (the typical case on a first-time upload of toc-entries), a new Excerpt will be created, and the match property will be added to that Excerpt.
+ **`copy-props`** This boolean value determines if the *props* fields in the bookmark will be copied to the matched or newly created Excerpt. This need not be set to true even if a new Excerpt is being created: the relevant match-prop will be set on the Excerpt even if other properties are not to be copied in.
+ **`range-expression`** The contents of this string will be set as the range-expression of the matched or created Excerpt. The syntax for range expressions is a comma-separated seqence of page ranges, where a page range can be a single page number, or a two pages separated by hyphens, representing an (inclusive range). For instance the value "1,3-4" would identify 3 pages of a document: 1, 3, and 4. While the administration interface can automatically attempt to deduce the pages covered by a toc-entry, direct setting is used in the API so that Excerpts associated with a Toc entry can include additional frontmatter and backmatter if necessary.
+ **`auto-publish`** If this boolean property is true, the created except will have its "AutoPublishExcerpt" metadata property set to true, which will ensure that the Excerpt will be published whenever the document is published.


# Callbacks

## `POST` (Client): status tracking 

Tizra software acts as a client to `POST` messages to external servers on the occurrence of significant events. One example is the Tizra [account status update interface](/Tizra/Tizra-Customer-Tracker/wiki/Account-Updates), by means of which Tizra submits JSon status updates to a remote server when user accounts are updated (administratively or by the user).

Tizra will `POST` selected resource status updates (such as the completion of publication), to a remote server (often as requested in a prior interaction).