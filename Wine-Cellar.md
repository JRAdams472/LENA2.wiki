# Wine Cellar

The **Wine** section tracks your cellar: what bottles you have, how many of each, and their character.

## Bottles (web)

**Wine → Bottles** lists the shared bottle catalog overlaid with your household's cellar holdings — the **Qty** and **Location** columns show what's actually on your rack, not just what exists in the catalog.

Each bottle entry records:

- **Identity** — type, country, region, vintage year, vineyard
- **Character** — ABV, acidity, tannin level, body, sweetness, oak integration
- **Logistics** — bottle size, **quantity** on hand, storage location, purchase date, bottle number

**Members** add catalog bottles to their cellar and adjust quantity, location, and purchase details; favorites are per-user and toggled with the same **star** control used on items and recipes. Each row's **− / + steppers** adjust the quantity on hand inline — the everyday "drank a bottle" update is one click. **Admins** additionally manage the catalog entries themselves — type, country, region, and vintage are chosen from pickers rather than typed as raw IDs.

![Web — the Bottles page with catalog filters and quantity on hand](images/wine-bottles.png)

## Reference catalogs (web)

The other Wine pages are the shared vocabulary bottles are described with — admin-managed on the web:

| Page | Use |
|---|---|
| **Countries / Regions** | Where the wine is from |
| **Types** | Red, white, sparkling, dessert… |
| **Vintages** | Vintage years |
| **Grape Varieties** | The grapes in the bottle |
| **Wine Flavor Profiles** | Flavor descriptors for pairing |

![Web — wine types](images/wine-types.png)

![Web — countries](images/wine-countries.png)

![Web — regions within each country](images/wine-regions.png)

![Web — vintages](images/wine-vintages.png)

![Web — grape varieties](images/wine-grape-varieties.png)

![Web — wine flavor profiles used for pairing](images/wine-flavor-profiles.png)

## On mobile

The mobile app's **More → Wine** cellar covers the day-to-day: browsing bottles and adjusting quantities right there in the cellar. See [Wine Cellar on Mobile](Mobile-Wine).

## Pairings

With a [birthdate on your profile](Privacy-and-Local-AI#age-gate-for-alcohol-features) and an AI provider configured, **Suggest pairings** on a recipe page recommends bottles from your cellar (marked *In your cellar*) plus style picks — see [AI Assistant](AI-Assistant). Flavor profiles on wines and foods inform those suggestions.
