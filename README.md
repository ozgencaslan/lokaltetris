# Lokaltetris

Lokaltetris ist eine eigenständige Tetris-Implementierung für den Browser im Retro-/Game-Boy-Stil. Das Spiel läuft vollständig lokal in einer einzelnen HTML-Datei und benötigt keinen Build-Prozess.

## Start

1. Öffne `tetris.html` direkt in einem modernen Browser.
2. Klicke auf **START**, um Spiel und Musik zu aktivieren.

Alternativ kann die Datei über einen lokalen Webserver bereitgestellt werden, beispielsweise:

```powershell
python -m http.server 8000
```

Danach `http://localhost:8000/tetris.html` aufrufen.

## Steuerung

| Taste | Aktion |
| --- | --- |
| Pfeil links/rechts | Stein bewegen |
| Pfeil unten oder `S` | Stein schneller fallen lassen |
| Pfeil hoch oder `W` | Stein drehen |
| Leertaste | Stein hart fallen lassen |
| `P` | Spiel pausieren/fortsetzen |
| `M` | Soundstil wechseln |

## Funktionen

- Klassisches Tetris-Spielfeld
- Punktestand, Linienzahl und Levelanzeige
- Vorschau des nächsten Steins
- Automatisch steigende Fallgeschwindigkeit
- Retro-Musik und Spiele-Soundeffekte über die Web Audio API
- Neustart-Funktion

## Technisch

Die Anwendung verwendet HTML, CSS und JavaScript ohne externe Abhängigkeiten. Der Ton wird erst nach einer Benutzerinteraktion initialisiert, damit Browser-Richtlinien für Audio eingehalten werden.
