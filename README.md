# KBS Jump-’n’-Run!

Das Jump’n’Run der Karoline-Breitinger-Schule mit Klassenmodus. Es läuft im Browser, auf dem Laptop wie auf dem Handy, ohne Installation und ohne Konten.

| Seite | Adresse | Für wen |
|---|---|---|
| Startseite | `/` | alle: mit Code mitspielen oder allein üben (einfach oder schwer, Standard: einfach) |
| Klassenmodus | `/lehrer` | Lehrkraft am Laptop mit Beamer, mit Level-Editor |
| Mitspielen | `/mitspielen` | SuS, wird über den QR-Code geöffnet |

Den Level-Editor gibt es nur auf der Lehrer-Seite. Die Seiten, die die SuS über den QR-Code öffnen, enthalten weder den Editor noch einen Link dorthin.

Figuren, Level und Grafik sind eigene Werke (© 2026 Sven Klawitter). Die Sprungphysik folgt den Bewegungswerten des NES-Klassikers. Das Spiel enthält keine Grafiken, Level oder Töne aus Nintendo-Spielen.

---

## Einmalige Einrichtung bei Cloudflare (etwa 10 Minuten)

Voraussetzung: ein kostenloses Cloudflare-Konto und dieses Repository bei GitHub.

1. Bei Cloudflare anmelden: <https://dash.cloudflare.com>
2. Links im Menü **Workers & Pages** öffnen. Je nach Ansicht steht der Punkt unter **Compute (Workers)**.
3. **Create application** (Anwendung erstellen) wählen, dann **GitHub** bzw. **Import a repository**.
4. Wenn Cloudflare nach GitHub fragt: verbinden und der Cloudflare-App den Zugriff auf das Repository `kbs-jumpnrun` erlauben.
5. Das Repository **kbs-jumpnrun** auswählen.
6. Einstellungen prüfen:
   - **Project name / Worker name:** `kbs-jumpnrun` (muss genau so heißen, sonst schlägt der Build fehl)
   - **Build command:** leer lassen
   - **Deploy command:** `npx wrangler deploy` (ist voreingestellt)
   - **Root directory:** leer lassen
7. **Save and Deploy** (bzw. **Deploy**) klicken. Nach ein bis zwei Minuten ist das Spiel online.
8. Die Adresse steht danach in der Übersicht des Workers, etwa `https://kbs-jumpnrun.<deine-subdomain>.workers.dev`.
   Den Klassenmodus erreichst du unter **`https://kbs-jumpnrun.<deine-subdomain>.workers.dev/lehrer`**. Speichere ihn als Lesezeichen.

**Updates:** Jede Änderung, die im Hauptzweig dieses GitHub-Repositorys landet, veröffentlicht Cloudflare automatisch.

---

## Ablauf im Unterricht

1. **Lehrer-Link am Laptop öffnen**, Beamer und Lautsprecher an. Oben rechts steht der Code der Sitzung.
2. **Qualifying einrichten:** ein Level wählen, die Rundenzahl (1 bis 5, Standard 1) und die **Schwierigkeit**. Bei mehr Runden muss das Level mehrmals hintereinander geschafft werden.
   - **Einfach** (Standard): das Level ohne Gegner (Käfer und Schnecken), ohne Stachelkugeln und ohne Schleim. Speed-Items, Kristalle, Lücken und Lifte bleiben.
   - **Schwer**: das Level, wie es gebaut ist.
   - Der Browser merkt sich die Wahl, fürs Qualifying und fürs Finale getrennt. Dann **Qualifying starten und QR-Code zeigen**.
3. **Die SuS scannen den QR-Code**, geben Vornamen und den ersten Buchstaben des Nachnamens ein (z. B. „Lena K.“) und tippen auf **Start**. Nach einem Countdown läuft das Level auf dem Handy. Der Vorname reicht; gibt es ihn schon, fragt das Handy „Bist du das?“ – **Ja** übernimmt den vorhandenen Eintrag samt Stand (z. B. anderes Handy oder anderer Browser), **Nein** bittet um den Anfangsbuchstaben. So steht niemand doppelt am Beamer.
   - Im Klassenmodus wird **nur gegangen**, auch am Laptop. Gesteuert wird mit dem Steuerkreuz und „Springen“; länger drücken springt höher.
   - Jede und jeder hat **einen Versuch**. Leben gibt es unbegrenzt: Wer erwischt wird oder abstürzt, beginnt das Level von vorn, die Uhr läuft weiter.
   - **Höchstens 2 Minuten pro Person**, gezählt ab dem eigenen Start. Bei 1:50 beginnt auf dem Handy ein Countdown von 10 Sekunden, danach heißt es „Zeit um!“. Wer dann nicht im Ziel ist, bekommt als Ergebnis die geschaffte Strecke in Prozent: die weiteste Stelle, die er in den 2 Minuten erreicht hat (über alle Runden gerechnet).
   - Während des Laufs geht nichts übers Netz. Im Ziel (oder wenn die Zeit um ist) wird das Ergebnis einmal gesendet.
4. **Die Zeiten erscheinen live am Beamer**: erst alle im Ziel nach Zeit, dahinter alle mit „Zeit um“ nach geschaffter Strecke. Unpassende Namen entfernst du mit dem **×**. **Qualifying neu starten** beginnt von vorn mit denselben Einstellungen und demselben QR-Code.
5. **Finale einrichten**, sobald mindestens zwei fertig sind (im Ziel oder nach 2 Minuten): Die vier Besten sind vorausgewählt. Sind weniger als vier im Ziel, rücken automatisch die nach, die dem Ziel am nächsten gekommen sind. Tippe Namen an, um sie hinzuzufügen oder zu entfernen (2 bis 4). Wähle **1 Level oder 2 Level hintereinander**, die Level selbst, die **Schwierigkeit** (einfach oder schwer, wie beim Qualifying) und ob alle im **gemeinsamen Level** laufen (siehe unten). Sobald alle Handys als verbunden angezeigt werden: **Finale starten**.
6. **Finale:** Nach einem Countdown spielen alle gleichzeitig, jede und jeder auf dem eigenen Handy, in der eigenen Farbe (Weiß, Blau, OP-Grün, Rosa). Wer zuerst an der letzten Fahne ist, gewinnt.
   - **Nach 2 Minuten ist immer Schluss**, wie im Qualifying. Bei 1:50 beginnt am Beamer und auf den Handys ein Countdown von 10 Sekunden, danach heißt es „Zeit um!“. Es gewinnt, wer im Ziel ist (nach Zielzeit), sonst wer dem Ziel am nächsten gekommen ist: Gewertet wird die weiteste Stelle, die jemand in den 2 Minuten erreicht hat. Wer kurz vor Schluss noch abstürzt, verliert dadurch also nichts.
   - Am Beamer steht neben jedem Namen die geschaffte Strecke in Prozent, im Ziel die Zielzeit.
   - Der Beamer zeigt **ein großes Breitbild**, die Kamera folgt der Spitze. Über den Figuren stehen die Initialen.
   - Oben zeigt eine **Fortschrittsleiste** für alle, wie weit sie sind. Wer gerade nicht im Bild ist, bekommt einen Pfeil am Rand.
   - Das Finale endet, wenn höchstens noch einer läuft oder drei im Ziel sind. Mit **Finale jetzt beenden** gewinnt nach derselben Regel, wer dem Ziel bis dahin am nächsten gekommen ist.
7. **Siegerehrung** am Beamer: Treppchen mit den Plätzen 1 bis 3, über jeder Figur ihr Name, Pokal beim Sieger. Danach **Revanche**, **Anderes Finale** oder **Zurück zum Qualifying**.

### Gemeinsames Level oder eigene Level

- **Gemeinsames Level** (Standard): Alle laufen durch dasselbe Level. Niemand kann jemanden blockieren, aber Münzen, zerbrochene Ziegel und Gegner gelten für alle. Damit es fair bleibt: Ziegel wachsen nach 4 Sekunden nach, getretene Panzer treffen nur Gegner und nie Mitspieler, Kristalle bekommt, wer zuerst da ist.
- **Eigene Level** (Haken aus): Jede und jeder läuft im eigenen Level. Die anderen sind als halb durchsichtige Geister zu sehen.

### Level-Editor

Den Editor öffnest du auf der Lehrer-Seite oben mit **Level-Editor**. Du kannst die Standard-Level ändern, kopieren und neue Level bauen (bis zu 12). Jede Änderung wird sofort im Browser der Lehrkraft gespeichert und gilt ab dem nächsten Qualifying oder Finale. **Testen** spielt das Level gleich am Laptop, so wie die SuS es im Klassenmodus spielen. Mit **Exportieren** und **Importieren** gibst du Level an Kolleginnen und Kollegen weiter.

Mitgeliefert sind fünf Level: **Auftakt** (Wiese), **Stollen** (Bergwerk), **Nachtschicht** (Klinikflur bei Nacht), **Gletscherpfad** (Eis und Schnee) und **Weinberg** (Kochertal). Alle sind auch nur gehend zu schaffen.

### Speed-Item, Schleim und Stachelkugeln

- **Speed-Item** (goldener Blitz): Wer ihn einsammelt, rennt 10 Sekunden lang, schneller und mit höheren Sprüngen. Auf dem Handy erscheint groß „Speed!“, die Figur flackert golden und zieht Nachbilder hinter sich her. Ein Balken unter den Münzen zeigt, wie lange es noch wirkt. In jedem Level liegen zwei bis vier Blitze, die meisten an Stellen, die schwer zu erreichen sind (zum Beispiel per Lift über der Stollendecke, in der Nische über dem Medikamentenregal oder oben auf der Schneeflocke). Den Blitz auf dem Flurdach der Nachtschicht erreicht nur, wer schon Speed hat.
- **Speedblock** (goldener Block mit Blitz): Wer von unten dagegen springt, bekommt keine Münze, sondern ein Speed-Item steigt heraus, wie der Kristall aus dem Kristallblock. Es gleitet nach rechts und fällt über Kanten; wer es fängt, hat Speed. Im Level-Editor unter „Speedblock“.
- **Schleim** (lila Pfütze am Boden): Wer hineintritt, klebt fest und wird sehr langsam, auch noch 2 Sekunden nach dem Verlassen. Springen geht normal. Jedes Level hat mindestens zwei Schleimstellen, die man überspringen oder auf einem anderen Weg umgehen kann (zum Beispiel oben über das Medikamentenregal).
- **Stachelkugel**: Wer sie berührt, wird getroffen wie von einem Gegner: Große Figuren schrumpfen, kleine verlieren ein Leben. Zertreten lässt sie sich nicht, Gegner drehen an ihr um. Jedes Level hat mindestens zwei Kugeln, die man überspringen oder auf einem anderen Weg umgehen kann (in Stollen zum Beispiel über die Ziegelreihe).
- Im gemeinsamen Level gehört der Blitz dem, der zuerst da ist. Schleim und Stachelkugeln gibt es für alle.
- Die **Fahnenstange** zählt in jeder Höhe: Auch wer von einer hohen Treppe oder mit Speed über ihre Spitze springt, greift die Fahne. Am rechten Levelrand steht eine Wand, niemand fällt aus dem Level.

**Tipps**
- Die Handys **quer** halten: Dann liegt das Steuerkreuz links und „Springen“ rechts vom Bild.
- **Mehrere Klassen gleichzeitig:** Jede Lehrkraft öffnet einfach `/lehrer` und bekommt einen eigenen Code. Die Räume sind voneinander getrennt.
- Wer die Seite versehentlich schließt, scannt den QR-Code noch einmal. Das Handy wird wiedererkannt, solange derselbe Browser benutzt wird. Im Finale holt es den verpassten Teil automatisch nach.
- **Sitzung → Neue Sitzung** erzeugt einen neuen Code, zum Beispiel für die nächste Klasse.

---

## Datenschutz

- **Gespeichert wird nur:** Vorname (ggf. mit Anfangsbuchstabe des Nachnamens) und die Zeiten. Keine Konten, keine E-Mail-Adressen, keine Cookies, keine Werbung, kein Tracking.
- Die Daten liegen im Klassenraum-Speicher bei Cloudflare und werden **6 Stunden nach der letzten Änderung automatisch gelöscht**. Sofort löschen: **Sitzung → Sitzung beenden und Daten jetzt löschen**.
- Im Browser der Handys speichert die Seite eine zufällige Geräte-Kennung, den eingegebenen Namen und die eigene Zeit, bis sie angekommen ist. Im Browser der Lehrkraft liegen Code, Einstellungen und die Level-Sammlung.
- Schriften und Programmbibliotheken liegen im Projekt selbst. Die Seiten laden nichts von Google oder anderen Drittanbietern nach.
- Cloudflare ist ein US-Anbieter. Stimme den Einsatz am besten kurz mit der Schulleitung oder dem Datenschutzbeauftragten ab.

---

## Kosten

Der kostenlose Cloudflare-Tarif reicht für den Unterricht. Im Qualifying sendet jedes Handy nur zwei Nachrichten (Anmeldung und Zeit). Im Finale schickt jedes Handy etwa 15 kleine Pakete pro Sekunde mit seinen Tastendrücken. Ein Finale mit vier Spielern und zwei Leveln ergibt damit einige Tausend Nachrichten. Cloudflare rechnet eingehende WebSocket-Nachrichten gebündelt ab (nach den aktuellen Preisangaben 20 Nachrichten wie eine Anfrage). Das Laden der Spieldateien zählt nicht mit.

---

## Notlösung ohne Cloudflare: Laptop als Server

1. [Node.js](https://nodejs.org) installieren (Version 18 oder neuer).
2. Das Repository herunterladen (bei GitHub: **Code → Download ZIP**) und entpacken.
3. Im Projektordner ein Terminal öffnen und `node server/local.mjs` eingeben.
4. Im Terminal erscheint eine Zeile „Im Netz: http://192.168.…:8787/lehrer“. Genau diese Adresse am Laptop öffnen (nicht `localhost`), damit der QR-Code die Netzwerkadresse des Laptops enthält.

Voraussetzung: Handys und Laptop sind im selben WLAN, und das WLAN erlaubt Verbindungen zwischen den Geräten. Viele Schul-WLANs blockieren das, deshalb ist Cloudflare der Normalfall.

---

## Technik

| Ordner/Datei | Inhalt |
|---|---|
| `public/js/engine.js` | Spiellogik: Physik, Gegner, Rennen über mehrere Level, Abgleich übers Netz (Rollback). Läuft im Browser und auf dem Server |
| `public/js/gfx.js` | Grafik: Figuren in vier Farben, fünf Themen, Initialen, Breitbild |
| `public/js/levels.js` | die fünf mitgelieferten Level |
| `public/js/play.js` | Spielablauf: Qualifying, Finale übers Netz, Beamer-Kamera |
| `public/js/lehrer.js`, `public/js/editor.js` | Beamer-Seite und Level-Editor (nur dort eingebunden) |
| `public/js/mitspielen.js` | Handy-Seite: Anmeldung, Qualifying, Finale |
| `public/js/solo.js` | Startseite mit Üben |
| `public/js/net.js` | WebSocket-Verbindung mit automatischem Wiederverbinden und Uhrabgleich |
| `src/room.mjs` | Raum-Logik einer Klasse (unabhängig vom Server) |
| `src/worker.mjs` | Cloudflare Worker und Durable Object (ein Raum je Code) |
| `server/local.mjs` | Lokaler Server ohne Zusatzpakete |

**So bleibt das Finale fair:** Die Spiellogik ist deterministisch. Gleiche Level und gleiche Tastendrücke ergeben auf jedem Gerät exakt dasselbe Spiel. Die Handys schicken nur ihre Tastendrücke, ein Zeichen pro Frame. Jedes Gerät rechnet das ganze Rennen nach. Kommt eine Eingabe später an als gedacht, rechnet es ab diesem Frame neu. Der Server rechnet das Rennen mit derselben Engine mit und legt daraus die Reihenfolge im Ziel fest.

**Tests**
- `npm test`: Engine (verhält sich allein gespielt Frame für Frame wie das Einzelspiel, Abgleich mit vier Handys und Beamer) und Raum-Logik.
- `node tools/bot.js --walk`: Ein Such-Bot prüft, ob jedes Level nur gehend zu schaffen ist. Den Lift-Abschnitt in „Stollen“ findet er allein nicht; er wurde abschnittsweise geprüft.
- Der Bot weicht dabei Gegnern und Stachelkugeln aus; `node tools/bot.js --walk --items` prüft, ob jedes Speed-Item gehend erreichbar ist (Stollen abschnittsweise mit `node tools/stollen-item.js`), `node tools/bot.js --walk --schleim`, ob man allen Schleim vermeiden kann.
- `node tests/e2e.cjs`: eine ganze Stunde im Browser mit Lehrer-Seite und vier Handys (braucht [Playwright](https://playwright.dev) mit Chromium).

**Lizenzen:** Schriften Bungee, Rubik und Silkscreen unter SIL Open Font License (siehe `public/fonts/`). QR-Code-Generator von Kazuhiko Arase unter MIT-Lizenz (`public/js/qrcode.js`). Das Schullogo gehört der Karoline-Breitinger-Schule.
