---
name: telegram-buttons
description: Fügt Telegram-Inline-Buttons zu Nachrichten hinzu. Nutze wenn du Nachrichten mit Auswahloptionen (z.B. "Ja/Nein", "Weiter", "Zurück") an Elkana senden sollst.
---

# Telegram Buttons

## Nutzung

Bei reply mit Inline-Buttons: `message` tool mit `presentation.blocks` (Buttons-Array).

## Syntax

```json
{
  "message": "Deine Frage hier",
  "presentation": {
    "blocks": [
      {
        "type": "buttons",
        "buttons": [
          {"label": "Ja", "value": "ja", "style": "primary"},
          {"label": "Nein", "value": "nein", "style": "secondary"},
          {"label": "Weiter", "value": "weiter", "style": "primary"}
        ]
      }
    ]
  }
}
```

## Button-Styles

- **primary**: Grün, für Hauptaktionen
- **secondary**: Grau, für Nebenaktionen  
- **danger**: Rot, für destruktive Aktionen

## Werte

Button `value` ist das Callback-Data – wird bei Klick zurückgesendet.

## Beispiel

Wenn Elkana fragt "Soll ich das Projekt archivieren?" → antworte mit Ja/Nein-Buttons.