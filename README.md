# O'quvchi ilovasi

GitHub Pages frontend; Google Apps Script v15 backend; Google Sheets remains the data store.

## GitHub Pages

The workflow deploys the repository root on every push to `main`. Enable GitHub Actions for Pages in repository Settings if prompted. Expected URL:

`https://shodiyor986.github.io/O-quvchi/`

## Apps Script backend

The frontend calls the Apps Script Web App using JSONP. The deployed Apps Script `doGet` accepts only an explicit allowlist of student-app methods and reads/writes the existing spreadsheet. Keep the Apps Script Web App deployed as owner; do not put Google credentials or bot tokens in this repository.

## Telegram bot

The bot code is in the Apps Script project's `Code.gs`:

1. Revoke the previously exposed bot token in BotFather and create a replacement.
2. In Apps Script Project Settings, add the new token as Script Property `TELEGRAM_BOT_TOKEN`.
3. Deploy the latest Apps Script version as a Web App.
4. Run `setupTelegramWebhook` once in Apps Script and approve its requested permissions.
5. Send `/start` to `@Uquv_qulanma_bot`; the bot responds with a button to the GitHub Pages site.

Never commit the token, paste it into chat, or put it in frontend JavaScript.

## Security note

The student API is public and the Web App executes as its owner. The allowlist limits callable functions but does not authenticate students; test submissions and public read methods should not be treated as tamper-proof or private.
