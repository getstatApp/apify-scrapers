# apify-scrapers

All 9 scrapers are on Apify: https://apify.com/andreis

| Scraper | Country | What it returns | Apify Store |
|---|---|---|---|
| Morizon.pl Scraper | Poland | Real estate listings for sale and rent: price, area, rooms, location, photos | [morizon-listings-scraper](https://apify.com/andreis/morizon-listings-scraper) |
| Gratka.pl Scraper | Poland | Real estate listings for sale and rent: price, area, rooms, location, photos | [gratka-listings-scraper](https://apify.com/andreis/gratka-listings-scraper) |
| Eleman.net Jobs Scraper | Turkey | Job postings: company, city, salary range, experience, education | [eleman-jobs-scraper](https://apify.com/andreis/eleman-jobs-scraper) |
| Keejob Jobs Scraper | Tunisia | Job postings: company, contract type, work mode, experience, full description | [keejob-jobs-scraper](https://apify.com/andreis/keejob-jobs-scraper) |
| Meteojob Jobs Scraper | France | Job offers: company, city, contract type, salary range, skills | [meteojob-jobs-scraper](https://apify.com/andreis/meteojob-jobs-scraper) |
| CV-Online.lt Jobs Scraper | Lithuania | Job offers with salaries: employer, town, working hours, full description | [cvonline-jobs-scraper](https://apify.com/andreis/cvonline-jobs-scraper) |
| EthicalJobs.com.au Scraper | Australia | Not-for-profit job ads: organisation, location, sector, work type, salary | [ethicaljobs-jobs-scraper](https://apify.com/andreis/ethicaljobs-jobs-scraper) |
| Ostjob.ch Jobs Scraper | Switzerland (Eastern) | Job ads: employer, place, workload %, home office, full ad text | [ostjob-jobs-scraper](https://apify.com/andreis/ostjob-jobs-scraper) |
| Codeur.com Projects Scraper | France | Freelance projects: category, budget, offers, views, full brief | [codeur-projects-scraper](https://apify.com/andreis/codeur-projects-scraper) |

Nine small scrapers published as [Apify Actors](https://apify.com/andreis). Plain HTTP requests, no browser, no login. Each one returns flat JSON and removes contact details (phone numbers, e-mails) at the source.

Rules all of them follow:

- robots.txt is requested first; disallowed paths are skipped.
- 429 or 503: up to 3 retries with a pause (2, 5 and 12 s, or Retry-After up to 120 s); if all 3 fail, the run stops and is marked FAILED. 401, 403, a captcha or a block page: the run stops at once and is marked FAILED. No workarounds.
- A field the page does not show is `null`, never an empty string.
- Pay per result, from $0.80 to $2.40 per 1,000 records.

## Actors

### Real estate (Poland)

| Actor | Output | Link |
|---|---|---|
| Morizon.pl Scraper | 56 fields per listing, from $1.50 / 1,000 | [apify.com/andreis/morizon-listings-scraper](https://apify.com/andreis/morizon-listings-scraper) |
| Gratka.pl Scraper | same 56-field record, from $1.50 / 1,000 | [apify.com/andreis/gratka-listings-scraper](https://apify.com/andreis/gratka-listings-scraper) |

### Job boards

| Actor | Country | Link |
|---|---|---|
| Eleman.net Jobs Scraper | Turkey | [apify.com/andreis/eleman-jobs-scraper](https://apify.com/andreis/eleman-jobs-scraper) |
| Keejob Jobs Scraper | Tunisia | [apify.com/andreis/keejob-jobs-scraper](https://apify.com/andreis/keejob-jobs-scraper) |
| Meteojob Jobs Scraper | France | [apify.com/andreis/meteojob-jobs-scraper](https://apify.com/andreis/meteojob-jobs-scraper) |
| CV-Online.lt Jobs Scraper | Lithuania | [apify.com/andreis/cvonline-jobs-scraper](https://apify.com/andreis/cvonline-jobs-scraper) |
| EthicalJobs.com.au Scraper | Australia (not-for-profit jobs) | [apify.com/andreis/ethicaljobs-jobs-scraper](https://apify.com/andreis/ethicaljobs-jobs-scraper) |
| Ostjob.ch Jobs Scraper | Eastern Switzerland | [apify.com/andreis/ostjob-jobs-scraper](https://apify.com/andreis/ostjob-jobs-scraper) |

### Freelance projects

| Actor | Country | Link |
|---|---|---|
| Codeur.com Projects Scraper | France | [apify.com/andreis/codeur-projects-scraper](https://apify.com/andreis/codeur-projects-scraper) |

## Write-ups

- [Polish real estate data without an API: Morizon and Gratka to JSON](https://dev.to/andreis_dev/polish-real-estate-data-without-an-api-morizon-and-gratka-to-json-3fcc)
- [Job listings from Turkey, Tunisia, France and Lithuania as JSON](https://dev.to/andreis_dev/job-listings-from-turkey-tunisia-france-and-lithuania-as-json-1i4k)
- [How I scrape nine sites with plain HTTP: the rules that keep an Actor from breaking](https://dev.to/andreis_dev/how-i-scrape-nine-sites-with-plain-http-the-rules-that-keep-an-actor-from-breaking-4dpl)

## Feedback

A missing field or a search that returns fewer results than expected: open an issue here or write in the Actor's Issues tab on Apify. Breakages are fixed first.
