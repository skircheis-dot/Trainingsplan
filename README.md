# Trainingsplan

Trainingsplan-App als einzelne Webseite fürs Handy. Erstellt aus Ziel, Erfahrung, Trainingstagen, Zeit und Ausrüstung einen Wochenplan und schlägt jeden Tag die nächste Einheit vor.

## Was sie kann (0.13.1)

- **Profil**: Ziel (Muskeln, Abnehmen & fit, Ausdauer, Beweglichkeit), Einsteiger/Fortgeschritten, 2–5 Tage, 30/45/60 Min, ohne Geräte / Kurzhanteln / Studio
- **Plan**: passende Aufteilung (Ganzkörper, Ober-/Unterkörper, Drücken/Ziehen, Zirkel, Läufe, Mobility) mit Sätzen und Pausen, jede Übung per ⇄ tauschbar
- **Schwachstellen**: bis zu zwei Bereiche auswählen, der Plan legt den Schwerpunkt darauf
- **Gesundheitsdaten**: Apple-Health-Export (ZIP, XML oder CSV) hochladen, der Plan reagiert auf Schlaf, Ruhepuls und Training außerhalb der App
- **Heute**: Vorschlag für die nächste Einheit, Übungen abhaken, „Anderer Vorschlag“ würfelt neu
- **Verlauf**: erledigte Einheiten und Wochenstand
- Hell- und Dunkelmodus nach Handy-Einstellung, Daten nur lokal im Browser

## Änderungen

**0.13.1 (31.12.2026)**
- Gibt es Gesundheitsdaten im Life hub (gleiche Adresse, gleicher Browser), nimmt die App sie automatisch und verlangt keinen eigenen Upload mehr. Auf dem Heimserver ist der Life hub die einzige Quelle
- Neue Importe im Life hub kommen auch an, wenn der Trainingsplan schon offen ist, und direkt nach der Einrichtung

**0.13.0 (30.12.2026)**
- Verlauf: „Was die App über dich lernt“. Schlaf und Ruhepuls werden laufend mit den Bewertungen der Einheiten abgeglichen. Schlüsse kommen erst bei genug Einheiten und klarem Unterschied
- Die Schlüsse wirken: Wer nach kurzen Nächten einbricht, wird früher gebremst, wer sie wegsteckt, später. Wer trotz „Platt“ mehrmals gut trainiert, bekommt den Hinweis seltener
- Erkennt, wenn weniger Tage geschafft als geplant werden (Umstellen per Tipp), wenn eine Übung stehen bleibt und wohin der Ruhepuls langfristig geht
- Erinnert, wenn die Gesundheitsdaten älter als eine Woche sind

**0.12.0 (30.12.2026)**
- Gesundheitsdaten im Profil hochladen: Export der Health-App (ZIP oder XML) oder CSV/ZIP aus Export-Apps wie „Simple Health Export CSV“. Gelesen wird nur im Browser, gespeichert werden Tageswerte der letzten 120 Tage
- Befinden vor dem Training: Nach kurzer Nacht oder bei ungewohnt hohem Ruhepuls ist „Platt“ vorausgewählt, mit Begründung. Das eigene Gefühl zählt mehr
- Wochenübersicht: leichtere Woche als Angebot bei mehreren schlechten Nächten oder dauerhaft erhöhtem Ruhepuls. Laufen, Radfahren & Co. außerhalb der App lassen sich für einen Ausdauer-Tag anrechnen
- Ausdauer-Einheiten zeigen einen Pulsbereich, das Gewicht im Profil zieht nach, VO2max der Uhr füllt „Wo stehst du?“, solange kein Ausdauertest da ist
- Liest den Health-Import des Life hub mit (`lifehub_health`, nur lesend), wenn beide auf derselben Adresse laufen

**0.11.0 (24.12.2026)**
- Schwachstellen: bis zu zwei Bereiche wählbar (Brust, Rücken, Schultern, Bizeps, Trizeps, Oberschenkel vorn, Po & Oberschenkel hinten, Waden, Rumpf, Ausdauer), in der Einrichtung oder direkt im Profil. Die Einstufungstests schlagen die schwächsten Bereiche vor
- Der Plan gibt ihnen mehr Übungen und Sätze und stellt große Muskeln an den Anfang, andere Bereiche geben dafür etwas ab, die Einheit bleibt etwa gleich lang. Bei Ausdauer kommt ab 3 Tagen eine Intervall-Einheit dazu
- Ändern im Profil lässt Block, Gewichte und passende Übungen stehen. Schon angefangene Tage wechseln erst am Montag
- Neu: drei Übungen für die Waden
- Behoben: Ohne Geräte ließ sich bei manchen Einstellungen kein Plan erstellen, weil es für Arme keine Übung gab. Dieselbe Übung kommt nicht mehr zweimal am Tag vor

**0.10.0 (23.12.2026)**
- Neue Optik nach Promillerechner 1.3.15: flache Abschnitte statt Karten, schwarze bzw. weiße Hauptknöpfe, Sportgrün nur für Werte und Auswahl, feste Leiste unten, eigene Icons. Altes CSS komplett ersetzt, Funktionen und Daten unverändert
- In der Claude-App bleibt die Leiste über dem Home-Balken

**0.9.2 (19.12.2026)**
- Doppeltipp-Zoom auf der ganzen Seite aus, damit es auch nicht zoomt, wenn ein Tipp knapp neben + oder − landet. Pinch-Zoom geht weiter

**0.9.1 (19.12.2026)**
- Kein Doppeltipp-Zoom mehr auf Knöpfen, Feldern und +/−, Pinch-Zoom geht weiter

**0.9.0 (19.12.2026)**
- Trainingsblock über 6 Wochen: nach Pause 2 Wochen Eingewöhnen, Aufbau, Woche 6 leichter (ein Satz weniger), danach neuer Block mit Krafttest-Hinweis
- Übersicht zeigt die aktuelle Blockwoche und eine Vorschau auf die nächsten 4 Wochen mit Tagen, Übungen, Sätzen und aktuellen Gewichten

**0.8.0 (19.12.2026)**
- Plan nach Studienlage für Freizeitsportler verfeinert: kleine Übungen mit 10–15 Wdh., Kraft-Ziel nur bei Grundübungen schwer, Pausen nach Übungstyp, Satzende mit 1–3 Wdh. Reserve, Aufwärmsätze, Supersatz-Tipp bei 20–30 Min, Intervalle 4 × 4 Min wenn Zeit und Form da sind
- Krafttest mit Reserve-Wdh. statt bis zum Limit, Aufwärmprotokoll, Hinweis bei über 12 Wdh.
- Profil: „Worauf der Plan beruht“ mit Quellen
- Bestehende Pläne bekommen die neuen Sätze und Pausen, Übungen bleiben

**0.7.0 (18.12.2026)**
- Neue Optik im iOS-Stil wie beim Promillerechner: schwarzer bzw. hellgrauer Grund, runde Karten, großer Titel mit Datum, schwebende Milchglas-Tableiste mit eigenen Icons, Bottom Sheets, Segment-Schalter. Akzent Sportgrün. Funktionen unverändert

**0.6.5 (18.12.2026)**
- Einseitige Übungen sind mit „je Seite“ markiert und erklären in der Anleitung, wie gezählt wird: eine Seite komplett, dann die andere, oder abwechselnd. Die Zahl gilt immer pro Seite

**0.6.4 (18.12.2026)**
- Krafttest mit Auswahl: Pro Testteil lässt sich die Übung aus allen passenden Varianten wählen (z. B. Bankdrücken mit Lang- oder Kurzhantel, Brustpresse, Schulterdrücken; Latzug, Rudern …). Die Wahl wird gemerkt

**0.6.3 (18.12.2026)**
- Alle Übungen nennen Kurzhantel oder Langhantel ausgeschrieben, keine Abkürzung „KH“ mehr. Gemerkte Gewichte, Pläne und Tests werden übernommen
- Rumänisches Kreuzheben neu mit Langhantel (für alle), die Kurzhantel-Variante gilt als fortgeschritten. Rumänisches Kreuzheben fliegt aus dem Krafttest

**0.6.2 (18.12.2026)**
- Einordnung nach Körpertyp: Kraft wird über Gewicht^0,67 verglichen statt nur durch das Körpergewicht geteilt, damit schwerere Menschen nicht schlechter dastehen. Vergleichsgruppe wählbar: alle in meinem Alter oder Freizeitsportler, nie Leistungssportler

**0.6.1 (18.12.2026)**
- Einrichtung fragt Geschlecht, Alter, Gewicht und Größe (optional)
- Profil: „Wo stehst du?“ ordnet die Testergebnisse je Muskelgruppe ein (Drücken, Ziehen, Kniebeuge, Hüfte, Rumpf, Ausdauer): Stufe von „ausbaufähig“ bis „stark“, Balken gegen den Durchschnitt und Vergleichsalter („wie ein Durchschnitt mit 34, also 12 Jahre jünger“). Kraft über geschätztes Maximum je Körpergewicht, Ausdauer über geschätzte VO2max als Fitnessalter. Grobe Richtwerte

**0.6.0 (18.12.2026)**
- Ausdauer breiter: neue Frage in der Einrichtung „Wie machst du Ausdauer am liebsten?“ mit Laufen/Joggen draußen, Walking, Radfahren draußen, Schwimmen und allen eigenen Cardio-Geräten. Die Ausdauer-Einheiten im Plan wechseln zwischen den Favoriten, jeweils locker, Intervalle oder lang, mit Anleitung
- Ausdauer-Einheiten haben jetzt Empfehlung und Bewertung wie Kraftübungen: draußen in Minuten, Ergometer und Rudergerät in Watt, Laufband in km/h, Crosstrainer und Stepper in Stufen. Startwerte kommen aus dem Ausdauertest des jeweiligen Geräts
- Ergometer wahlweise nach Watt oder nach Programm & Stufe, das Programm wird gemerkt

**0.5.1 (18.12.2026)**
- Ausdauertest getrennt pro Gerät: Ergometer, Rudergerät, Laufband usw. haben jeweils ein eigenes Ergebnis und eigene Empfehlungen
- Rudergerät rechnet jetzt in Watt statt Stufen (Test: Durchschnittswatt über 10 Minuten). „Locker durchbewegen“ nimmt die Watt aus dem jeweiligen Test

**0.5.0 (18.12.2026)**
- Einstufungstests, aufgeteilt auf drei Tage: Krafttest Oberkörper (Drücken, Ziehen), Krafttest Beine & Rumpf (Kniebeuge, Hüfte, Plank), Ausdauertest (Ergometer-Watt, Laufband, Crosstrainer, Rudergerät, Stepper oder 12-Minuten-Lauf). Die Testübung passt sich an die eigenen Geräte an
- Aus „x Wiederholungen mit y kg“ schätzt die App das Maximum (Epley) und setzt das Arbeitsgewicht für den eigenen Wiederholungsbereich, umgerechnet auf alle Übungen derselben Muskelgruppe und gerundet auf vorhandene Gewichte
- Nach der ersten Einrichtung: Auswahl „Erst testen“ oder „Direkt loslegen“, Tests dauerhaft im Profil
- Neue Bewertungen „Viel zu leicht“ und „Viel zu schwer“: zwei Stufen auf einmal

**0.4.2 (18.12.2026)**
- Profil: roter Knopf „Alle Daten löschen“ ganz unten, mit Bestätigung. Löscht Profil, Plan, Bewertungen, Gewichte und Verlauf, danach startet die Einrichtung neu

**0.4.1 (18.12.2026)**
- Befinden vor jedem Trainingstag: Energie (fit, normal, platt) und Muskelkater (Beine, Oberkörper, Rücken, Bauch)
- Daraus Vorschläge mit Empfehlung: anderen offenen Tag vorziehen, der die müden Muskeln schont; leichte Version (ein Satz weniger, eine Stufe leichter, zählt nicht für die Steigerung); „Locker durchbewegen“ (lockeres Cardio passend zu den eigenen Geräten plus Mobility, Tag bleibt offen); oder wie geplant
- Übungen, die Muskelkater-Muskeln treffen, sind auf der Tagesseite markiert

**0.4.0 (18.12.2026)**
- Neuer Ablauf: Wochenübersicht mit allen Trainingstagen, Tag auswählen (z. B. Montag → Tag 1), eigene Tagesseite mit allen Übungen. Ein Tag gilt als erledigt, sobald er per Knopf abgeschlossen ist. Ab Montag sind alle Tage wieder offen
- Jede Übung hat eine Anleitung: Ausführung und worauf man achten muss, damit man nicht googeln muss
- Pro Übung: Empfehlung (Gewicht, Watt, Stufe oder km/h), „Letztes Mal“ mit Wert und Bewertung, Wert mit −/+ in echten Stufen eintragen, danach bewerten
- Cardio-Geräte bekommen eigene Einheiten: Ergometer in Watt, Crosstrainer, Stepper und Rudergerät in Stufen, Laufband in km/h
- Reiter „Heute“ und „Plan“ zu „Training“ zusammengelegt

**0.3.0 (18.12.2026)**
- Bewertung nach jeder Übung: Gewicht eintragen (vorausgefüllt) und „Zu leicht / Genau richtig / Am Limit / Zu schwer“ wählen, jeweils mit Erklärung. Die App merkt sich das Gewicht pro Übung und steigert nach doppelter Progression: zu leicht = sofort eine Stufe hoch, zweimal genau richtig = eine Stufe hoch, am Limit = bleibt, zu schwer = eine Stufe runter. Eine Stufe ist immer das nächste Gewicht, das man wirklich hat
- Ohne Zusatzgewicht: Hinweis auf mehr Wiederholungen oder eine schwerere Variante
- Abschluss der Einheit mit Gesamtbewertung (locker, genau richtig, am Limit) und Notiz, beides im Verlauf sichtbar
- Gemerkte Gewichte bleiben auch bei einem neuen Plan erhalten

**0.2.2 (18.12.2026)**
- Homegym komplett: Geräte in Gruppen (freie Gewichte, Bank & Rack, Maschinen, Zubehör, Cardio), u. a. Kraftstation, Multipresse, Beinpresse, Power Tower, Trap Bar, Scott-Pult, Rückenstrecker, Parallettes, Bauchroller, Laufband, Crosstrainer, Rad, Stepper, Boxsack
- Kraftstation (Kettler & Co.): eigener Schritt mit Latzug, Butterfly, Brustpresse, Beinstrecker, Beinbeuger, unterem Zug und Seilzug, dazu der Gewichtsblock als Obergrenze fürs Startgewicht
- Rund 40 neue Übungen für diese Geräte

**0.2.1 (18.12.2026)**
- Erfahrung zweigeteilt: Technik (neu, Grundlagen, sicher) bestimmt, welche Übungen vorkommen. Stand (lange Pause, wieder dabei, regelmäßig) bestimmt Startgewicht und Sätze. Wer früher viel trainiert hat und lange raus war, bekommt alle Übungen, aber vorsichtige Gewichte, und im Plan einen Hinweis zum Wiedereinstieg

**0.2.0 (18.12.2026)**
- Einrichtung beim ersten Start: Ziel (neu: Stärker werden), Erfahrung, Beschwerden (Knie, Rücken, Schulter), Tage (bis 6) und Zeit (20–75 Min), Ort (zuhause, Homegym, Studio)
- Homegym: Geräte auswählen (Kurz- und Langhantel, Kettlebell, Bank, Rack, Klimmzugstange, Dips, Bänder, TRX, Kabelzug, Cardio-Gerät, Springseil), dazu vorhandene Hantelpaare, verstellbare Hanteln, Kettlebells und Langhantel-Gewicht
- Übungsliste auf rund 100 Übungen erweitert. Startgewicht je Übung passend zu den eigenen Hanteln. Übungen, die eine angegebene Beschwerde belasten, fallen weg
- Profil-Reiter zeigt die Angaben, „Profil ändern“ startet die Einrichtung neu

**0.1.1 (18.12.2026)**
- Kopplung mit dem Tagebuch im Resteverwerter: abgeschlossene Einheiten (mit Dauer und MET) erscheinen dort als Aktivität. Geteilt über localStorage auf skircheis-dot.github.io, der Resteverwerter liest nur

**0.1.0 (17.12.2026)**
- Erste Konzeptfassung

Keine medizinische Beratung.
