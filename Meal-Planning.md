# Meal Planning

Meal planning in LENA is organized around **weekly plans**: one page per week, with a grid of days and meals.

![Your meal plans](images/meal-plans.png)

## Creating a weekly plan

1. Go to **Meal Planning → Weekly Plan**.
2. Create a new plan and pick its **week start date**.
3. Open the plan — you'll see a card for each day of the week.

![The weekly grid — dinners planned for Sunday and Monday](images/meal-plan-week.png)

## Filling in meals

Each day has slots for **Breakfast, Lunch, and Dinner**. For each slot you can:

- Pick a **recipe** from your household collection, or leave it blank
- Set **servings** — how many people the meal needs to feed. Servings matter: they're used to scale ingredient quantities on your grocery list

Slot edits apply **in place** — changing the recipe or servings updates the slot rather than rebuilding it, so manually adjusted items on the slot survive the save.

You don't have to fill every slot — plan just dinners, or the whole week, whatever suits you.

> If a planned recipe conflicts with someone's [allergy records](Allergy-Tracking), the slot shows a warning chip — hover or tap for which member and which allergen.

## The plan and the Dashboard

When today's date falls inside a plan's week, that plan becomes "active" and its meals show up on your [Dashboard](Dashboard-and-Notifications) under today's Breakfast / Lunch / Dinner.

## Nutrition at a glance

Every filled slot carries a small **flame button**, and each day header carries one too. They open nutrition popups built on the same nutrition-label panel you see on recipe cards and items:

- **Per meal** — totals for that one slot's recipe, scaled to the slot's servings.
- **Per day** — everything planned that day rolled together.

![A meal's nutrition popup](images/meal-plan-meal-nutrition.png)

Nutrition is honest about coverage: when some ingredients in a recipe have no nutrient data, the panel says so with a partial-coverage banner rather than presenting the totals as exact. Staples resolve through their ingredient's USDA nutrient panel first, so coverage is usually good for whole-food cooking.

![A full day's nutrition popup](images/meal-plan-day-nutrition.png)

## Generating a grocery list

From the plan page, hit **Create Grocery List**. LENA walks the week's recipes and writes a grocery list with every ingredient across all planned recipes — **scaled by each slot's servings, minus what your pantry already has** (needs your stock fully covers are dropped). Run it again after adjusting the plan and it **refreshes the same list in place** — generated lines are recomputed, anything you added by hand survives, and you never end up with two lists for the same week.

See [Grocery Lists](Grocery-Lists) for how to shop with it.

## Printing the week

The plan page has a **Print** button in the week toolbar. It produces a one-page-per-week fridge-door sheet: the day/meal grid in flat black and white and blank cells left open for handwritten notes — no navigation, banners, or buttons. Print it and stick it on the fridge so the household can see the week without opening the app.

## Copying last week

**Copy last week** in the week toolbar fills the current plan from the plan exactly one week earlier. If the current week is still empty the copy just runs; when you have meals already planned, LENA asks first — copying **replaces** every existing slot, and the confirmation dialog names exactly how many entries would be replaced. Nothing is ever silently overwritten. Copying needs a plan to exist for the previous week with at least one meal in it; otherwise the toolbar shows a notice explaining why there is nothing to copy.

## Editing and managing plans

From the meal plans list, each row offers **Details** (open the week grid) and **Manage** (rename, adjust the week, or delete). Destructive actions always ask first through a confirmation dialog.

## Sharing

Weekly plans are household-shared: anyone in your household can open the plan and adjust it. Changes notify the other members, so nobody plans dinner on stale information.
