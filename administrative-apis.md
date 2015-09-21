# Introduction to JSon administrative APIs

These APIs allow for advanced remote administration of Tizra sites, including updates, publication, etc.  Contact Tizra before using these interfaces to ensure that you receive appropriate support, and that you can be notified of any changes or adjustments to the APIs.

Tizra has adopted the use of JSon data formats for the transmission of information in our APIs. We lose a little bit in terms of XML tooling (most significantly the several XML schema languages that could be used). The tradeoff makes good sense given the overall gain in the simplicity of the programming at both ends, the widespread adoption of JSon in many places, as well as its inherent integration with browser technology.

This page attempts to give the context needed to understand and get started with the API. as well as the practical details (authentication) needed to use it. The actual calls are summarized here:


* [getting content and status (GET-api)](GET-api)
* [updating content directly (PUT-api)](PUT-api)
* [changing status, updating matching documents, etc. (POST-api)](POST-api)
* [deleting things (DELETE-api)](DELETE-api)
* [User Account Management (UserData-api)](UserData-api)
* [How asynchronous request processing works (POST-asynch-api)](POST-asynch-api)
* [Session-based login (POST-session-login)](POST-session-login)
* [Managing Licenses for accounts (licenses-api))](licenses-api)

# Information about the Tizra data model

In managing publications in the Tizra system, there are many options for how to divide, aggregate, and tag data. Understanding the options is the best way to ensure that your efforts remain flexible, and that the results are maintainable. While you can orient yourself to the structure of the API without it, a basic undestanding of the Tizra data is a prerequisite to understanding the the specifics of the API operations.

[Introduction to issues in document modeling with Tizra](document-modeling)

[Tizra objects are represented by hierarchical data records using JSon notation.](Tizra-data-records)

# General considerations on REST and Tizra APIs

Tizra's Json protocols are intended to be RESTful in a relatively serious way. They use HTTP mechanisms and verbs (including `GET`, `POST`, `DELETE`, etc.). Tizra's REST URLs frequently include query parameters. HTTP status codes are used to indicate the success of operations and whether they can be retried or not. Administrative operations (most often `POST` or `PATCH`) either return an immediate status, or create a resource to represent the request. Such request resources can be polled to determine status, although callbacks are strongly preferred to polling when a notification of a completion status is required.

## HTTP methods supported

The REST approach defines, to a large extent, the appropriate HTTP methods to be used for different content management operations, and so the following protocol discussion is organized by methods. In all the following discussions the work __server__ will indicate the target of an HTTP operation, and the word __client__ will indicate the machine performing an operation. This should ensure clarity even though many of the these operations will be unattended interactions between systems that _are servers_ in the simple sense. 

HTTP `POST` is used for non-idempotent operations. These are operations that may change the state of a server on every successful completion, even if multiple operations with identical inputs are performed. In particular, `POST` is used for operations that create a resource at a new URL location determined by the web server and not the client. 

## HTTP response codes and operation results

+ `2xx` responses indicate success.

+ `3xx` indicate redirects (which may not be supported by all clients); note that the `Location:` header is used in non-redirect HTTP responses as well, to indicate URLs relevant to the result of a request.

+ `4xx` responses indicate some form of error in the request itself, so the request should not be retried as is.  This could be a syntactic problem with the request, or due to its referring to nonexistent data on the server (e.g. `404`).

+ `5xx` errors indicate server problems that may be resolved at a later time, or an unexpected error such as a bug. Recording such requests for later retry may make sense.

[Full description of error and result returns can be found in the http response documentation](HTTP-status-conventions)
 
## API Versions and undocumented features
A documented version of a Tizra JSon interface establishes a contract about information that is guaranteed to be provided or accepted (depending on the verb).A Tizra interface may provide additional fields or information, or accept additional options or information. Clients should not treat the delivery of extra information as an error, and may make use of it in any way. If your application *depends* on undocumented fields or operational options, you should make sure that the features in question will persist, and Tizra will commit to support of that feature by documenting the additional protocol elements.

Sometimes additional information or command options result from the use of a  standard representation of a Tizra object in multiple parts of the protocol -- at other times such fields may support Tizra-internal functions. Further development may at any time remove such additional information.

# Authentication for administrative API functions:

Most Administrative calls will be made from an external processor of some kind, generally integrated
with some other production or upload tools. While the standard Tizra authentication cookies and mechanisms
will work for the administrative API, this is supported to allow browser-side tools to be created,
and to accomodate use of the administrative version of the query API in a browser.

Most remote agents will access the administrative APIs over a secure connection using a simple API token to authorize a JSon API call.
The token is included in a custom `Tizra-Authentication-Token` header on each API. This method can only be used over a secure connection, and
provides security against traffic sniffing, though it does not protect against man in the middle attacks or DNS poisoning.

The API token can be set in the Advanced Site properties tab of a site.

# URLs

Just as the query API is located in the  `/api/` URL tree, the administrative APIs are located in the `/admin-api/` URL tree. Each admin-api URL includes the site code of the site in question as part of the URL, _e.g._ `/admin-api/19gb/`

[Administrative access to the query API](GET-api) is required to search [information about user accounts](Account-Updates) and will return additional information (_e.g._ about unpublished documents and non-user-visible properties of an object). 

## Server names (Live, Staging, Content management)

Every Tizra site has a published state with a custom hostname, like (http://abedemo.tizrapublisher.com/). Each site also has some system generated hostnames that are permanently available (indeed the public hostname is implemented by a `CNAME` DNS entry to one of these).

Each of these names is currently constructed by the system in a regular way, and using them with the JSon Query interface will allow access to the metadata published to that variant of the site:

+ **Live site:** `s<some number>.tizrapublisher.com` _e.g._ (http://s26475054.tizrapublisher.com/) 
+ **Testing site:** `s<some number>-test.tizrapublisher.com` _e.g._ (http://s26475054-test.tizrapublisher.com/). Accesses to the test site must be made by a user logged into an administrative account, but that account is not granted any special access privileges.
+ **Staging site:** `s<some number>-preview.tizrapublisher.com` _e.g._ (http://s26475054-preview.tizrapublisher.com/). Access to this requires an administrative login, and all access is granted, although offers are displayed, as on the live site.
+ **CMS site:** `s<some number>-cms.tizrapublisher.com` _e.g._ (http://s26475054-cms.tizrapublisher.com/). This is not guaranteed to be a complete and consistent site when accessed in a browser (since derived objects like Pages are created only on publication of a document), but resources and metadata fetched under this hostname reflect the unpublished content in the administration interface.

For instance 
`http://s26475054-cms.tizrapublisher.com/api/query?tizra-id=2s22` would return information on the content-management state of an object, while 'http://s26475054.tizrapublisher.com/api/query?tizra-id=2s22' would return information on the live state of that object, _if and only if_ it is published to live.
