## License `GET` method

The license management operations available via `GET` are information on individual licenses, and various formats of lists of licenses.

### License information

A Tizra licenses represents a user's or a user group's right to access content. It links a user or group of users to a piece of content. Tizra does not limit access control to any one kind of content, so the item in question could be a Book, Collection, an Excerpt corresponding to a Book chapter or an Article, etc. Each licenses has an associated `term-sheet` which specifies the precise limits on that access. These limits can include duration of access, scope of the relevant content (e.g. should attached files be included or not), etc.

The basic License information appears in the top-level of the JSON record representing the license. These top-level items are called `fields` in Tizra. One of the fields contains uder-definable properties that can be used to tailor the information stored with a license.

#### Example: Retrieving information about an individual license

Information about a particular license can be retrieved by performing a get to the license management URL returned by the License listing method. For instance a `GET` from `https://s1001-admin.tizrapublisher.com/admin-api/9p2/licenses/274948339` might return a result like this:

	{
		"user": "frosa@tizra.com",
		"id": 9576327,
		"controlled": "9udm",
		"status": 1,
		"is-online-sale": true,
		"parsed-props": {
			"gimpus": "I am a gimpus",
			"AdminTags": [
				"gogo",
				"hoo"
			],
			"isFreeAccess": false
		},
		"props": {
			"gimpus": "I am a gimpus",
			"AdminTags": "gogo;hoo",
			"isFreeAccess": "false"
		},
		"terms": {
			"is-expired": false,
			"duration": "perpetual",
			"excluded-views": [
			    "sourceDownload",
				"attachment"
			]
		},
		"active": true,
		"creation-date": "Mon Sep 21 13:44:15 EDT 2015"
	}

Other fields may be returned as the interface evolves, but the License fields (top-level) in this example are all guaranteed to be returned.

#### License Fields

Top-level Fields that that may be returned include:

+ `id` This is the unique ID of the license.
+ `user` This contains the name of the user account to which this license grants access, if it applies to an individual user.If it was a purchase, this is the purchaser.
+ `user-set` This contains the name of the user set to which this license grants access, if it applies to a user set rather than an individual user.
+ `terms` Contains a map whose fields define the business terms enforced by the license. These copied from the offer from which the license is created. 
+ `active` This is a calculated value that indicates whether the license is currently active and  un-expired.
+ `creation-date` When the license was created.
+ `controlled` This is the tizra-id of the object to which the license grants access.
+ `parsed-props` This field holds the properties of the license. License properties are based on the properties of the offer from which the license was created. Some licenses may not have `parsed-props` set (either because they pre-date this feature, or because of how they were created).  Some properties may have special names starting with the strings "t-" or "Tizra-" which may have special meaning, and configure special forms of access control.
+ `status` This indicates the status of the license:
   + 0 `license-pending` This idicates that the license has not yet been used, in which case, details like expiration date may not yet be determined.
  + 1 `license-active` This license is currently in use to control access to a particular object.
  + 2 `status-consumed` The rights granted by this license have been consumed. Consumable are: rights to a limited number of items in a collection (a _multipack_ license); limited page accesses (as used in _sampling_ licenses).
  + 3 `status-cancelled` This license has been cancelled by the action of an administrator.
+ `is-online-sale` this boolean value is set to true if Tizra's online commerce system created the license.
+ `props` This field is included for compatibility, and contains a string representation of `parsed-props`.

#### Tailorable License properties

Each license contains a `parsed-props` field that holds Tizra properties for that license. These properties can be supplied directly via the API or an SSO implementation. (The `props` field is an older format of this information, supplied for compatibility with older clients).

#### Tailorable License properties in e-commerce
When Licenses are created by e-commerce, the licese properties are specified on the Offer describing the pruchase made by the user. This allows information like product identifiers to be attached to each offer, and thus propagated to each License created. 

In some cases, it may also be useful to have additional properties to indicate other information, such as a subscription type. Tizra `term-sheets` for access control have a lot of options. Setting a property which represents a product class, removes the need to parse the full access control record supplied with the license.

### Listing licenses

License lists can include additional information, can be restricted. The list values returned from this operation are paginated the same way as values returned from the [[JSON Query Interface]], which means that the operation can take Tizra-standard pagination parameters.

#### License query parameters
Query parameters that can be supplied include:

  + **`start`**: *(integer)* Specify the starting page for a paginated list of results, as described in the query interface,
  + **`page`**: *(integer)* Specify the maximum number of items in a single "page" of a paginated result. The default limit is 100 if none is specified.
  + **`limit`**: *(integer)* Specify the maximum number of items to be returned in total. If no limit is supplied all items found will be returned.
  + **`full-list`**: *(boolean)* If value is true, the licenses in question will be included directly in the result. If unspecified, or false, the result will be a list of URLs for retrieving information about each license.
  + **`date-start`**: *(ISO date)* Date of the first license creation  that will be included in the list. *(This is inclusive)*
  + **`date-end`**: *(ISO date)* Date of the first license creation date that will not be included in the list. *(This is exclusive)*
  + **`transaction-grouping`** *(boolean)* If this is specified and true, information will be included about the transactions that created the licenses. A single transaction can create multiple licenses at a time, so when this format is specified, the licenses will be grouped under their transactions. When this is specified licenses that were not created by the commerce system will not be listed, as there is no corresponding transaction under which they can be grouped. 

#### License list examples
A list of the management URLs for all licenses in a site is available by a  `GET` operation to the admin-api `/licenses` URL path, for instance a URL like `https://s1001-admin.tizrapublisher.com/admin-api/<site-code>/licenses` will return a potentially paginated list of all the licenses for a particular site.

An example return value from a `GET` request to `https://s1001-admin.tizrapublisher.com/admin-api/19gb/licenses` might look like this:

	{
		"size": 15,
		"result": [
			"/admin-api/19gb/licenses/214420900",
			"/admin-api/19gb/licenses/431555962",
			"/admin-api/19gb/licenses/11385982",
			"/admin-api/19gb/licenses/11385984",
			"/admin-api/19gb/licenses/128619993",
			"/admin-api/19gb/licenses/132592240",
			"/admin-api/19gb/licenses/137205823",
			"/admin-api/19gb/licenses/20677190",
			"/admin-api/19gb/licenses/36285881",
			"/admin-api/19gb/licenses/359055483",
			"/admin-api/19gb/licenses/431555058",
			"/admin-api/19gb/licenses/431555969",
			"/admin-api/19gb/licenses/259823482",
			"/admin-api/19gb/licenses/171557171",
			"/admin-api/19gb/licenses/274948339"
		]
	}

The following request would retrieve a simple license list with full results:

`https://s1001-admin.tizrapublisher.com/admin-api/19gb/licenses?limit=4&full-list=true`

might return results looking like this:

````
{
    "result":[
        {
            "user":"remoteuser",
            "id":214420900,
            "controlled":"-1",
            "parsed-props":{
                "isFreeAccess":false
            },
            "status":1,
            "is-online-sale":false,
            "props":{
                
            },
            "terms":{
                "is-expired":false,
                "is_expired":false,
                "excluded_views":[
                    "sourceDownload"
                ],
                "duration":"perpetual",
                "excluded-views":[
                    "sourceDownload"
                ]
            },
            "active":true,
            "creation-date":"2014-07-15 14:24:27.536"
        },
        {
            "user":"su@tizra.com",
            "id":11385982,
            "controlled":"1qm0",
            "parsed-props":{
                "isFreeAccess":false
            },
            "status":1,
            "is-online-sale":true,
            "props":{
                
            },
            "terms":{
                "end-date":null,
                "end_date":null,
                "is-expired":false,
                "is_expired":false,
                "excluded_views":[
                    "sourceDownload"
                ],
                "duration":36,
                "excluded-views":[
                    "sourceDownload"
                ],
                "start_date":null,
                "start-date":null
            },
            "active":true,
            "creation-date":"2009-01-06 13:52:13.039"
        },
        {
            "user":"",
            "id":11385984,
            "controlled":"1qm0",
            "parsed-props":{
                "isFreeAccess":false
            },
            "status":1,
            "is-online-sale":true,
            "props":{
                
            },
            "terms":{
                "end-date":"2009-02-19 00:00:00.0",
                "end_date":"2009-02-19 00:00:00.0",
                "is-expired":true,
                "is_expired":true,
                "excluded_views":[
                    "sourceDownload"
                ],
                "duration":36,
                "excluded-views":[
                    "sourceDownload"
                ],
                "start_date":"2009-01-14 00:00:00.0",
                "start-date":"2009-01-14 00:00:00.0"
            },
            "active":false,
            "creation-date":"2009-01-06 13:52:18.817"
        },
        {
            "id":128619993,
            "controlled":"elsk",
            "parsed-props":{
                "isFreeAccess":false
            },
            "status":1,
            "is-online-sale":false,
            "props":{
                
            },
            "terms":{
                "sampling_limits":1,
                "is-expired":false,
                "sampling-limits":1,
                "is_expired":false,
                "excluded_views":[
                    "attachment",
                    "sourceDownload",
                    "pdfdownload"
                ],
                "duration":"perpetual",
                "excluded-views":[
                    "attachment",
                    "sourceDownload",
                    "pdfdownload"
                ]
            },
            "active":true,
            "creation-date":"2013-06-28 14:12:14.646"
        }
    ],
    "size":40,
    "next":"/admin-api/19gb/licenses?limit=4&full-list=true&start=4"
}
````

#### License list grouped by Transaction

This example shows what transaction-oriented lists look like. **(Note that this is an alpha specification; specific fields and formats of the Transaction record are still subject to change, but they are unlikely to change in very significant ways)**:


A request like this:

`https://s1001-admin.tizrapublisher.com/admin-api/19gb/licenses?start=2018-06-28&transaction-grouping=true`

might return something like this:

````
{
    "result":[
        {
            "id":234242,
            "status":1,
            "fulfiller": "fulfiller_paypalpro",
            "transaction-id": "7043201UUI13793Y||44395475-15378234231428-1710537510",
            "user-name": "someuser",
            "first-name": "John",
            "last-name": "Doe",
            "tax-country": "US",
            "tax-state": "NY",
            "tax-city": "NY",
            "tax-rate": "0.0",
            "tax-amount": "0",
            "zip-or-region": "13350",
            "transaction-amount": "10.00",
            "transaction-currency": "USD",
            "user-tizra-id": "sd9xde3",
            "transaction-time": "2018-07-23 19:44:17.29",
            licenses: [
            	"/admin-api/19gb/licenses/214420900",
				"/admin-api/19gb/licenses/431555962"
            ]
        }    ],
    "size":1
}
````

Full information on the licenses could be obtained like this:

`https://s1001-admin.tizrapublisher.com/admin-api/19gb/licenses?start=2018-06-28&transaction-grouping=true&full-list=true`

giving a result like this (abbreviated for clarity):

````
{
    "result":[
        {
            "id":234242,
            "status":1,
            "fulfiller": "fulfiller_paypalpro",
            "transaction-id": "7043201UUI13793Y||44395475-15378234231428-1710537510",
            "user-name": "someuser",
            "first-name": "John",
            "last-name": "Doe",
            "tax-country": "US",
            "tax-state": "NY",
            "tax-city": "NY",
            "tax-rate": "0.0",
            "tax-amount": "0",
            "zip-or-region": "13350",
            "transaction-amount": "10.00",
            "transaction-currency": "USD",
            "user-tizra-id": "sd9xde3",
            "transaction-time": "2018-07-23 19:44:17.29",
            licenses: [
		        {
		            "user":"remoteuser",
		            "id":214420900,
		            "controlled":"-1",
		            "parsed-props":{
		                "isFreeAccess":false
		            },
		            "status":1,
		            "is-online-sale":false,
		            "props":{
		                
		            },
		            "terms":{
		                "is-expired":false,
		                "is_expired":false,
		                "excluded_views":[
		                    "sourceDownload"
		                ],
		                "duration":"perpetual",
		                "excluded-views":[
		                    "sourceDownload"
		                ]
		            },
		            "active":true,
		            "creation-date":"2014-07-15 14:24:27.536"
		        }, 
		        
		        ... etc., more licenses ...
            ]
        }
    ],
    "size":1
}
````




