There are four offer blocks, in total:

+ The excerpt purchase links in the ToC. These are straightforward. They relate only to offers on excerpts overlapping the `toc` entry's page.
+ The buy object access block. This one will give a single offer on a publication if it has exactly one offer associated with it, and includes the purchase/add to cart button. Otherwise it acts like the contextual offer list, but will never restrict by the current viewId, and unfiltered-by `AdminTags` because there are none in the block.
+ The contextual offer list: generates a list of offers for the current displayed object.  If on an access denied page it restrict to offers that will give the user access to the originally requested view. It will filter out offers that will not add to the user's access privileges at this moment.
+ The access denied message block basically acts like the contextual offer list. Much more so, now that it's allowed on other kinds of pages (to make master block editing easier.
