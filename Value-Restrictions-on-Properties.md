In the Property creation and editing dialogs, there are new options that allow for more control over metadata vocabularies, as well as alternate input methods to interact with them.

[[property dialog1.png]]

These features can be used on publication properties, as well as user account properties. When used with user accounts, the selection of input methods (drop-downs, checkboxes, etc.) will also be used on the user registration and update pages, if the properties are editable by users themselves.

There are 3 controls that affect field inputs:
1. The `Property Type` has always affected the input interface, and there are a few new values that affect the interface to metadata fields.
2. The new `Value Restrictions` field is used to list values that are suggested (or required) for the value.
2. The  `Are values limited?` flag determines how stringently the value restrictions will be applied.

#### Value Restrictions

This field lists all the values that are legal (or suggested) for a particular field, and can be applied to implement error checking on any type of property -- however it will only affect the interface for some property types.

It is a simple list of values separated by semicolons. Property value restrictions may contain one "pipe" character `|`. If present, the pipe indicates that there is a user display value for the property, distinct from the value stored in the metadata.

In the example on this page, there are 3 possible values: `ri` `ny` and `go`. The value `ri` will be displayed to users and administrators as `Rhode Island`, and `ny` as `Nea Yorki`. Note that the display values are used on controls to manage the contents of the field -- they are not stored in the database or search indexes, and can be changed, added or removed at any time without republication of any content.

#### Property types
[[property dialog2.png]]

The `Keyword List` field works as it did in the past, except that the values presented in the tag picker reflect the suggestions or restrictions defined by the `Value Restrictions`.

`Keyword Checklist` is a new field type. It also represents a traditional Tizra Keyword List, but instead of a textual list of semicolon-separated keywords or the Tizra tag picker, each permitted value for the field (as specified by the `Value Restrictions`) is displayed and edited as a checkbox button. The value of the keyword field will be a list of the values for which the box is checked. This property type requires value restrictions to be in place to define checkboxes to present.

The `Single Keyword` type will present its values as a drop-down list, if the value restrictions exist on the field, otherwise the traditional tag picker will be used. The ability to control whether non-listed values can be entered will 

#### Fixed selection lists

If `Are values limited?` is set to `yes` then input values for this property will be limited to controlled vocabulary for both administrative and end-user input options. pre-existing property values are not removed if they conflict with the value specification, but an error is displayed in the administrative interface, when the object with a bad value is edited. This ensures that enabling restrictions will not change or damage data, even if the restrictions are erroneous in some way.

In particular, making values limited means that the Tizra tag picker will not offer the "add tag" option, and drop down menus for `Single Keyword` properties will not include the `Enter Value` option.

When this is set to false, use of values outside of the listed values will not cause any error indications in the administrative interface, and options will be provided to enter any non-listed values.

#### example controls:
[[NewPickers.png]]