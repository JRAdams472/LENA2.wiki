# Recipes

Recipes are the heart of LENA — they feed meal plans, grocery lists, events, and recommendations.

## Browsing and searching

Open **Recipes → Recipes** to see the household's collection. You can:

- **Search** by name (the list narrows as you type)
- **Semantic search** (✨ **Semantic** switch, shown when the server has embeddings configured) — describe what you're in the mood for instead of matching names: "cozy comfort dinner", "something fresh with citrus", "quick weeknight pasta"
- **Filter by category** — one dropdown per group (Course, Dish Type, Dietary, Difficulty, Main Ingredient, Cuisine). Picks combine across groups, so "Italian" + "Easy" finds easy Italian recipes; picking two options in one group matches either
- **Filter to favorites** with the Favorite toggle
- **Peek at a recipe** — click its name or description to open a read-only preview: the ingredient list (grouped by section, optional lines marked) and the numbered steps with their durations, without leaving the table. Each row then offers two clearly-named actions: **Details** edits the metadata only (name, times, servings) while **Manage** opens the full recipe page with ratings, categories, ingredients, steps, and tweaks — there's no ambiguous pencil to guess at
- **Favorite with one tap** — the star on each row toggles the recipe's favorite flag in place, the same control as on items and wine bottles

![A recipe preview — ingredients and steps without opening the editor](images/recipe-preview.png)

![The recipe collection — search, filters, household-recipe badges, and the recipe table](images/recipes.png)

![The recipe collection, with category filters](images/recipe-category-filter.png)

![Semantic search in action](images/recipes-semantic.png)

> **Results are ranked for you.** Keyword mode puts favorites first, then recipes your household has actually cooked (from meal plans and events), then ones you've opened before, then ones matching things you've searched for. Semantic mode ranks by how close each recipe's *meaning* is to your description — name, description, ingredients, and categories all count — with a small nudge for favorites and household staples. The more you use LENA, the closer the top of the list gets to "what you were probably going to pick anyway".
>
> Semantic mode runs on a small local embedding model (Ollama's `nomic-embed-text` by default). If your server doesn't have it configured, the switch simply doesn't appear and everything else works the same. One honest limitation: embeddings don't understand *negation* — "pasta with no cheese" may still surface cheesy recipes, so double-check the ingredients.

## Recipe cards

Everywhere a recipe is referenced — an autocomplete picker, a meal-plan slot, the dashboard, an event dish — a small **info button** opens its **recipe card**: a popup with everything you'd want to check without navigating away. Ingredients (grouped, optional lines marked), numbered steps with durations, allergy warnings, and a per-serving **nutrition label**:

![A recipe card — ingredients, steps, and the nutrition label](images/recipe-card.png)

The nutrition panel is the same label-style surface used by the meal planner's popups and the item catalog, and it's honest about coverage: if some ingredients have no nutrient data, a banner tells you the totals are partial rather than letting them pass as exact.

## Categories

Categories are how you organize the collection. They come in **groups**, each with its own rules:

| Group | Pick | Examples |
|---|---|---|
| Course | one | Breakfast, Lunch, Dinner, Dessert, Snack, Side |
| Dish Type | many | Soup, Bread, Casserole, Single Pan, Cocktail |
| Dietary | many | Low Calorie (admins can add more — gluten-free, etc.) |
| Difficulty | one | Easy, Medium, Skilled |
| Main Ingredient | one | Chicken, Beef, Fish, Pork, Vegetarian |
| Cuisine | one | Italian, Mexican, French, American, Asian… |

Groups marked *pick one* are exclusive — a recipe can't be both Mexican and Italian, for example. Groups marked *many* allow several categories at once.

**Assigning categories:** open a recipe and scroll to **Categories**. Radio buttons appear under exclusive groups, checkboxes under the rest — just tap to apply; there's no separate save step. Any household member can categorize recipes.

![Assigning categories on a recipe](images/recipe-detail.png)

**Curating the taxonomy (admins):** **Recipes → Categories** lists every group with its exclusivity and display order, and lets you add, rename, reorder, or delete groups and categories.

![The admin Recipe Categories page — groups with exclusivity and counts](images/recipe-categories-admin.png)

## Allergy warnings

If a recipe's ingredients conflict with a household member's [allergy or dietary records](Allergy-Tracking), the recipe page shows an alert naming the member and the allergen — a red banner for a confirmed allergy against a `contains` flag, amber for dietary restrictions and `may contain`. The line's allergen tags are listed just underneath.

![A recipe flagged for a member's milk allergy](images/recipe-allergy-warning.png)

Warnings are advisory — they name the conflict so your household can decide, they don't block the recipe.

## Rating recipes

On a recipe's page, tap the stars under **Your rating**. LENA shows the household's average rating and how many people rated — ratings feed the "Due for a revisit" and "Recommended for you" suggestions on your Dashboard, so it's worth the two seconds.

## Creating and editing a recipe

Open a recipe to edit it, or create a new one with **Create recipe**. Who you are decides where the recipe lands:

- **Household members** create recipes **private to their household**. A private recipe is a first-class citizen from the moment it's saved — you can plan it, shop for it, cook it in events, and see it in nutrition totals — but no other household ever sees it. It carries a **Private** badge in the list.
- **Admins** create directly into the shared public catalog.

A recipe has:

![A recipe page — servings, rating, and the ingredient table](images/recipe-detail.png)

![The ingredients section — ingredient picker, preferred brand, and mixed lines](images/recipe-detail-ingredients.png)

- **Name**, description, and **servings** — the **Nutrition** button beside the servings line opens the same per-serving label as the recipe card without leaving the editor, and it always reflects the recipe's current state
- **Ingredients** — each with a generic [ingredient](Ingredients) (search or create inline), an optional **preferred brand**, quantity, and unit of measure. Classic item-only lines still work; ingredient-keyed lines let recipes say "corn" without pinning a brand. Creating an ingredient inline runs [canonical matching and the guided nutrition flow](Ingredients#nutrition-when-you-create-an-ingredient) — variant spellings fold onto the canonical row, USDA-backed foods self-nutrition, and anything else offers a branded product to copy from or a manual entry window
- **Steps** — numbered instructions, plus optional **timing metadata** per step:
  - **Duration** (minutes)
  - **Step type** (e.g. prep, cook)
  - **Passive** — check this for "walk away" steps like simmering, rising, or marinating
  - **Depends on** — which earlier step must finish first (defaults to the previous step; override it to describe steps that can run in parallel)
  - **Appliance** — oven, stove, mixer, etc. LENA uses this to spot scheduling conflicts in event timelines

> You only need timing metadata if you want the [event timeline](Food-Events) to schedule that recipe. Plain recipes work fine without it — LENA estimates a single-slot duration for unscheduled steps.

## Household tweaks

Recipes are shared, but tastes aren't. Any household member can **tweak** a recipe for the household — the original recipe stays untouched, and every view that household sees (the recipe page, meal plans, grocery lists, servings scaling, event snapshots, and Ask Dot's suggestions) uses the tweaked version.

![The Household tweaks panel — swap, adjust, remove, and add for lines and steps](images/recipe-tweaks.png)

On a recipe page, each ingredient line and step has a **Tweak** button:

- **Swap** — replace a line's ingredient or preferred brand (e.g. garlic → shallot)
- **Adjust** — change the quantity or unit
- **Remove** — drop the line or step entirely
- **Add** — new lines and steps are drafted in the tweaks panel itself

Tweaked rows carry small badges (**Swapped**, **Adjusted**, **Added**, **Replaced**) so it's always clear what isn't original, and the panel lists every pending change until you save or discard it. **Household version** / **Original recipe** at the top of the page flips between the tweaked and untouched recipe.

![The household (tweaked) view with delta badges](images/recipe-delta-household.png)

![The original view — canonical lines with no badges](images/recipe-delta-original.png)

![The tweak editor on a line](images/recipe-delta-tweak-editor.png)

If the original recipe is edited after your household made tweaks, a banner flags the drift — **Mark reviewed** dismisses it once you've checked the changes still make sense. Tweaks whose original lines were deleted don't vanish silently; they show as "no longer applies" chips you can remove at your leisure.

![The stale-tweaks drift banner](images/recipe-delta-stale.png)

Every tweak action is recorded in **Tweak history** at the bottom of the panel — who saved the tweak set (and how many lines and steps it contained), who cleared the tweaks, and who marked them reviewed, newest first:

![The Tweak history section — actor, action, and timestamp for every tweak change](images/recipe-tweak-history.png)

![The recipe detail page in dark mode](images/recipe-detail-dark.png)

## Submitting a recipe for public review

Proud of a household recipe? Open it and use **Submit for public review** — the recipe goes into the admin's review queue and its badge flips to **Pending**. While it's pending the recipe is locked for editing (admins can still adjust it during review); change your mind with **Rescind submission** and it's plain private again.

![A private household recipe with the submit action](images/recipe-detail-private.png)

![A pending recipe — locked, with the rescind action](images/recipe-detail-pending.png)

If the admin approves it, the recipe joins the public catalog **as the same recipe** — your meal plans, event dishes, and grocery lists keep pointing at it, now shared with every household. If the admin returns it, the recipe comes back editable with a **Rejected** badge and the reviewer's note explaining what to fix; fix it and resubmit whenever you're ready.

![A rejected recipe showing the reviewer's reason](images/recipe-detail-rejected.png)

## Importing a recipe from a photo (OCR)

Recipe photo import is an optional deployment capability. **Upload Recipe Scan** appears only when the server enables the OCR import pipeline; deployments with OCR disabled hide the button and reject scan uploads as unavailable. If you do not see the button, ask the deployment owner whether OCR import is intentionally enabled.

Have a handwritten card, a cookbook page, or a photo of a recipe? On the web Recipes page, use **Upload Recipe Scan**:

1. Choose the image file.
2. LENA queues it for OCR processing.
3. The import appears under **Recipes → Pending Reviews** while it works its way through processing (OCR → draft → review).
4. Once processed, review the extracted recipe, fix anything the OCR got wrong, and save it to your collection.

Status chips tell you where each import stands: **Processing** (working), **Ready** (waiting for you), **Reviewing**, **Failed**, or **Profanity** (flagged by the content filter — edit and resubmit).

> Tip: clear, straight-on photos with good light import best. One recipe per image.

## Reviewing submitted recipes (admins)

Member submissions land on the recipe's own page — open it and the review bar offers **Approve** or **Reject** (rejection asks for a reason, which the submitter sees). The submitter is notified either way. **Pending Recipes** (admin-only, under **Administration**) lists every submission waiting for a decision alongside scan imports working through OCR — same review-queue pattern as [pending items](Inventory-and-Pantry#approving-new-items-admins).

Approving converts the recipe in place: it keeps its identity, so the submitting household's meal plans and events never break. One wrinkle — public recipe names are unique across the catalog, so if a public recipe already holds the name, approval is refused until you rename the submission (admins can edit pending recipes for exactly this).

![The Pending Recipes review queue](images/recipes-pending.png)

## Who sees which recipes

The catalog has two layers. **Public recipes** are shared across every household on the server — a favorite is still personal to you, and [household tweaks](#household-tweaks) apply only to your own household's view, plans, and lists. **Household recipes** (anything a member added that isn't approved yet) are visible only inside their owning household — other households can't see them, search them, or even guess at them. If a recipe is attached to a [food event](Food-Events), the event keeps its own copy, so editing the shared recipe never surprises a planned dinner.
