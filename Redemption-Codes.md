# Redemption Codes

Redemption codes are a way to create a code that will grant privileges to a Tizra User. Redemption codes can package up any Tizra access control privileges (as specified in Licenses and Offers), or can add tags to an account (which can make that account a member of a User Set).

One unique capability of Redemption codes is the ability to create a *Session License*, which only lasts for the duration of a single web session. Combined with control over the number times a code can be used, it provides another way to provide sampling or review access to content.

The details of how the different types of codes work is explained in the [[API documentation|POST-redemption-api]]. More documentation on Codes and their management is forthcoming in the Tizra User Guide.

## Using a code

The API can return the codes in the form of a URL that will redeem the code (prompting the user to log in, or create an account, if that is sensible). These URLs look like this:

`https://secure.agilepdf.com/redeem/<site-code>?redemptionCode=<some-code>&successUrl=<fill-in-a-URL-path-here>`

Redemption can also be performed by POST in the obvious way:

`POST` to `https://secure.agilepdf.com/redeem/<site-code>` with form fields `redemptionCode` and `successUrl`.

The `successUrl` can be used to redirect the user to a bookshelf or account page, or even directly to relevant content within the site. The `site-code` is the alphanumeric code that shows up in your administration URLs.

So for instance, a minimal redemption code form might look like this:

````
<form action="https://secure.agilepdf.com/code1" method="post">
<input type="hidden" name="successUrl" value="/~userInfo" />
<p><b>Enter Redemption code</b><input name="redemptionCode" type="text" /></p>
</form>
````

If the user is already logged into Tizra, the code is applied to the user account, and the user is redirected. Otherwise, the codes is recorded, and the Registration template page is used, offering the user the ability to log in or registers a new account, after which the account privileges are updated, and the user redirected to the `targetUrl`.

If no `targetUrl` is specified (or a blank one is given), the user will remain on the registration page, which will show a notification that redemption was successful.

## API access and management
The Tizra Commerce tools include the ability to manually create and update access codes in batches. There are also API calls that allow allocation of new codes and management of existing codes:

+ **[[POST-redemption-api]]**
+ **[[GET-redemption-api]]**

