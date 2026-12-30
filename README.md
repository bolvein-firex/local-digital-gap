# The local digital gap: OpenStreetMap business records in 116 cities

**349,712 of 556,623 named local businesses on OpenStreetMap have no website on their map record (63%).**
67% have no phone number and 67% no opening hours. The records cover 64 kinds of business
in 116 cities across 11 countries, from OpenStreetMap extracts of 5 December 2026 to 29 December 2026.

This repository holds the data behind the study at **[getalistof.com/local-digital-gap](https://getalistof.com/local-digital-gap/)**: one row per
city and kind of business (6,837 rows), the summary JSON, the charts below and the script that builds them.
Last numbers change: 29 December 2026.

![Share of local businesses on OpenStreetMap with no website on their record, by kind of business](charts/no-website-by-kind.svg)

Laundromats lead the list (88% with no website listed); advertising agencies have the fewest gaps
(31%). The single largest pile is restaurants in Paris: 5,803 of
9,019 list no website.

## Read this before quoting a number

"No website listed" means the map record has no `website`, `contact:website` or `url` tag. It does not mean the business
has no website. A volunteer simply has not added one yet.

The city numbers show how much of the gap is about the map itself. Across the 116 cities, the share of records
with no website tracks the share with no phone number closely (Pearson r = 0.81) and the share with no
opening hours clearly (r = 0.69). Its link to how many businesses a city has mapped is close to nothing (r = 0.04 against the log of the count).
Where mappers fill in contact details, they tend to fill in all of them; where they mostly add a name and a shop
type, all three stay blank.

![Share of records with no website against share with no phone, one dot per city](charts/website-vs-phone-by-city.svg)

So a high share in Cleveland, OH (86%) next to a low one in Seattle, WA (29%) says at least as much about
local mapping habits as about local businesses. Compare kinds of business within one city, or cities within one country,
before comparing across countries. Only 2,403 records (0.4%) point to a social or directory
page instead of the business's own site.

## By country

![No website on the map record, by country](charts/no-website-by-country.svg)

| Country | Cities | Named businesses | No website | No phone | No opening hours |
|---|---:|---:|---:|---:|---:|
| Singapore | 1 | 12,328 | 82% | 84% | 79% |
| South Africa | 3 | 10,089 | 76% | 72% | 78% |
| New Zealand | 3 | 15,627 | 72% | 73% | 73% |
| Australia | 8 | 62,211 | 71% | 77% | 76% |
| France | 1 | 36,295 | 68% | 64% | 53% |
| Canada | 16 | 67,182 | 67% | 67% | 72% |
| United Kingdom | 29 | 112,526 | 66% | 77% | 78% |
| Ireland | 2 | 7,115 | 58% | 69% | 77% |
| United States | 48 | 166,114 | 57% | 58% | 66% |
| Germany | 4 | 59,146 | 52% | 58% | 34% |
| Netherlands | 1 | 7,990 | 39% | 66% | 52% |

## Largest gaps

City lists with the most named businesses and no website on their record:

| Kind of business | City | No website listed | Share | The list |
|---|---|---:|---:|---|
| Restaurants | Paris | 5,803 of 9,019 | 64% | [list](https://getalistof.com/lists/restaurants/paris-fr/) |
| Restaurants | London | 5,051 of 8,937 | 57% | [list](https://getalistof.com/lists/restaurants/london-uk/) |
| Cafes | London | 4,820 of 6,592 | 73% | [list](https://getalistof.com/lists/cafes/london-uk/) |
| Restaurants | New York City, NY | 3,779 of 7,797 | 48% | [list](https://getalistof.com/lists/restaurants/new-york-ny/) |
| Restaurants | Singapore | 3,619 of 4,438 | 82% | [list](https://getalistof.com/lists/restaurants/singapore-sg/) |
| Hairdressers and barbers | London | 3,571 of 4,289 | 83% | [list](https://getalistof.com/lists/hair-salons/london-uk/) |
| Restaurants | Melbourne | 2,930 of 4,198 | 70% | [list](https://getalistof.com/lists/restaurants/melbourne-vic/) |
| Restaurants | Sydney | 2,679 of 3,687 | 73% | [list](https://getalistof.com/lists/restaurants/sydney-nsw/) |

Every city has its own breakdown at `https://getalistof.com/local-digital-gap/<city>/`, and each row of the CSV links to the free list it was counted from.

## Files

| File | What it holds |
|---|---|
| [`data/local-digital-gap.csv`](data/local-digital-gap.csv) | one row per city and kind of business: `city`, `country`, `kind_of_business`, `group`, `named_places`, `website_listed`, `social_or_directory_page_only`, `no_website_listed`, `no_website_pct`, `phone_listed`, `phone_pct`, `opening_hours_listed`, `opening_hours_pct`, `osm_extract_date`, `list_url`, `licence` |
| [`data/local-digital-gap.json`](data/local-digital-gap.json) | the same counts rolled up by kind, city and country, plus the largest and smallest gaps (cells under 20 records are left out of the rankings) |
| [`charts/`](charts) | the three charts on this page, as SVG |
| [`scripts/build.py`](scripts/build.py) | downloads the current files from the study (`--fetch`) and rebuilds the charts and this README; standard-library Python |

## Method

- **What counts as a business:** a named OpenStreetMap record inside the city's boundary, tagged as one of 64 kinds
  of business. Records without a name are left out. A chain's branches count like any other business.
- **Website listed:** a `website`, `contact:website` or `url` tag pointing to the business's own site. A record whose only
  link is a Facebook, Instagram, link-in-bio, booking or directory page counts as "social or directory page only".
- **Phone and opening hours:** a `phone`, `contact:phone` or `contact:mobile` tag, and an `opening_hours` tag.
- **Boundary:** the one OpenStreetMap holds for the city; some lists cover a metro area, and each list page says which.
- **Freshness:** each city is rebuilt from a fresh extract about once a month. The study is recomputed with every
  rebuild and this repository follows it; the date above moves only when a number changed.

Counts are records on the map, not a census of businesses. Check any single business before you act on it.

## Licence and credit

The data is derived from OpenStreetMap and is available under the
[Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/) (see [`LICENSE`](LICENSE)).

- Credit: **© OpenStreetMap contributors**, and link to the study: https://getalistof.com/local-digital-gap/
- Share-alike: if you publish an adapted version of this data, keep it under the ODbL.
- The charts and text in this repository may be reused with the same credit.

Cite as:

> Get a List Of (2026). The local digital gap: websites, phone numbers and opening hours of 556,623 local businesses
> on OpenStreetMap, 116 cities. Updated 29 December 2026. https://getalistof.com/local-digital-gap/

Published by the people behind [getalistof.com](https://getalistof.com), which turns the same OpenStreetMap records into free
"list of shops in a city" CSVs. Found a mistake in a count? Open an issue. Found a business with a wrong or missing
website? Fix it on [openstreetmap.org](https://www.openstreetmap.org/), and the next monthly rebuild picks it up.
