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
**Ergänzt 03.12.2026 (Michael) – Punkte 21–27:** (21) keine Geheimnisse im Browser-Code: alles mit öffentlichem Präfix (`VITE_`, `NEXT_PUBLIC_`, `REACT_APP_` …) oder per `define` steht lesbar im
ausgelieferten JavaScript – Schlüssel für KI, fal, Mail, Bezahlen, Webhooks nur im Server; (22) Lieferkette: Lockfile + feste Versionen, Paketprüfung (`npm audit` o. Ä.)
als eigener Schritt, der nicht hinter anderen Tests übersprungen wird, Basis-Image aktuell halten; (23) Datenbankabfragen nur mit Parametern, nie
Nutzertext in SQL zusammensetzen (auch LIKE/ORDER BY); (24) Protokoll + Alarm: Anmeldefehler, Sperren und Admin-Aktionen protokollieren, bei
Auffälligkeiten jemanden benachrichtigen, nie Passwörter/Tokens/Schlüssel in Logs; (25) eingehende Webhooks nur mit geprüfter Signatur, CORS nie `*`
zusammen mit Anmeldung/Cookies – nur die eigene Herkunft; (26) Geheimnisse nie in der Git-Historie (`.env` gitignored, Historie prüfen, z. B. gitleaks;
Fund = Schlüssel beim Anbieter erneuern); (27) im Fehlerfall sperren statt öffnen: wirft eine Prüfung (Anmeldung, Lizenz, Limit, Signatur) einen Fehler,
gilt die Anfrage als abgelehnt.

- Kunde: Michael (Flexisticker), Deutsch, Du-Form. Wunsch 25.10.2026: Schach aus Nova (`flexisticker/nova-assistant`,
  Zweig `claude/loving-thompson-bdc8o1`, `plugins/schach.py` + Cockpit) als eigenständige HTML-App mit Sprüchen,
  lustigen Effekten, Stufen 1–10 (1 wirklich sehr leicht) und grübelndem Männchen am Tisch.
- Alles steckt in `index.html` (keine Build-Schritte). Engine = `ENGINE()`; Stufen-Tabellen `WEAK`/`STRONG`,
  Gegner-Typen `LEVELS`, Sprüche `L`, Effekte `SFX`/`burst`/`confetti`/`stamp`, Quatsch `pigeon/snail/sneeze/ufo`.
- Nach Änderungen: `node tests/perft.js` (alle OK) und im Browser bei 1280 px und 390 px prüfen.
- Grafiken/Sprüche bewusst selbst gezeichnet bzw. fest hinterlegt (fal.ai-Downloads sind in der Cloud-Sitzung gesperrt).
- Nicht getestet: echte Handys/Tablets (Touch, Sprachausgabe je Gerät), Spielstärke-Gefühl der Stufen.
