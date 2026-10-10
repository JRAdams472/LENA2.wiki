# Wine Cellar

The **Wine** section tracks your cellar: what bottles you have, how many of each, and their character.

## Bottles (web)

**Wine → Bottles** lists your cellar. Each bottle entry records:

- **Identity** — type, country, region, vintage year, vineyard
- **Character** — ABV, acidity, tannin level, body, sweetness, oak integration
- **Logistics** — bottle size, **quantity** on hand, purchase date, bottle number

Adding a bottle ties it to the reference catalogs below — so pick (or create) the region, vintage, and grape varieties it belongs to.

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

## Bottles on mobile

The mobile app's **More → Wine** cellar covers the day-to-day: browse your bottles and **adjust quantities** — handy when you pull a bottle for dinner and want to decrement the count right there in the cellar.

![Mobile — the wine cellar entry and bottle list](images/mobile-wine.png)

![Mobile — the bottles list with quantities](images/mobile-bottles.png)

The **Adjust** form's bottle field opens a searchable sheet instead of a long dropdown, so a large catalog stays usable:

![Mobile — the bottle picker: server-side search in a bottom sheet](images/mobile-bottle-picker.png)

![Mobile — adjusting a bottle's on-hand count](images/mobile-adjust-bottle.png)

![Mobile — editing a bottle's details](images/mobile-edit-bottle.png)

## Pairings

With a [birthdate on your profile](Privacy-and-Local-AI#age-gate-for-alcohol-features) and an AI provider configured, **Suggest pairings** on a recipe page recommends bottles from your cellar (marked *In your cellar*) plus style picks — see [AI Assistant](AI-Assistant). Flavor profiles on wines and foods inform those suggestions.
