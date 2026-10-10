# Allergy Tracking

LENA tracks each household member's **allergies and dietary restrictions** and warns before anyone cooks something risky — on recipe pages, meal plans, grocery lists, and food events, on both web and mobile.

## Recording your allergies

Every member edits their own records — warnings always name the member so nobody has to guess who a flag is for.

**On the web**, open **Profile** in the sidebar and find **Allergies & dietary restrictions**. Every allergen in the registry gets a tri-state toggle:

- **None** — no record (the default)
- **Dietary** — a preference or restriction, not a medical allergy (vegetarian-adjacent flags like pork or gelatin live here)
- **Allergy** — a true allergy; warnings against confirmed allergens escalate to red

![Web — the profile allergy editor with tri-state toggles per allergen](images/profile-allergies.png)

**On mobile**, the same tri-state editor lives under the **People** tab — handy for fixing a record without walking to a computer:

![Mobile — the same allergy editor on the People tab, milk set to Allergy](images/mobile-allergies.png)

## Where warnings appear

When a recipe, meal slot, grocery line, or event dish conflicts with someone's records, LENA says so inline:

- **Recipe detail** — an alert banner naming the member, the allergen, and the kind of conflict (*E2E User — milk (allergy; contains)*). Confirmed-allergen + `contains` conflicts are red; dietary restrictions and `may_contain` flags stay amber.
- **Lists and cards** — meal plans, grocery lists, and event pages show a small "N allergy warnings" chip; hover (web) or tap (mobile) for the member-by-member breakdown.

**On the web**, the banner sits at the top of the recipe page:

![Web — a recipe flagged for a member's milk allergy, with its allergen tags](images/recipe-allergy-warning.png)

**On mobile**, warning icons ride along on grocery lines, meal-plan slots, recipe pages, and event dishes — so the person standing in the kitchen sees the flag before the pan is hot:

![Mobile — a grocery line flagged for a member's milk allergy](images/mobile-allergy-warning.png)

Warnings are advisory — LENA flags the conflict and lets your household decide; nothing is blocked or hidden.

> **"No allergen information" is not "no allergens."** Flag coverage is curated and still growing, so an entity that shows *No allergen information* simply has no data yet — it is never a statement that the food is safe.

## Curating allergen data (web, admins)

Warnings come from flags on the catalog, managed on the web:

- **The registry** — **Inventory → Allergens** lists the taxonomy (milk, eggs, peanuts, tree nuts, wheat, gluten, soy, sesame, fish, shellfish, sulfites, corn, dietary entries like pork/beef/gelatin, and more). Admins can add, rename, or deactivate entries; an inactive allergen stops producing warnings everywhere at once.
- **Flags** — item and ingredient editors carry **contains** / **may contain** flag controls. `contains` means the food has the allergen; `may contain` is advisory (shared equipment, processing risk). Ingredient flags flow to every recipe line that references them — and a household's [ingredient override](Ingredients) wins over the catalog mapping, so flagging stays correct even when your household re-maps a product.

![Web — the allergen registry, the taxonomy every warning draws from](images/allergen-registry.png)

## AI-suggested flags (web, admins)

Flagging a whole catalog by hand is tedious, so the assistant can propose flags for you — **never applying them automatically**. On **Inventory → Allergen Suggestions**:

1. Pick a recipe and hit **Suggest flags** — the assistant reads its ingredients and proposes target + allergen + kind (`contains`/`may_contain`) with a short rationale.
2. Proposals land in the **review queue**, filtered by pending / accepted / dismissed. Re-running the suggester can't stack duplicates — one open proposal per target + allergen.
3. **Accept** writes the real flag under your name; **Dismiss** records the rejection for the audit trail. Either way the row keeps its provenance (which recipe produced it, who reviewed it, when).

![Web — the allergen suggestion review queue with pending proposals](images/allergen-suggestions.png)

Because every proposal needs a human accept, a wrong guess (and small local models do guess) never becomes a false warning — it just sits in the queue until you dismiss it.

← Back to [Home](Home)
