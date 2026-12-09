# Lern-Apps – öffentliche Bereitstellung

Dieses Repository dient ausschließlich der Veröffentlichung freigegebener, eigenständiger Lern-Apps über GitHub Pages. Es ist kein Entwicklungs-Repository.

## Veröffentlichungsregeln
- Entwicklungsquellcode, Spezifikationen, Testdaten, persönliche Lernanforderungen, Bildschirmaufnahmen und interne Dokumentation bleiben privat.
- Nur explizit freigegebene, technisch geprüfte Release-Artefakte und notwendige öffentliche Navigation übernehmen. Kein Spiegeln privater Repositories oder ihrer Git-Historie.
- HTML, JavaScript, Ressourcen und Git-Metadaten vor der Veröffentlichung auf personenbezogene Informationen, Zugangsdaten, unerwünschte externe Verbindungen und eingebettete Metadaten prüfen. Keine Kindernamen, Schulangaben oder individuellen Lernprofile.
- Keine Tracking-Dienste, Benutzerkonten oder Übertragung von Lernfortschritten. Fortschritt lokal im Browser; GitHub als Hosting-Anbieter kann technische Zugriffsdaten verarbeiten.
- Änderungen über Release-Branch und Pull Request; vor Merge Artefaktidentität und Umfang prüfen. Nach Veröffentlichung HTTPS-Adresse und App-Funktion prüfen. Keine Veröffentlichung ohne ausdrückliche Freigabe.
- Keine externen Build-Dienste erforderlich. GitHub Pages: Source „Deploy from a branch“, main, / (root); .nojekyll für statische Auslieferung.

## Anwendungen
- Zahlen-Galaxis v1.1: `zahlengalaxis/index.html`
- Heidelberger Schulkompass v0.5.0: `schulkompass/index.html` (allgemeine, öffentlich recherchierte Schulmerkmale; keine personenbezogenen Schulzuordnungen)
- Startseite: `index.html`

Release 1.1 (SHA-256 HTML): `8bf58f7f894cffbb6c12410b582450fc42e8eded3a1293cf616f1655c755b605`.

Space Cargo 2.0 mit freier Steuerung und austauschbarem Frachtraum. Spielstände der Version 1.0 bleiben im selben lokalen Profilformat erhalten.

Schulkompass v0.5.0: Git-Blob `35164f5fde752a23b83eff0c1b49ff5d0af92e40`. Verdichtete Entscheidungsoberfläche, bestätigte Profilanpassungen und lokale Erkundungsnotizen. Schuldaten und Bewertungsalgorithmen unverändert. Vor dem rein redaktionellen Familienrelease-Patch lokal geprüft: 45/45 S03, 44/44 S04 und 71/71 isolierte Chromium-Prüfpunkte. Textpatch per exaktem Vergleich und Rekonstruktion des Builds geprüft; keine erneuten Laufzeittests. Echte Browserpersistenz nicht verifiziert.
