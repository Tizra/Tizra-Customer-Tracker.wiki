## Creating a Tizra session with externally controlled authorization and authentication information

The tizra `session-login` function allows an administratively privileged API function to create a login session with privileges and identity information dynamically determined at a remote server.

A `POST` operation to the `/admin-api/<site-code>/session-login` will create the session and session privileges as determined by a JSon  record, like this:

```
{
     "user-name": "username",
     "props": {
         "FirstName": "David",
         "LastName": "Durand",
      },
      "site-path": "URL path for site",
      licenses: [
          {
              "offer": "tizra-id",
              "match-objects": true,
              "match-property": "prop-name",
              "match-values": [
                 "value1", "value2", ...
              ]
           },
           ... other license records, if needed ...
      ],
      permanent-licenses: [
          {
              "offer": "tizra-id",
              "match-objects": true,
              "match-property": "prop-name",
              "match-values": [
                 "value1", "value2", ...
              ]
           },
           ... other license records, if needed ...
      ]
}
```

This record can contain the following fields:

* `user-name` an account name to be used for the virtual acccount associated with the session to be created.
* `props` properties of the virtual account to be created for the session.
* `site-path` if present, is a URL path to a page on the site to which the user should be redirected once they are logged in.
* `licenses` an array of specifications of licenses to be created for the session. Each license specification is a map with the following fields:
    * `offer` This field is mandatory and represents an offer describing rights that should be applied to the session.
	* `match-objects` if this field is false or not present, the offer should be applied as-is, granting access to the object that owns it. If this field is present, and has the value true, the terms of the offer will be applied to all matching Tizra objects as determined by the `match-property` and `match-values` fields. 
    * `match-property` The name of a Tizra property that should be used as a key to match values to determine access rights.
    * `match-values`  If the value is an array, each item in it represents a value. Any Tizra object that matches any of these values, will get access.
* `permanent-licenses` an array of license specifications (just as in the `licenses` field), for licenses that will be permanently added to the account. Note that this option will create duplicate licenses if called more than once with the same specification.

The return result includes a URL that will update a user's session privileges appropriately (it contains a unique token that links the result of the API request made by a remote server to a site access request made from the user's browser). This URL is given in the Location header of the result. The JSon record returned will contain the URL as the value of the `location` field.
