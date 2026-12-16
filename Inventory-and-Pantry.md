# Inventory & Pantry

LENA splits food into two layers, and keeping them straight makes everything else click:

- **The catalog** — a shared reference of items, brands, categories, units, and nutrition info. Think of it as "things that exist in the world."
- **Your pantry** — what *your household* currently has in stock, and how much.

## The item catalog

Under **Inventory** (web) you'll find the catalog's building blocks:

| Page | What it holds |
|---|---|
| **Items** | The products themselves — name, brand, category, expiry info, and their generic ingredient |
| **Ingredients** | Generic foods recipes can name without a brand — *corn*, not *Green Giant corn* (see [Ingredients](Ingredients)) |
| **Brands** | The brands items come in |
| **Categories** | How items are grouped (produce, dairy, spices…) — the *Protein* flag drives defrost reminders |
| **Nutrient Types** | The nutrient reference data (names + units) nutrition is expressed in |
| **Food Flavors / Flavor Profiles** | Taste descriptors used for pairing and recommendations |
| **Allergens** | The allergen taxonomy plus per-item/per-ingredient `contains` / `may contain` flags — drives cooking warnings (see [Allergy Tracking](Allergy-Tracking)) |
| **Allergen Suggestions** | Admin review queue for assistant-proposed allergen flags — nothing applies until a human accepts (see [Allergy Tracking](Allergy-Tracking)) |

**Items** is the catalog's front door — every product with its brand, stock quantity, and favorite flag. Search and the labeled **In stock** / **Favorites** filter switches make a large catalog manageable. Favorites are a one-tap **star** on each row — the same star control used on recipes and wine bottles, so the gesture means the same thing everywhere:

![Web — the Items catalog: search, brand filter, stock and favorite toggles](images/inventory-items.png)

The same page in dark mode — the catalog is fully theme-aware:

![Web — the item catalog in dark mode](images/inventory-items-dark.png)

**Categories** group items (produce, dairy, spices…). The *Protein* flag on a category is what drives the freezer-defrost reminders:

![Web — Categories admin, where the Protein flag lives](images/inventory-categories.png)

The supporting catalogs are admin-managed too. **Brands** are the names items come in:

![Web — Brands admin, the shared brand vocabulary](images/inventory-brands.png)

**Nutrient Types** define the nutrients and units nutrition is expressed in (calories, grams of protein…). Nutrient values themselves live on the items and ingredients — every row on the Items page carries a **flame button** that opens the item's nutrition label, the same panel used by recipe cards and the meal planner:

![Web — an item's nutrition panel](images/item-nutrition-panel.png)

![Web — Nutrient Types admin](images/inventory-nutrient-types.png)

**Flavor Profiles** are the taste vocabulary and **Food Flavors** apply it to items and ingredients — both feed pairing and recommendation features:

![Web — Flavor Profiles admin](images/inventory-flavor-profiles.png)

![Web — Food Flavors on an item or ingredient](images/inventory-food-flavors.png)

Recipes reference catalog items as ingredients, which is why the catalog matters — the richer it is, the better your grocery lists and recommendations get.

The **Items** grid shows each product's linked ingredient, and the item edit dialog carries two ingredient fields — **Catalog ingredient** (admin, shared) and **Household ingredient** (your household's private override). See [Ingredients](Ingredients) for how generic ingredients, usual brands, and overrides fit together.

The dialog picks **Brand** and **Category** from the catalogs rather than raw IDs, and pantry fields use preserve-or-clear semantics: fields you don't touch keep their values, so a quantity-only edit never wipes a purchase date, expiry, minimum, or notes:

![Web — the item edit dialog with brand and category pickers](images/inventory-item-edit.png)

## USDA enrichment

The catalog is enriched from the USDA FoodData Central archive. Products the archive covers carry real reference data instead of bare names:

- **nutrient panels** — calories, macros, and micronutrients, shown on the item detail and used wherever nutrition rolls up
- **serving sizes** — both the labeled serving and household measures ("1 slice", "1 cup")
- **ingredient statements** — the printed INGREDIENTS text, which also feeds allergen-suggestion proposals (see [Allergy Tracking](Allergy-Tracking))
- **categories** — the USDA's own product categorization

Scanning a barcode reaches beyond the visible catalog: hundreds of thousands of additional archived products are staged for lookup, and when you pick one — scanning it into your pantry or approving a submission — it materializes into the catalog with its full panel already attached. Noise rows (products the archive doesn't cover, non-food items misfiled as food) are classified out of search but never deleted, and anything a user created is structurally untouchable by the enrichment pipeline.

## Your pantry stock

The pantry (`userItems` in the data model) tracks what you actually have — browsable on mobile under the [Pantry tab](Mobile-Pantry):

- **Current quantity** — the number your grocery lists subtract from recipe needs. On the web each row carries **− / + steppers**, so the everyday adjustment is one click instead of opening the edit dialog
- **Minimum quantity** — your "don't run out" threshold on staples (flour, oil, coffee). Set it on the web Items page; when stock falls to or below it, the item surfaces under **Time to restock** on the Dashboard and on your grocery list (see [Analytics & Recommendations](Analytics-and-Recommendations))
- **Expiry date** — set it on the web Items page and LENA sends an *expiring soon* reminder a few days ahead, with an **Add to list** action to restock (see [Notifications](Dashboard-and-Notifications))
- **Notes**

Keeping counts honest matters more than the exact numbers: a grocery list generated tomorrow subtracts whatever the pantry says you have, so stale counts mean buying duplicates — or missing something entirely.

## Scanning: the fast way to keep counts honest

The mobile app's **Scan** tab is built for this — see [Barcode Scanning](Mobile-Scanning) for the full flow, and [Pantry on Mobile](Mobile-Pantry) for the stock list:

- **Scan a barcode of something you bought** → LENA finds the catalog item by UPC → add quantity to pantry.
- **Scan it again when you use it up** → subtract from pantry.

If the barcode is unknown, LENA offers to **submit the item** — fill in its name and details, and it enters a review queue (**Pending Items**, admin-only on the web) before joining the catalog.

## Approving new items (web, admins)

Submitted items land on **Pending Items** (admin-only, under **Administration** in the sidebar) where an admin approves or rejects them — this keeps the shared catalog clean while letting anyone contribute via the scanner.

![Web — the Pending Items review queue](images/items-pending.png)

## Why it matters

- Grocery lists subtract what you already have — accurate counts mean fewer duplicate purchases
- Item records power recipe ingredients, barcode lookups, and nutrition tracking
