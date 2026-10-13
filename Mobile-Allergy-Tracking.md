# Allergy Tracking on Mobile

The same member allergy records and warnings live on the phone — see [Allergy Tracking](Allergy-Tracking) for how records, flags, and warnings work overall.

## Editing your records

Open the **People** tab — the same tri-state toggles the web Profile page shows (**None / Dietary / Allergy**) per allergen. Records are per-member; whoever's cooking can fix their own right from the kitchen.

![Mobile — the allergy editor on the People tab, milk set to Allergy](images/mobile-allergies.png)

The first time you record an allergy or dietary restriction, a **consent sheet** slides up with the [medical & allergen disclaimer](https://lenaskitchen.app/disclaimer) summary — tap **I understand and accept** and your record writes immediately. **Not now** leaves the toggle untouched. Acceptance is once per user across devices; switching back to *None* never asks. If the server thinks your acceptance is stale, the sheet re-opens once and retries the write automatically.

![Mobile — the disclaimer consent sheet over the People-tab allergy editor](images/mobile-disclaimer-consent.png)

The consent sheet links out to the full disclaimer — the same text as the public web page:

![Mobile — the full medical & allergen disclaimer screen](images/mobile-disclaimer-screen.png)

Recipe detail and **cook mode** also carry a tappable *"always check the product's label"* caption that opens the full disclaimer — warnings stay advisory and nothing is blocked.

![Mobile — the disclaimer caption at the foot of a recipe page](images/mobile-recipe-disclaimer.png)

![Mobile — the disclaimer caption pinned under a cook-mode step](images/mobile-cook-disclaimer.png)

## Where warnings show up

Warning icons ride along on the surfaces you touch while cooking and shopping — grocery lines, meal-plan slots, recipe pages, and event dishes. Tap a warning chip for the member-by-member breakdown (who's affected, which allergen, contains vs. may-contain).

![Mobile — a grocery line flagged for a member's milk allergy](images/mobile-allergy-warning.png)

Confirmed-allergen `contains` conflicts show red; dietary restrictions and `may_contain` flags stay amber — same severity rules as the web.

## Web-only

The **allergen registry** (Inventory → Allergens) and the **AI flag review queue** (Inventory → Allergen Suggestions) are admin surfaces on the web — see [Allergy Tracking](Allergy-Tracking#curating-allergen-data-web-admins).

← Back to [Using the Mobile App](Mobile-App)
