# Honest Hawaiʻi open data

The datasets behind [honesthawaii.com](https://honesthawaii.com/data), as CSV and JSON with a [Frictionless Data](https://datapackage.org/) descriptor (`datapackage.json`). Each CSV is built by the same code as the file the site serves at the link given below.

| Dataset | Files | Rows | Checked | License |
|---|---|---|---|---|
| [Honest Hawaiʻi places dataset](https://honesthawaii.com/data) | `places.csv`, `places.json` | 200 | 2026-12-09 | CC BY 4.0 |
| [Hawaiʻi Resort Fee Index: resort, self-parking and valet fees by hotel](https://honesthawaii.com/where-to-stay/resort-fee-index) | `hawaii-resort-fees.csv`, `hawaii-resort-fees.json` | 101 | 2026-12-10 | CC BY 4.0 |
| [Hawaiʻi travel costs: hotel rates, visitor spending, Honolulu-area prices and fees](https://honesthawaii.com/hawaii-travel-costs) | `hawaii-travel-costs.csv`, `hawaii-travel-costs.json` | 164 | 2026-12-10 | CC BY 4.0 |
| [What a Hawaiʻi trip costs in 2027: every figure in the report](https://honesthawaii.com/reports/hawaii-trip-cost-2027) | `hawaii-trip-cost-2027.csv`, `hawaii-trip-cost-2027.json` | 155 | 2026-12-10 | CC BY 4.0 |

**Checked** is the latest date in the dataset on which a person read a source; rows carry their own dates.

## Honest Hawaiʻi places dataset

- **Page:** https://honesthawaii.com/data
- **On the site:** https://honesthawaii.com/data/places.csv
- **What it is:** Places to visit across the six main Hawaiian islands: names, island and region, approximate coordinates, category, reservation notes and official booking links, approximate visitor fees, closures, and for some entries the date a person checked them against official sources.
- **How it's checked:** `checked` is filled only when a person compared the entry's reservation, fee, hours and closure facts with the official page that day; `sources` lists the pages read. Most entries don't have one yet, and it is never back-dated. Fees are approximate (they drive the site's budget tool): quote the official page for anything you publish.
- **Update cadence:** Reservation, fee and closure facts change without notice. The site's data-refresh check lists checked park fees older than 60 days and closures older than 30 days for a person to re-read; each row's `checked` date says how fresh it is.
- **License:** CC BY 4.0. The /data page: "Both files, places.json and places.csv, are licensed under Creative Commons Attribution 4.0 International (CC BY 4.0)." The license covers this dataset (the place data). It does not cover photos shown on the site: each photo carries its own Wikimedia Commons or public-domain license, credited next to it.
- **Cite as:** Honest Hawaiʻi, honesthawaii.com, checked 2026-12-09.

## Hawaiʻi Resort Fee Index: resort, self-parking and valet fees by hotel

- **Page:** https://honesthawaii.com/where-to-stay/resort-fee-index
- **On the site:** https://honesthawaii.com/data/hawaii-resort-fees.csv
- **What it is:** One row per hotel (101 hotels): the resort fee, self-parking and valet charge as each hotel's own website states it, with the page it was read on and the date, plus any change the hotel has announced.
- **How it's checked:** Every fee is read on the hotel's own website, never from news stories, booking sites or fee trackers, and never guessed. A page we couldn't load is marked could_not_load and nothing is claimed for it.
- **Update cadence:** Re-checked monthly, in the first week of each month: a script lists hotel pages that changed or mention a figure we don't store, and a person reads each flagged page. Announced changes are recorded only when the hotel states them.
- **License:** CC BY 4.0. The /data page lists this file "(same license)" as the places dataset.
- **Cite as:** Honest Hawaiʻi, honesthawaii.com, checked 2026-12-10.

## Hawaiʻi travel costs: hotel rates, visitor spending, Honolulu-area prices and fees

- **Page:** https://honesthawaii.com/hawaii-travel-costs
- **On the site:** https://honesthawaii.com/data/hawaii-travel-costs.csv
- **What it is:** Every series on the site's travel-cost tracker, one row per figure: hotel and vacation-rental average daily rates by island, visitor spending per person per day, Honolulu-area consumer prices, the combined lodging tax, the median resort fee, checked park fees and the state's rental-car charges, each with the period it covers, the year-earlier figure where one is printed, the source and the day it was read.
- **How it's checked:** Figures are copied from the official releases (DBEDT hotel, vacation-rental and visitor-statistics reports; the BLS consumer price index; state tax and statute pages) with the printed percentage changes. The site's tests check each printed change against its figures and each BLS change against the API index. Nothing is estimated or forecast; months an agency didn't print are left blank.
- **Update cadence:** Monthly: DBEDT's hotel and vacation-rental reports (about the third week) and visitor release (about the last business day); BLS Urban Hawaii CPI every other month.
- **License:** CC BY 4.0, as the /data page states. The license covers our compilation; the official figures in it come from the agencies named in each row's source column.
- **Cite as:** Honest Hawaiʻi, honesthawaii.com, checked 2026-12-10.

## What a Hawaiʻi trip costs in 2027: every figure in the report

- **Page:** https://honesthawaii.com/reports/hawaii-trip-cost-2027
- **On the site:** https://honesthawaii.com/data/hawaii-trip-cost-2027.csv
- **What it is:** Every figure in the 2027 trip-cost report, one row each: lodging taxes by county, hotel fee medians and ranges for 2026 and 2027, rental-car charges, checked park fees, the worked example and DBEDT visitor spending by market and island, with source, link and read date.
- **How it's checked:** Every figure is computed from the site's sourced data files (lodging tax, the Resort Fee Index, announced fee changes, checked park fees, the changes log) and the official figures read for the report: DBEDT's visitor statistics, the rental motor vehicle surcharge (DOTAX, HRS §251-2) and the airport customer facility charge (HRS §261-7).
- **Update cadence:** Each month when DBEDT publishes its visitor release (about the last business day); hotel and tax changes flow in from the Resort Fee Index and the tax data.
- **License:** CC BY 4.0, as the /data page states. The license covers our compilation; the official figures in it come from the agencies named in each row's source column.
- **Cite as:** Honest Hawaiʻi, honesthawaii.com, checked 2026-12-10.

## Not in this package

- **Photos.** None are in these files. Photos on the site carry their own Wikimedia Commons or public-domain licenses, credited next to each one.
- **Hawaiian name meanings.** The literal meanings come from Pukui, Elbert & Mookini, *Place Names of Hawaiʻi* (University of Hawaiʻi Press, 1974). They are third-party text, so neither the site's downloads nor this dataset include them; `hawaiian_source` links each entry on [Wehewehe Wikiwiki (University of Hawaiʻi at Hilo)](https://wehe.hilo.hawaii.edu/).
- **Booking windows, the crowd calendar and the resort-fee change log.** The site shows them, but /data doesn't state a license for them, so they aren't published here. (Announced fee changes still in the future are in the resort-fee CSV's `announced_change` column.)

## Format

CSV files are UTF-8 with a byte-order mark (so spreadsheets show ʻokina and kahakō correctly), comma-separated, CRLF line endings, with a header row. Lists inside a cell are separated by semicolons. In the JSON files, empty cells are `null` and numeric columns are numbers.

## Corrections

Rules, fees and closures change; the official page always wins. Found a mistake? Tell us at https://honesthawaii.com/feedback. Fixes are logged at https://honesthawaii.com/corrections.

Generated 2026-12-11 by `npm run export:data` in the site's repository.
