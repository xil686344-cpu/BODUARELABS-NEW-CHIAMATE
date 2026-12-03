[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | **🇩🇪 Deutsch**

# ★ Chiamate

![Chiamate: Nummern rein, Rückrufe erledigt](docs/screenshot-chiamate-de.png)

![Chiamate-Demo: hinzufügen, Überfällige zuerst, anrufen, exportieren — Schritt für Schritt](docs/demo-chiamate-de.gif)

Web-App, deine **lokale Anruf-Agenda**: wen anrufen, wann und warum — zuerst Überfällige und Anstehende, Anruf per Fingertipp, live diktierte Notizen, Ergebnis festgehalten, ICS in den Kalender und CSV ins Archiv. Alle Daten bleiben auf deinem Gerät. Läuft auf **Mac, PC, iOS und Android**. ★ BoduareLabs ©.

## Funktionen

- 📞 Anrufe: Name, Nummer, Datum, Uhrzeit, Grund — Überfällige markiert, Erledigte archiviert
- 📲 Anruf per Fingertipp (`tel:`), live diktierte Notizen (Web Speech), Ergebnis festgehalten
- 📅 ICS-Export in jeden Kalender, CSV-Archiv, Volltextsuche
- 🌐 5 UI-Sprachen, keine Abhängigkeiten, installierbar, 100 % offline

## Schnellstart

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Chiamate.git
cd BoduareLabs-NEW-Chiamate
```

1. Öffne `index.html` (oder `python3 server.py`).
2. + Neu: Name, Nummer, Datum, Uhrzeit, Grund — speichern.
3. Öffne das Detail: Anrufen, Notizen diktieren, Ergebnis festhalten.

## Datenschutz

Alles bleibt auf deinem Gerät (localStorage). Die interne Dokumentation ist auf Italienisch.

## Monterey auf Mac Pro 2013 (Trashcan): TIPPS und WORKAROUNDS

Gedacht für diesen Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — 6-Kern-Xeon, 64 GB RAM, doppelte AMD FirePro D500 — mit macOS Monterey (12.x)**, dem letzten offiziellen macOS für dieses Gerät. Catalina wird weiterhin unterstützt: unten zusätzliche Hinweise für Monterey.

- **Browser**: Auf Monterey aktuelles Chrome oder Firefox (Safari 16 reicht für Basics; Mikro und Diktat laufen auf Chrome am besten). Alles läuft lokal: `index.html` öffnen oder `python3 server.py 808X`, dann http://localhost:808X.
- **Mikrofon**: Im Browser in Systemeinstellungen → Datenschutz & Sicherheit erlauben; Diktat nutzt die Browser-Stimme.
- **Installierbar und offline**: Auf iPhone/Android Teilen → Zum Home-Bildschirm; auf Mac/PC als Offline-Seite. Kein Konto, keine Cloud.
- **WORKAROUND Ports**: Falls der Port belegt ist, ändern (`python3 server.py 8085`) oder die andere App schließen — der Trashcan Pack nutzt 8081–8098.

## Lizenz

**MIT © 2026 BoduareLabs** — vollständiger Text in [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
