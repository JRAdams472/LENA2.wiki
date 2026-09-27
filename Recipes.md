# Recipes

Recipes are the heart of LENA — they feed meal plans, grocery lists, events, and recommendations.

## Browsing and searching

Open **Recipes → Recipes** to see the household's collection. You can:

- **Search** by name (the list filters as you type)
- **Filter to favorites** with the Favorite toggle
- Open any recipe to see its full ingredients, steps, and ratings

![The recipe collection](images/recipes.png)

## Rating recipes

On a recipe's page, tap the stars under **Your rating**. LENA shows the household's average rating and how many people rated — ratings feed the "Due for a revisit" and "Recommended for you" suggestions on your Dashboard, so it's worth the two seconds.

## Creating and editing a recipe

Open a recipe to edit it, or create a new one. A recipe has:

![A recipe page — servings, rating, and the ingredient table](images/recipe-detail.png)

- **Name**, description, and **servings**
- **Ingredients** — each with an item, optional brand, quantity, and unit of measure
- **Steps** — numbered instructions, plus optional **timing metadata** per step:
  - **Duration** (minutes)
  - **Step type** (e.g. prep, cook)
  - **Passive** — check this for "walk away" steps like simmering, rising, or marinating
  - **Depends on** — which earlier step must finish first (defaults to the previous step; override it to describe steps that can run in parallel)
  - **Appliance** — oven, stove, mixer, etc. LENA uses this to spot scheduling conflicts in event timelines

> You only need timing metadata if you want the [event timeline](Food-Events) to schedule that recipe. Plain recipes work fine without it — LENA estimates a single-slot duration for unscheduled steps.

## Importing a recipe from a photo (OCR)

Have a handwritten card, a cookbook page, or a photo of a recipe? On the web Recipes page, use **Upload Recipe Scan**:

1. Choose the image file.
2. LENA queues it for OCR processing.
3. The import appears under **Recipes → Pending Reviews** while it works its way through processing (OCR → draft → review).
4. Once processed, review the extracted recipe, fix anything the OCR got wrong, and save it to your collection.

Status chips tell you where each import stands: **Processing** (working), **Ready** (waiting for you), **Reviewing**, **Failed**, or **Profanity** (flagged by the content filter — edit and resubmit).

> Tip: clear, straight-on photos with good light import best. One recipe per image.

## Recipes belong to the household

Everyone in the household sees the same recipe collection — a favorite for one person is visible to all. If a recipe is attached to a [food event](Food-Events), the event keeps its own copy, so editing the shared recipe never surprises a planned dinner.
