# Wedding anniversary gifts by year: seven lists side by side

Paper for year 1, silver for 25, gold for 50. Past those, the lists disagree, and most websites show only one of them without saying which. This table keeps seven dated lists, from 1899 to 2016, in separate columns, so you can see which source says what.

**File:** `anniversary-gifts-by-year.csv` (60 anniversary years, UTF-8). A blank cell means that source names nothing for that year.

## What the table shows

- All 5 traditional lists give a gift for the same 7 years, and they agree on 6 gifts: wood at 5, tin at 10, crystal at 15, china at 20, silver at 25, and gold at 50. The Chicago Public Library also offers aluminum at 10, and at year 1 four lists give paper while Pears gives cotton or paper.
- From years 16 through 49, there are 28 years for which none of the 5 traditional lists gives a gift. The Chicago Public Library's modern list covers all 28.
- Emily Post lists gifts for 8 years and Maud C. Cooke for 17. Debrett's and the Chicago Public Library's traditional list cover 25 years each, and the library's modern list covers 57.

## Where the traditional lists disagree

| Year | US library 2000 | Debrett's 2012 | Pears / later UK lists | Cooke 1899 | Post 1922 |
|---|---|---|---|---|---|
| 1 | Paper | Paper | Cotton or paper | Paper | Paper |
| 2 | Cotton | Cotton | Paper or cotton | Cotton | no entry |
| 4 | Linen (Silk) | Flowers, fruit | Linen, silk | no entry | no entry |
| 6 | Iron | Sugar | Sugar | no entry | no entry |
| 8 | Bronze | Bronze, pottery | Bronze, salt | no entry | no entry |
| 9 | Pottery (China) | Willow, pottery | Copper | no entry | no entry |
| 45 | Sapphire | Sapphire | Sapphire | Bronze | no entry |
| 60 | Diamond | Diamond | Diamond | no entry | no entry |
| 65 | no entry | no entry | Blue sapphire | Crown-diamond | no entry |
| 70 | no entry | Platinum | Platinum | no entry | no entry |
| 75 | diamonds, diamondlike stones, gold | no entry | Diamond, gold | Diamond | Diamond |

## Why the lists differ

The lists come from different dates and publications, and some cover many more years than others. Time reported in 2017 that retail jewelers worked toward a uniform list in the 1920s and 1930s. Wikipedia reports that an expanded list appeared in 1937. Both accounts are secondary reports. The Chicago Public Library gives its own references. It credits an article in RQ 25 from 1985, the 1997 World Almanac, and the 1997 World Book.

More on this, with links to each report: [sources and method](https://anniversarygiftsbyyear.net/sources-and-method/).

## Which column should I use?

- For a US audience, use the Chicago Public Library's traditional column or pick its modern column if you need more years.
- For a UK audience, use the Debrett's column from 2012.
- For a historical piece, use the column closest to the period you cover, such as Cooke (1899) or Post (1922), and cite its date because these lists reflect their times and there is no official list.

## Columns and sources

| Column | Source | Years filled |
|---|---|---|
| `us_traditional_chicago_public_library_2000` | Chicago Public Library librarians' list, December 2000 ([archived copy](https://web.archive.org/web/20071230073534/http://www.chipublib.org/008subject/005genref/giswedding.html)) | 25 |
| `us_modern_chicago_public_library_2000` | Same list, modern gifts | 57 |
| `uk_debretts_2012` | Debrett's ([archived 15 June 2012](https://web.archive.org/web/20120615233405/http://www.debretts.com/etiquette/rites-of-passage/wedding-anniversaries/british-anniversaries.aspx)) | 25 |
| `uk_pears_1978_or_later_uk_list_as_reported_by_wikipedia` | Pears Cyclopaedia 1978-79, and later UK lists for 65, 70 and 80, as reported by [Wikipedia](https://en.wikipedia.org/wiki/Wedding_anniversary) on 22 November 2026. Secondary source | 25 |
| `cooke_1899` | Maud C. Cooke, *Twentieth Century Culture and Deportment* ([Project Gutenberg 58133](https://www.gutenberg.org/ebooks/58133)) | 17 |
| `emily_post_1922` | Emily Post, *Etiquette* ([Project Gutenberg 14314](https://www.gutenberg.org/ebooks/14314)) | 8 |
| `gemstone_gia_2016` | GIA anniversary gemstones, 2016 ([years 1 to 10](https://4cs.gia.edu/en-us/blog/wedding-anniversary-gemstone-years-one-through-ten/)) | 32 |

The CSV also has a `year` column and a `source` column that links to the method page.

## Example

Find the years where the US library list and Debrett's both name a gift but word it differently:

```python
import csv

with open("anniversary-gifts-by-year.csv", encoding="utf-8") as f:
    for row in csv.DictReader(f):
        us = row["us_traditional_chicago_public_library_2000"]
        uk = row["uk_debretts_2012"]
        if us and uk and us.lower() != uk.lower():
            print(row["year"], "US:", us, "| UK:", uk)
```

## Limits

- The Pears column is second-hand. It records what Wikipedia reported on 22 November 2026, and the original book was not checked.
- The gemstone column follows GIA and answers a different question from the gift columns.
- The table covers US and UK lists only.

## Citation and licence

The Anniversary Gifts by Year team. (2026). *Wedding anniversary gifts by year: seven lists side by side* [Data set]. https://anniversarygiftsbyyear.net/sources-and-method/

The compiled table is shared under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The gift names are facts from the sources above. A readable chart is at [anniversarygiftsbyyear.net](https://anniversarygiftsbyyear.net/).

Found a mistake? Open an issue with the year, the column and a link to the source.
