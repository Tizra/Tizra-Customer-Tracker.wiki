# `DELETE` operations

# (Server): Deleting a Tizra object

Performing a DELETE HTTP operation on the Management URL of an object will delete it from the system.

For instance, 

It is not possible to use query URLs to delete multiple objects.

The following kinds of objects are currently deleteble:

+ Tizra objects:
*`site-prefix`*`/objects/tizraid`

+ Asynchronous requests:
*`site-prefix`*`/requests/tizraid`

+ Source files:
*`site-prefix`*`/objects/`*`tizraid`*`/source-name/`*`file-name`*

Examples:

`/admin-api/9p2/objects/s23uw`

`/admin-api/9p2/objects/s23uw/PdfSource/testing.pdf`

