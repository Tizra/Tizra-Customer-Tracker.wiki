There are actually 3 metatypes in a VC:

* `VirtualCollectionDefinition` is the top level that defines the list of variable properties that the whole nested bunch of objects will be fixing. The definition is the object that provides that key list of variable properties.  Each  `VirtualCollectionDefinition` owns its own sub-collections, They own theirs, until the variable properties all have fixed values.

* The  `VirtualCollection` type is for all levels in the middle (if there are any). Each `VirtualCollection` has a non-empty list of variable properties (that will lead to subcollections), and fixes the value of one variable property. This reduces the list of open variable properties by removing one. 

* The bottom (final) level VCs have the `VirtualCollectionInstance` type. They fix the remaining variable property, and contain whatever objects match all the fixed properties going up to the definition object.
