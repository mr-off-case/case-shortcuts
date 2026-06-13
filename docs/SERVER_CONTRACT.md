# `/case/shortcut` Server Contract

## Endpoint

```text
POST https://case.mr-off.com/case/shortcut
```

Compatibility alias:

```text
POST https://case.mr-off.com/case/text
```

## JSON quick request

```json
{
  "text": "Что спросить или что сделать с input",
  "mode": "quick",
  "source": "ios-shortcut",
  "conversation_id": "iphone-action",
  "response_format": "voice_short",
  "max_chars": 700
}
```

Optional Share Sheet fields:

```json
{
  "url": "https://example.com/article",
  "title": "Article title",
  "selected_text": "Selected text",
  "shortcut_input": "Raw Shortcut Input"
}
```

The server combines query, selected text, title, URL, and attachment text into one Hermes prompt.

## Multipart request for files

Fields:

```text
text
mode
source
conversation_id
response_format
max_chars
file | document | attachment | shortcut_input
```

Supported text extraction:

- text/plain
- markdown
- csv
- json
- yaml
- xml
- html
- log
- pdf, first 8 pages when PyMuPDF is installed

## Successful response

```json
{
  "ok": true,
  "answer": "Text to show on screen.",
  "speak": "Shorter text to speak.",
  "conversation_id": "iphone-action",
  "mode": "quick",
  "source": "ios-shortcut",
  "action": {
    "type": "answer_only"
  }
}
```

## Error response

```json
{
  "ok": false,
  "answer": "Не смог получить ответ. Проблема с моделью или сетью.",
  "speak": "Не смог получить ответ.",
  "error_code": "MODEL_TIMEOUT"
}
```

## Current action support

Currently the server returns:

```json
{"type": "answer_only"}
```

Future safe local iPhone actions:

- create_reminder
- create_calendar_event
- open_url
- copy_to_clipboard
- save_note

Potentially dangerous actions must require confirmation in Shortcuts via `Show Alert`.
