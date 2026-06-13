# Install Ask CASE V2

## Current limitation

The real one-tap install link must be created by Apple Shortcuts/iCloud:

```text
https://www.icloud.com/shortcuts/<id>
```

CASE cannot create that link from the Linux Hermes container. The Shortcut must be created once on an Apple device, then shared from the Shortcuts app.

## Fast manual creation checklist

Create a Shortcut named:

```text
Ask CASE
```

### Shortcut details

Enable:

- Show in Share Sheet
- Accept Text
- Accept URLs
- Accept Rich Text
- Accept PDFs
- Accept Files

Assign Action Button:

```text
Settings → Action Button → Shortcut → Ask CASE
```

Optional triggers:

```text
Settings → Accessibility → Touch → Back Tap → Ask CASE
Settings → Accessibility → Vocal Shortcuts → Run Shortcut → Ask CASE → Phrase: “Кейс”
```

## Actions

### 1. Get input

If `Shortcut Input` has any value:

```text
Set Variable query = Shortcut Input
Set Variable isShare = true
```

Otherwise:

```text
Dictate Text
- Language: Russian
- Stop Listening: After Pause
```

If `Dictated Text` has any value:

```text
Set Variable query = Dictated Text
```

Otherwise:

```text
Ask for Input: Что спросить?
Set Variable query = Provided Input
```

### 2. POST to CASE

Action:

```text
Get Contents of URL
```

URL:

```text
https://case.mr-off.com/case/shortcut
```

Method:

```text
POST
```

Headers:

```text
Authorization: Bearer <PASTE_DEDICATED_CASE_SHORTCUT_TOKEN>
Accept: application/json
Content-Type: application/json
```

JSON body:

```json
{
  "text": "query",
  "mode": "quick",
  "source": "ios-shortcut",
  "conversation_id": "iphone-action",
  "response_format": "voice_short",
  "max_chars": 700
}
```

In Shortcuts UI, set `text` to the `query` variable, not the literal word `query`.

### 3. Parse response

From `Contents of URL`, get dictionary values:

```text
ok → ok
answer → answer
speak → speak
action → action
```

If `ok` is false:

```text
If speak has no value → Set speak = "Не смог получить ответ."
Speak Text speak
Show Result answer
Stop Shortcut
```

If `speak` has no value:

```text
Set speak = answer
```

Then:

```text
Speak Text speak
Show Result answer
```

### 4. Menu

Choose from Menu:

```text
Ещё
Скопировать
Открыть Telegram
Стоп
```

Branches:

```text
Ещё → Run Shortcut Ask CASE
Скопировать → Copy answer to Clipboard
Открыть Telegram → Open App Telegram
Стоп → Stop Shortcut
```

## Publishing the install link

After creating the Shortcut:

1. Open Shortcuts app.
2. Long-press `Ask CASE`.
3. Tap Share.
4. Choose `Copy iCloud Link`.
5. Paste the URL into:
   - `README.md`
   - `web/index.html`
   - release notes

Do not paste the Bearer token into this repository.
