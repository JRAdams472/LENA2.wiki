# Ingredients

LENA draws a line between the *food* and the *product*:

- An **ingredient** is the generic thing a recipe calls for — *garlic*, *olive oil*, *corn*.
- An **item** is a branded product you can actually buy — *Ahold Garlic Salt*, *Green Giant Corn Niblets*.

Recipes, meal plans, and grocery lists can reference either, so a recipe can say "corn" without committing you to a brand — and your pantry stays item-precise.

## Recipes: ingredient first, brand optional

When you add a line to a recipe, the **Ingredient** picker comes first. Type a name to search the catalog of generic ingredients, or pick **Create "…"** to mint a new one on the spot. The **Preferred brand** picker underneath is optional — use it when the recipe genuinely wants a specific product ("Heinz ketchup"), and the row still displays ingredient-first.

![The recipe editor — ingredient picker, optional preferred brand, and a mixed item table](images/recipe-detail-ingredients.png)

A line can be:

| Form | Example | What it means |
|---|---|---|
| Ingredient only | `garlic` | Any garlic product counts |
| Ingredient + preferred brand | `salt — Ahold Garlic Salt` | Prefer this product, but it's still "salt" |
| Item only (classic) | `Ahold Angel Hair Pasta` | Exactly this product |

Existing branded recipe lines keep working unchanged — ingredients are additive, not a migration you have to do.

## Usual brands

When a grocery line is ingredient-only, the first time you check it off LENA asks **"Which \<ingredient\> did you buy?"** Pick the product you grabbed and two things happen: the line is checked and the pantry is credited with *that item*, and LENA remembers it as your household's **usual brand** for that ingredient.

![The brand picker on first check-off](images/grocery-brand-picker.png)

From then on, that ingredient's grocery lines show a "usually buys …" caption and check straight off against the remembered product — no picker. You can also tap **Check off without a brand** to credit the ingredient generically instead.

![A checked ingredient line showing its remembered usual brand](images/grocery-list.png)

## Household overrides

A catalog item can carry a *canonical* ingredient (admins set it under **Inventory → Items → edit** — the **Catalog ingredient** field). If your household buys a product that's categorized differently — or isn't categorized at all — the **Household ingredient** field on the same dialog lets *your* household map it to a different ingredient without touching the shared catalog. Your override wins everywhere your household looks; other households keep the catalog mapping.

## Managing ingredients (admins)

**Inventory → Ingredients** lists every ingredient with search, create, edit, deactivate, per-ingredient nutrient panel entry — and **Merge into…**, which repoints every recipe line, grocery line, usual-brand memory, and household override from a duplicate into the canonical ingredient. Use it when "carrot" and "carrots" both got created.

![The ingredients admin page](images/ingredients-admin.png)

## USDA nutrition mapping

The ingredient catalog covers the canonical **USDA FoodData Central** foods (Foundation and SR Legacy datasets) — a one-time mint pass created an ingredient for every canonical food that lacked one, and the deterministic mapping engine attaches the rest. A mapped ingredient carries:

- a **nutrient panel** — calories, macros, and micronutrients per 100 g, so recipe and meal-plan nutrition resolves real numbers for ingredient lines even before any brand is chosen
- a **portion table** — the USDA's household measures for that food ("large egg" = 50 g, "cup, shredded" for cheese), which is how quantity text like "2 large eggs" resolves to grams
- **generated aliases** — alternate names like `large eggs`, `unsalted butter`, or `sharp cheddar cheese` that make typed and scanned input hit the right ingredient more often

Recipes and meal plans resolve nutrition ingredient-first and fall back to the preferred brand's panel when a line has one.

## Nutrition when you create an ingredient

Typing a new ingredient into the recipe editor doesn't just mint a bare row — LENA runs **canonical matching** behind the scenes:

- **Variant spellings fold.** "Amaranth grains" returns the canonical *amaranth grain* instead of minting a duplicate — the same canonicalization the USDA engine uses, so the catalog stays deduplicated as it grows.
- **USDA-backed foods self-nutrition.** If the new ingredient genuinely is new but matches canonical USDA rows (say you type a food the catalog simply hadn't needed yet), the nutrient panel, portion table, and aliases attach immediately — no popup, no extra work.
- **Anything still nutrientless opens a guided popup.** LENA searches your product catalog for matching branded items and offers to copy one product's nutrition facts onto the ingredient — after which *every* recipe using the ingredient counts them, not just lines with that brand picked.

![The popup offering real branded products for a freshly created ingredient](images/ingredient-nutrition-popup.png)

![The confirmation after picking a product — the values now count everywhere](images/ingredient-nutrition-popup-picked.png)

- **No matching product? Enter it manually.** When the search comes up empty — spice blends, homemade staples, anything without a branded twin — the popup offers a manual entry window: per-100 g nutrient rows straight off a package label or trusted reference.

![The no-match state offering manual entry](images/ingredient-nutrition-no-match.png)

![The manual nutrient entry window — per-100 g rows with add and remove](images/ingredient-nutrition-manual.png)

Skipping is always fine and honest: the ingredient simply reports as unmeasured mass in nutrition totals until data arrives. The same entry window lives on the **ingredients admin page** for after-the-fact corrections.

Ingredients also carry **allergen flags** (`contains` / `may contain`, set in the ingredient edit dialog) — flagging an ingredient protects every recipe that references it. See [Allergy Tracking](Allergy-Tracking).

## Product-to-ingredient links

Catalog items link to ingredients automatically where the evidence is strong — a deterministic linker matches name structure, FDC category, and aliases, and only writes rows no human has ever decided (links carry provenance; curated and admin links are untouchable). Rows the linker can't decide with high confidence land in **Inventory → Item link review** (admin-only): accept the suggested ingredient, correct to any other ingredient, or dismiss. The queue is the curated path for genuinely ambiguous products — nothing is ever auto-guessed into place.

Enriched branded products also carry their **ingredient statements** from the USDA archive, and allergen evidence parsed from those statements flows into the allergen-suggestion review queue with clause-level rationale — see [Allergy Tracking](Allergy-Tracking).

## Where ingredients show up

- **Grocery lists** — ingredient-primary labels with "usually buys …" brand captions; the [brand picker](Grocery-Lists) on first check-off
- **Allergy warnings** — ingredient flags roll up into recipe, meal-plan, and grocery warnings ([Allergy Tracking](Allergy-Tracking))
- **Meal plans & events** — recipe lines display the ingredient name with the preferred brand after a dash
- **Household tweaks** — a [tweak](Recipes#household-tweaks) can swap a line to a different ingredient or add an ingredient-keyed line without touching the shared recipe
- **Barcode scanning** — a scanned item shows its resolved ingredient, and unlinked items offer to map one
- **Mobile** — the same pickers and flows as the web ([Grocery Lists](Mobile-Grocery-Lists), [Recipes](Mobile-Recipes-and-Meal-Plans))
