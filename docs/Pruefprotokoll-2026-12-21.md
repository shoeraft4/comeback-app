# Comeback Community · Prüfprotokoll 21.12.2026

**Geprüft:** lokaler `main`-Stand (Commit `25d1393`, identisch mit `origin/main`), lokal gehostet unter `http://127.0.0.1:8765` (python http.server), im Browser auf Desktop-Grösse und auf Handy-Grösse (375 × 812).
**Grundlage:** Marius' Notizen vom 21.12. und die Folien «Abschlussarbeit Comeback Community · Stand 21.12. Mittag».
**Am Code wurde nichts geändert.**

**Legende:** ✅ erfüllt · 🟡 teilweise oder nur simuliert · ❌ fehlt

---

## 1. Ergebnis auf einen Blick

- **117 automatisierte Klick-Tests** (davon 24 Edge Cases), alle direkt in der laufenden App ausgeführt: **94 bestanden, 23 nicht bestanden**.
- Von den 24 Anforderungen aus den Folien sind **15 erfüllt, 8 teilweise, 1 offen** (Crew-Zusammenfassung).
- Von den 10 übrigen Punkten («Sonst») ist nur **«mehrere Verletzungen»** erfüllt. Login, gespeicherte Konten, Premium und Profil-Kurzbeschreibung fehlen noch.
- Die nicht bestandenen Tests sind fast alle **bewusst simulierte Prototyp-Stellen** (keine Datenbank, kein Versand). Dazu kommen **6 echte kleine Fehler**, siehe Abschnitt 4.

---

## 2. Checkliste mit Status

### A · Anforderungen aus den Folien

| # | Anforderung | Folie | Status | Was in der App drin ist | Getestet mit |
|---|---|---|---|---|---|
| A1 | Karma für «Hat geholfen» | 7, 10, 22, 27 | 🟡 | «Hat geholfen» gibt der antwortenden Person +1 Karma und setzt die Frage auf «beantwortet». **Aber:** Laut Folie 10 und 25 soll auch «Danke» Karma geben, das tut es nicht. Saras eigenes Karma ist fix 2. | CR-4a/b/c, CR-5c |
| A2 | Reaktion «Kenn ich» | 8, 18, 23 | ✅ | Drei Reaktionen «Stark · Kenn ich · Danke», eine pro Beitrag, wechselbar, nochmals tippen nimmt sie zurück. | CR-5a/b |
| A3 | Reha-Buddies im Onboarding, Matching nach Verletzung, Sportart, Woche | 10, 20 | ✅ | Schritt 5 «Das ist deine Crew» zeigt 2 Vorschläge, sortiert nach gleicher Sportart und Wochen-Nähe. Anfrage → «Angefragt» → nach 3 s bestätigt (simuliert). | OB-5b–e |
| A4 | Mentor-Badge an Antworten | 10, 22, 27 | ✅ | Badge «Mentor*in · zurück im Sport», Antwort pfirsichfarben. | CR-3c |
| A5 | Matching | 11, 13 | ✅ | Räume Alle / Verletzung / Sportart (bei zwei Verletzungen 4 Räume), Schalter «In derselben Reha-Phase» (±2 Wochen), Wochen-Badge «W8 · OP» gefüllt, wenn nahe. | CR-1, CR-6 |
| A6 | Meilensteinplan, anpassbar, mit Fortschritt | 17, 21 | ✅ | Vorlage pro Verletzung, Ziel + Wunschdatum, 0–10 Zwischenziele, umbenennen, Woche ±, Drag-and-drop, löschen. Home zeigt «% bis nächstes Zwischenziel» und «% bis Comeback». Zwei Edge-Fehler, siehe Abschnitt 4. | OB-4a–h, HO-1 |
| A7 | Privates Tagebuch, Streak nur fürs Eintragen, Erinnerung 1× pro Woche | 11, 21 | 🟡 | Check-in mit Schmerz 1–5, Beschwerden, Übungen ja/teilweise/nein. «Nein» zählt für die Serie. Serie nur für Sara sichtbar. **Aber:** Es gibt keine Tagebuch-Historie (nur die aktuelle Woche), keine Wochenlogik (Nachholen ist nur Text) und die Erinnerung ist nur ein Schalter. | HO-2a–g |
| A8 | Mentor-Bewerbung nach dem Comeback | 10, 26 | 🟡 | «Comeback erreicht?» mit 3 Optionen, Bewerbung landet bei Nadine, rückgängig machbar. **Aber:** Wenn Nadine Sara freischaltet, wird Sara nicht Mentorin. Die Mentor-Ansicht gibt es nur für Luca. | PR-6a–e |
| A9 | Hinweis an Mentor*innen nach 24 h ohne Antwort | 11, 22, 26 | 🟡 | Luca sieht «Jonas wartet seit 24 h» und die offenen Fragen. Das ist fest im Beispiel, es gibt keine echte Zeitmessung. | LU-2c, LU-2e |
| A10 | Hinweis an die fragende Person bei Antwort | 11, 22 | 🟡 | Nach dem Posten einer Frage antwortet Luca (simuliert, 3,5 s) und Sara bekommt die Meldung «Luca hat auf deine Frage geantwortet» als kurze Einblendung. Keine Mail, kein Push, keine Liste unter der Glocke. | CR-3a/b, HO-5 |
| A11 | Mentor*innen posten Stories | 13, 28 | ✅ | Luca: Plus-Button und Home-Karte öffnen «Erzähl dein Comeback» mit Titel, Thema, «Comeback der Woche»-Vorschlag und Pflicht-Einwilligung. Story erscheint danach im Stories-Tab. Video ist ein Platzhalter. | LU-5a–c |
| A12 | Crew-Zusammenfassung 1× pro Woche | 11 | ❌ | Nur der Schalter «Neue Beiträge in meiner Crew · Zusammenfassung einmal pro Woche». Eine Zusammenfassung selbst gibt es nicht. | PR-3c |
| A13 | Alle Benachrichtigungen einzeln abschaltbar | 11 | 🟡 | Sara: 3 Schalter, funktionieren. Luca: 2 Schalter + «Pause als Mentor», die Schalter sind aber nicht verdrahtet. | PR-3a/b, LU-6b |
| A14 | Netiquette am Anfang (4 Regeln + Gesundheitsdaten) | 14 | ✅ | Onboarding-Schritt 3: 4 Regeln, «Wer sieht was», zwei Pflicht-Haken (Regeln + Einwilligung revDSG). «Weiter» erst mit beiden Haken. | OB-3a–f |
| A15 | Wer sieht was | 12, 14 | 🟡 | Andere sehen Name, Sport, Badges, Karma, Verletzung und Woche. Schalter blendet Woche im Profil und an Beiträgen aus. Tagebuch und Plan sind «nur für dich». **Aber:** Im Raum «Alle» steht die Verletzung trotzdem in der Meta-Zeile des Beitrags, und ein Pseudonym kann man nicht wählen. | OB-3e/f, PR-5, PR-5b, PR-9 |
| A16 | Mentor*innen: gleiches UI, offene Fragen der eigenen Verletzung zuerst, Story-Werkzeug | 19, 26 | ✅ | Gleiche Navigation, Home zeigt «X offene Fragen in Kreuzband», Meniskus-Fragen erscheinen nicht. Plus-Button = Story erstellen. | LU-2a/b/d, LU-4 |
| A17 | Community Manager: eigenes Home mit Meldungen | 19, 29, 30 | ✅ | «Heute in der Crew»: Meldungen, Fragen über 24 h, Neue begrüssen, Mentor-Bewerbungen und die 3 KPIs (Beispieldaten, nicht berechnet). | NA-1, NA-2, NA-2b |
| A18 | Meilenstein-Textbox ohne vorgegebenen Text (Folie 23) | 23 | ✅ | Nach «Geschafft» erscheint «Willst du ihn in der Crew teilen?» mit einem **leeren** Feld. Der graue Text «Was hat dir geholfen? Als Erfahrung, nicht als Rat (optional)» ist nur ein Platzhalter. Es wird nie automatisch gepostet. Automatisch ist nur die Überschrift «Erster Lauf geschafft!». | HO-3a–f, Screenshot Handy |
| A19 | Badges: Karma, Meilensteine, Buddies, Comeback | 25 | ✅ | Vier Kacheln im Profil, Comeback grau bis bestätigt. | PR-1 |
| A20 | Drei Leitplanken für neue Mentor*innen | 26 | ✅ | Freischalt-Screen und Luca-Home: «Erfahrung teilen, nicht diagnostizieren / Antworten, wenn du Zeit hast / Sorgen weitergeben». | LU-1 |
| A21 | «Erzähl dein Comeback»-Werkzeug | 28 | ✅ | Liegt nicht im Profil, sondern hinter dem Plus-Button, der Home-Karte «Die Crew hat abgestimmt» und «+ Neue Story erstellen» im Stories-Tab. | LU-5a, LU-7 |
| A22 | Melden mit 4 Gründen | 29 | ✅ | Medizinischer Ratschlag / Respektlos oder verletzend / Spam oder Werbung / Ich mache mir Sorgen um diese Person. Ohne Grund gesperrt, eigener Beitrag nicht meldbar. | CR-7a–d |
| A23 | CM: 4 Vorlagen + 3 Massnahmen | 29, 32 | 🟡 | Verbinden / Einordnen / Schützen / Auffangen, passend zum Grund vorausgewählt, Text anpassbar. Hinweis senden / Beitrag ausblenden / Keine Massnahme. **Aber:** «Beitrag ausblenden» blendet den Beitrag im Forum nicht aus. | NA-3a–c, NA-4a/b, NA-6 |
| A24 | Rückmeldung an die meldende Person | 29 | ✅ | Hat Sara gemeldet, sieht sie auf Home die Karte «Deine Meldung wurde bearbeitet». In-App, kein Push. | NA-5 |

### B · Weitere Anforderungen («Sonst»)

| # | Anforderung | Status | Was in der App drin ist | Getestet mit |
|---|---|---|---|---|
| B1 | Voll funktionsfähige Web-App, Konten bleiben gespeichert | ❌ | Alles liegt nur im Arbeitsspeicher. Neu laden setzt alles zurück (Onboarding, Serie, eigene Beiträge). Kein localStorage, keine Datenbank. | SY-3 |
| B2 | Anmeldung mit E-Mail + Passwort, Bestätigung per Mail | ❌ | Kein Login, keine Registrierung. | SY-1 |
| B3 | Rollen Verletzte, Mentor*in, Admin | 🟡 | Drei Ansichten gibt es, aber nur per Demo-Schalter im Profil, den alle benutzen können. | SY-2 |
| B4 | Mentor*in mit neuer Verletzung | ❌ | Rollen schliessen sich aus. Luca hat keinen Plan, kein Tagebuch. | Code-Durchsicht |
| B5 | Mehrere Verletzungen angeben | ✅ | Kreuzband + Meniskus gleichzeitig, ein gemeinsames Datum, letzte Verletzung nicht abwählbar, weitere als «bald». | OB-1a–d |
| B6 | Sportarten erweitern oder Freitext | 🟡 | 6 Sportarten + «Anderes», kein Freitext. | OB-2 |
| B7 | Profil-Kurzbeschreibung | ❌ | Fremde Profile (Luca, Lea …) haben eine Bio, Sara kann keine eigene schreiben. | PR-4a |
| B8 | Übungsbibliothek | 🟡 | Teaser «Bald» auf Home mit 3 Beispielübungen und Chips «Eigenes Video hinzufügen», ohne Funktion. | HO-4 |
| B9 | Premium (Comeback Plus) | ❌ | Nicht in der App. | ST-3 |
| B10 | Tagebuch herunterladen, Konto löschen (Folie 12, 14) | 🟡 | Beide Buttons zeigen nur «(Prototyp)». | PR-7, PR-8 |

---

## 3. Wie getestet wurde

1. **Setup:** Repo auf `main`, mit `origin/main` abgeglichen (gleicher Stand). `python -m http.server` im Repo, Seite im integrierten Browser geöffnet.
2. **Testmethode:** Ein kleines Test-Skript in der Seite klickt die echten Buttons (gleiche Klick-Ereignisse wie ein Finger), füllt Felder und prüft danach sichtbaren Text und den App-Zustand. Jeder Test hat eine ID (OB = Onboarding, HO = Home, CR = Crew, PR = Profil, LU = Luca/Mentor, NA = Nadine/Community Management, ST = Stories, SY = System).
3. **Ablauf:** einmal komplett als Sara durch Onboarding → Home → Crew → Profil → Comeback-Flow, dann als Luca (Freischaltung, Antworten, Story), dann als Nadine (Bewerbung freischalten, Meldung bearbeiten), zurück zu Sara (Rückmeldung), zum Schluss Neuladen.
4. **Edge Cases (Auswahl):** Zukunftsdatum, Datum über ein Jahr zurück, letzte Verletzung abwählen, 11. Zwischenziel, alle Zwischenziele löschen, Wunschdatum ganz nach vorne, leeres Ziel, HTML/Script in Namen und Beiträgen, leere Beiträge und Antworten, Check-in nur halb ausgefüllt, zweiter Check-in, Teilen ohne Text, «Nein danke», Reaktion wechseln und zurücknehmen, «Hat geholfen» zweimal, Melden ohne Grund, eigenen Beitrag melden, Sichtbarkeit aus, Neuladen.
5. **Optik:** Handy-Grösse 375 × 812 kurz geprüft (kein horizontales Scrollen, Meilenstein-Textbox wie Folie 23). Dunkelmodus nicht erneut geprüft.

### Alle Testergebnisse

**Onboarding**
- ✅ OB-0 Willkommen sichtbar
- ✅ OB-1 Schritt 1 erreicht
- ✅ OB-1a Nur Knie aktiv, Sprunggelenk/Hamstring/Schulter «bald»
- ✅ OB-1b Mehrfachauswahl Kreuzband + Meniskus
- ✅ OB-1c *(Edge)* Letzte Verletzung nicht abwählbar
- ✅ OB-1d Ein Datum für alle Verletzungen
- ✅ OB-1e *(Edge)* Zukunftsdatum wird auf heute gekappt (Woche 0)
- ❌ OB-1f *(Edge)* Datum 2020 per Tastatur wird angenommen → «Woche 363»
- ✅ OB-1g Woche aus Datum berechnet (58 Tage = W8)
- ✅ OB-1h «Seit Verletzung, ohne OP» umschaltbar
- ✅ OB-2 Sportarten: feste Liste (Fussball, Handball, Unihockey, Basketball, Volleyball, Ski, Anderes)
- ✅ OB-3a 4 Spielregeln
- ✅ OB-3b «Weiter» gesperrt ohne Haken
- ✅ OB-3c *(Edge)* Nur Regeln angehakt: weiter gesperrt
- ✅ OB-3d Beide Haken: weiter frei
- ✅ OB-3e «Sehen andere / Siehst nur du / Nie» angezeigt
- ✅ OB-3f Schalter Verletzung/Woche ändert den Text
- ✅ OB-4a Vorlage Kreuzband mit 5 Zwischenzielen
- ✅ OB-4b Vergangene Ziele vorab abgehakt
- ✅ OB-4c Maximal 10 Zwischenziele
- ✅ OB-4d *(Edge)* Alle löschen = 0 möglich
- ✅ OB-4e *(Edge)* Wunschdatum mindestens aktuelle Woche + 1
- ❌ OB-4f *(Edge)* Wunschdatum vorziehen: Zwischenziele liegen danach nach dem Ziel (W12, W20, W30 bei Ziel W9)
- ❌ OB-4g *(Edge)* Leeres Ziel wird akzeptiert
- ✅ OB-4h *(Edge)* HTML im Zwischenziel-Namen wird nicht ausgeführt
- ✅ OB-5a Crew-Screen mit Räumen
- ✅ OB-5b 2 Buddy-Vorschläge (Jonas: Kreuzband · W9 · gleiche Sportart, Lea: Kreuzband · W7)
- ✅ OB-5c *(Edge)* Sichtbarkeit aus: keine Vorschläge, Hinweis erscheint
- ✅ OB-5d Buddy anfragen → «Angefragt»
- ✅ OB-5e Buddy bestätigt (simuliert)
- ✅ OB-5f Landet auf Home

**Home**
- ✅ HO-1 Fortschritt: «67 % bis Erster Lauf», «21 % bis Comeback»
- ✅ HO-2a Check-in gesperrt ohne Schmerz und Übungen
- ✅ HO-2b *(Edge)* Nur Schmerz: weiter gesperrt
- ✅ HO-2c «Nein» bei Übungen erlaubt Speichern
- ✅ HO-2d Speichern: Serie +1
- ✅ HO-2e *(Edge)* Zweiter Check-in in derselben Woche nicht möglich
- ❌ HO-2f Tagebuch-Einträge als Verlauf gespeichert
- ❌ HO-2g «Nachholen» hat echte Wochenlogik
- ✅ HO-3a Meilenstein «Geschafft» → Teilen-Angebot
- ✅ HO-3b Textbox leer, nur Platzhalter
- ✅ HO-3c Kein Auto-Post
- ✅ HO-3d Teilen postet mit eigenem Text
- ✅ HO-3e *(Edge)* «Nein danke» postet nichts
- ✅ HO-3f *(Edge)* Teilen ohne Text möglich
- ✅ HO-4 Übungsbibliothek als «Bald»
- ❌ HO-5 Glocke zeigt eine Liste von Benachrichtigungen (zeigt nur eine feste Einblendung)

**Crew**
- ✅ CR-1 Räume (mit 2 Verletzungen: Alle / Kreuzband / Meniskus / Handball)
- ✅ CR-2a *(Edge)* Leerer Beitrag wird nicht gepostet
- ✅ CR-2b Hinweis «keine Diagnosen» am Eingabefeld
- ✅ CR-2c *(Edge)* HTML/Script im Beitrag wird nicht ausgeführt
- ✅ CR-2d Frage gepostet, Status «offen»
- ✅ CR-3a Mentor-Antwort kommt (simuliert)
- ✅ CR-3b Hinweis «Luca hat auf deine Frage geantwortet»
- ✅ CR-3c Mentor-Badge an Antwort
- ✅ CR-4a Nur die fragende Person sieht «Hat geholfen»
- ✅ CR-4b «Hat geholfen»: Luca Karma 47 → 48, Frage «beantwortet»
- ✅ CR-4c *(Edge)* Kein zweites «Hat geholfen»
- ✅ CR-5a «Kenn ich» +1, Wechsel nimmt «Stark» zurück
- ✅ CR-5b *(Edge)* Nochmals tippen nimmt Reaktion zurück
- ❌ CR-5c «Danke» gibt Karma (laut Folie 10 und 25)
- ✅ CR-6 Filter gleiche Reha-Phase ±2 Wochen
- ✅ CR-7a *(Edge)* Melden nur bei fremden Beiträgen
- ✅ CR-7b 4 Meldegründe wie Folie
- ✅ CR-7c *(Edge)* Melden ohne Grund gesperrt
- ✅ CR-7d Meldung landet bei Nadine
- ❌ CR-8 Buddy-Nachricht schreiben (nur «Bald»)

**Profil**
- ✅ PR-1 Badges Karma / Meilensteine / Buddies / Comeback
- ✅ PR-2 Plan im Profil, «nur für dich», bearbeitbar
- ✅ PR-3a 3 Benachrichtigungen einzeln abschaltbar
- ✅ PR-3b Abschalten wirkt im App-Zustand
- ❌ PR-3c Benachrichtigungen werden zugestellt (Mail, Push oder In-App-Liste)
- ❌ PR-4a Eigene Kurzbeschreibung
- ✅ PR-5 Sichtbarkeit aus: Woche weg im Profil und an eigenen Beiträgen
- ❌ PR-5b *(Edge)* Sichtbarkeit aus: Verletzung steht im Raum «Alle» trotzdem in der Meta-Zeile
- ✅ PR-6a Comeback-Ansicht mit 3 Optionen
- ✅ PR-6b Comeback bestätigen + bewerben, Badge freigeschaltet
- ✅ PR-6c Bewerbung erscheint bei Nadine
- ❌ PR-6d Nach Freischaltung wird Sara Mentorin
- ✅ PR-6e Rückgängig: zurück in die Reha
- ❌ PR-7 Tagebuch herunterladen (nur «Prototyp»)
- ❌ PR-8 Konto löschen (nur «Prototyp»)
- ✅ PR-9 Fremdes Profil zeigt Name, Sport, Verletzung, Woche, Karma
- ✅ PR-10 Mentor*in: nur folgen, keine Direktnachricht

**Luca, Mentor**
- ✅ LU-1 Freischalt-Screen mit 3 Leitplanken
- ✅ LU-2a Gleiche Navigation (4 Tabs + Plus)
- ✅ LU-2b Home: offene Fragen in Kreuzband (Jonas W9, Lea W7, ggf. Sara)
- ✅ LU-2c «Jonas wartet seit 24 h»
- ✅ LU-2d *(Edge)* Meniskus-Frage von Nina erscheint nicht bei Luca
- ❌ LU-2e 24-h-Regel mit echter Zeitmessung
- ✅ LU-3a Antwortfeld mit Regel-Hinweis
- ✅ LU-3b Antwort ist für die Demo vorausgefüllt
- ✅ LU-3c *(Edge)* Leere Antwort wird nicht gesendet
- ✅ LU-3d Karma steigt nach «Hat geholfen» (simuliert)
- ✅ LU-4 Luca sieht Räume Alle + Kreuzband
- ✅ LU-5a Story-Werkzeug mit Titel, Thema, Einwilligung (ohne Haken gesperrt)
- ✅ LU-5b Geteilte Story erscheint im Stories-Tab
- ❌ LU-5c Echter Video-Upload
- ✅ LU-6 Mentor-Hinweise und «Pause als Mentor» sichtbar
- ❌ LU-6b Mentor-Schalter ändern etwas
- ✅ LU-7 Story-Werkzeug ist über Plus-Button erreichbar (nicht im Profil)

**Nadine, Community Management**
- ✅ NA-1 Eigenes Home «Heute in der Crew»
- ✅ NA-2 3 KPIs wie Folie 30
- ❌ NA-2b KPIs aus echten Daten berechnet
- ✅ NA-3a 4 Vorlagen
- ✅ NA-3b *(Edge)* Grund «Sorge» wählt automatisch «Auffangen» mit Tel. 143
- ✅ NA-3c Stufe wechseln ersetzt die Vorlage
- ✅ NA-4a 3 Massnahmen
- ✅ NA-4b Erledigte Meldung mit Massnahme in der Liste
- ✅ NA-5 Sara sieht «Deine Meldung wurde bearbeitet»
- ❌ NA-6 «Beitrag ausblenden» blendet den Beitrag im Forum aus

**Stories und System**
- ✅ ST-1 Gefolgte Mentor*innen, Comeback der Woche, Abstimmung
- ✅ ST-2 Abstimmen nur einmal, Ergebnis in Prozent
- ❌ ST-3 Premium-Grenze bei Stories
- ❌ SY-1 Login / Registrierung
- ❌ SY-2 Rollen per Login statt Demo-Schalter
- ❌ SY-3 Daten bleiben nach Neuladen erhalten

---

## 4. Echte Fehler (unabhängig von «noch nicht gebaut»)

| # | Fehler | Wo | Schwere |
|---|---|---|---|
| F1 | «Danke»-Reaktion gibt kein Karma, obwohl Folie 10, 25 und das Profil («Karma gibt es nur für ‹Hat geholfen› und ‹Danke›») es sagen | Crew | mittel (Widerspruch App ↔ Folien) |
| F2 | «Beitrag ausblenden» bei Nadine hat keine Wirkung im Forum | Nadine | mittel (Demo-Pfad Folie 29) |
| F3 | Nach Freischaltung durch Nadine bleibt Sara normale Verletzte | Sara/Nadine | mittel (Kreislauf Folie 35) |
| F4 | Verletzung bleibt im Raum «Alle» sichtbar, obwohl ausgeblendet | Crew | klein, aber Datenschutz-Versprechen |
| F5 | Wunschdatum vorziehen lässt Zwischenziele hinter dem Ziel stehen; leeres Ziel möglich | Plan | klein |
| F6 | Datum per Tastatur älter als 1 Jahr wird angenommen (Woche 363) | Onboarding | klein |
