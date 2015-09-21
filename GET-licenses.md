## License `GET` method

#### Listing licenses
A list if the management URLs for all licenses in a site is available by a  `GET` operation to the admin-api `/licenses` URL path, for instance a URL like `https://secure.agilepdf.com/admin-api/<site-code>/licenses` will return a potentially paginated list of all the licenses for a particular site.

An example return value from a `GET` request to `https://secure.agilepdf.com/admin-api/9p2/licenses` might look like this:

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

The values returned from this operation are paginated the same way as values returned from the [[JSon Query Interface]].

#### Retrieving information about a license

Information about a particular license can be retrieved by performing a get to the license management URL returned by the License listing method. For instance a `GET` from `https://secure.agilepdf.com/admin-api/9p2/licenses/274948339` might return a result like this:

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
			"death",
			"sourceDownload",
				"attachment"
			]
		},
		"active": true,
		"creation-date": "Mon Sep 21 13:44:15 EDT 2015"
	}

Other fields may be returned, but the License fields (top-level) in this example are all guaranteed to be returned.

Fields that may be returned include:

+ `user` This contains the name of the user account to which this license grants access, if it applies to an individual user.
+ `user-set` This contains the name of the user set to which this license grants access, if it applies to a user set rather than an individual user.
+ `controlled` This is the tizra-id of the object to which the license grants access.
+ `status` This indicates the status of the license:
   + 0 `license-pending` This idicates that the license has not yet been used, in which case, details like expiration date may not yet be determined.
  + 1 `license-active` This license is currently in use to control access to a particular object.
  + 2 `status-consumed` The rights granted by this license have been consumed. Consumable are: rights to a limited number of items in a collection (a _multipack_ license); limited page accesses (as used in _sampling_ licenses).
  + 3 `status-cancelled` This license has been cancelled by the action of an administrator.
+ `is-online-sale` this boolean value is set to true if Tizra's online commerce system created the license.
+ `id` This is the ID of the license.
+ `parsed-props` This field hold a Map containing the properties of the license. License properties are based on the properties of the offer from which the license was created. Some licenses may not have `props` set (either because they pre-date this feature, or because of how they were created).  Like publication properties some may have special names starting with the strings "t-" or "Tizra-" which may have special meaning, and configure special forms of access control.
+ `props` This field hold a Map containing the properties of the license in string form. It is included for compatibility; `parsed-props` is usually a better choice.
+ `terms` Contains Map whose fields define the business terms enforced by the license. These copied from the offer from which the license is created. 
+ `active` This is a calculated value that indicates whether the license is currently active and  un-expired.
+ `creation-date` When the license was created.