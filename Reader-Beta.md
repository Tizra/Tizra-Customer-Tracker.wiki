#Downloads Panel

The list of downloads now includes all attachments, including Free Attachments if there are any. The order of items is in terms of specificity and relevance, with content downloads, if present, taking first place. The contents of the downloads panel contain:

+ **Local Excerpts** These are any excerpts that contain the current page. They are listed directly after the global header, with no additional header added to them. This is marked with two classes: `t-attachment-list` (this applies to all attachment lists) and `t-downloads-list` (which applies only to PDF excerpt downloads).
+ **All Excerpts** This is a list of all the excerpts for a book. It will contain duplicates of any dominating excerpts. Container div is marked with `t-attachment-list` and `t-all-downloads-list`. The default rendering for this list is as a collapsible list (like tables of contents), as it can be long.
+ **Local Attachments** These are any attachments for the **Local Excerpts**. The contents are unordered lists, with the style `t-attachment-list` on all lists. If different lists are to formatted differently, there is an source-specific class also attached `t-${sourceName?lower_case}-list` -- for instance `t-attachments-list`, `t-freeattachments-list`.
+ **Document Attachments** These are the things attached directly to the document itself. Styles attached to these lists are the same as for **Local Attachments**

##Header Overrides
The addition of more attachment sources means that the design parameters used to override the default headers have changed. The list of parameters is now:

+ `downloadHeader` is still the main header for the download block (H2)
+ `pdfDownloadHeader` is the header for the list of all Excerpt downloads for the current publication.
+ `${sourceName}Header` Each type of attachment has its own default header and override parameter, for most sites these will be the `AttachmentsHeader` and `FreeAttachmentsHeader` Note the case and the lack of spaces.

## Link Roles: `rel` attributes
Link attachments and links within a PDF (see [[]]) can now have values of the `rel` link attribute specified for them. Certain rel values have predefined meanings to Tizra. Other values can be used to activate special handling of link targets by means of javascript. Values that are currently significant to Tizra are:
+ `lightbox` It is assumed that links with this attribute are links to images, and that the URLs are suitable for placement in an `img` tag. When clicked in the reader, a `lightbox` link will create a jQuery Mobile popup for the image and expose it. The Title attribute of the link, if present, will be used as a caption for the image popped up. The popup can be dismissed by clicking outside the image, but also has a close box for users who prefer that. The caption should be styled to a reasonable max-width if long captions are likely. There is currently not a way to specify the size of an image in advance, and so that popup will not be placed until the image has loaded (and the size is known), or until the load has failed (in which case the browser's default "broken image" will be used).
+ `external` This rel value is used in the default jQuery Mobile fashion, to indicate a link that should not be loaded by Ajax linking. This should be be used if you want to load an external link into the current window.

###Custom link relations
If you use another value for the `rel` attribute, it can be used to trigger a custom jquery popup, perhaps containing an iframe or other custom markup for interacting with an HTML quiz, video or Flash content, etc.

When a link with a `rel` attribute and the `t-tizra-link` class is loaded by the Tizra reader, a search is made for the 