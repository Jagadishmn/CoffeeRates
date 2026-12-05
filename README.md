# Coffee Rates

A small read-only web app that shows daily coffee and pepper rates from the "Coffee price log" Google Sheet: latest rates, a trend chart and the full history. It is a static page served by GitHub Pages and can be added to a phone's home screen.

## Setup

1. In the Google Sheet: File > Share > Publish to web > choose the `Log` tab and `Comma-separated values (.csv)` > Publish.
2. Paste the link it gives into `CSV_URL` near the top of the script in `index.html`.
3. In the repository: Settings > Pages > deploy from the `main` branch, root folder.

Until `CSV_URL` is set the page shows a built-in snapshot. If the sheet cannot be reached, it shows the copy last saved on the phone.

## Sheet columns

`Date | Source | AP (Rs/50kg) | AC (Rs/kg) | RP (Rs/50kg) | RC (Rs/kg) | Pepper (Rs/kg) | Notes`

Dates are DD-MM-YYYY. The Source that appears most often draws the trend line and is shown as "Market"; rows from other sources appear as separate dots and in the history table.

## Order of rates

Robusta rates come first. Open the page with `?first=arabica` at the end of the address to put Arabica first.
