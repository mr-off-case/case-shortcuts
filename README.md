# CASE Shortcuts

Installable and documented iPhone Shortcuts for CASE/Hermes.

## Ask CASE V2

Primary endpoint:

```text
https://case.mr-off.com/case/shortcut
```

Capabilities:

- Action Button voice query
- Share Sheet text/URL sharing
- document/file sharing through multipart form upload
- direct JSON response with `answer`, `speak`, and `action`
- Telegram remains a fallback/log destination, not the primary quick path

## Install status

Apple only creates a real one-tap install URL in this format after a Shortcut is shared from the Shortcuts app on iPhone/Mac:

```text
https://www.icloud.com/shortcuts/<id>
```

A Linux server cannot mint that iCloud install link or sign a Shortcut as Apple. This repo contains the source-of-truth blueprint and publishing checklist. After the Shortcut is created once on iPhone/Mac and shared to iCloud, paste the iCloud URL into this README and `docs/INSTALL.md`.

## Files

- `blueprints/ask-case-v2.json` — machine-readable Shortcut blueprint.
- `docs/INSTALL.md` — exact iPhone setup and publish steps.
- `docs/SERVER_CONTRACT.md` — `/case/shortcut` request/response contract.
- `web/index.html` — small public landing page for the future install link.

## Security

Do not commit the Bearer token. Store it inside the Shortcut action headers on your device, or use a dedicated revocable token scoped only to `/case/shortcut`.
