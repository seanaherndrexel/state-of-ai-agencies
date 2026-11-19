# State of AI Agencies: open dataset (Q4 2026)

The counted figures behind the State of AI Agencies report published by AI Agency Search, a free directory of AI agencies and consultants.

Full report and method: https://aiagencysearch.com/state-of-ai-agencies

Every number here was counted from the AI Agency Search directory database on 6 November 2026. Nothing is a survey, an estimate or a projection. Seeded placeholder rows are excluded from every figure.

## Who is counted

- 388 listings in total, placeholders excluded.
- 99 of them are self-listed: the agency created its own listing through the sign-up form at https://aiagencysearch.com/submit and chose a team size and hourly rate from fixed dropdown options.
- 289 were added by the directory from each firm's own public website. They carry services and location, and none carries a rate or a team size.

The directory does not check what a listing says about its rates, size or work. These are the figures agencies chose to publish.

## Files

| File | What it holds | Group counted |
| --- | --- | --- |
| data/summary.csv | Headline figures | Named on each row |
| data/team_size.csv | Agencies by team size band | 88 self-listed agencies that gave a team size |
| data/minimum_hourly_rate.csv | Agencies by minimum hourly rate | 83 self-listed agencies that gave a minimum rate |
| data/service_categories.csv | Listings per service category | 388 listings (categories overlap) |
| data/countries.csv | Listings by country | 388 listings |

## Cautions when quoting

- The sign-up form's lowest rate option is $50 an hour and 46 of 83 agencies picked it, so the true floor may be lower than the table shows.
- Category counts overlap because one listing can sit in several categories.
- City and country counts mostly reflect where the directory has researched so far, not where AI agencies cluster.
- "United States" and "USA" were counted as one country.

## How to cite

Please name the group a figure comes from and link to the report, for example:

> 49 of 88 self-listed agencies on AI Agency Search have five people or fewer (State of AI Agencies, Q4 2026, https://aiagencysearch.com/state-of-ai-agencies).

## License

The data in this repository is released under Creative Commons Attribution 4.0 International (CC BY 4.0): https://creativecommons.org/licenses/by/4.0/ You may reuse it for any purpose with credit to AI Agency Search and a link to https://aiagencysearch.com/state-of-ai-agencies

## Updates and questions

The next edition is planned for the first quarter of 2027. For a cut of the data that is not shown here, write to partnerships@aiagencysearch.com
