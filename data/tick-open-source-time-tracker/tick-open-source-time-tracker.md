## Overview

Tick is a small open-source (MIT) time tracker that runs in the browser with no sign-up. Its author built it after other trackers asked for an account before the first timer or kept features behind a paid plan, so it keeps to the basics: a timer, a month calendar view, reports for any date range, and export to CSV and PNG.

In the hosted version, entries stay in the browser's localStorage and never leave the machine, so clearing site data deletes them; Settings has a JSON backup for that. Run locally, Tick writes to a SQLite file instead.

## Features

- A month calendar where each day is colored by the projects you worked on. Click a day to see its entries.
- Timer (start, pause, stop) that keeps running if you reload the page
- Reports by project or by day, for any date range
- Earnings: hours times your rate, with currency conversion if you need it
- Export to CSV, save reports as PNG, back up and restore as JSON
- Dark and light themes, English and Ukrainian

## Pricing

- **Free**, no paid plan

## Use Cases

- Freelancers who just need to know how many hours to bill this month
- Developers curious where their working time actually goes

## Links

- Live demo: <https://yuragets.github.io/tick/>
- Source code: <https://github.com/yuragets/tick>
