# Troubleshooting

## MT5 does not show the EA

1. In the User app, select **Install or Repair EA** again.
2. Restart MT5 or right-click Navigator and choose Refresh.
3. Confirm the chart is `XAUUSD` or `GOLD` and the EA is under `Expert Advisors`.

## Logger is stopped

Confirm Algo Trading is enabled for the attached EA, logger consent is ON, and the chart remains open. The app cannot collect records until MT5 creates the local database.

## Cloud sync is offline

Local logging continues. Check the device license/invite status, then select **Sync Now**. Do not paste another PC's lease, owner token, or any API key into the app.

## Telegram test fails

Verify the bot token and chat ID, then use **Test Telegram**. Clear and re-enter credentials if the bot was regenerated.

## Update fails

Keep the current app folder. Download the latest verified Free release manually, verify `checksums.sha256`, close the app, then extract the replacement files over the existing release folder. See the rollback guide if startup fails.

## Support report

Use **Help > Export diagnostic report**. The report redacts tokens, account credentials, and personal paths where possible.

