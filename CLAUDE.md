# Grübelschach – Projektgedächtnis

**Regel (Kundenvorgabe 30.11.2026, gilt für alle Projekte): Sicherheits-Checkliste bei jeder Änderung mitdenken** – neue Routen/Funktionen
vor dem Ausliefern gegen diese 20 Punkte prüfen: Auth nicht nur in Middleware/Frontend (Pfad-Tricks), keine internen Dateien ausliefern
(.git, .env, data, .map), Datei-/Upload-Ordner nur mit Auth, Preise/Rollen/IDs nie vom Client übernehmen, Login/Codes mit Fehlversuch-Sperre,
keine offenen DB-/Admin-Ports, Fremdskripte mit fester Version + CSP/kein innerHTML mit Fremddaten, kostenpflichtige Aufrufe (KI, fal, Mail, SMS)
nur mit Auth + Limit, Fremdtext in KI-Prompts als Daten behandeln (KI-Ausgabe nie ungeprüft in Shell/Pfade/HTML), starke Zufalls-Tokens
(crypto) + HttpOnly/SameSite-Cookies + zeitkonstanter Vergleich, Race Conditions (gleichzeitige Anfragen), keine unbestätigten E-Mails
verknüpfen, keine verwaisten DNS-Ziele, SSRF (Nutzer-URLs nicht auf LAN/localhost), Path Traversal/ZIP-Slip, Links nie aus Host-Header,
keine Stacktraces/Interna an den Client, Clickjacking-Schutz (frame-ancestors), keine offenen Redirects, gleiche Fehlermeldung egal ob
Benutzer existiert. Dazu: keine Shell mit Nutzertext, CSRF-Schutz, keine Secrets im Repo.

- Kunde: Michael (Flexisticker), Deutsch, Du-Form. Wunsch 25.10.2026: Schach aus Nova (`flexisticker/nova-assistant`,
  Zweig `claude/loving-thompson-bdc8o1`, `plugins/schach.py` + Cockpit) als eigenständige HTML-App mit Sprüchen,
  lustigen Effekten, Stufen 1–10 (1 wirklich sehr leicht) und grübelndem Männchen am Tisch.
- Alles steckt in `index.html` (keine Build-Schritte). Engine = `ENGINE()`; Stufen-Tabellen `WEAK`/`STRONG`,
  Gegner-Typen `LEVELS`, Sprüche `L`, Effekte `SFX`/`burst`/`confetti`/`stamp`, Quatsch `pigeon/snail/sneeze/ufo`.
- Nach Änderungen: `node tests/perft.js` (alle OK) und im Browser bei 1280 px und 390 px prüfen.
- Grafiken/Sprüche bewusst selbst gezeichnet bzw. fest hinterlegt (fal.ai-Downloads sind in der Cloud-Sitzung gesperrt).
- Nicht getestet: echte Handys/Tablets (Touch, Sprachausgabe je Gerät), Spielstärke-Gefühl der Stufen.
