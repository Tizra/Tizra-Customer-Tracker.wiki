## Overview
## specifics

The doc isn't ready for the new design property stuff, but here are
the names of the new properties (perhaps sufficiently self-evident).
You can use Text, String, or HTML as you prefer for them, depending on
how you want to edit.

To change the definition of a design property that already exists, you
click on the adjust link next to it.
Files and other properties can't be converted into each other, because
they are too different internally.

doctypeDeclaration
 -- should be the doctype with nothing else. String is probably a good choice...

contentTypeForHTML
 -- This lets you change the HTTP description of the content sent to
the browser. I found it really useful to set this to
"application/xhtml+xml; charset=UTF-8"  (don't use the quotes in the
value), because that forces very strict browser validation for XML
well-formedness...

The following are all the properties that can be used to customize
things in the reader at this point:

readerMarkup is the original one to put things in the header of the
new reader. You should be careful about  rearranging things outside
that block --Tizra doesn't guarantee that the reader markup won't
change, but markup that fits within the area allocated by the current
styles will continue to have a similar environment.

Here are the new paramters for the reader:
readerHelp
   contents of the block exposed by the ? icon.

For the download area, in order, we have:
downloadHeader
  element contents for the heading element at the top of the downloads region

excerptAttachmentHeader
   contents of the heading for the list of attachments to excerpts
that contain this page

pdfDownloadHeader
    contents of the heading for PDFs of excerpts that overlap this
page (the original PDF downloads)

documentAttachmentHeader
    contents of the header for the attachments to this document

When you click into the document itself, you'll notice a beige navigation bar across the top.  This can be customized to match the rest of your site by going to PRESENTATION > Properties, and editing the following properties...

readerCSS -- CSS for customizable parts of the new reader.
readerLogo -- Image that appears at the left end of the navigation bar
readerMarkup -- Markup for the navigation bar.

When you click Save at the bottom of the Properties page, you'll see that the version of the reader in staging is immediately updated.

