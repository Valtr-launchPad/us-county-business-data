# U.S. County Business Density Data (2023) — 14 Local Business Types

Establishment counts for **14 common local business types across every reportable U.S. county** — 19,935 county × business rows. Compiled and cleaned by [Valtr](https://valtr.xyz) from official U.S. government business statistics (2023 vintage, the newest published), as part of the Valtr market dataset.

Use it to answer questions like: *How many laundromats are in Kings County? Which counties have the most food trucks? How saturated is pet care in my market?*

## Files

One CSV per business type, sorted by establishment count (descending). Columns: `county_fips, county_name, establishments, naics`.

| File | Business type | Counties | Interactive analysis |
|---|---|---|---|
| `data/laundromats.csv` | Laundromats / coin laundry | 579 | [Where are the most laundromats?](https://valtr.xyz/blog/where-are-the-most-laundromats-in-the-us) |
| `data/car-washes.csv` | Car washes | 1,109 | [Where are the most car washes?](https://valtr.xyz/blog/where-are-the-most-car-washes-in-the-us) |
| `data/coffee-and-snack-shops.csv` | Coffee & snack shops | 1,955 | [Where are the most coffee shops?](https://valtr.xyz/blog/where-are-the-most-coffee-shops-in-the-us) |
| `data/cleaning-janitorial.csv` | Cleaning / janitorial | 1,738 | [Where are the most cleaning businesses?](https://valtr.xyz/blog/where-are-the-most-cleaning-businesses-in-the-us) |
| `data/landscaping.csv` | Landscaping | 2,250 | [Where are the most landscaping businesses?](https://valtr.xyz/blog/where-are-the-most-landscaping-businesses-in-the-us) |
| `data/auto-body-and-detailing.csv` | Auto body & detailing | 1,839 | [Where are the most car detailing shops?](https://valtr.xyz/blog/where-are-the-most-car-detailing-shops-in-the-us) |
| `data/pet-care.csv` | Pet care & grooming | 1,236 | [Where are the most pet care businesses?](https://valtr.xyz/blog/where-are-the-most-pet-care-businesses-in-the-us) |
| `data/barber-shops.csv` | Barber shops | 454 | [Where are the most barber shops?](https://valtr.xyz/blog/where-are-the-most-barber-shops-in-the-us) |
| `data/beauty-salons.csv` | Beauty salons | 1,644 | [Where are the most beauty salons?](https://valtr.xyz/blog/where-are-the-most-beauty-salons-in-the-us) |
| `data/child-day-care.csv` | Child day care | 2,259 | [Where are the most day care centers?](https://valtr.xyz/blog/where-are-the-most-day-care-centers-in-the-us) |
| `data/specialty-trades-handyman.csv` | Handyman / specialty trades | 1,708 | [Where are the most handyman businesses?](https://valtr.xyz/blog/where-are-the-most-handyman-businesses-in-the-us) |
| `data/pest-control.csv` | Pest control | 988 | [Where are the most pest control companies?](https://valtr.xyz/blog/where-are-the-most-pest-control-companies-in-the-us) |
| `data/food-trucks-mobile-food.csv` | Food trucks / mobile food | 852 | [Where are the most food trucks?](https://valtr.xyz/blog/where-are-the-most-food-trucks-in-the-us) |
| `data/gyms-fitness.csv` | Gyms & fitness | 1,324 | [Where are the most gyms?](https://valtr.xyz/blog/where-are-the-most-gyms-in-the-us) |

## Check your own market

The interactive version — pick a business + county, get the saturation read plus nearby-market comparison: **[valtr.xyz/check](https://valtr.xyz/check)**

## Notes

- A county appears only where the 2023 count is reportable (very small counts are suppressed at source), so per-file county coverage varies.
- `county_fips` is the 5-digit state+county FIPS code. `naics` is the 6-digit industry code.
- Canada (metro/subdivision level) is available in the interactive tool; a CSV export may follow.

## License & citation

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — free to use, share, and build on, **with attribution**. Please cite as:

> Valtr market data (2023), https://valtr.xyz

