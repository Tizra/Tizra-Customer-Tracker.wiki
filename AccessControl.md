# Access Control

Access control in Tizra is based, like all access control systems, on the user identity (`User`), and the content being accessed (`Content`), as well as type of `Action` the `User` is attempting to perform.

In Tizra all `Action`s are a request to view some content, but there are multiple ways (`View`s) that content can be delivered, corresponding to possible types of access. For instance, access to the `Attachments` area of a publication can be separately granted from access to read the content in the reader. The object that represents  Every page delivered by Tizra is 

 + `User` is a Tizra account. 
    + a User can have a License, which grants access to particular views of an object.
    + A user may also be a member of one or more `Account Set`s based on the tags in the user account's properties. `Account Set`s can also have associated licenses
    + User sets can 
User accounts have Tags on them. Relevant access control for `Users

 The link between these is configured either by default access rules for the site, or by a `License`, which grants access to the  `User` for the Content.