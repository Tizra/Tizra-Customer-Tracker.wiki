This includes two major features:
 
1. All properties now have an optional External Name. If present, the value of the field will be delivered along with site pages in a `<meta>` tag in the <head> of the HTML document. List-valued fields will create several `<meta>` tags, one for each value. Missing or blank values will not be included.

2. System-defined metadata properties can be overridden with new definitions. This means that you can set the new External name, control the sort order of Tizra's built-in properties, add value restrictions or requirements (see [Value-Restrictions-on-Properties]), or even change the data type of a field.

It also includes a minor feature: you can select documents by Custom URL in the `Filter` option of the document listings.

The first thing you'll notice about the change is the new editing links to the left of some fields in the admin. Once you have edited a system property, there will an additional link allowing you to remove your overriding definition for that property. You can't delete system properties, however. Most of the time, you won't want to change the data type of a system field, but we expect that changing the sort order of system fields, adding prompts or restrictions 

[[images/property-editing.png]]

If you edit the definition of a property, a new link `[remove override]` will appear next to the property, to allow you to revert to the system defaults. Abstract (and other HTML fields) present these options in a special entry immeidately below the entry box, just as they do for user-defined HTML properties.

The new property dialog just has an extra field for the external names of the tags.

[[images/external-meta-dialog.png]]

Here's an example of customizing a property in this way:


The property definition edit link is now present on many system properties, in case you have custom needs that 

 As for other fields, changing the data type may require republishing all affected documents for indexes and 
 Property overrides can also be removed if they have been p