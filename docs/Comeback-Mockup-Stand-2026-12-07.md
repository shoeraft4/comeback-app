# Comeback Community · Mockup-Stand 07.12.2026 (EOD)

> **Für Claude und das Team:** Dieses Dokument beschreibt den **klickbaren Mockup, wie er am 7. Dezember 2026 abends live ist**, und die Gedanken und Entscheidungen von **Marius** dazu. Es ist als Kontext gedacht, den alle Teammitglieder in ihr Claude ziehen können, damit wir vom Gleichen sprechen.
>
> - Live: https://comeback-app-gilt.vercel.app
> - Code: `shoeraft4/comeback-app`, eine einzige `index.html` (HTML, CSS, JS ohne Build). Vercel deployt automatisch von `main`.
> - Ausführliches PRD: `ProductRequirementDocument.md` (Stand 7.12. morgens). **Wo PRD und dieses Dokument sich widersprechen, gilt für den Mockup dieses Dokument.** Die Änderungen sind unten in Abschnitt 6 aufgelistet.
> - Kurs: Community Management HS26, HSG · Team: Jan-David, Léon, Marc, Marius, Paul · Präsentation am 11.12.2026 (15 Min., Mockup ist Teil davon).

---

## 1. Die Idee in drei Sätzen

Comeback ist eine App-Community für Sportler*innen mit einer Langzeitverletzung (zum Start Kreuzband und Meniskus). Man findet Leute mit derselben Verletzung und in einer ähnlichen Reha-Woche, Mentor*innen, die ihr Comeback geschafft haben, beantworten Fragen, und ein privates Tagebuch plus eigene Meilensteine halten einen bei den Übungen dran. Claim: **«Comeback ist ein Teamsport.»**

**Kernnutzen, zweigeteilt:**
1. **Körperlich:** Übungen richtig machen, einordnen können, was «normal» ist (z. B. Schwellung in Woche 7).
2. **Psychologisch:** Zugehörigkeit zu einem Team in derselben Lage und Selbstbindung, um dranzubleiben.

**Erfolg** misst sich an der Community (Fragen werden beantwortet, Rückkehrer*innen werden Mentor*innen), nicht an Bildschirmzeit.

---

## 2. Grundsätze von Marius (Brain Dump, verdichtet)

- **Habit-forming ja, süchtig machend nein.** Hook-Modell bleibt (wöchentlicher Trigger, schnelles Tagebuch, Antworten als variable Belohnung, Meilensteine als Investment). Keine Ranglisten, keine Downvotes, kein endloser Feed, nie automatisch posten.
- **Die Streak bleibt, aber sie belohnt Ehrlichkeit, nicht Leistung.** Sie zählt Wochen mit Check-in. Auch «Übungen gemacht: nein» zählt. Ein verpasster Check-in lässt sich bis zum nächsten nachholen. Die Zahl sieht nur man selbst. Satz für die Präsentation: *«Die Streak belohnt Ehrlichkeit, nicht Leistung: Auch ‹diese Woche nichts gemacht› zählt, und ein verpasster Check-in lässt sich nachholen.»* Begründung: Wer wöchentlich dranbleibt, kommt eher zurück aufs Feld, also verbessert es das Leben der Nutzer*innen (Nir Eyals «Facilitator»).
- **Das Tagebuch ist privat.** Check-ins werden **nicht** in der Crew geteilt. Wer etwas aus der Woche teilen will, schreibt einen Beitrag vom Typ «Erfahrung».
- **Die Reha-Woche ist eine Linse, nicht der Kern.** Fortschritt ist pro Person sehr unterschiedlich. Die Woche erscheint als Badge (z. B. «W7 · OP») und als Filter «In derselben Reha-Phase» (±2 Wochen). Die Story aus dem Pitch («Sara in Woche 8 findet Leute in Woche 8») bleibt damit sichtbar.
- **Eigene Ziele statt fixer Timeline (IKEA-Effekt).** Vorlage pro Verletzung, aber alles anpassbar: Ziel, Wunschdatum, 0 bis 10 Zwischenziele.
- **Mentor*innen sind das Ende des Kreislaufs.** Man kann ihnen nur folgen (Regel, kein Nudge). Mentor*in wird man per Bewerbung, das Team bestätigt.
- **Datenschutz ist sichtbar.** Einwilligung für Gesundheitsdaten im Onboarding, «Verletzung und Reha-Woche zeigen» abschaltbar, Tagebuch herunterladen, Konto löschen.
- **Demo-Tauglichkeit vor Feature-Fülle.** Was nicht klickbar sein muss, ist angedeutet und zeigt beim Antippen «… (Prototyp)».

---

## 3. Begriffe (so heissen die Dinge in der App)

| Begriff | Bedeutung |
|---|---|
| **Crew** | Die Community. Tab mit Forum und Buddies. |
| **Räume** | Filter oben in der Crew: **Alle** (Standard), **meine Verletzung** (z. B. Kreuzband), **meine Sportart** (z. B. Handball). Gilt für Buddies und Forum. |
| **Reha-Buddies** | Gegenseitige Verbindung (anfragen, die andere Person bestätigt). Im Mockup bestätigt die Person automatisch nach ca. 3 Sekunden. Nachrichten nur zwischen Buddies (im Mockup nicht klickbar). |
| **Folgen** | Einseitig, nur für Mentor*innen. Gefolgte Mentor*innen erscheinen oben im Stories-Tab. |
| **Mentor*in** | Hat das Comeback geschafft, hat sich beworben, vom Team bestätigt. Badge «Mentor*in». |
| **Moderator*innen** | Mentor*innen mit Moderationsauftrag und Community Manager*innen. Sie schauen sich Meldungen an. |
| **Comeback-Tagebuch** | Wöchentlich, privat: Schmerz (1–5), Beschwerden (Freitext), «Übungen gemacht?» (ja / teilweise / nein). |
| **Streak (Flamme)** | Anzahl Wochen mit Check-in, nur für einen selbst sichtbar, setzt nie zurück. |
| **Comeback-Plan** | Grosses Ziel (z. B. «Erstes Spiel»), Wunschdatum (Woche + Datum), Zwischenziele. Nur für einen selbst sichtbar. |
| **Zwischenziele** | Meilensteine im Plan, 0 bis 10, mit Woche, abhakbar. Vorlage pro Verletzung. |
| **Karma** | Nur aus «Hat geholfen» und «Danke». Keine Rangliste. |
| **Comeback-Badge** | Für alle, die ihr Comeback bestätigen, unabhängig von der Mentor*innen-Rolle. |
| **In derselben Reha-Phase** | Filter im Forum: Beiträge von Leuten in der eigenen Woche ±2. |

---

## 4. Screens und Logik

Navigation unten: **Home · Crew · (+) · Stories · Profil**. Der Plus-Button öffnet das Eingabefeld in der Crew. Persona im Mockup: **Sara K.**, Handball, Kreuzband-OP, Woche 8.

### 4.1 Onboarding (Willkommen + 5 Schritte)

0. **Willkommen:** «Comeback ist ein Teamsport.» Social Proof (128 Verletzte unterwegs, 20 Mentor*innen), Button «Mein Comeback starten», Hinweis «Beta · Einladung über Verein, Physio oder Mentor*in».
1. **Was ist passiert? + Wo stehst du?** Verletzung wählen (Kreuzband, Meniskus aktiv; Sprunggelenk, Hamstring, Schulter ausgegraut «bald»). «Seit OP» (vorausgewählt) oder «Seit Verletzung, ohne OP». **Datum der OP bzw. Verletzung eingeben**, die App berechnet «Du bist in Woche X (Tag Y)».
2. **Was ist dein Sport?** Fussball, Handball, Unihockey, Basketball, Volleyball, Ski, Anderes. (Ziel-Level wurde gestrichen.)
3. **Spielregeln und deine Daten:** Die vier Regeln:
   1. Erfahrungen teilen, keine Diagnosen
   2. Respekt, gerade bei Rückschlägen
   3. Was hier geteilt wird, bleibt hier
   4. Melden statt streiten: Moderator*innen schauen sich Meldungen an

   Darunter: wer was sieht (andere Mitglieder / nur du / nie), Schalter «Verletzung und Reha-Woche zeigen» (an), zwei Checkboxen: Spielregeln und Einwilligung Gesundheitsdaten (revDSG). «Weiter» erst, wenn beide angehakt sind.
4. **Dein Ziel, dein Plan:** Vorlage für die Verletzung ist eingetragen.
   - «1 · Was ist dein grosses Ziel?» (Text) und «Bis wann?» (Wunschdatum mit − / +)
   - «2 · Deine Zwischenziele»: abhaken, was schon geschafft ist; Namen antippen und ändern; Woche mit − / +; per **Drag-and-drop (⠿)** umsortieren (die Wochen bleiben an ihrem Platz, nur die Inhalte wandern); mit × löschen; «+ Zwischenziel (n/10)», maximal 10.
5. **Das ist deine Crew:** Räume (Verletzung · Sport · Alle), Buddy-Vorschläge mit «Anfragen».

Vorlagen: **Kreuzband** (Wunsch Woche 38): Volle Streckung W3, Ohne Krücken gehen W6, Erster Lauf W12, Sprünge und Richtungswechsel W20, Erstes Teamtraining W30. **Meniskus** (Woche 20): Volle Belastung W4, Volle Beugung W8, Erster Lauf W10, Sprünge und Richtungswechsel W14, Erstes Teamtraining W17.

### 4.2 Home

- Oben: «Hey Sara · Woche 8 seit OP · Kreuzband», Flamme (Streak, nur für dich), Glocke.
- **Dein Comeback:** grosse Wochenzahl, Tag, Balken «x % bis *nächstes Zwischenziel*» und «x % bis Comeback» mit Datum.
- **Comeback-Tagebuch · Woche 8 (nur für dich):** Schmerz 1–5, Beschwerden, «Übungen gemacht?» mit Hinweis «Auch ‹Nein› zählt für deine Serie: Sie belohnt Ehrlichkeit, nicht Leistung.», «Im Tagebuch speichern», «Verpasst? Du kannst den Check-in bis zum nächsten nachholen.» Danach: Button «Etwas aus deiner Woche als Erfahrung teilen» (öffnet das Eingabefeld in der Crew).
- **Nächster Meilenstein** mit «Geschafft». Beim Abhaken: Angebot «Teilen / Nein danke» (nie automatisch).
- Crew-Teaser (14 online, letzte Frage), **Comeback der Woche** (Story), **Übungsbibliothek** (angedeutet).

### 4.3 Crew (von oben nach unten)

1. Kopf: «Deine Crew», Raumname, Mitglieder, online, Anzahl Mentor*innen.
2. **Frag deine Crew:** Beitragsart Frage / Erfahrung / Meilenstein, Eingabefeld (3 Zeilen), darunter klein und grau: «Erfahrungen teilen, keine Diagnosen. Bei akuten Beschwerden nicht warten: Ärztin oder Physio kontaktieren.»
3. **Räume:** Alle · Kreuzband · Handball («Alle» ganz links und vorausgewählt).
4. **Deine Reha-Buddies** (einklappbar, beim Öffnen der Crew immer ausgeklappt): eigene Buddies und Anfragen, darunter 2 Vorschläge (nach Verletzung, Sportart, Woche) mit «Anfragen». Gilt für den gewählten Raum.
5. **Crew-Forum:** Filterkarte mit Schalter **«In derselben Reha-Phase»** (Woche ±2) und darunter Segmenten **Alle · Fragen · Erfahrungen · Meilensteine**. Danach die Beiträge.

Beiträge: Name, ggf. Badge «Mentor*in», Wochen-Badge «W7 · OP» (gefüllt, wenn in deiner Phase), Typ (Frage offen/beantwortet, Erfahrung, Meilenstein), Zeit, im Raum «Alle» auch die Verletzung. Antworten mit Mentor*innen-Badge und «Fragt»-Markierung. Nur die fragende Person kann «Hat geholfen» markieren. Reaktionen: **Stark · Kenn ich · Danke**. «Melden» → «Danke. Moderator*innen schauen sich den Beitrag an.»

Beispielinhalte: Lea (W7, Knie schwillt an, von Luca beantwortet), Jonas (W9, Sprünge, offen), Luca (Willkommen in der Kreuzband-Crew), Nina (W5, Meniskus-Schiene, von Mia beantwortet), ein Meilenstein von Jonas.

### 4.4 Stories

1. **Mentor*innen, denen du folgst:** Avatare mit Story-Ring und ihre neuesten Videos (horizontal). Ohne Gefolgte: Hinweis, wie man folgt.
2. **Alle Stories:** «Comeback der Woche» (Anna: «In Woche 9 wollte ich aufhören»), Abstimmung «Worüber soll Luca in seiner nächsten Story sprechen?», Filter **Alle · Mindset · Reha/Training · Gespeichert**, Raster mit Videos.
   - Mindset: Was mir durchs Reha-Loch geholfen hat · Wir waren bei Lucas erstem Spiel · Zurück im Team: was ich anders mache
   - Reha/Training: Übungen im Alltag: meine Routine · Mein Warm-up seit dem Comeback · Erster Lauf: worauf ich geachtet habe

Abspielen zeigt nur «… wird abgespielt (Prototyp)».

### 4.5 Profil

1. Kopf: Sara K., Sport, Verletzung, Woche (letztere nur, wenn sichtbar geschaltet).
2. **Mein Comeback-Plan** (nur für dich): gleicher Editor wie im Onboarding (Ziel, Wunschdatum, Zwischenziele bearbeiten, Drag-and-drop, löschen, hinzufügen). Ganz unten **«Comeback erreicht?»**.
3. **Badges und Karma** (sehen alle): vier Kacheln **Karma · Meilensteine · Buddies · Comeback** (Comeback grau bis erreicht).
4. **Deine Verbindungen:** Reha-Buddies (gegenseitig), Du folgst (einseitig), Buddy-Vorschläge.
5. **Benachrichtigungen:** wöchentlicher Check-in (So 18 Uhr), Antworten auf meine Fragen (sofort), neue Beiträge in der Crew (wöchentliche Zusammenfassung). Höchstens eine Erinnerung pro Woche. Die Mentor*innen-Einstellung (offene Fragen nach 24 h) ist für Sara ausgeblendet.
6. **Privatsphäre:** Schalter «Verletzung und Reha-Woche zeigen», **Tagebuch herunterladen** → «Tagebuch wird heruntergeladen (Prototyp)», **Konto löschen** (löscht alle Daten inkl. Tagebuch) → «Konto wird gelöscht (Prototyp)».
7. «Onboarding neu starten» (für die Demo).

### 4.6 Comeback erreicht (Flow)

Aus dem Plan «Comeback erreicht?» → Ansicht mit Ziel und Datum, drei Optionen:
- **Comeback bestätigen und als Mentor*in bewerben** (das Team prüft)
- **Comeback bestätigen und dabei bleiben** (keine wöchentlichen Check-ins mehr)
- **Ich brauche noch Zeit** → zurück zum Plan im Profil, dort verschiebt man das Wunschdatum selbst («Kein Problem. Verschiebe dein Wunschdatum in deinem Plan.»)

Nach der Bestätigung steht im Plan «★ Comeback erreicht.» mit zwei Buttons:
- **«Als Mentor*in bewerben»** bzw. **«Bewerbung zurückziehen»**
- **«Doch noch nicht so weit? Zurück in die Reha»** macht alles rückgängig (Badge, Bewerbung, Check-ins wieder an, Zwischenziele wie vorher).

### 4.7 Fremdes Profil

Mitglied: «Als Reha-Buddy anfragen» → «Angefragt» → bestätigt. «Nachricht schreiben» erscheint nur bei Buddies (nicht klickbar). Mentor*in: «Folgen».

---

## 5. Demo-Pfad (rund 2 Minuten, Sara in Woche 8)

1. Onboarding: Verletzung + OP-Datum, Sport, Regeln + Einwilligung, Plan anpassen (Zwischenziel abhaken, umbenennen, ziehen), Crew.
2. Home: Balken, Tagebuch ausfüllen (auch «Nein» zählt), Flamme.
3. Crew: Frage stellen, Hinweis sehen, Lea/Luca-Beispiel mit «Hat geholfen», Filter «In derselben Reha-Phase».
4. Buddy anfragen (bestätigt automatisch).
5. Stories: gefolgte Mentor*innen, Comeback der Woche, abstimmen.
6. Profil: Plan, Badges, «Comeback erreicht?» → Mentor*in bewerben → rückgängig machen.

Psychologie dahinter: Nudging (OP vorausgewählt, Sichtbarkeit an), Cues-Filtered-Out (Regeln, Hinweis, Melden), IKEA-Effekt (eigener Plan), Gamification (Streak, Badges, Karma), Reziprozität (Frage → Antwort → «Hat geholfen» → Karma → Mentor*in), Social Proof (Comeback der Woche, Mitgliederzahlen).

---

## 6. Was sich am 7.12. gegenüber dem PRD geändert hat

| Thema | PRD (morgens) | Mockup jetzt |
|---|---|---|
| Onboarding | 8 Schritte | Willkommen + 5 Schritte (Verletzung+Datum, Sport, Regeln+Daten, Plan, Crew) |
| Woche | Slider | Datum der OP/Verletzung, Woche wird berechnet |
| Ziel-Level | Freizeit / Breitensport / Leistungssport | **gestrichen** |
| Streak | private Tagebuch-Streak | bleibt, zählt Check-ins inkl. «nein», setzt nie zurück, nachholbar |
| Check-in teilen | bewusst in der Crew teilbar | **nicht mehr teilbar**, stattdessen «Erfahrung» posten |
| Crew-Aufbau | Räume, Mentor*innen-Ringe, Eingabe, Filter | Eingabe → Räume (Alle zuerst) → Reha-Buddies → Crew-Forum |
| Wochen-Filter | Chip «Ähnliche Woche (±2)» | Schalter «In derselben Reha-Phase» |
| Mentor*innen in der Crew | Story-Ringe oben | entfernt; Gefolgte stehen im Stories-Tab |
| Stories-Filter | Alle, Prävention, Gespeichert | Alle, Mindset, Reha/Training, Gespeichert |
| Profil | «Dein Weg», Badge pro Meilenstein | «Dein Weg» weg; Plan zuerst; 4 Kacheln |
| Comeback erreicht | Button im «Dein Weg» | Button unten im Plan; rückgängig machbar |
| «Ich brauche noch Zeit» | verschiebt automatisch um 4 Wochen | führt zurück zum Plan |
| Zwischenziele | hinzufügen, umbenennen, verschieben, löschen | dasselbe + Drag-and-drop, max. 10, auch 0 möglich |
| Mentor*innen-Benachrichtigung | im Profil sichtbar | nur für Mentor*innen (bei Sara ausgeblendet) |
| Melden | «Ein*e Mentor*in schaut sich das an» | «Moderator*innen schauen sich Meldungen an» |
| Tagebuch herunterladen / Daten löschen | «bald» | klickbar mit Prototyp-Hinweis; «Konto löschen» |

---

## 7. Bewusst nur angedeutet oder gefakt

- Buddy-Bestätigung (automatisch nach 3 Sekunden), «Nachricht schreiben»
- Videos abspielen, Tagebuch herunterladen, Konto löschen (Toast «… (Prototyp)»)
- Übungsbibliothek auf Home
- Mentor*innen-Eskalation nach 24 h, Moderations-Backend, KI-Bot, Erlöse, Physio-Rolle: nur Konzept
- Daten sind nicht gespeichert: Neuladen setzt alles zurück

---

## 8. Ideen und offene Punkte

- **Idee (Marius):** Profil-Kachel «Events besucht» (passt zu Events wie «Comeback Day»).
- Markt: Deutschschweiz oder DACH?
- Physios: eigene Rolle/Label oder nur Gäste bei Events?
- Was bietet die App Leuten, die «dabei bleiben» oder nicht ganz zurückkommen?
- Erlöse: Favorit Sponsoring durch Versicherer (keine Gesundheitsdaten an Sponsoren); Events; Sportmarken. Gestrichen: Physio-B2B, «Comeback Plus». Jan schaut sich das Erlösmodell an.
- Meniskus: eigene Vorlagen für Teilentfernung und Naht?

## 9. Nächste Schritte

- **Code-Freeze am Abend des 10.12.**, danach ein kompletter Durchklick auf Handy und Laptop (Hell- und Dunkelmodus).
- Änderungen am Mockup: auf einem Branch, lokal testen, dann auf `main` (GitHub behält alte Versionen, Rollback möglich).
