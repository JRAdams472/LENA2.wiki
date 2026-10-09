# Using the Mobile App

The mobile app is built for the moments you're *not* at a desk: cooking, shopping, and standing in front of the pantry. Sign in with the same Google account and you're in the same household — everything syncs.

The app shares the web client's look: a sage header and navigation bar over a warm cream background, rounded white cards, and the same friendly Nunito typeface. It also follows your device's light/dark setting — or pick your own under **More → Appearance** (Light / System / Dark), the same choices the web offers under **Profile → Appearance** and the header toggle.

![Mobile dashboard](images/mobile-dashboard.png)

![More → Appearance, and the dashboard in dark mode](images/mobile-more-dark.png)

![The dashboard in dark mode](images/mobile-dashboard-dark.png)

## The eight tabs

Eight tabs is a lot for a phone's bottom bar, so only the tab you're on shows its label — the rest sit there as icons until you need them.

| Tab | What it's for |
|---|---|
| **Home** | Your day at a glance — a greeting header, **Today's meals**, and **Delicious ideas for tonight** → [details](Mobile-Dashboard) |
| **Grocery** | Your grocery lists — open one and check items off as you shop → [details](Mobile-Grocery-Lists) |
| **Events** | Food events and their cooking timelines → [details](Mobile-Events) |
| **Scan** | The barcode scanner — add to / remove from pantry stock by UPC → [details](Mobile-Scanning) |
| **Pantry** | What's in stock: quantities, minimums, notes → [details](Mobile-Pantry) |
| **People** | Members, invites, and the notification feed → [details](Mobile-Household) |
| **Ask Dot** | The same "Ask Dot" chat as the web — free-form questions about your household's data → [details](Mobile-Ask-Dot) |
| **More** | The planning-and-browsing surfaces: recipes, meal plans, wine cellar, and the item catalog → [details](Mobile-Recipes-and-Meal-Plans) |

![The More tab](images/mobile-more.png)

Two small kindnesses worth knowing about: the camera permission is only asked for when you first open **Scan**, never at launch, and forms you didn't type in (like an edit screen that loads a bottle's details) always float their labels above the values instead of drawing through them.

Allergy warnings travel with you too — recipes, meal plans, grocery lines, and event dishes show the same member-named flags as the web, and you can edit your own records from the People tab. See [Allergy Tracking](Allergy-Tracking).

## Tablets and landscape

Turn the app sideways — or run it on a tablet — and it stops stretching the phone layout. Past ~600dp wide the bottom bar becomes a **NavigationRail** down the left edge with every tab labeled:

![The dashboard with the navigation rail on a tablet](images/tablet-01-dashboard-rail.png)

![Ask Dot on a tablet — rail on the left, chat centered with a comfortable width](images/tablet-13-assistant.png)

Past ~840dp the list screens go **two-pane**: the list stays on the left (~360dp) and the detail you tap opens beside it instead of pushing over the whole screen. Grocery lists, recipes, meal plans, events, pantry items, and wine bottles all work this way:

![Grocery lists in two-pane mode — the list on the left, an aisle-grouped list on the right](images/tablet-03-grocery-two-pane.png)

When nothing is selected yet, the right pane shows a gentle placeholder ("Select a list"):

![An unselected two-pane layout — the grocery lists pane beside a "Select a list" placeholder](images/tablet-02-grocery-lists.png)

Deep links and notifications still open the detail directly, and on a phone nothing changes — taps push detail screens full-screen as before. The More tab keeps its tile layout on tablets too:

![The More tab on a tablet — rail on the left, the same tile grid](images/tablet-04-more.png)

## The item catalog on mobile

Under **More → Items** the whole catalog is browsable and editable — item names, brands, categories, UPCs, and the household ingredient override.

![The item catalog list](images/mobile-items.png)

![Editing an item on mobile](images/mobile-edit-item.png)

## The web app on a phone

The web app is fully responsive — if you'd rather use a browser than install the app, every page adapts to a phone-width viewport:

<table>
<tr>
<td><img src="images/dashboard-mobile.png" alt="Web dashboard at phone width"><br>Dashboard</td>
<td><img src="images/recipes-mobile.png" alt="Web recipes at phone width"><br>Recipes</td>
</tr>
<tr>
<td><img src="images/grocery-list-mobile.png" alt="Web grocery list at phone width"><br>Grocery list</td>
<td><img src="images/meal-plan-week-mobile.png" alt="Web meal plan at phone width"><br>Meal plan</td>
</tr>
<tr>
<td><img src="images/recipe-detail-mobile.png" alt="Web recipe detail at phone width"><br>Recipe detail</td>
<td><img src="images/inventory-items-mobile.png" alt="Web item catalog at phone width"><br>Inventory</td>
</tr>
<tr>
<td><img src="images/household-mobile.png" alt="Web household page at phone width"><br>Household</td>
<td><img src="images/assistant-mobile.png" alt="Web Ask Dot at phone width"><br>Ask Dot</td>
</tr>
</table>

## What mobile doesn't do (yet)

A few surfaces stay web-first:

- **Admin reviews** — pending items and recipe-import reviews are on the web.
- **Reference catalogs** — brands, categories, nutrient types, and the wine reference tables are web-managed; mobile edits individual items and bottles.
- **Event snapshot editing** — per-step and per-ingredient edits to event copies are on the web event page.

> The plan is to keep mobile focused on fast, in-the-moment tasks while the web stays the home for planning and organization — with the gaps filled in over time.
