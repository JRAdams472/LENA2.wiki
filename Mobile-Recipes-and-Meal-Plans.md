# Recipes & Meal Plans on Mobile

Recipes, meal plans, the wine cellar, and the item catalog live under the **More** tab — the planning-and-browsing surfaces that don't fit the quick-action tabs. You can also reach them from **Home** (suggestion cards, "Plan it →") and from links throughout the app.

## Finding recipes

![The recipes list with search and filters](images/mobile-recipes.png)

![The recipes list on a tablet — search and filters across the full pane](images/tablet-09-recipes.png)

The Recipes screen has the same search + filter powers as the web:

- **Search** by name in the field at the top — results narrow as you type (pausing records the search, which helps rank future results)
- **Star toggle** in the top bar limits the list to favorites
- **Filter icon** (with a count badge) opens a category sheet — tap chips to filter; exclusive groups like Course and Cuisine pick one, Dish Type and Dietary can pick several

On a recipe page, scroll to **Categories** to assign them with the same tap-to-apply chips. You can edit a recipe in place — name, description, ingredients, steps, and times.

The recipe editor's add-row is [ingredient-first](Ingredients): the **Ingredient** picker searches generic ingredients (with inline create), and **Preferred brand** underneath is optional. Existing lines display the ingredient name with the brand after a dash. If the recipe conflicts with a member's allergy records, a warning banner and allergen chips sit at the top of the editor.

On a tablet the recipe list and the editor sit side by side:

![Recipes two-pane — the list on the left, the recipe editor with allergen banner and tweak badges on the right](images/tablet-10-recipe-two-pane.png)

## Cook mode

The chef's-hat button in the recipe editor's top bar opens **cook mode** — a full-screen step pager built for propped-up-on-the-counter use: a big `N / total` counter, headline-sized instructions, step-type and hands-off badges, and chevrons (or swipes) to move between steps. Steps with a duration show a tap-to-start countdown chip, and the screen stays awake until you leave.

![Cook mode step 1 — the ingredients rail on the left, the step pager on the right](images/tablet-11-cook-mode.png)

![Cook mode step 2 — the progress bar tracks your place](images/tablet-12-cook-mode-step2.png)

Ingredients ride along in a left rail on wide screens; on phones a floating button opens them as a bottom sheet.

The recipe page shows your household's [tweaks](Recipes#household-tweaks) by default — swapped, adjusted, removed, or added lines and steps carry badges, and a **Household / Original** switch flips to the untouched recipe. A **Household tweaks** card lists the pending changes; per-line and per-step tweak sheets cover swap, adjust, remove, and add, then **Save** writes the whole set at once. When the original recipe changes underneath, a banner offers **Mark reviewed** to acknowledge the drift.

![The stale-tweaks banner over the household view — delta badges on Adjusted, Swapped, Added, and Replaced lines](images/mobile-recipe-tweaks-stale.png)

![The same recipe after tapping Mark reviewed — the banner clears and the tweaked household view stays](images/mobile-recipe-tweaks-reviewed.png)

![The Original view — canonical lines without badges, with the household tweaks listed below](images/mobile-recipe-tweaks-original.png)

![The per-line tweak sheet — swap, adjust, or remove an ingredient row](images/mobile-recipe-tweak-sheet.png)

![The Household tweaks card — every pending change with add ingredient and add step actions](images/mobile-recipe-tweaks-card.png)

![The mobile recipe editor — floating labels, allergen banner, and ingredient rows](images/mobile-recipe-editor.png)

![The mobile recipe editor's ingredient picker](images/mobile-ingredient-picker.png)

![The filter sheet — search and category filters](images/mobile-recipe-filter-sheet.png)

![Creating a recipe on mobile](images/mobile-new-recipe.png)

## Meal plans

The Meal Plans screen shows the household's plans — each row is a card with the plan's name and its localized week. Opening a plan lands on the **week view**: a 7-day × Breakfast/Lunch/Dinner grid on wide panes, or scrolling day sections on a phone. Each occupied cell shows the recipe (and any free-form items) with its servings; tap an empty `+` to add a slot — a weekday is implied by the cell, so you only pick a meal type and an optional recipe. Tapping a filled cell offers edit (remove + re-add) or remove. Meal types outside the three standard ones group under **Other**.

![The meal-plan week grid — seven days by three meal types, recipe cells with servings and allergen badges](images/tablet-06-meal-plan-week.png)

![Meal plans in two-pane mode — plans on the left, the week grid on the right](images/tablet-05-meal-plans.png)

The week view's top bar carries two extras:

- **Suggest meals** (sparkles) asks the server's AI for ideas — each card shows the recipe, the proposed day and meal type, the reason, and which expiring pantry items it would use up. **Add** drops it straight into the grid.
- **Nutrition** (chart icon) renders the plan's aggregate nutrients and warnings — including lines skipped because an ingredient isn't linked to an item yet.

![The Suggest meals sheet — proposed slot, reason, and expiring-item reuse](images/tablet-07-suggest-meals.png)

![The Nutrition sheet — aggregate nutrients and unlinked-ingredient warnings](images/tablet-08-nutrition.png)

![Mobile meal plans](images/mobile-meal-plans.png)

![The meal-plan recipe picker — server-side search with a None row](images/mobile-recipe-picker.png)

![Editing a meal plan's days and slots](images/mobile-edit-meal-plan.png)

The dashboard's **Today's meals** card and its **Plan it →** link land here too.

## Wine

Bottle counts live on mobile too. The cellar screen has one labeled **Adjust** button for holdings, and the wine-glass icon in the top bar opens the shared bottle catalog. See [Wine Cellar](Wine-Cellar) for the full feature.

![Mobile wine cellar](images/mobile-wine.png)

← Back to [Using the Mobile App](Mobile-App)
