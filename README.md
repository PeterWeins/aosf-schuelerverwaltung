# AO-SF Schülerverwaltung

Übersicht über AO-SF-Verfahren für das Team Gemeinsames Lernen (GU-Team) der Kupferstädter Gesamtschule Stolberg (KUGESA).

Konzept & Design: P. Weins · realisiert mit Claude (Anthropic) · ©w1pet

Stand dieser Notiz: 28.12.2026 · Version 19.3

---

## Was das Tool macht

- Drei Abschnitte: Verdacht, laufendes Verfahren, Bestandsliste mit festgestelltem Bedarf
- Jahrgänge 5–10, Förderschwerpunkte, Fristen laufender Verfahren
- Rolle und Zuständigkeit je Jahrgang (SOPÄD, MPT, Lesezugang für Schulleitung und KOBSI)
- Schuljahreswechsel: alle Jahrgänge und Klassen rücken um eins hoch (5a wird 6a), Jg. 10 wird verabschiedet; 30 Tage lang auf demselben Gerät rücknehmbar
- Liste fürs Sekretariat als CSV zum Abgleich mit SchILD, mit Erinnerung je Quartal
- Export als CSV, als JSON und als Aggregat ohne Namen

Das Tool besteht aus **einer einzigen Datei** (`index.html`). Es braucht keinen Server, keine Installation und keine Anmeldung. Es ruft keine fremden Server auf, auch die Schrift ist in die Datei eingebettet.

## Datenschutz

Im Tool stehen besondere personenbezogene Daten (Art. 9 DSGVO, § 120 SchulG NRW).

- Dieses Repository enthält **nur das Programm**, keine Schülerdaten.
- **Niemals** eine JSON- oder CSV-Datei mit Schülerdaten in dieses Repository hochladen. Es ist öffentlich.
- JSON-Dateien gehören in den Dateibereich des privaten Teams-Kanals des GU-Teams.
- Für Schüler*innen möglichst Kürzel verwenden.
- Nach einem Schuljahreswechsel bleibt der vorige Stand samt Jg. 10 bis zu 30 Tage im Browser. Gelöscht wird er, wenn das Tool danach wieder geöffnet wird.

## Wo die Daten liegen

Alle Eingaben speichert der Browser der jeweiligen Person (localStorage). Das Tool sendet nichts nach außen.

Daraus folgt:

- Jede Person hat ihren eigenen Stand. Es gibt keinen automatischen gemeinsamen Stand.
- Wer den Browserverlauf samt Website-Daten löscht, löscht auch die Eingaben.
- Die Daten gehören zur **Adresse**, unter der das Tool geöffnet wird. Unter einer anderen Adresse ist das Tool leer.

## Verbindung zum GU-Team-Tool

Beide Tools liegen unter derselben Adresse `peterweins.github.io`. Wer beide im selben Browser öffnet, bekommt deshalb ohne weiteren Schritt:

- in der Schülerverwaltung die Teamliste und die Jahrgangszuordnungen aus dem GU-Team-Tool (unter **Rolle & Zuständigkeit**),
- im GU-Team-Tool die Summen je Jahrgang aus der Schülerverwaltung. Dabei gehen keine Namen und keine Kürzel hinüber.

Wer das GU-Team-Tool nicht im selben Browser hat, wählt dort **Einstellungen → Lokalen Stand als JSON exportieren** und liest die Datei `GU-Team-Stand_*.json` hier über **JSON laden** ein.

## Nutzung

- Im Browser: die Adresse dieses Tools öffnen.
- In Microsoft Teams: im Kanal des GU-Teams oben auf **+** → **Website** → Name „AO-SF Schülerverwaltung“ → Adresse einfügen.

## Datenstand sichern und teilen

- **JSON sichern** speichert den Stand in einer Datei. Wer Jahrgänge pflegt, bekommt die Wahl zwischen dem eigenen Jahrgang und dem Gesamtstand.
- **JSON laden** liest eine Datei wieder ein. Bei geteilten Jahrgängen gleicht das Tool Datensatz für Datensatz ab; die jüngere Fassung gewinnt.
- Gehören Datei und Tool zu verschiedenen Schuljahren, sperrt das Tool den Abgleich. Dann zuerst den Schuljahreswechsel nachholen. Wer stattdessen den ganzen Stand ersetzt, übernimmt auch das Schuljahr der Datei.
- Sind Einträge hier jünger als die Datei, warnt das Tool vor dem Ersetzen.

Empfehlung für das Team: Jede zuständige Person sichert nach Änderungen ihren Jahrgang und legt die Datei im Teams-Kanal ab. Eine Person führt daraus den Gesamtstand zusammen und legt ihn ebenfalls dort ab. Schulleitung und KOBSI laden den Gesamtstand.

Vor jedem größeren Schritt (neue Version, Umzug, Schuljahreswechsel) den Gesamtstand sichern.

## Liste fürs Sekretariat

1. Zuerst den aktuellen Gesamtstand laden. Ausgegeben wird, was in diesem Browser steht.
2. **Liste fürs Sekretariat** öffnen. Beim ersten Mal Mailadresse und Teams-Ordner eintragen; beides bleibt in diesem Browser.
3. CSV herunterladen, in den geschützten Teams-Ordner legen, Mail öffnen und abschicken.
4. **Als übermittelt vermerken**. Mit eingeschalteter Erinnerung meldet sich das Tool im nächsten Kalenderquartal wieder.

Die Liste enthält Name, Klasse, Jahrgang, Förderschwerpunkte, Status und Aufhebung. Verdachtsfälle und Bemerkungen kommen nie hinein. Am besten macht das eine einzige Person, denn der Vermerk gilt nur für ihren Browser.

## Neue Version einspielen

1. Alle sichern vorsorglich ihren Stand.
2. Die neue Datei in `index.html` umbenennen.
3. In diesem Repository die alte `index.html` ersetzen (Add file → Upload files) und speichern (Commit).
4. Nach ein bis zwei Minuten ist die neue Version online. Die Daten in den Browsern bleiben erhalten, solange die Adresse gleich bleibt.

Danach laden alle die Seite einmal neu. Bis dahin arbeitet ein offenes Fenster mit der alten Version weiter.

## Neu in 19.3

- Liste fürs Sekretariat mit vorbereiteter Mail und Quartalserinnerung

## Neu in 19.2

- Beim Schuljahreswechsel rückt die Klasse mit.
- Löschmarken tragen das Datum der eingelesenen Datei, nicht das von heute. Spätere Änderungen anderer bleiben beim Abgleich erhalten.
- „Abbrechen“ im Rollenfenster verwirft die Eingaben.
- Laufende Verfahren lassen sich nach Frist sortieren; der Jahrgang folgt der eingegebenen Klasse; bei doppelt angelegten Kindern fragt das Tool nach.
- Der Ausdruck nennt Abschnitt, Schuljahr und Stand.
- Gestaltung nach „Ein Licht“: Erhaben heißt bedienbar, eingedrückt heißt gewählt.

## Umzug an eine andere Adresse

Zum Beispiel vom Konto PeterWeins in eine GitHub-Organisation der Schule. Dabei ändert sich die Adresse (`…github.io/…`). Deshalb:

1. Alle sichern ihren Stand **vor** dem Umzug.
2. Repository übertragen (Settings → Transfer) und unter Settings → Pages die Veröffentlichung prüfen.
3. Alle öffnen die **neue** Adresse und laden ihren Stand.
4. Den Teams-Reiter auf die neue Adresse umstellen.

Das GU-Team-Tool sollte zusammen umziehen. Nur unter derselben Adresse sehen sich beide Tools gegenseitig.

## Verantwortung

| Aufgabe | Zuständig |
|---|---|
| Repository verwalten | Peter Weins; nach Übergabe: Schulleitung und Schul-IT (mindestens zwei Personen) |
| Fachliche Pflege | GU-Team |
| Datenschutz | Datenschutzbeauftragte*r der Schule |

## Lizenz

MIT-Lizenz, siehe `LICENSE`. Die Schule und alle anderen dürfen das Tool dauerhaft nutzen, verändern und weitergeben, wenn der Urheberhinweis erhalten bleibt. Der Name „Le.pApP“ ist von der Lizenz nicht erfasst.
