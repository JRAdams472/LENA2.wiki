# Inventory & Pantry

LENA splits food into two layers, and keeping them straight makes everything else click:

- **The catalog** — a shared reference of items, brands, categories, units, and nutrition info. Think of it as "things that exist in the world."
- **Your pantry** — what *your household* currently has in stock, and how much.

## The item catalog

Under **Inventory** (web) you'll find the catalog's building blocks:

| Page | What it holds |
|---|---|
| **Items** | The products/ingredients themselves — name, brand, category, expiry info |
| **Brands** | The brands items come in |
| **Categories** | How items are grouped (produce, dairy, spices…) |
| **Food Nutrients / Nutrient Types** | Nutrition info attached to items |
| **Food Flavors / Flavor Profiles** | Taste descriptors used for pairing and recommendations |

Recipes reference catalog items as ingredients, which is why the catalog matters — the richer it is, the better your grocery lists and recommendations get.

## Your pantry stock

The pantry (mobile **Pantry** tab, `userItems` in the data model) tracks what you actually have:

- **Current quantity**
- **Minimum quantity** — when stock dips below this, the item shows up as **Depleted Stock** on your next generated grocery list
- **Notes**

Set minimums on staples (flour, oil, coffee) and restocking takes care of itself.

## Scanning: the fast way to keep counts honest

The mobile app's **Scan** tab is built for this:

- **Scan a barcode of something you bought** → LENA finds the catalog item by UPC → add quantity to pantry.
- **Scan it again when you use it up** → subtract from pantry.

If the barcode is unknown, LENA offers to **submit the item** — fill in its name and details, and it enters a review queue (**Pending Items**, admin-only on the web) before joining the catalog.

## Approving new items (admins)

Submitted items land on **Pending Items** where an admin approves or rejects them — this keeps the shared catalog clean while letting anyone contribute via the scanner.

## Why it matters

- Grocery lists fold in **depleted stock** automatically
- Accurate pantry counts mean fewer duplicate purchases
- Item records power recipe ingredients, barcode lookups, and nutrition tracking
