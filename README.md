# Ebay-Listing-Photos-
Tools to speed up eBay.ca listings for Pokémon cards and clothing: SKU tracking, pricing audits, photo indexing, and bulk-upload CSV generation.

## Listing photos

`card-batch-1/<SKU>/` holds the photos for each listing (KN-0001 to KN-0112), resized to 1600px on the long edge with metadata stripped. Files are in listing order: front first, then back, and `copyN` for each copy when quantity is more than 1. The eBay upload file's "Item photo URL" column links to these files through raw.githubusercontent.com, so this repository must stay public until eBay has copied the photos.

`mixed-batch-2/<SKU>/` holds the photos for KN-0113 to KN-0122 (Funko Pop, Xbox 360 games and watches): cropped close to the item, colour-corrected for the room lighting, up to 1600px on the long edge, metadata stripped. Files are in listing order.
