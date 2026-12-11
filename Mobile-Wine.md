# Wine Cellar on Mobile

Your cellar travels with you — the mobile app covers the day-to-day bottle work while the web stays home for the reference catalogs. Find it under **More → Wine**.

![Mobile — the wine cellar screen](images/mobile-wine.png)

## Bottles

The **Bottles** list shows your cellar with quantities on hand — the same data as the web's Wine → Bottles page.

![Mobile — the bottles list with quantities](images/mobile-bottles.png)

Tap a bottle to **edit** it — identity, character, and logistics fields all editable on the phone:

![Mobile — editing a bottle's details](images/mobile-edit-bottle.png)

## Adjusting quantities

Pulled a bottle for dinner? The **Adjust** button decrements the count right there in the cellar — no walking back to a computer.

![Mobile — adjusting a bottle's on-hand count](images/mobile-adjust-bottle.png)

The Adjust form's bottle field opens a **searchable bottom sheet** instead of a long dropdown, so a large catalog stays usable:

![Mobile — the bottle picker: server-side search in a bottom sheet](images/mobile-bottle-picker.png)

## Adding a bottle that isn't in the catalog

The **+** action on the Bottles screen creates a catalog entry right from the phone. What happens next depends on your role:

- **Admins** create the bottle directly — it joins the shared catalog immediately.
- **Members** submit it for review instead: the bottle enters the pending queue with a "pending admin review" confirmation, and it shows a **Pending** badge in the bottle list until an admin approves it on the web. Anyone can contribute a find from a shop or tasting without waiting for a computer, while the shared catalog stays curated.

## Web-only

The **reference catalogs** (types, countries, regions, vintages, grape varieties, flavor profiles) are admin-managed on the web — see [Wine Cellar](Wine-Cellar). Mobile edits individual bottles against that shared vocabulary.

← Back to [Using the Mobile App](Mobile-App) · See also [Wine Cellar (web)](Wine-Cellar)
