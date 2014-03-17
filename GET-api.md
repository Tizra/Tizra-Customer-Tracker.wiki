# API methods Using the `GET` method

## (Server): Regular query access (for site implementation)

The current use of the `GET` method for JSon data exchange is via a [JSon query interface](/Tizra/Tizra-Customer-Tracker/wiki/JSon-Query-Interface). The client can issue queries for specific information about the live, staging, or content-management versions of a Tizra site, by means of the site-specific hostnames. They were originally designed for use by JavaScripts to render dynamic content on public sites.

## (Server): Administrative access (via the `/admin-api/site-id/query` version of the query interface)

There is an additional query parameter allowed for administrative queries:

+ **`pub-type`** indicates which state of a publication object should be accessed. The values `cms`, `staging`, and `live` are used to identify the different states of a document, the one currently stored in the admin editing tools, the version published to the staging (preview) site, and the version published to the live site.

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


## (Server): Access to Source information for a Tizra object (via `GET`)

Tizra objects that may be accessed by management URLs include user accounts as well as publications.

### Tizra Documents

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

#### (Server):  Access to Source contents (PDF files or attachments)

Files within a source are keyed by their names. The name of a file can include `/` characters, so that packages of files corresponding to a portion of a web site can be put in place, with their relative URLs continuing to work properly. These slashes do _not_ correspond to directories on the server side, and it is not possible to get any kind of directory listings based on the internal slashes within file names.

The `GET` operation on the a Source file's management URL will return the content, with content-type, content-disposition, etc. all set as appropriate.

### User accounts

When a GET is performed on a management URL for a user account a description of that account is returned as a JSon record. This includes account status, any defined metadata for the account and so on. Accounts are treated as objects of meta-type `UserData`, but have some custom fields, just as offers and excerpts do. An example user record might be:

```
{
    "email": "frosa@tizra.com", 
    "meta-type": "UserData", 
    "props": {
        "AdminTags": [
            "tizra.com", 
            "blarg", 
            "avectra", 
            "sdfsdf", 
            "code", 
            "remote"
        ], 
        "City": [
            "Providence"
        ], 
        "CountryCode": "PL", 
        "Email": "", 
        "EmailAddress": "", 
        "FirstName": "david", 
        "JobFunction": "232", 
        "LastName": "testo", 
        "Province": [], 
        "SchoolDistrictOrg": "", 
        "State": "", 
        "Street": "9 Catalpa Road", 
        "Street2": "", 
        "Zip": "02906"
    }, 
    "tizra-id": "pfss", 
    "url-id": "pfss", 
    "user-status": 1, 
    "user-status-description": "Active"
}

```
Records returned by the system may include document-oriented information on publishing status, MetaSources, etc. These document-oriented aspects may have future applications in account management, but should be ignored at this time. The system man also return duplicate data with alternate field names (for compatibility). The response shown above includes only those fields whose use is both supported and preferred at this time.

The account name appears as `email`; this reflects Tizra's preference for the use of email addresses as account names, but this is not a requirement imposed by the system. As shown, it is possible to configure a custom property to hold an email address if preferred.