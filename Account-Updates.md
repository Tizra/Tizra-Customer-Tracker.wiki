Description of interface for updating a remote server on certain User Administration events.

The remote server will encrypt the connection using https and authenticate by means of Client certificates. Basic authentication (acceptable over an encrypted, validated connection) can perhaps be added as an optional additional protection.

Messages are sent via PUT to single service URL, and are in JSon format. The JSon formats described here are very similar to the [general Tizra JSon Interface](JSon).

# Operations
## account property update
This is essentially a user record, with the field `event` added to it.

```
{
        "event": "account-update",
        "tizra-id":"Id of the account",
        "email":"some.user@some.server",
        "props":{
                "FirstName":"david",
                "LastName":"durand",
                "Some account property": "sub1;sub2;sub3",
                ...
         },
         ... other properties, as system is extended.
            Expect that other fields may show up here (generally you should ignore them,
            and in any case do not count on their presence or meaning
             unless they are documented.
}
```

## create an account
This is essentially identical to the update operation, but notes that that account did not 
previously exist in the Tizra system.

```
{
        "event": "account-create",
        "tizra-id": "Id of the account",
        "email":"some.user@some.server",
        "props":{
                "FirstName":"david",
                "LastName":"durand",
                "Some account property": "sub1;sub2;sub3",
                ...
         },
         ... other properties, as system is extended.
            Expect that other fields may show up here (generally you should ignore them,
            and in any case do not count on their presence or meaning
             unless they are documented.
}
```

## purchase
```
{     "event" : "purchase",
      "tizra-id": "some string",
      "user":    { ... as in account-update minus the "event" field ... },
      "total": float,
      "currency-code": "USD",
      "items" : [
           {   "tizra-id": "232kj",
               "name": "",
               "props": {
                       "product-code": "",
                       ... potentially other properties ...
                },

                "offer-id": "tizra-id",
                "price": float,
                "currency-code": "USD",
                "license-id": integer
                  ... perhaps others ...
           }, 
           { other purchases in same transaction} ...,
           { If taxes were charged, they will be treated as special items, with the a unique name
              and product code identifying the specific type of tax }

      ],
}
```

The purchase operation includes a product-code property in the item record. This is available for synchronization with the external agent's product-code database. The product code is filled in based on the Offer under which a purchase was made, or based on product that was purchased, in that order of priority. So if the Offer has a `productCode` property, that is the value that will be used in the purchase record. If the Offer does not have an associated `productCode` then the value of the `productCode` property on the purchased content will be used instead. If neither of these two properties are present, a unique tizra-assigned product code string will be used, composed of the TizraId of the item sold, a hyphen, and the TizraId of the offer.

In planning a commerce integration with a separate data management engine, the first decision to be made is whether the Tizra product database is the authoritative source for product identities, or whether that is at the external database. Where the many offers or remixed products are being managed, we recommend that Tizra's database be the primary source for product identifiers. This is the easiest scenario:
 * no `productCode` properties are defined
 * Tizra will create identifiers for all distinct purchasable items.

When Tizra is not controlling the identifiers, product codes should be used. If the terms of sale for each distinct unit of content are the same, product codes should be assigned to content. If the same content can be sold with different access control rules at different price points, or to different audiences at different price points, then the `productCode` should be attached to the various Offers.

Because each purchase will have just one product code, care is required if you need to mix product codes on both Offers and on content.
 
# Operation responses
HTTP response codes should be used to signal errors, according to the [standard](https://tools.ietf.org/html/rfc2616#section-10).

Currently, the only codes that we will process are: 
* `200` Success. The information will be marked as transmitted at the Tizra end, and the operation will not be retried
* `3XX` Redirects will not be accommodated for this interface, and will be treated as a fatal
error and not retried.
* `400` bad syntax. The request cannot even be parsed properly, and retrying won't help. This can be used for any non-retryable error. In general, 400 errors should be used when retrying won't help.
* `406` bad semantics. The request is not valid, and retrying won't help.
* `401` Additional authentication over the SSL channel may be supported at some point, and this is the only 401 code on which the Tizra server might retry an operation.
* `503` or `500` or will indicate an operation
failure, and the content of the message-body will be the error
message. 500 should be used for errors when retrying may work at a later time.


## A few preliminary notes on access control
The tizra-id is the database UID for any item in the Tizra system. So each record or subrecord that has a tizra-id is an object on our database.

 I didn't really explain the e-commerce before. Here the object model in a (hopefully) simple paragraph. Capitalized words are objects in the system.

A User gets access to an Object, because they have a License which links a (User,Object) pair to a Termsheet (a description of the access control rules that limit that User's access to that Object). A user gets a License in a few ways, but the in this case by making a purchase described by an Offer. An Offer specifies the Termsheet for the license the user will get once the offer is purchased (or accepted for free). That offer may be restricted to different user groups, etc. (It's also possible for people to get Licenses by being assigned one by an administrator, or based on their membership in a Group, as determined by a boolean test on the AdminTags associated with an account). 

yes, we're literally pulling these components from our object models. That's why you may see other fields which you can ignore. The "props" section of Offers and Users is something that can be reconfigured at any time. Other fields are more wired into the system's workings. It's worth noting that tizra-ids are strings, and not numbers.
 