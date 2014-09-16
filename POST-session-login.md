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
      licenses: [
          {
              "offer": "tizra-id",
              "match-property": "prop-name",
              "match-values": [
                 "value1", "value2", ...
              ]
           },
           ... other license records, if needed ...
      ]
}
```

Fie