# Ebay-Listing-Photos-
Tools to speed up eBay.ca listings for Pokémon cards and clothing: SKU tracking, pricing audits, photo indexing, and bulk-upload CSV generation.

## Listing photos

`card-batch-1/<SKU>/` holds the photos for each listing (KN-0001 to KN-0112), resized to 1600px on the long edge with metadata stripped. Files are in listing order: front first, then back, and `copyN` for each copy when quantity is more than 1. The eBay upload file's "Item photo URL" column links to these files through raw.githubusercontent.com, so this repository must stay public until eBay has copied the photos.

`electronics-batch-3/<SKU>/` holds the photos for KN-0123 to KN-0125, FB-0024 and FB-0025 (USB cable, headset transmitter, Xbox headset adapter, action camera and controller): cropped close to the item, slightly brightened, metadata stripped. Files are in listing order.

`comics-batch-4/<SKU>/` holds the photos for four comic lots, FB-0019 to FB-0022 (Ironjaw set, 1990s #1 issues, Spider-Man pair, Spider-Man and Venom pair), prepared the same way. The first photo of each lot shows every front cover together.

`card-batch-5/<SKU>/` holds the photos for KN-0126 to KN-0131 (Pokemon basic energy cards): turned upright, straightened and cropped to the card, metadata stripped. Where two copies are for sale, both are shown.

`card-batch-6/<SKU>/` holds the photos for KN-0132 to KN-0138 (more Pokemon energy cards) and a second copy of KN-0131, prepared the same way as batch 5.
