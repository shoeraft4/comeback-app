# Comeback Community · Offene Punkte und Umsetzungsvorschlag (21.12.2026)

Nur was noch **nicht** (oder nur teilweise) in der App ist. Grundlage: [Prüfprotokoll](Pruefprotokoll-2026-12-21.md). Abgabe ist am 2. Januar 2027, deshalb steht bei jedem Punkt eine Priorität und ein grober Aufwand.

**Entschieden (Marius, 21.12.):** Echte Konten, Login und Datenbank (Supabase) werden für die Abgabe **nicht** umgesetzt. Sie stehen im [Outlook](#7-outlook-nach-der-abgabe-nicht-umsetzen) am Schluss. Der Prototyp bleibt ein klickbarer Mockup mit Demo-Rollenwechsel.

**Priorität:** P1 = vor der Abgabe machen · P2 = wenn Zeit bleibt · P3 = bewusst als Lücke lassen und in den Folien begründen
**Aufwand:** S = unter 1 h · M = halber Tag · L = 1 bis 2 Tage

---

## 1. Meine Empfehlung in Kürze

1. **Zuerst die 6 kleinen Fehler fixen** und den Rollenwechsel über den Avatar bauen (zusammen ca. 2 h). Die Fehler widersprechen sonst direkt den Folien.
2. **Keine echte Mail und kein Push** (entschieden, Marius 21.12.). Stattdessen eine In-App-Benachrichtigungsliste unter der Glocke. In den Folien steht bereits «Ziel: native App mit Push» (Folie 17), das passt.
3. **Tagebuch-Verlauf und Wochenrückblick** bauen, damit Folie 11 und 21 in der App sichtbar sind.
4. **Premium nur als sichtbare Karte**, ohne Bezahlung.

---

## 2. Fehler im heutigen Stand

| # | Was | Wie ich es lösen würde | Prio | Aufwand |
|---|---|---|---|---|
| F1 | «Danke» gibt kein Karma, Saras Karma ist fix 2 | **Entschieden (Marius, 21.12.):** «Danke» gibt der Autor*in +1 Karma (beim Zurücknehmen −1), nur bei fremden Beiträgen. **Saras Karma muss sich mitbewegen:** Es wird aus «Hat geholfen» und «Danke» auf ihre Beiträge berechnet statt fix angezeigt (Profil-Kachel und fremde Sicht). Damit man das in der Demo sieht: Teilt Sara einen Meilenstein oder eine Erfahrung, sagt nach ein paar Sekunden z. B. Lea «Danke» (simuliert, wie heute Lucas Antwort), mit Einblendung «Lea sagt Danke, +1 Karma». | P1 | S |
| F2 | «Beitrag ausblenden» wirkt nicht | Meldung mit Beitrag verknüpfen. Ausgeblendete Beiträge im Forum für andere entfernen, für die Autor*in grau mit «Von der Moderation ausgeblendet, Hinweis in deinen Benachrichtigungen». | P1 | S |
| F3 | Freigeschaltete Sara wird nicht Mentorin | Nach «Freischalten» bei Sara ein Mentor-Merkmal setzen: Badge an Antworten, Mentor-Hinweise, Story-Werkzeug. | P1 | M |
| F4 | Verletzung im Raum «Alle» trotz Ausblenden sichtbar | Meta-Zeile wie das Wochen-Badge nur zeigen, wenn die Person Verletzung und Woche zeigt. | P1 | S |
| F5 | Zwischenziele hinter dem Wunschdatum, leeres Ziel möglich | Beim Vorziehen des Wunschdatums Zwischenziele auf höchstens Wunschwoche − 1 begrenzen. Leeres Ziel beim Verlassen des Felds auf «Erstes Spiel» zurücksetzen. | P2 | S |
| F6 | Datum älter als 1 Jahr wird angenommen | Beim Eingeben auf das Minimum begrenzen, wie es beim Zukunftsdatum schon passiert. | P2 | S |

---

## 3. Offene Funktionen aus den Folien

| # | Was fehlt | Wie ich es machen würde | Prio | Aufwand |
|---|---|---|---|---|
| A7 | Tagebuch-Verlauf als Physio-Download | **Entschieden (Marius, 21.12.):** **Kein Nachholen.** Jeder Check-in gehört zu einer Reha-Woche (gezählt ab OP bzw. Verletzung wie im Onboarding) und ist nur während dieser 7 Tage offen. Ist die Woche vorbei, bleibt sie leer. Der Satz «Verpasst? Du kannst den Check-in nachholen» fällt weg. **Serie fällt auf 0, wenn eine Reha-Woche ohne Check-in endet** (entschieden, Marius 21.12.; ersetzt «setzt nie zurück» vom 7.12.). «Nein» bei Übungen zählt weiterhin. Kein «Längste Serie»-Zusatz: Ein Check-in ist nur ein paar Taps, auch in einer schlechten Woche. Die Serie soll genau dazu bewegen, die App einmal pro Woche zu öffnen. Für die Demo startet Sara mit Serie 7 (Wochen 1 bis 7 vorbefüllt). **Verlauf = Download-Ansicht** («Mein Tagebuch», erreichbar über Home und Profil, nur für dich): oben eine Grafik der Schmerzskala 1–5 über die Wochen, darunter eine einfache Übersicht «Übungen gemacht» (pro Woche ja / teilweise / nein als farbige Punkte), darunter für jede Woche die Angaben des Check-ins (W-Nummer, Datum, Schmerz, Beschwerden, Übungen). Leere Wochen erscheinen als «kein Eintrag». Button «Herunterladen» speichert genau diese Ansicht als PDF (Druckansicht des Browsers). Gratis. Für die Demo sind Saras Wochen 1 bis 7 mit Beispieleinträgen vorbefüllt, damit die Grafik etwas zeigt. | P1 | M |
| A7, A9, A10, A24 | Benachrichtigungen kommen nirgends an | **Benachrichtigungs-Center unter der Glocke** (Liste mit ungelesen-Punkt): Check-in-Erinnerung (Sonntag 18 Uhr), «Luca hat auf deine Frage geantwortet», «Frage seit 24 h offen» (nur Mentor*innen), «Deine Meldung wurde bearbeitet», Wochenrückblick. Jeder Eintrag respektiert den Schalter im Profil. Details zu Mail/Push in Abschnitt 5.1. | P1 | M |
| A9 | 24-h-Hinweis ohne echte Zeit | Fragen bekommen einen Zeitstempel. Mentor*innen sehen Fragen ohne Antwort älter als 24 h (bzw. 12 h, wenn Nadine umstellt) oben mit «wartet seit …». | P2 | S |
| A12 | Crew-Zusammenfassung 1× pro Woche | **Entschieden (Marius, 21.12.).** Eine Karte **«Dein Wochenrückblick»** auf Home und als Eintrag in der Glocke: Comeback der Woche, X neue Fragen in deiner Verletzung, Y davon beantwortet, neue Meilensteine. Folie 32 erwähnt genau so einen Rückblick. Ich würde ihn bauen, nicht weglassen: wenig Aufwand, schliesst eine Lücke im Benachrichtigungstakt von Folie 11. | P2 | S |
| A13 | Mentor-Schalter wirkungslos | Die zwei Schalter und «Pause als Mentor» an den Zustand binden. Pause = keine 24-h-Hinweise, Status «gerade in Pause» im Profil. | P2 | S |
| A15 | Pseudonym wählbar | Im Onboarding ein Feld «Wie sollen dich andere sehen?» (Vorname oder Pseudonym), vorausgefüllt mit «Sara K.». | P2 | S |
| A11, B8 | Video-Upload | Für den Prototyp nicht bauen. Videos bleiben Platzhalter. Begründung: Speicher, Gesundheitsdaten in Videos, Moderationsaufwand. | P3 | – |
| CR-8 | Buddy-Nachrichten | Als «Bald» lassen. Ein Chat ist viel Aufwand und wird in der Präsentation nicht gebraucht. | P3 | – |

---

## 4. Offene Punkte aus «Sonst»

| # | Was fehlt | Wie ich es machen würde | Prio | Aufwand |
|---|---|---|---|---|
| B3a | Rollenwechsel für die Demo schwer zu finden (Karte ganz unten im Profil) | **Entschieden (Marius, 21.12.):** Tipp auf den eigenen Avatar oben links öffnet ein kleines Menü «Ansicht wechseln» mit Sara, Luca, Nadine. Funktioniert auf jedem Tab, kein neuer sichtbarer Knopf, Screenshots bleiben gültig. Die Karte «Prototyp: Ansicht wechseln» unten im Profil bleibt als Rückfall. In den Slides klar erwähnen. | P1 | S |
| B3b | Demo sauber neu starten | **Entschieden (Marius, 21.12.):** Button **«Demo zurücksetzen»** in der Karte «Prototyp: Ansicht wechseln» im Profil (bei Sara, Luca und Nadine). Setzt wirklich alles auf den Anfang zurück: Beiträge, Meldungen, Karma, Buddies, Stories, Plan, Tagebuch, Rolle, und startet beim Willkommens-Screen. Mit kurzer Rückfrage «Alles zurücksetzen?». Ersetzt «Onboarding neu starten», das heute nur Teile zurücksetzt. Heute reicht noch Neuladen; Pflicht wird der Button, sobald B1-light gebaut ist. | P1 | S |
| B3c | Angaben aus dem Onboarding lassen sich nachher nicht ändern | Heute geht das nur über «Onboarding neu starten», das auch Plan und Tagebuch zurücksetzt. **Vorschlag:** neue Karte **«Meine Angaben»** im Profil (bei Sara oben, direkt unter dem Kopf) mit Name/Pseudonym, Verletzung(en), «Seit OP / ohne OP», Datum und Sportart, mit denselben Auswahlknöpfen wie im Onboarding. Woche, Räume, Badges und Buddy-Vorschläge passen sich sofort an. Wird die Verletzung geändert, fragt die App: «Plan-Vorlage für Meniskus übernehmen oder deinen Plan behalten?» (Standard: behalten). Danach braucht es «Onboarding neu starten» nicht mehr, es wird durch B3b ersetzt. | P1 | M |
| B1-light | Neuladen löscht alles | **Vorschlag, noch zu besprechen:** Stand im Browser speichern (localStorage), ohne Server und ohne Konten. Wer den Link öffnet, behält seinen Stand. Weil Neuladen dann nicht mehr zurücksetzt, braucht es einen Button **«Demo zurücksetzen»** in der Karte «Prototyp: Ansicht wechseln», der wirklich alles löscht (heute setzt «Onboarding neu starten» nur Saras Onboarding, Plan, Tagebuch und Buddies zurück, nicht Beiträge, Meldungen, Karma und Stories). | P2 | S |
| B6 | Sportarten | Liste auf ca. 14 erweitern (zusätzlich Tennis, Eishockey, Laufen, Leichtathletik, Turnen, Rugby, Tanz) + «Anderes» öffnet ein Freitextfeld. Der Sport-Raum gilt dann nur für Listensportarten; bei Freitext gibt es keinen eigenen Raum, sonst entstehen leere Räume. | P2 | S |
| B7 | Profil-Kurzbeschreibung | Optionales Feld «Über mich» (max. 160 Zeichen) im Profil, öffentlich, mit Hinweis «Keine Diagnosen oder Arztnamen». Dort kann man Level, Position oder frühere Verletzungen nennen. Das ersetzt auch das gestrichene «Ziel-Level» ohne Pflichtfeld. | P2 | S |
| B8 | Übungsbibliothek / eigene Videos | **Keine eigenen MP4-Uploads.** Teaser bleibt, aber umbenannt zu «Übungsbibliothek mit Partner-Physios · Comeback Plus». Die Chips «Eigenes Video hinzufügen» und «Eigener Plan (Beispiel)» entfernen, sie versprechen etwas, das es nicht gibt. Passt zu deiner Idee, auf Standardübungen zu verzichten. | P2 | S |
| B9 | Premium «Comeback Plus» | Im Profil eine Karte «Comeback Plus» mit den Plus-Inhalten und «Ein Monat gratis pro eingeladenem Buddy». Die Übungsbibliothek auf Home bekommt das Plus-Label. Keine echte Bezahlung. Physio-Report und «Stories in voller Länge» siehe 5.6. | P2 | S |
| B10 | Tagebuch herunterladen, Konto löschen | **Download:** siehe A7 (Verlauf = Download-Ansicht). **Konto löschen:** Bestätigungsdialog «Wirklich löschen? Das kann nicht rückgängig gemacht werden», danach zurück zum Willkommens-Screen (im Mockup = alles zurücksetzen). | P2 | S |

---

## 5. Antworten auf deine offenen Fragen

### 5.1 Mail oder Push für Erinnerung, 24-h-Hinweis und Antwort-Hinweis?
**Entschieden (Marius, 21.12.): Mail und Push lassen wir beim Mockup weg.** Meine Empfehlung bleibt, die Inhalte stattdessen im In-App-Benachrichtigungs-Center unter der Glocke zu zeigen (A7/A9/A10/A24).
- **Push** im Web geht auf dem iPhone nur, wenn die Seite zum Home-Bildschirm hinzugefügt ist, und nur nach einem Tipp auf einen «Erlauben»-Knopf ([Apple](https://developer.apple.com/documentation/usernotifications/sending-web-push-notifications-in-web-apps-and-browsers), [WebKit](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/)). Dazu kommen Service Worker und ein Server, der sendet. Für eine Demo vor Publikum ist das unzuverlässig.
- **Mail** bräuchte Konten und einen Mail-Dienst, beides kommt erst im Outlook. Ausserdem widerspricht eine Mail-Flut dem zurückhaltenden Takt von Folie 11.
- In den Folien steht schon «Ziel: native App mit Push für Check-in und Antworten» (Folie 17). Ein In-App-Center zeigt genau dieselben Inhalte, und ihr könnt sagen: «In der nativen App kommt das als Push.»

### 5.2 Crew-Zusammenfassung 1× pro Woche: weglassen?
**Entschieden (Marius, 21.12.): als kleine Karte bauen (A12).** Nicht weglassen, aber klein halten: eine Karte «Dein Wochenrückblick» (siehe A12). So stimmen Folie 11, Folie 32 und der Schalter im Profil mit der App überein. Wenn die Zeit knapp wird, ist es der erste Punkt, den man streichen kann; dann den Schalter im Profil auch entfernen.

### 5.3 Was heisst «Sorgen weitergeben»?
**Entschieden (Marius, 21.12.): passt so, die Community Manager*innen übernehmen.** Das ist die dritte Leitplanke für Mentor*innen (Folie 26, Notizen): Wenn Luca merkt, dass es jemandem psychisch schlecht geht (z. B. «nichts ergibt mehr Sinn»), soll er das **nicht allein auffangen**, sondern an die Moderation melden. In der App heisst das: «Melden» → Grund «Ich mache mir Sorgen um diese Person». Nadine übernimmt dann mit der Stufe «Auffangen» (persönlich nachfragen, Hinweis auf die Dargebotene Hand, Tel. 143). Es schützt die betroffene Person und auch die Mentor*innen, die Peers und keine Fachpersonen sind. Das ist in der App schon so verdrahtet (Grund «Sorge» wählt automatisch «Auffangen»).

### 5.4 Slide 23: Textbox nach geschafftem Meilenstein
Kein vorgegebener Text, das passt schon so. Das Feld ist leer, der graue Text «Was hat dir geholfen? Als Erfahrung, nicht als Rat (optional)» ist nur ein Platzhalter und verschwindet beim Tippen. Gepostet wird nur, wenn Sara «Teilen» drückt; der Text ist optional. Automatisch ist nur die Überschrift des Beitrags («Erster Lauf geschafft!»). Falls die Folie den Eindruck eines vorgegebenen Texts erweckt, würde ich im Screenshot ein Beispiel zeigen, in dem Sara etwas eingetippt hat.

### 5.5 Mehrere Verletzungen, nur 1 Datum?
Einverstanden: ein Datum (OP oder Verletzung) reicht. Kreuzband und Meniskus passieren meist im selben Moment. Für den seltenen Fall mit unterschiedlichen Daten zählt die zuletzt operierte Verletzung. So ist es heute schon gebaut.

### 5.6 Premium
**Entschieden (Marius, 21.12.): Physio-Report (= Tagebuch-Download, A7) gratis, «Stories in voller Länge» nicht als Plus.**
- **Physio-Report: gratis.** Das sind eure eigenen Daten, und nach revDSG hat man ohnehin Anspruch auf Herausgabe. Ein Report hinter einer Bezahlschranke würde auch zu Folie 12 («Privacy by Design») schlecht passen.
- **Stories in voller Länge:** einverstanden, schwacher Anreiz. Würde ich streichen; es schwächt auch den Social-Proof-Gedanken, wenn Mentor-Stories teilweise gesperrt sind.
- **Übungsbibliothek mit Partner-Physios:** als Kern von Comeback Plus behalten, passt zur B2B-Partnerschaft.
- Achtung: Folie 39 nennt noch alle drei Plus-Inhalte. Wenn ihr umstellt, die Folie anpassen.

### 5.7 «Erzähl dein Comeback» im Profil oder bei Stories?
In der App liegt es schon dort, wo du es haben willst: hinter dem Plus-Button (für Luca), auf der Home-Karte «Die Crew hat abgestimmt» und als «+ Neue Story erstellen» oben im Stories-Tab. Im Profil gibt es das Werkzeug nicht. Ich würde es so lassen und nur die Folie 28 prüfen, falls dort «Profil» steht.

Die Fragen zu Anmeldemaske, Admin-Interface, Sicherheit und Mentor*innen mit neuer Verletzung stehen jetzt im Outlook (Abschnitt 7).

---

## 6. Vorschlag für die Reihenfolge

1. F1 bis F6 fixen, Avatar-Rollenwechsel (B3a) und «Demo zurücksetzen» (B3b) und «Meine Angaben» im Profil (B3c) bauen (ca. halber Tag)
2. Tagebuch-Verlauf als Physio-Download, ohne Nachholen (ca. halber Tag)
3. Benachrichtigungs-Center + Wochenrückblick (ca. halber Tag)
4. Kleinkram: Sportarten, Bio, Pseudonym, Mentor-Schalter, Plus-Karte, Übungsbibliothek-Teaser, Konto-löschen-Dialog (ca. halber Tag)
5. Optional: Stand im Browser speichern (B1-light, unter 1 h)

Zusammen etwa 1,5 bis 2 Tage. Alles bleibt in der einen `index.html`, kein Server.

---

## 7. Outlook: nach der Abgabe, nicht umsetzen

Diese Punkte gehören zur «Beta» aus Folie 17 («Echte Logins und Profile über eine Datenbank, ein Testkonto pro Rolle») und zum Ziel «native App mit Push». Für die Präsentation reicht es, sie als nächsten Schritt zu nennen.

### 7.1 Echte Konten und Datenbank
- **Technik:** Supabase (Datenbank + Login + Mail-Bestätigung), direkt aus der bestehenden `index.html` nutzbar, Vercel bleibt.
- **Tabellen:** `profiles` (Name/Pseudonym, Sport, Rolle, sichtbar ja/nein, Bio), `injuries`, `plans` + `milestones`, `diary_entries`, `posts`, `replies`, `reactions`, `buddies`, `follows`, `reports`, `mentor_applications`, `stories`, `notifications`.
- **Anmeldung:** E-Mail + Passwort mit Bestätigungsmail, Login-Screen vor dem Onboarding. Der eingebaute Mail-Versand von Supabase geht nur an Mitglieder des eigenen Supabase-Teams, für echte Nutzer*innen braucht es einen eigenen Mail-Dienst ([Supabase Production Checklist](https://supabase.com/docs/going-into-prod)).
- **Demo:** drei Testkonten (Sara, Luca, Nadine). Der Demo-Rollenwechsel bleibt nur für diese Testkonten.
- **Aufwand:** ca. 1 bis 2 Tage.

### 7.2 Rollen per Login, eine Anmeldemaske
Eine Maske für alle (E-Mail + Passwort). Die Rolle (Mitglied, Mentor*in, Community Management) steht in der Datenbank und wird nur vom Team gesetzt, nie vom Browser. Mentor*in wird man nicht bei der Anmeldung, sondern über die Bewerbung nach dem Comeback. Für das Community Management reicht dieselbe App mit eigenem Home, wie heute bei Nadine. Ein separates Admin-Tool lohnt sich erst später.

### 7.3 Mentor*in, die sich wieder verletzt
Rollen sollten sich **ergänzen statt ausschliessen**: Ein Konto hat «aktive Verletzungen» und «Mentor*in für». Die App prüft das automatisch:
- aktive Verletzung vorhanden → oben auf Home der eigene Fortschritt und das Tagebuch wie bei Sara,
- Mentor*in → darunter «Deine Crew braucht dich» mit offenen Fragen.

Der Home-Screen wird also etwas länger, aber nur für diese seltene Doppelrolle. Beim Erfassen einer neuen Verletzung fragt die App: «Willst du als Mentor*in pausieren?» (Pause gibt es schon als Button).

### 7.4 Sicherheit
Mail-Bestätigung an, Passwort mindestens 8 Zeichen, Zugriff in der Datenbank pro Zeile geregelt (Tagebuch und Plan liest nur die Besitzerin, Rollen setzt nur das Team), keine geheimen Schlüssel im Code (nur der öffentliche Supabase-Schlüssel), HTTPS über Vercel, Einwilligung mit Datum speichern, Konto wirklich löschen, Haken «Ich bin mindestens 16» (Folie 14). Zwei-Faktor-Login braucht es nicht.

### 7.5 Echte Benachrichtigungen
Push in der nativen App (Folie 17) für Check-in-Erinnerung, Antworten und 24-h-Hinweise an Mentor*innen. Mail höchstens für den Wochenrückblick und nur mit Opt-in. Das In-App-Center aus Abschnitt 3 bleibt dabei die Grundlage.

### 7.6 Weitere Punkte für später
Echter Video-Upload für Stories, Buddy-Nachrichten (Chat), KPIs im Dashboard aus echten Daten statt Beispieldaten, echte Bezahlung für Comeback Plus.
