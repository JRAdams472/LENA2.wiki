# Barcode Scanning

The **Scan** tab is the mobile app's superpower — it turns the phone's camera into a pantry scanner.

The camera permission prompt waits until you open this tab for the first time — it never fires at app launch.

![The scan screen](images/mobile-scan.png)

1. Point the camera at a product barcode.
2. LENA looks the item up by UPC — 12-, 13-, and 14-digit codes are normalized to GTIN-14 before lookup.
3. **Found?** Enter a quantity and tap add or remove — the pantry count updates instantly. The result card shows the item's resolved [ingredient](Ingredients) when one is linked, marked *(household)* when your household has overridden the catalog link.
4. **Not found?** Fill in the item's name and details to submit it — it goes to the **Pending Items** review queue on the web and joins the catalog once approved.
5. **Found but unlinked?** LENA offers to pick the generic ingredient the item belongs to, so future recipe lines and grocery lists resolve it.

![Found item — quantity adjust and add/remove](images/mobile-scan-found.png)

![After adding — the confirmation stays on the card](images/mobile-scan-added.png)

![Unlinked item offering the Link ingredient flow](images/mobile-scan-unlinked.png)

![The ingredient search — pick what the item generically is](images/mobile-scan-link-ingredient.png)

![Unknown UPC — the submit-for-approval form](images/mobile-scan-submit.png)

![The scan screen in dark mode](images/mobile-scan-dark.png)

Use it when you unpack groceries, when you finish a product, or to check whether you already own something while standing in the store aisle.

Scans feed the same pantry counts you see on the [Pantry tab](Mobile-Pantry), and items below their minimum automatically land on the next [grocery list](Mobile-Grocery-Lists).

← Back to [Using the Mobile App](Mobile-App)
