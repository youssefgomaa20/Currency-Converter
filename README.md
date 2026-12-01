# Currency Converter

A currency converter web app built with JavaScript. It reads live exchange rates from ExchangeRate-API and converts an amount between two currencies.

## Features
- Amount field with "from" and "to" currency lists
- Conversion result shown as "amount FROM = result TO"
- Converts on load and when you press Convert

## Screenshot
![Currency Converter](screenshots/home.png)
*The converter form. The result line stays empty until an API key is set.*

## Run locally
1. Get a free API key from https://www.exchangerate-api.com.
2. In `script.js`, replace `YOUR_API_KEY` in the first line with your key. Do not commit your key to a public repository.
3. Open `index.html` in a browser.

## Built with
HTML, CSS, JavaScript, ExchangeRate-API.
