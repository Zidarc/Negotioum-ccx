# Negotium - Cryptocurrency Trading Platform

**Negotium** is a simulated cryptocurrency trading game, built as the CCX module of Negotium 4.0 (2024). Teams sign in, see coin prices and their balance, and buy or sell coins with virtual money.

> The hosted site is currently down.

## Features

- Team sign-in page
- Seven coins: Bitcoin, Polkadot, Luna, Dogecoin, XRP, BNB and Ethereum, with prices and price changes read from the database
- Buy, sell and "liquidate" (sell all of the selected coin)
- Shows each team's holdings, free money and total worth

## Tech stack

- HTML, CSS and plain JavaScript (Bootstrap script from a CDN)
- Netlify Functions (Node.js serverless functions)
- MongoDB with Mongoose
- decimal.js for precise coin amounts

## Folder guide

| Path | Contents |
| :-- | :-- |
| `index.html`, `login.js` | Sign-in page |
| `user.html`, `module.js` | Trading screen |
| `teamdata.js` | Keeps the signed-in team in the browser's local storage |
| `functions/` | Serverless functions: `read`, `update` (buy/sell), `totalworth` |
| `models/userdata.js` | Database schema for a team |
| `css/`, `assets/` | Styles and images |
| `index.js` | Small Express test server, separate from the Netlify functions |
| `netlify.toml` | Tells Netlify where the functions are |

## Running your own copy

The project is set up for Netlify, so opening the HTML files directly will not work.

1. Clone the repository and install dependencies:
   ```powershell
   git clone https://github.com/Zidarc/Negotioum-ccx.git
   cd Negotioum-ccx
   npm install
   ```
2. Set up your own MongoDB database. It needs team documents matching `models/userdata.js`, plus one named by the code as `MasterCoins` that holds the coin prices.
3. In `functions/`, replace the database connection and the old site address with your own.
4. Deploy to Netlify.

These steps are based on reading the code and have not been tested.
