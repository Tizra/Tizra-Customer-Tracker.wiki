## `POST` to a Source

The record representing a typical Source (or Attachment area) looks like this:

```
{
    "is-breakable": false, 
    "name": "Attachments",
    "files": [
        {
            "content-type": "application/excel", 
            "name": "4-sale-web.xls", 
            "number-of-pages": 1, 
            "props": {
                "DisplayName": "4-sale-web.xls", 
                "isDownload": "true", 
                "isVisible": "true", 
                "rel": ""
            }, 
            "size": 93696, 
            "url": "/amazonec2/~~Attachments/4-sale-web.xls"
        }, 
        {
            "content-type": "application/msword", 
            "date-uploaded": "2013-05-08 12:52:03.077", 
            "name": "GettingStartedTips.doc", 
            "number-of-pages": 1, 
            "props": {
                "DisplayName": "getting started tips", 
                "isDownload": "true", 
                "isVisible": "true", 
                "rel": ""
            }, 
            "size": 105472, 
            "url": "/amazonec2/~~Attachments/GettingStartedTips.doc"
        }, 
        {
            "content-type": "application/url", 
            "date-uploaded": "2014-03-27 17:25:27.528", 
            "name": "/url-value/remote.htm", 
            "number-of-pages": 1, 
            "props": {
                "DisplayName": "This is a URL", 
                "isDownload": "false", 
                "isUrlName": "true", 
                "isVisible": "true", 
                "rel": "lightbox"
            }, 
            "size": 0, 
            "url": "/amazonec2/~~Attachments//url-value/remote.htm"
        }
    ]
}
```

A POST to a source's management URL will update that source in accordance with the `operation` field specified in the request. Like other update operations, the rest of the record is the same as a source record.

The `is-breakable` field of a Source cannot be changed, nor can it's name. The source names for a document, and whether or not they are breakable sources is defined in the document's MetaType.

The files field can be updated by the following operations:

+ `add-update` This operation will go through each element of the `files` array and update or replace the earlier information for that file with the new information provided. Files are always identified by their `name`, which holds the URL of an externally stored resource, so updating a URL essentially always amounts to deleting the old URL, and creating a new one. It is not possible to delete a file by means of this operation.
+ `replace` This operation will update the files of a source to match the given list, deleting any other files that may be in the source.