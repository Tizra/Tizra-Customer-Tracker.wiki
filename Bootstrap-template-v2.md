# Features
- pervasively responsive and usable on mobile devices
- easy configuration of colors and nav in site properties
- per-user bookshelf supports books and excerpts
- tested on Chrome, Firefox, Safari, MS Edge, Internet Explorer 11


# Requirements
## Required site settings
- maximum zoom level that will be visible for free: .31 (or higher)
- EnableIE7Compatibility: No
- Enable logical page numbers: Yes
- Generate old-style Tizra markup: No
- Support old `<div class=”wrapper”>`: No

**screenshots of site settings**

![](https://d2mxuefqeaa7sj.cloudfront.net/s_BF4B127B500FD713931ED641A1FED81AFACEA3ECAC521174B75EB5BF89E40620_1510861575525_Screenshot+2017-11-16+at+2.44.57+PM.png)

![](https://d2mxuefqeaa7sj.cloudfront.net/s_BF4B127B500FD713931ED641A1FED81AFACEA3ECAC521174B75EB5BF89E40620_1510853750441_Screenshot-2017-11-16+Tizra+Publisher+for+Scampersandbox1.png)

## Required site properties
- doctype Declaration: `<!DOCTYPE html>`
- Enable macro template markup: No

**screenshot of site properties**

![](https://d2mxuefqeaa7sj.cloudfront.net/s_BF4B127B500FD713931ED641A1FED81AFACEA3ECAC521174B75EB5BF89E40620_1510853696910_Screenshot-2017-11-16+Tizra+Publisher+for+Scampersandbox.png)

# Simple setup

The Tizra bootstrap template is designed to support “simple setup” scenarios out of the box. The following sections explain how to configure your site.


## navbar
![](https://d2mxuefqeaa7sj.cloudfront.net/s_BF4B127B500FD713931ED641A1FED81AFACEA3ECAC521174B75EB5BF89E40620_1510845662480_Screenshot-2017-11-16+Staging+Scampersandbox+Home.png)


The navbar consists of logo, quick search, nav buttons (right side) and nav links (gray strip).

The nav buttons and nav links are configurable using the “navButtons” and “navLinks” site properties, respectively. The HTML is sensitive to changes in markup and class names, so be careful—it’s a good idea to save aside the original content for comparison. When making changes, be sure to test on mobile since the markup is reused there with a mobile presentation.

**shopping cart**
The cart icon is included by default but can be disabled for sites without e-commerce. To disable the cart, comment it out in the “navButtons” site property.

**browse links**
By default “Browse Titles” is shown and links to the alphabetical book index. There are two other links available but commented by default: “Browse Authors” and “Browse Topics.”

To enable “Browse Authors,” first create a virtual collection based on Authors, with the custom URL “authors.” Then uncomment the link in the “navLinks” site property.

To enable “Browse Topics,” you will need at least one collection, then you can uncomment the link in the “navLinks” site property. By default Tizra JavaScript will automatically set the link to the first collection alphabetically. To use a different target, change the link from “#” to the proper target.

**Tip:** If you only want some of your collections to appear in the “Browse Topics” list, you can give those collections a metadata tag (e.g. “topic”) and then modify the “Sidebar - Collections” master block to filter the list by the same admin tag.

**bookshelf and account**
The “My Bookshelf” and “My Account” nav items link to ~userLicenses and ~userInfo respectively. Note that because the ~userLicenses URL needs a Tizra id for context, the HTML has href=”#” and is updated by Tizra JavaScript automatically.

**quick search**
The screenshot above shows a scope selector with “All Documents” selected. The scope selector is hidden by default—it displays automatically when there multiple contexts available to search. Note that on mobile the scope selector is always hidden for simplicity and ease of use.


## jumbotron

The jumbotron image is configurable using the “Jumbotron” site property. For best results:

- the image should have a 3:1 ratio (approximate)
- the image should be between 2000 and 4000 pixels wide to accommodate retina screens
- the image should be a jpeg rather than png

Note that the full height of the image will always show, but the scaling algorithm will crop evenly from the sides for mobile devices. See how the default jumbotron image is wide on desktop and narrow on mobile, but always full-height:

**desktop**

![](https://d2mxuefqeaa7sj.cloudfront.net/s_BF4B127B500FD713931ED641A1FED81AFACEA3ECAC521174B75EB5BF89E40620_1510850008158_Screen+Shot+2017-11-16+at+11.25.57.png)


**mobile**

![](https://d2mxuefqeaa7sj.cloudfront.net/s_BF4B127B500FD713931ED641A1FED81AFACEA3ECAC521174B75EB5BF89E40620_1510850037046_Screen+Shot+2017-11-16+at+11.27.48.png)


**jumbotron text**
The text overlay on the jumbotron is configured using the “Home Page Intro” site property. If you need to override the text color, the easiest way is by using the HTML editor widget to directly set the color you want.

**basic home page**
For sites without a jumbotron, there’s a substitute master block available that omits the jumbotron image.


## colors

The Tizra bootstrap template provides three configurable colors in site properties:

- colorPrimary is used for buttons and links (except in the nav)
- colorAccent is used for the short accent line under headings
- colorNavLink is used for buttons and links in the nav

In the typical configuration, colorPrimary and colorNavLink will be set to the same color, though this isn’t required. For example, here are the Tizra default colors:

![](https://d2mxuefqeaa7sj.cloudfront.net/s_BF4B127B500FD713931ED641A1FED81AFACEA3ECAC521174B75EB5BF89E40620_1510854869834_Screenshot-2017-11-16+Tizra+Publisher+for+Scampersandbox2.png)


The template calculates hovers and text colors automatically based on the site properties you provide. For example, button text will be white on a dark button and black on a light button. The calculation uses the YIQ colorspace to account for human perception of color contrast.

**Tip:** If you’re getting a button text color that you didn’t expect, it might be that colorPrimary or colorNavLink is on the edge of contrast and accessibility. Try using this tool to make small adjustments to your colors until they work as you’d like: http://contrast-finder.tanaguru.com/


## bookshelf

The per-user bookshelf provides a gallery list of the books and excerpts for which the user has a license. By default these are titled “My books” and “My chapters” on the bookshelf, and the content of their sections is controlled by an attribute on the div. If your site has different nomenclature, you can change the titles and adjust the metatype in the Free HTML blocks on the User Licenses page:

![](https://d2mxuefqeaa7sj.cloudfront.net/s_BF4B127B500FD713931ED641A1FED81AFACEA3ECAC521174B75EB5BF89E40620_1510868036608_Screenshot-2017-11-8+Tizra+Publisher+for+Scampersandbox2.png)
![](https://d2mxuefqeaa7sj.cloudfront.net/s_BF4B127B500FD713931ED641A1FED81AFACEA3ECAC521174B75EB5BF89E40620_1510868036674_Screenshot-2017-11-8+Tizra+Publisher+for+Scampersandbox3.png)


**Tip:** data-metatype can be a comma-separated list in case you want to put books and excerpts together under one heading.


## detail (toc) pages

This section applies to the following pages:

- Document ToC (book details)
- Excerpt ToC (excerpt details)
- Access Denied (details relevant to a specific page)

**cover images**
Each of these pages—as well as the bookshelf—includes a cover image for a book or excerpt. The cover image can optionally be supplied explicitly in the book or excerpt metadata, see http://support.tizra.com/tizra_help_manual_v2-9/120

If there’s no cover image supplied then the first page of the PDF will be used automatically. In the case of an excerpt, the first page of the excerpt range will be used.

**Tip:** Make sure the “maximum zoom level that will be visible for free” is set to 0.31 or higher in site settings, otherwise the automatic cover images might not work.

**abstract and details**
On the book and excerpt detail pages, the abstract is displayed long-form and the rest of the metadata is displayed in columns:

![](https://d2mxuefqeaa7sj.cloudfront.net/s_BF4B127B500FD713931ED641A1FED81AFACEA3ECAC521174B75EB5BF89E40620_1510868463266_Screenshot-2017-11-16+Staging+Structure+and+Interpretation+of+Computer+Programs+2nd+ed+.png)


The details will be shown using the sort order defined on the metadata for the publication, see http://support.tizra.com/tizra_help_manual_v2-9/379

**Tip:** Put the abstract before the details by giving it a high-priority sort value, or put the details first by giving the abstract a low-priority sort value.

