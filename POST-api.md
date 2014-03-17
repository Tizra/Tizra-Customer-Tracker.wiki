# `POST` operations

## (Server): Creating a new Tizra object or updating an existing one

The Tizra server responds to `POST` messages, encoded in JSon, to create or update documents. These `Post` requests can be directed to the management URL for a specific object, or to the *object root* URL. This is a well-known endpoint relative to the root of the API object tree for the server, at a relative url of `objects`. Thus for an admin-api URL based at: `https://secure.agilepdf.com/admin-api/3h5u1u/`, `POST` requests to create a new object would be made to the URL `https://secure.agilepdf.com/admin-api/3h5u1u/objects`.

It is possible for one `POST` to specify multiple operations to be performed at the same endpoint. Such an operation is performed by posting a JSon Array instead of a JSon Object. The array is treated as a series of requests to be performed. Each request has the standard form, and is performed as if made individually on the same resource. Array requests are generally performed asynchronously, will callbacks made to the system-configured callback target.

`POST` requests to the management URL for an object will be directed at that object, if it exists, without any form of matching.

In many applications, the document to be updated will be identified by the metadata properties defined on the site, and the external system will not be using `tizra-id`s to manage the content. Typical fields like this would include ISBN or DOI. `POST` requests to the `/objects` URL can also be used to update a document, and will match against the database to find the document to update.

Each request specifies an operation (the kind of update being requested), any options specifying how the operation should be performed, matching parameters if matching is required, as well as the content of the update.

A `POST` request to an object management URL `/objects/id` (or the root URL  `/objects`)contains the following fields:

+ **`operation`** specifies what kind of resource creation request is desired:
     + `update` specifies that the object is to be updated. This operation will only work when invoked on the management URL for the specific object.
     + `update-only` specifies that the object will be selected by matching the object should already exist, and it will be updated, or an error will be returned.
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

### Updating content within a publication

In addition to metadata records, each publication contains multiple `Sources`. These are areas within which files are stored, which are either deliverable verbatim (as "Attachments"), or are used in the publication process to create the pages of the document. The update of Sources and their file is described in [POST to update Sources and Files](wiki/POST-sources)

## Resource Operations (`POST` to a specific resource URL returned on resource creation)

Publishing or unpublishing a document is done by posting to the specific control URL for that document. All `POST`s to an object have an "operation" field, which specifies the operation to be performed, as follows:

+ **`operation`** = "live". The resource in question will be published to the live site and the staging site.
+ **`operation`** = "staging". The resource in question will be published to the staging site only.
+ **`operation`** = "unpublish" The document will be unpublished from the live and staging versions of the site.
+ **`operation`** = "delete" The document will be completely deleted. This cannot be undone.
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

# Callbacks

## `POST` (Client): status tracking 

Tizra software acts as a client to `POST` messages to external servers on the occurrence of significant events. One example is the Tizra [account status update interface](/Tizra/Tizra-Customer-Tracker/wiki/Account-Updates), by means of which Tizra submits JSon status updates to a remote server when user accounts are updated (administratively or by the user).

Tizra will `POST` selected resource status updates (such as the completion of publication), to a remote server (often as requested in a prior interaction).