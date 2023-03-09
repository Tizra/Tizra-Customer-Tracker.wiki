# Access Control

Access control in Tizra is based, like all access control systems, on the user identity (`User`), and the content being accessed (`Content`), as well as type of operation the `User` is attempting to perform. In Tizra, operations are almost basically "read" operations that generate a web page. However, each page template can be individually controlled because it has a `ViewId` associated with it. File downloads also have unique `ViewIds`, allowing individual attachment areas (and PDF downloads) to be explicitly controlled. This is how, for instance, a book can have teacher-only resources stored in it without giving answers to students.

The final result of a user request depends on site settings, as well as the particular `User` and the (`Content` and `ViewId` of their request).

The following summarizes some of the basic facts in bullet form:
 + `User` is a Tizra account. Without special configuration a being logged in as a `User` does not grant any special access not granted to sessions where no user is logged in.
    + A `User` can have a `License`, which grants access to particular views of an object.
    + A `User` may also be a member of one or more `Account Sets` based on the tags in the user account's properties. `Account Sets` can also have associated licenses.
    + Standard site configurations include an `All Users` `Account Set`, which can be used to grant privileges to everyone with a valid login.
    + In single sign-on (SSO) implementations, a Tizra account is created and/or updated at login.
 + Sessions with **no** logged in `User` may have privileges granted to them, by means of special `Account Sets` requiring one of the tags `NOT_LOGGED_IN` or `LOGGED_OUT`. (The two tags function identically, and the duplication is simply a historical quirk).
 + The `Home Page` of a site represents the whole site, but is also a piece of `Content` itself. Many standard `ViewIds` are typically handled by directly by the site. However, as the home page also "owns" all content, one must be very careful in adjusting the global access privileges.
  + The `ViewId` _may_ appear in the URL:
     + as a final component preceded by a tilde `~`, e.g. `~registerUser`;
     + downloads and site assets are usually represented by a viewID with two tildes `~~` based on the name of the `source` or attachment area, e.g. `~~Attachments/download.xls`, `~~PdfSource/0`
  + The ViewId for a request may be determined by the server based on various checks, as for instance, `~accessDenied`, which is normally not visible in the URL, and which represents the page displayed when an attempt is made to access something to which a user does not have access.
  + If the URL does not contain a `tizra-id` or custom URL for a piece of content, the view is applied to the Site Object.
  + If no view is specified, the view used is `~toc`.

Site settings for access control (and modifications to them) are all based on two lists:
  + `freeUserViews` a list of views that are explicitly permitted.
  + `restrictedUserViews`, a list of views that must be authorized by a `License`, which must be attached to either the `User` or an active `Account Set`.

The selection of site access options in the Site Settings allows a choice between four preconfigured options, with different free and restricted views:
  + open (no restrictions)
     + `freeUserViews`: 
     + `restrictedUserViews`:
  + block access to documents only (unauthorized visitors can see site pages and abstracts but not documents)
  + block access to documents and metadata (unauthorized visitors can see site pages only)
  + private (everything is restricted to unauthorized users, including the home page)

It is possible for a single object to override the site view settings for 