---
name: xtik-portfolio
description: Work with the user's XTIK investment portfolio (Israeli and international holdings, dividends, tax). Use when the user mentions XTIK, their portfolio, holdings, broker statements, dividends or capital-gains tax.
---

# XTIK portfolio

XTIK is a free portfolio tracker for investors in Israel. The XTIK tools read the user's own portfolio and can add data to it.

## Language

Many users write in Hebrew. Answer in the user's language. Amounts carry their currency (₪, $ and others); keep it.

## Reading

- Start with `connection_status` if you are unsure the connection works or what it may do.
- `get_portfolio_summary` for the total, today's change and the split by account.
- `get_holdings`, `get_dividends`, `get_history` and `get_transactions` for details.
- `simulate_sale_tax` estimates Israeli capital-gains tax for a sale. It is an estimate, not tax advice.

## A new user with no data yet

If the user has no accounts in XTIK yet, do not stop at "you have no holdings". Offer to build the portfolio now:
- the user sends a screenshot of their broker app, a broker statement, or simply lists what they hold (name or ticker, quantity, and the price they paid if known);
- then use `preview_import_holdings` with `new_account_name` to create the account together with those holdings (one preview, one approval).

## Changing data

Every change is two steps:
1. Call a `preview_` tool and show the user what it will do.
2. Only after the user says yes, call the `apply_` tool the preview names.

Never apply without the user's yes. Imports can be undone for 7 days.

## Limits

XTIK keeps records only. It never moves money or places trades, and nothing it returns is investment or tax advice.
