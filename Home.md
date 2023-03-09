# Getting started

### [[Quickstart template]]
How to configure the Quickstart template.

### [[Search app]]
How to configure the Search app.

# Advanced customization

### [[Access Control]]
This is an outline of how Site-level access control is configured and controlled, and how that affects what a user can see. Tizra generally consults when a site is going live to get things set up properly. However, this may be useful if you want to make changes, or need an unusual kind of access control, or if you just want to understand in more detail exactly how things work.

### [[Design Parameters]]
In addition to design parameters that are created to enable easy variation of a Tizra design, there are special built-in design parameters that control special features.

### [Customizing Tizra Reader](wiki/Customizing-New-Reader)
How to customize the Tizra reader. Also, read about the 2.0 reader interface [[Reader-2.0]]. Enable it for your staging site and see what it's like. (faster for one thing!).

### [[Customized Links In PDFs]]

Describes how it's possible to customize some aspects of links (like whether they open a new window) by using special Tizra fragment-identifiers (URL hash-strings).

### [[SSL Delivery]]

You can enable https (secure) delivery for your website. This is something that many browser manufacturers are starting to encourage by highlighting sites that don't use this as "insecure" or "potentially insecure".

### [[Annotations]]

Tizra implements the Annotator.js V1 protocol, allowing readers to make annotations within the Tizra Reader. Tizra has to take some actions to enable annotations, and there are some templates that need to be added to your design for Annotations to work.

### [[Sampling Frames]]
Describes a widget approach to making embedding Tizra sample content in other web pages.

### [[Customizing Tizra forms]]
Describes pitfalls and issues if you want to replace a form that the Tizra server generates with one of your own.

## Advanced (or new) administration features:

### [[Redemption Codes]]
Create unique codes that grant access to Tizra-hosted content. The redemption process either applies to the user's current account, or allows them to log in or create a new one. These codes support all of Tizra's access control options, including some special ones.

### [Advanced Attachments](wiki/New-attachment-features)
Describes some new features of the attachments uploader and manager.

### [Advanced Properties settings (edit properties with dropdowns, checkboxes and more)](wiki/Value-Restrictions-on-Properties)

How to configure data entry for administrators, and also for end-user account properties that can be required on registration.

### [System Property overrides and *Automatic HTML \<meta\> tag generation*](wiki/Property-overrides)

Change the definitions of system properties so that they automatically add metadata to the HTML head for your documents.

This also allows you to apply the advanced property settings to system-defined tags like Title, Authors, AdminTags. For instance, you could restrict or pre-seed the vocabulary of document tags to make site management easier.

Custom URLs are now handled as properties \[except that they are always the same in staging and live\], so you can use the filter to look up a URL while administering a site.

### [[Email templates reference]]
How to use Freemarker macros to customize Tizra-generated emails to you and to customers.

# For programmers and large sites
## Site building and scripting tools
### [[JSON Query Interface]]

Describes the Tizra JSON data retrieval interfaces, which can be used by javascripts on a web site to implement complex features, and improve performance by incremental content delivery. These API calls do not require administrative access, and results are filtered to reflect that.

### [[Search APIs]]

The Query interface is oriented to simple queries, but if you really need to make more complex searches, or enumerate field values (*e.g.* for faceting), you need these more advanced APIs. Current documentation is under revision and incomplete.

### [Session-based login (POST-session-login)](POST-session-login)

Interface to have a remote secure server post login information to Tizra for a user; this returns a secure, limited-duration token that can be used by the user's browser to get access to the site.

### [[Advanced user import]]
How to upload lists of users and create accounts from them.

### [[Account Updates]]
This is the first instance of a Tizra notification interface, which can securely post information in JSON format to a remote server when Tizra accounts are updated.

<!-- ### [Tizra WebDAV for programmers](WebDAV)
A description of the details of using WebDAV to update a site. -->

## [Administrative APIs](wiki/administrative-apis)

These APIs allow for advanced remote administration of Tizra sites, including updates, publication, etc.  Contact Tizra before using these interfaces to ensure that you receive appropriate support, and that you can be notified of any changes or adjustments to the APIs.

### Information about the Tizra data model

[Introduction to issues in document modeling with Tizra](wiki/document-modeling)


