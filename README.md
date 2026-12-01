# XTIK connector for AI assistants

[XTIK](https://www.xtik.co.il) is a free portfolio tracker for investors in Israel (Hebrew app on iPhone, Android and the web).
This repository is XTIK's plugin for AI assistants (Grok Bot, Cursor and other apps that read this format).
It holds only the plugin's description, logo, guidance for the AI and the address of XTIK's hosted
server. There is no code to run and nothing to install.

## What it does

Ask about your portfolio in plain words:
- What are my holdings worth today? How much did I earn today?
- What dividends do I get this year?
- How much tax would I pay if I sold these shares? (an estimate, not tax advice)

Add data from the chat:
- Create an account from a broker statement or a screenshot of your broker app.
- Import holdings or transactions, or update a holding.

Every change is shown as a preview first and saved only after you approve. Imports can be undone for 7 days.
XTIK never moves money or places trades.

## Connect

- **Server address:** `https://www.xtik.co.il/api/mcp` (remote MCP over streamable HTTP)
- **Sign-in:** OAuth. An XTIK window opens where you sign in, or create a free account (email, Google or Apple), and choose what the AI may do.
  Your XTIK password is never shared with the AI. You can disconnect at any time from XTIK's menu: "Connected AI apps".
- **Help pages:** [Claude](https://www.xtik.co.il/guides/claude) · [Grok](https://www.xtik.co.il/guides/grok)

## Privacy and support

- Privacy policy: https://www.xtik.co.il/privacy
- Terms: https://www.xtik.co.il/terms
- Support: support@xtik.co.il

## בעברית

XTIK היא אפליקציה חינמית למעקב אחר תיק ההשקעות, למשקיעים בישראל. החיבור מאפשר לשאול את העוזר AI שלך על התיק:
שווי האחזקות, השינוי היומי, דיבידנדים וסימולציית מס. אפשר גם להוסיף נתונים מהצ'אט: חשבון חדש מדוח או מצילום מסך של
אפליקציית הברוקר, אחזקות ועסקאות. כל שינוי מוצג קודם לאישורך, ונשמר רק אחרי שאישרת. XTIK לא מעבירה כסף ולא מבצעת
עסקאות.

כתובת החיבור: `https://www.xtik.co.il/api/mcp` · תמיכה: support@xtik.co.il

## License

The files in this repository are under the MIT license (see [LICENSE](LICENSE)). The XTIK name and logo are
trademarks of Y.S. Forex Tech LTD. The XTIK service itself is governed by its [terms](https://www.xtik.co.il/terms).
