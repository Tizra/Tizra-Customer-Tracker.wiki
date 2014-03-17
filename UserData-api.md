# User Account Information

User accounts have associated metadata like a publication, and can be updated by the same basic Methods as publications.

The MetaType for user information is `UserData`.

Associated with a User is a list of the `Licenses` attached to that user that define the user's privileges and purchases.

It is possible to directly fetch the information for a user by use of a `GET` operation on that user's management API URL. See [the `GET` API documentation for details](wiki/GET-api)

## UserData Type

Both user accounts and licenses can have associated properties which can be tailored as needed. These show up as the "props" field in the JSon record descriptions below. The basic types that you might be interested in using in this scenario are: keywormost useful data typs for use in access control are `keyword`, `boolean`, `integer`, `date`, or the associated list types: `keyword-list`, `boolean-list`, `integer-list`.  [more on Types](wiki/MetaTypes)

A UserData record represents the identity of a user in the Tizra system. As always, Tizra JSon records may contain additional fields that are not described here -- additional fields can be safely ignored. In actual records, you will see some duplicate fields with slightly different names (included to support older uses of the JSon records).

Here's a typical example:

```
{
   "email": "test@tizra.com", 
   "metaType": "UserData", 
   "props": {
       "AdminTags": ["tizra.com", "remote", "code"], 
	"IsTeacher": true,
       "City": "Providence", 
       "CountryCode": "PL", 
       "Email": "", 
       "EmailAddress": "", 
       "FirstName": "david", 
       "JobFunction": "232", 
       "LastName": "testo", 
       "Province": "", 
       "SchoolDistrictOrg": "", 
       "State": "", 
       "Street": "9 Catalpa Road", 
       "Street2": "", 
       "Tizra-customUrl": "", 
       "Zip": "02906"
   }, 
   "tizra-id": "pfss", 
   "url-id": "pfss", 
   "user-status": 1, 
   "user-status-description": "Active"
}
```

In this example, I've added an IsTeacher property with a boolean value to indicate whether the individual is a teacher. User groups in Tizra are based on the "AdminTags" property. The presence of a value in that keyword list indicates a property of the user in question. Instead of a boolean value keyword propety, we could instead add a "teacher" tag to this list, which would allow it to control group membership (and access control) directly.

As with publication updates each field or property is updated individually, (but all at once, even if it's a list); this means that adding a tag to a user must be done by first reading the current tags for the user, updating the list, and submitting the update.

The email field is the account name of the account. It need not be an email address, and if you wish it not to be, then you can create a property (visible in "props") to hold the actual email address.

## `UserData` operations

It is not currently possible to create User accounts using the API.

When updating a User account the `meta-data` property must be specified and equal to `UserData`. It is not possible to change the username of an account,  or the `user-status` of the account via the API at this time, but all props, including `AdminTags` can be updated.

## Finding Users

The UserData meta-type can be used in the [[JSon Query Interface]], however the secure variant of the query interface must be used, based at `/admin-api/site-id/query`, since user account data is privileged information. 

## Licenses

A license record looks like this:

{
   "active": true, 
   "controlled": "hed", 
   "props": {
       "testProp": "test value"
   }, 
   "terms": {
       "duration": 30, 
       "end-date": null, 
       "excluded-views": [], 
       "is-expired": false, 
       "start-date": null
   }
}

In case where you are examining a license to allow an external system to make an access control decision (as for an external resource), you should create a Tizra-local resource to represent the external resources and indentify it by the `tizra-id` of that resource. Licenses on that resource will have `controlled` values containing that `tizra-id`.