# Projektzeit Stets – Übergabe

Persönliche Web-App (PWA), mit der Ray seine Arbeitszeit und Überstunden im Projekt „Stets“ erfasst. Sie wird aufs Handy installiert, läuft offline und hat keinen Server.

## Aufbau

| Datei | Zweck |
|---|---|
| `index.html` | Die ganze App: HTML, CSS und JavaScript in einer Datei (~230 KB, ~590 Zeilen) |
| `sw.js` | Service Worker: lädt zuerst aus dem Netz, nutzt den Cache als Fallback (Offline-Betrieb) |
| `manifest.webmanifest` | PWA-Manifest (Name, Icons, `display: standalone`, `lang: de-CH`) |
| `icon-180/192/512.png` | App-Icons (Apple-Touch, Android, maskable) |
| `robots.txt` | Sperrt Suchmaschinen (`Disallow: /`) |
| `.nojekyll` | Für GitHub Pages: Dateien werden unverändert ausgeliefert |

Es gibt keinen Build-Schritt, kein npm und keine Abhängigkeiten. Was im Repo liegt, wird so ausgeliefert.

## Lokal starten

```bash
git clone https://github.com/rayson12/pz-yl6z7e1v5i
cd pz-yl6z7e1v5i
python3 -m http.server 8000
# dann http://localhost:8000 öffnen
```

Die App nicht per `file://` öffnen. Service Worker und CSP brauchen http(s).

## Veröffentlichung

- Gehostet über **GitHub Pages** auf dem Branch `main`. Ein Push auf `main` ist das Deployment.
- Das Repo ist **öffentlich**. GitHub Pages aus einem privaten Repo geht nur mit einem kostenpflichtigen GitHub-Plan. Wird das Repo privat gestellt, ist die App ohne Plan nicht mehr erreichbar.
- Deshalb gehören keine persönlichen Daten, Zugangsdaten oder echten E-Mail-Adressen in den Code. Die Nutzerdaten liegen nie im Repo (siehe unten).

## Versionierung – wichtig bei jeder Änderung

Aktueller Stand: **Version 14** („Rückfrage vor dem Laden einer Sicherung“, 24.12.2026).

Bei jeder Änderung an einer ausgelieferten Datei:
1. In `sw.js` den Cache-Namen hochzählen: `const C='projektzeit-v14'` → `'projektzeit-v15'`.
   Sonst bekommen installierte Apps die neue Version nicht.
2. Neue Dateien zusätzlich in `FILES` in `sw.js` eintragen.
3. Commit-Nachricht im Stil `Version 15: <was sich ändert>`.

## Daten und Speicherung

Alles liegt im `localStorage` des Browsers, auf dem jeweiligen Gerät:

- `ueberstunden-v1`: `{ set, ent }`
  - `set` (Einstellungen): `name`, `projekt`, `startSaldo` (Minuten), `laufend` (laufender Timer oder `null`), `mail`, `mailName`, `mailLang`, `sent` (gemeldete Wochen/Monate → Datum)
  - `ent` (Einträge): `{ id, datum, typ:'arbeit', von, bis, pause, notiz }`
- `projektzeit-pin`: Hash der App-PIN

Defaults: `const DEF={startSaldo:0,laufend:null,name:'Ray',projekt:'Stets'}`.
Den Schlüssel `ueberstunden-v1` nicht umbenennen. Sonst sind bestehende Daten weg. Neue Felder abwärtskompatibel ergänzen (mit Default).

## Funktionen

- Start/Stopp-Timer, Startzeit nachträglich ändern, Einträge nachtragen und bearbeiten
- Saldo (Überstunden) mit Startsaldo, Wochenübersicht mit Kalenderwoche
- PDF erstellen und melden, Wochenbericht als PDF teilen, Monat als CSV kopieren
- Überstunden per E-Mail melden, gemeldete Wochen/Monate markieren und zurücknehmen
- **Datensicherung**: „Sicherung speichern“ lädt `Projektzeit-Sicherung_<Datum>.json` herunter, „Sicherung laden“ spielt sie nach einer Rückfrage zurück (Einstellungen)
- PIN-Sperre mit „Jetzt sperren“ und „PIN ändern“. PIN vergessen = alles löschen, danach Sicherung laden

## Gestaltung

Ruhig, klar, Stempelkarten-Idee. Anthrazit `#313131`, Mecanor-Grün `#9AC33F`, Schrift Inter. Hell/Dunkel über `light-dark()`. Oben Uhr und Saldo, darunter Woche als Balken, dann Einträge nach Tagen. Texte auf Deutsch (Schweiz, kein ß).

## Sicherheit

Strenge Content-Security-Policy im `<head>` von `index.html`: nur eigene Quellen, kein externes Laden, `connect-src 'self'`. Externe Bibliotheken, Schriften oder APIs gehen nur, wenn die CSP bewusst angepasst wird. Lieber ohne auskommen.

## Arbeitsweise

- In `index.html` gezielt editieren statt die Datei neu zu schreiben, weil sie gross ist.
- Nach Änderungen lokal im Browser testen, auch in der Handy-Ansicht und im Dunkelmodus.
- Vor dem Pushen: Cache-Version in `sw.js` erhöht?
- **Nach jeder Änderung synchronisieren:** Den aktuellen Stand direkt nach iCloud Drive kopieren, Ordner `Dokumente/IT/Claude/Projektzeit Stets`
  (auf dem Mac: `~/Library/Mobile Documents/com~apple~CloudDocs/Documents/IT/Claude/Projektzeit Stets`).
  Ohne `.git`-Ordner, nur die Projektdateien, z. B.:
  `rsync -a --delete --exclude .git ./ ~/Library/Mobile\ Documents/com~apple~CloudDocs/Documents/IT/Claude/Projektzeit\ Stets/`
