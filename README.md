# Wedding anniversary gifts by year: seven lists side by side

Paper for year 1, silver for 25, gold for 50. In other years the lists often disagree, or name nothing at all. This table keeps seven dated lists, from 1899 to 2016, in separate columns, so you can see which source says what.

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

## French names (added 18 December 2026)

`french-wedding-anniversary-names.csv` lists the French name for every year from 1 to 75, compared across 11 French-language sources from France, Belgium and Québec.

Findings:

- The French lists agree for most of years 1 to 50. 16 of the 75 years have a second name in at least one source.
- Éphéméride du jour mixes in names from the English-language list: papier (paper) at 1, ivoire at 14, rubis at 40, saphir at 45.
- Real splits start after 50: merisier or cerisier (53), zibeline or sable (54), buis or lapis-lazuli (56), vison or olivier (59), platane or sycomore (61).
- Belgian communes hold receptions at 50, 60, 65 and 70 years. For 65 years, one commune report says palissandre (Vaux-sur-Sûre) and another says brillant (Villers-la-Ville).
- Which to use: the `name_fr` column is the name most sources give. Use `other_names_fr` when a family or region uses another name.

Columns: `year`, `name_fr`, `other_names_fr` (names given by fewer sources), `sources_naming_it` (count), `source_keys`.

French sources:

- `abcsalles`: [Du coton à l’eau, 100 anniversaires de mariage à se souhaiter pour célébrer l’amour - ABC Salles](https://www.abcsalles.com/guide/mariage/liste-anniversaires-mariage) (FR, fetched 2026-12-11)
- `aleteia`: [Le guide ultime des anniversaires de mariage, de 1 à 100 ans !](https://fr.aleteia.org/2024/02/14/noces-dor-de-saphir-ou-de-coton-le-guide-ultime-des-anniversaires-de-mariage/) (FR, fetched 2026-12-11)
- `bridebook-fr`: [Anniversaire de mariage : Guide complet, du calendrier des anniversaires aux idées cadeaux - Bridebook | Conseils | Bridebook](https://bridebook.com/fr/article/anniversaire-de-mariage-guide-complet-du-calendrier-des-anniversaires-aux-idees-cadeaux) (FR, fetched 2026-12-11)
- `ephemeride`: [Anniversaire de mariage : liste des noces par année - Ephéméride Du Jour](https://www.ephemeridedujour.com/anniversaire-mariage-liste-noces/) (FR, fetched 2026-12-11)
- `larousse`: [Définitions : noce - Dictionnaire de français Larousse](https://www.larousse.fr/dictionnaires/francais/noce/54730) (FR, fetched 2026-12-11)
- `lasoeurdelamariee`: [Quelles noces pour un anniversaire de mariage ? – La Sœur de la Mariée](https://www.lasoeurdelamariee.com/quelles-noces-pour-un-anniversaire-de-mariage/) (FR, fetched 2026-12-11)
- `lavenir-vaux`: [Des noces de palissandre aux noces d'or, 475 années de mariages et 10 couples honorés à Vaux-sur-Sûre - L'Avenir](https://www.lavenir.net/regions/luxembourg/vaux-sur-sure/2026/05/23/des-noces-de-palissandre-aux-noces-dor-475-annees-de-mariages-et-10-couples-honores-a-vaux-sur-sure-27ZFNKSDBNATTKTNS6BC7JUVFY/) (BE, fetched 2026-12-11)
- `lavenir-villers`: [Quinze couples à l'honneur à Villers-la-Ville : un de platine, d'autres en diamant et en or  - L'Avenir](https://www.lavenir.net/regions/brabantwallon/villers-la-ville/2026/04/27/quinze-couples-a-lhonneur-a-villers-la-ville-un-de-platine-dautres-en-diamant-et-en-or-QQ2PW57HBNEL5J6I5BODNFDY6M/) (BE, fetched 2026-12-11)
- `mariage-fr`: [Anniversaire de mariage - Noce de mariage](https://www.mariage.fr/organisation-mariage/anniversaire-mariage.php) (FR, fetched 2026-12-11)
- `noovomoi`: [Cadeaux de noces: des idées symboliques pour chaque étape](https://www.noovomoi.ca/vivre/famille/cadeaux-noces-idees-symboliques.html) (CA, fetched 2026-12-11)
- `wikipedia-fr`: [Anniversaire de mariage, Wikipédia (texte de l’article, version du 11 décembre 2026)](https://fr.wikipedia.org/wiki/Anniversaire_de_mariage) (FR, fetched 2026-12-11)

A readable French list with every source and disagreement: [Noces de mariage : liste, noms et signification](https://anniversarygiftsbyyear.net/fr/).

Limits: no French town hall page listing the years was found, and two sites that block scripts (mariages.net, Le Robert) were left out.

## Spanish names (added 23 December 2026)

`spanish-wedding-anniversary-names.csv` lists the Spanish name for 59 anniversary years between 1 and 75, compared across 14 Spanish-language sources from Spain, Mexico, Colombia and Argentina.

Findings:

- Year 10 is the main dispute. 9 sources say aluminio and 2 (Anatole, Bodalia) say estaño. 6 lists put estaño at 33.
- Platinum is year 65 in all 6 Spanish-language lists that name it. The UK and French lists put platinum at 70, where 5 Spanish-language lists say titanio.
- Azteca Jalisco (Mexico) differs from the majority at 7 (cobre, not lana) and 12 (hilo, not seda).
- No source names 56 to 59, 61 to 64, 66 to 69 or 71 to 74. Those years are left out, not filled with invented names.
- Which to use: `name_es` is the name most sources give. `notes_es` holds every disagreement, with its source in square brackets.

Columns: `year`, `name_es`, `notes_es`, `sources_naming_it` (count), `source_keys`.

Spanish sources (fetched 2026-12-11):

- `alianzasexclusivas`: [Nombres de cada aniversario de boda - Alianzas Exclusivas](https://alianzasexclusivas.com/nombres-de-cada-aniversario-de-boda/) (ES)
- `anatole`: [Nombres de los aniversarios de boda: lista completa del año 1 al 100 | Guía de Bodas Anatole](https://anatole.wedding/es/boda/aniversarios/nombres-aniversarios/) (ES)
- `ayto-elda`: [El Ayuntamiento de Elda rendirá homenaje un año más a las parejas de la ciudad que celebran sus Bodas de Oro | Excmo. Ayuntamiento de Elda](https://www.elda.es/el-ayuntamiento-de-elda-rendira-homenaje-un-ano-mas-a-las-parejas-de-la-ciudad-que-celebran-sus-bodas-de-oro/) (ES)
- `aztecajalisco`: [El significado de los aniversarios de boda y cuándo celebrarlos – Azteca Jalisco](https://www.aztecajalisco.com/arte-y-cultura/significado-aniversarios-bodas) (MX)
- `bodalia`: [Aniversarios de boda por años: nombres y qué regalar | Bodalia](https://bodalia.es/revista/vida-en-pareja/aniversarios-de-boda-nombres-por-anos) (ES)
- `colombia-com`: [Aniversarios de boda y su significado](https://www.colombia.com/vida-y-estilo/pareja/aniversarios-de-boda-y-su-significado-217887) (CO)
- `concepto`: [Aniversario de bodas - Cuáles son, lista, origen, historia y tipos](https://concepto.de/aniversario-de-bodas/) (AR)
- `milenio`: [Cuáles son las bodas de porcelana - Grupo Milenio](https://amp.milenio.com/estilo/cuales-son-las-bodas-de-porcelana) (MX)
- `officialpress`: [Nombres aniversario de boda por año](https://officialpress.es/nombres-aniversario-de-boda-por-ano/) (ES)
- `quien`: [¿Es tu aniversario? Te decimos qué regalar según su significado](https://www.quien.com/estilo-de-vida/2022/06/13/es-tu-aniversario-te-decimos-que-regalar-segun-su-significado) (MX)
- `rae-dle`: [boda | Definición | Diccionario de la lengua española | RAE - ASALE](https://dle.rae.es/boda) (ES)
- `rae-estudiante`: [boda | Diccionario del estudiante | RAE](https://www.rae.es/diccionario-estudiante/boda) (ES)
- `unotv`: [Aniversarios de bodas: Nombre y significado de cada una - UnoTV](https://www.unotv.com/estilo-de-vida/aniversarios-de-bodas-nombre-y-significado-de-cada-una/) (MX)
- `wikipedia-es`: [Aniversario de bodas - Wikipedia, la enciclopedia libre](https://es.wikipedia.org/wiki/Aniversario_de_bodas) (ES)

A readable Spanish list with every source: [Aniversarios de bodas: nombres por años y su significado](https://anniversarygiftsbyyear.net/es/).

## Limits

- The Pears column is second-hand. It records what Wikipedia reported on 22 November 2026, and the original book was not checked.
- The gemstone column follows GIA and answers a different question from the gift columns.
- The main table covers US and UK lists only. French and Spanish names are in their own files.
- Year 14 lists ivory (Chicago Public Library 2000, Debrett's 2012). Trade in real ivory is restricted under the UK Ivory Act 2018 and US federal rules (50 CFR 17.40(e)), read 20 December 2026. The table keeps the published name; the [14th anniversary page](https://anniversarygiftsbyyear.net/14th-anniversary-gifts/) suggests ivory-coloured gifts instead.

## Citation and licence

The Anniversary Gifts by Year team. (2026). *Wedding anniversary gifts by year: seven lists side by side* [Data set]. https://anniversarygiftsbyyear.net/sources-and-method/

The compiled table is shared under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The gift names are facts from the sources above. A readable chart is at [anniversarygiftsbyyear.net](https://anniversarygiftsbyyear.net/).

Found a mistake? Open an issue with the year, the column and a link to the source.
