# Publish Ask CASE iCloud install link

After building `Ask CASE` in Shortcuts.app on Mac, publish it as an iCloud Shortcut link.

## Publish from Mac

1. Open **Shortcuts.app**.
2. Find `Ask CASE`.
3. Right click or long press.
4. Click **Share**.
5. Choose **Copy iCloud Link**.
6. Wait until macOS finishes uploading the Shortcut.
7. You should get a link like:

```text
https://www.icloud.com/shortcuts/<id>
```

## Test on iPhone

1. Send/open the iCloud link on iPhone.
2. Tap **Get Shortcut**.
3. Open the installed Shortcut.
4. Confirm the Authorization header is present.
5. Run once manually.
6. Assign to Action Button:

```text
Settings → Action Button → Shortcut → Ask CASE
```

7. Test Share Sheet:

```text
Safari → Share → Ask CASE
Notes → Share → Ask CASE
Files/PDF → Share → Ask CASE
```

## Send link back to CASE

Send the final `icloud.com/shortcuts/...` link to CASE.

CASE will update:

- `README.md`
- `web/index.html`
- release notes

## Security note

If the iCloud Shortcut includes a Bearer token, treat the iCloud link as sensitive. Anyone who installs the Shortcut may be able to inspect the token in the Shortcut actions.

Preferred next step: use a dedicated revocable token scoped only to `/case/shortcut`, with low rate limits and no admin/tool permissions.
