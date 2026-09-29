# Grocery Lists

Grocery lists turn a meal plan into a shopping trip — generated automatically, checked off as you shop.

## Generating a list

Two ways:

- From a **weekly meal plan** page — **Generate Grocery List** (web)
- From the **Grocery Lists** page — **Generate Grocery List** and pick the plan and date (web), or the generate dialog on mobile

Generating for a plan that already has a list **updates that list in place** — "From Menu" lines are recomputed against the current plan and pantry stock, and anything you added manually stays. You won't end up with two lists for the same week.

![The Grocery Lists index](images/grocery-lists.png)

The generated list has one section, plus anything you add by hand:

| Source label | Where it came from |
|---|---|
| **From Menu** | Ingredients needed by the recipes on the meal plan — quantities scaled by each slot's servings, **minus what your pantry already has**. Needs your stock fully covers don't appear at all. |
| **Depleted Stock** | Restock suggestions you tapped **Add** on — pantry items that hit their minimum (below) |
| **Manual** | Items you typed in yourself |

![A generated grocery list — Suggested Restock above the From Menu items](images/grocery-list.png)

## Suggested Restock

Above the list proper, the **Suggested Restock** card proposes pantry items that are at or under their [minimum quantity](Inventory-and-Pantry), ranked by how often your household uses them. Tap **Add** to drop one onto the list — it lands in the **Depleted Stock** group, and since it's now on the list it stops being suggested.

Items you never engage with don't clutter the section: a suggestion needs both low stock *and* household usage signals.

## Shopping with the list

Open the list and check items off as you go — each check saves immediately, so if your partner is holding the same list on their phone, they see the check appear.

- **Check/uncheck** — tap the checkbox
- **Delete a line** — trash icon, for things you decided not to buy
- **Add a manual item** — name, quantity, and unit; gets its own **Manual** group

If you're both shopping at once, keep the list open — checks sync in real time.

## What's on the list vs. in the pantry

The generator already subtracts your [pantry stock](Inventory-and-Pantry) from each recipe's needs — if the plan needs 2 lb of potatoes and you have 2 lb on hand, the line never appears. So the more honest your pantry counts are, the shorter and more accurate your list gets. Stock recorded in a different unit is converted when the units are compatible; when they aren't, the full amount stays on the list.

## After the trip

Checked items stay checked as a record of the trip. When you unpack, open the mobile app's **Scan** tab and scan barcodes to add purchases to pantry stock — that's what keeps the stock subtraction accurate next week.
