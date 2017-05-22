# Freemarker cheat sheet

##Tizra-specific things

Special variables:

+ _this_ the current object (may be a list item, or the object being displayed)
   + _parsed_props_ The properties of the object, parsed accorting to type e.g. list, number, etc.
   + _url_id_ URL for this object (_may be custom url_)
   + _tizra_id_ Internal ID for this object, usually in default URL

## Variables

`${`_expression_`}`

Examples:

```
${this.parsed_props.Title}
${mainUser}
${this.props.Title}
```

## Built-ins

Functions for expressions:

`?replace(`_old_`,`_new`)` `?trim` `?uppercase`

`?c` Convert to character value (e.g. boolean, number)

## Flow control

`[#list` _expression_ as _variable_ `]`

stuff, probably including `${variable}`
		
`[/#list]`

`[#if `_expression_`]`

_template1_

`[#else]`

_template2_

`[/#if]`

also, if you have complicated tests: `[#elseif `_expression_`]`

## Macros and functions

`[@name param=`_value_`param2= `_value2_`/]`

or 

`[@name param=`_value_`param2= `_value2_`]`
_stuff to nest_ `[/#macro]

`${function_name(`_arg1_`,`_arg2 ..._`)`

##Tizra macro and function library:


+ `lib.currentPropValue("name")` Look up a property, even if name is "funny"
+ `lib.currentPropDefaultedValue("name", "default")` look up a property, and default if nonexistent.
+ `lib.inUserSet("name")` true if logged-in user is in the named set
+ `lib.loggedIn()` True if user is logged in
+ `lib.designConfiguration("name")` Return a JSon design parameter.
+ `lib.lookupProperty("tizraId", "name", "default")` use this to store values on another object.
+ `lib.viewIsAccessible("viewName")` Useful with licenses to check access rights

