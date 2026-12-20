# Recipes & Meal Plans on Mobile

Recipes, meal plans, the wine cellar, and the item catalog live under the **More** tab — the planning-and-browsing surfaces that don't fit the quick-action tabs. You can also reach them from **Home** (suggestion cards, "Plan it →") and from links throughout the app.

## Finding recipes

![The recipes list with search and filters](images/mobile-recipes.png)

![The recipes list on a tablet — search and filters across the full pane](images/tablet-09-recipes.png)

The Recipes screen has the same search + filter powers as the web:

- **Search** by name in the field at the top — results narrow as you type (pausing records the search, which helps rank future results)
- **Star toggle** in the top bar limits the list to favorites
- **Filter icon** (with a count badge) opens a category sheet — tap chips to filter; exclusive groups like Course and Cuisine pick one, Dish Type and Dietary can pick several

Tapping a recipe opens a read-only view — its name, the ingredient list, and the numbered steps — with an **Edit** action in the app bar for the full editor. Going back lands on the list exactly as you left it: search text, filters, and scroll position are all preserved. The same view opens when you tap a recipe suggestion on the dashboard.

On the recipe view or editor, scroll to **Categories** to assign them with the same tap-to-apply chips. You can edit a recipe in place — name, description, ingredients, steps, and times.

## Household recipes and submission

![The mobile recipe list — Private, Pending, and Rejected chips](images/mobile-recipe-badges.png)

![A pending recipe on mobile — locked, with rescind](images/mobile-recipe-pending-lock.png)

Recipes your household added itself carry a small **Private**, **Pending**, or **Rejected** chip in the list. Open one and the detail view shows the same submission workflow as the web: **Submit for public review** sends it to the admin's queue (the edit action disappears while it's pending — submissions are locked during review, and **Rescind submission** pulls it back), and a rejected recipe shows the reviewer's note with editing re-enabled so you can fix and resubmit. Members don't see an edit action on public recipes at all — [tweaks](Recipes#household-tweaks) are the customization path there.

The recipe editor's add-row is [ingredient-first](Ingredients): the **Ingredient** picker searches generic ingredients (with inline create), and **Preferred brand** underneath is optional. Existing lines display the ingredient name with the brand after a dash. If the recipe conflicts with a member's allergy records, a warning banner and allergen chips sit at the top of the editor.

On a tablet the recipe list and the editor sit side by side:

![Recipes two-pane — the list on the left, the recipe editor with allergen banner and tweak badges on the right](images/tablet-10-recipe-two-pane.png)

## Cook mode

The chef's-hat button in the recipe editor's top bar opens **cook mode** — a full-screen step pager built for propped-up-on-the-counter use, with a keep-awake display, timed-step countdowns, and ingredients in a side rail (tablet) or bottom sheet (phone). See [Cook Mode](Mobile-Cook-Mode) for the full walkthrough.

![Cook mode on a tablet — the ingredients rail on the left, the step pager on the right](images/tablet-11-cook-mode.png)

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

The Meal Plans screen shows the household's plans — each row is a card with the plan's name and its localized week. Opening a plan lands on the **week view**: a 7-day × Breakfast/Lunch/Dinner grid on wide panes, or scrolling day sections on a phone. The grid sizes its columns to the pane it lands in — on a tablet's two-pane detail view all seven days fit at once (columns adapt down to a 110dp floor; below that the grid scrolls horizontally). Each occupied cell shows the recipe (and any free-form items) with its servings; tap an empty `+` to add a slot — a weekday is implied by the cell, so you only pick a meal type and an optional recipe. Tapping a filled cell offers edit (remove + re-add) or remove. Meal types outside the three standard ones group under **Other**.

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

The cellar lives under **More → Wine** — browse bottles and adjust quantities from the pantry floor. See [Wine Cellar on Mobile](Mobile-Wine) for the bottles list, the searchable bottle picker, and the Adjust form.

← Back to [Using the Mobile App](Mobile-App)
