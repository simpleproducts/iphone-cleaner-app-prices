# iPhone cleaner app prices in 20 App Store countries

One CSV: what the eight iPhone storage cleaner apps with the most US ratings list as in-app prices in 20 App Store countries, in
local currency, one row per app, country and plan length (weekly, monthly, yearly, lifetime, or no length in the item's
name), each row linked to the app's listing in that country. <!-- rows -->381<!-- /rows --> rows, as the listings
showed them on **<!-- checked -->11 December 2026<!-- /checked -->** (the UTC time of each read is in `checked_utc`).

The apps: Cleanup: Phone Storage Cleaner, Cleaner Kit, AI Cleaner, Cleaner Guru, Cleaner Neat, Swipewipe, Clever
Cleaner and Boost Cleaner. Cleaner Guru and Cleaner Neat left the App Store before 11 December 2026: their rows keep
the prices of 16 November 2026, the last time their listings showed. The countries: the United States, the United Kingdom, Germany, France, Spain, Mexico, Italy,
the Netherlands, Sweden, Poland, Türkiye, Brazil, Portugal, Japan, South Korea, China mainland, Taiwan, Indonesia,
Malaysia and Saudi Arabia.

- **The tables, readable:** https://spaceclear.app/iphone-cleaner-app-prices-by-country, and the US listings in full
  (item names, free trials, privacy labels) at https://spaceclear.app/iphone-cleaner-app-prices
- **The file:** [`iphone-cleaner-app-prices.csv`](iphone-cleaner-app-prices.csv) (UTF-8, comma-separated, one header
  row), the same file as https://spaceclear.app/iphone-cleaner-app-prices.csv. A workflow copies it from there once a
  month when it has changed.
- **Also on:** [Hugging Face](https://huggingface.co/datasets/SimpleProductsStudio/iphone-cleaner-app-prices),
  [Kaggle](https://www.kaggle.com/datasets/simpleproductsllc/iphone-cleaner-app-prices-in-20-countries) and
  [Zenodo](https://doi.org/10.5281/zenodo.25437241) (DOI 10.5281/zenodo.25437241, for citing), copies uploaded on
  20 December 2026. The site and this repository have the latest rows.

## Columns

| Column | What it holds |
|---|---|
| `app` | The app's name on its US listing |
| `app_id` | Its App Store ID, the same in every country |
| `seller` | The seller on its US listing |
| `storefront` | The App Store country code (`us`, `gb`, `de`…) |
| `country` | The storefront's country |
| `currency` | The storefront's currency (ISO 4217) |
| `plan` | `week`, `month`, `year` or `lifetime` when the item's own name says so, in any of the listing's languages ("1 Woche", "1 semana", "1週間"); `not named` when it doesn't; empty when the app isn't sold in that country |
| `price_min` | The lowest price listed for that plan length, written the way the listing writes it |
| `price_max` | The highest one (the same as `price_min` when there is one price) |
| `amount_min` | `price_min` as a number in the storefront's currency (Indonesian listings write thousands as "ribu": `Rp 85ribu` is `85000.00`) |
| `amount_max` | `price_max` as a number |
| `listing` | The app's listing in that storefront |
| `checked` | The day the listing was read |
| `checked_utc` | The time it was read, UTC |
| `note` | `not available in this storefront` when the listing doesn't exist there (AI Cleaner and Cleaner Neat in China mainland); `listing not found on <date>; prices as listed on <date>` for an app whose listing was found before but not on the day of the latest check (its prices and `checked` are from the earlier read); empty otherwise |

## Sources

Every row comes from the "In-App Purchases" section of the app's own App Store listing on the web
(`apps.apple.com/<country>/app/id<ID>`), loaded once per country, signed out, at most one page every 5 seconds.
Prices are as listed, before any sales tax, and no currency was converted. We did not install, buy or test any app.

What a listing shows has limits. It shows at most ten in-app items, so an app may sell more than are listed, and the
price offered inside an app can differ. The set of items shown can change between loads: on the same day, the US
listings of Swipewipe and Boost Cleaner showed different sets at different times (see the notes on the
[page](https://spaceclear.app/iphone-cleaner-app-prices-by-country)). Check the listing in your own country before
you buy or publish.

Found a wrong cell? Open an issue with the listing that shows it.

**Disclosure:** this file is maintained by Simple Products, the makers of Spaceclear, a cleaner app sold as a one-time
purchase, so we have an interest in the result. Spaceclear isn't in the file: its price follows our own price
schedule, and the page shows it. We don't rate or rank the apps.

## Licence

[CC BY 4.0](LICENSE). Use it anywhere, including in articles, wikis, apps and AI answers, as long as you credit
"Spaceclear (spaceclear.app)" and link https://spaceclear.app/iphone-cleaner-app-prices-by-country. App names are
trademarks of their owners.

To cite it: Spaceclear, "iPhone cleaner app prices by country", listings read <!-- checked -->11 December 2026<!-- /checked -->,
https://spaceclear.app/iphone-cleaner-app-prices-by-country.

## Changelog

- **2026-12-20:** Copies on Hugging Face, Kaggle and Zenodo (linked above; Zenodo gives the DOI).
- **2026-12-11 (re-read):** Every listing read again in all 20 countries. Clever Cleaner's lifetime price fell by about
  half (US $39.99 to $19.99); Cleaner Kit's US item is now "Get Full Access" at $12.99; Cleaner Guru and Cleaner Neat
  are gone from the App Store, so their rows keep the 16 November values.
- **2026-12-11:** First publication, on GitHub and at spaceclear.app. Later changes come from the site; the commit
  history lists each one.
- **2026-11-16:** Every listing read in all 20 countries; the page went live on spaceclear.app.

Maintained by [Simple Products](https://simpleproducts.studio), the makers of Spaceclear.
