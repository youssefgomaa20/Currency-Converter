# Currency Converter

A currency converter web app built with JavaScript. It reads live exchange rates from ExchangeRate-API and converts an amount between two currencies.

## Features
- Amount field with "from" and "to" currency lists
- Conversion result shown as "amount FROM = result TO"
- Converts on load and when you press Convert

## Screens

### Converter form
![Converter form](screenshots/01-home.png)

The default state: amount 100, converting from USD to INR. The two lists hold the currency codes from `currency-codes.js`. The result line under the Convert button stays empty until a key is set in `script.js`.

### Changing amount and currencies
![Changing amount and currencies](screenshots/02-selection.png)

The amount field accepts any number and both lists can be changed. Here the amount is 250, from EUR to EGP. Pressing Convert fetches the rates from ExchangeRate-API and shows `amount FROM = result TO` (needs your own API key). An empty amount shows an alert asking you to fill it.

### Mobile layout
![Mobile layout](screenshots/03-mobile.png)

The same form on a narrow phone-sized screen (390 px wide).

## Run locally
1. Get a free API key from https://www.exchangerate-api.com.
2. In `script.js`, replace `YOUR_API_KEY` in the first line with your key. Do not commit your key to a public repository.
3. Open `index.html` in a browser.

## Built with
HTML, CSS, JavaScript, ExchangeRate-API.
