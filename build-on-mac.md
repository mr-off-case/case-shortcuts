# Build Ask CASE on Mac quickly

This is the fastest reliable path because Apple's real install URL is created only by Shortcuts.app/iCloud.

## Goal

Create the Shortcut once on your Mac, then send it to your iPhone through iCloud link. Building on Mac is much faster than tapping actions on iPhone.

## Prerequisites

- Mac signed into the same Apple ID/iCloud as the iPhone, or any Apple ID that can share iCloud Shortcuts.
- Shortcuts app installed, usually built into macOS.
- CASE bridge token available locally, but do **not** commit it to this repo.

## 1. Create Shortcut

Open **Shortcuts.app** on Mac.

Create new shortcut:

```text
Name: Ask CASE
```

Open shortcut details / info panel:

```text
Use as Quick Action / Show in Share Sheet: enabled
Accepted input: Text, URLs, Rich Text, PDFs, Files
```

## 2. Add input logic

Add action:

```text
If
```

Condition:

```text
Shortcut Input has any value
```

Inside **If**:

```text
Set Variable
Name: query
Value: Shortcut Input

Set Variable
Name: source
Value: ios-share
```

Inside **Otherwise**:

```text
Dictate Text
Language: Russian
Stop Listening: After Pause
```

Then add:

```text
If Dictated Text has any value
  Set Variable query = Dictated Text
Otherwise
  Ask for Input
  Prompt: Что спросить?
  Set Variable query = Provided Input
End If

Set Variable source = ios-shortcut
```

## 3. Add HTTP request

Add action:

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
Authorization: Bearer <PASTE_CASE_SHORTCUT_TOKEN>
Accept: application/json
Content-Type: application/json
```

Request Body:

```text
JSON
```

Fields:

```text
text: query                    # variable, not literal text
mode: quick
source: source                 # variable
conversation_id: iphone-action
response_format: voice_short
max_chars: 700
```

## 4. Parse response

Add actions:

```text
Get Dictionary Value
Key: ok
Dictionary: Contents of URL
Set Variable: ok

Get Dictionary Value
Key: answer
Dictionary: Contents of URL
Set Variable: answer

Get Dictionary Value
Key: speak
Dictionary: Contents of URL
Set Variable: speak

Get Dictionary Value
Key: action
Dictionary: Contents of URL
Set Variable: action
```

## 5. Error handling

Add:

```text
If ok is false
  If speak has no value
    Set Variable speak = Не смог получить ответ.
  End If
  Speak Text speak
  Show Result answer
  Stop Shortcut
End If
```

Then:

```text
If speak has no value
  Set Variable speak = answer
End If
```

## 6. Output

Add:

```text
Speak Text speak
Show Result answer
```

## 7. Menu

Add:

```text
Choose from Menu
```

Menu items:

```text
Ещё
Скопировать
Открыть Telegram
Стоп
```

Branches:

```text
Ещё → Run Shortcut → Ask CASE
Скопировать → Copy to Clipboard → answer
Открыть Telegram → Open App → Telegram
Стоп → Stop Shortcut
```

## 8. Test on Mac

Click Run in Shortcuts.app.

Expected behavior:

- asks/dictates input;
- sends POST to CASE;
- speaks short answer;
- shows full answer;
- menu appears.

If it fails, check:

- Authorization header includes `Bearer ` prefix;
- URL is exactly `/case/shortcut`;
- `text` field uses the `query` variable;
- server is reachable: `https://case.mr-off.com/health`.

## 9. Send to iPhone

In Shortcuts.app on Mac:

```text
Right click / long press Ask CASE
Share
Copy iCloud Link
```

Open that iCloud link on iPhone and tap:

```text
Get Shortcut
```

Then assign it:

```text
Settings → Action Button → Shortcut → Ask CASE
```

Also verify Share Sheet:

```text
Safari / Notes / Telegram → Share → Ask CASE
```
