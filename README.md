# RKTel

**RKTel** ist ein Telefonbuch fürs Handy, gemacht für den Dienst beim RK Steiermark. Es knüpft an die Services an, die du ohnehin nutzt – den **Online Dienstplan** mit seiner Telefonliste und deinem persönlichen Dienstplan-Kalender – und macht daraus eine schnelle App: Kontakte suchen, anrufen oder per WhatsApp schreiben, und auf Wunsch sehen, mit wem du deinen nächsten Dienst hast.

RKTel läuft als Web-App (PWA) im Browser und lässt sich auf iPhone und Android wie eine normale App auf den Home-Bildschirm legen – ohne App Store.

> **Privates Eigenprojekt.** RKTel ist kein Angebot des ÖRK und wird von diesem weder entwickelt, betrieben, geprüft noch unterstützt. Es besteht keine Verbindung zum Online Dienstplan oder dessen Betreibern; RKTel verarbeitet lediglich Exporte (PDF, Kalender), auf die du selbst Zugriff hast. Genannte Namen und Marken gehören ihren jeweiligen Inhabern. Bei Fragen zu RKTel bitte nicht an Stellen des ÖRK wenden, sondern an den [Kontakt](#kontakt) unten.

**Der Weg durch diese Anleitung**

1. [App installieren](#1-app-installieren)
2. [Telefonbuch befüllen](#2-telefonbuch-befüllen) – Telefonliste aus dem Online Dienstplan importieren
3. [Im Alltag](#3-im-alltag) – suchen, anrufen, Favoriten
4. [Einsatzmittel](#4-einsatzmittel) – Fahrzeuge/Funkrufnamen mit mehreren Nummern und ISSI
5. [Optional: Dienstplan verbinden](#5-optional-dienstplan-verbinden) – nächste Dienste samt Kollegen
6. [Daten & Sicherheit](#6-daten--sicherheit)

---

## 1. App installieren

RKTel ist unter **[https://vitushg.github.io/rktel/](https://vitushg.github.io/rktel/)** erreichbar. Diese Adresse im Browser des Handys öffnen (iPhone: Safari, Android: Chrome) und dann zum Home-Bildschirm hinzufügen:

- **iPhone (Safari):** RKTel öffnen → Teilen-Symbol → „Zum Home-Bildschirm“.
- **Android (Chrome):** RKTel öffnen → Menü ⋮ → „App installieren“ bzw. „Zum Startbildschirm hinzufügen“. Bietet Chrome die Installation an, erscheint unter *Einstellungen → Über RKTel* auch „Als App installieren“.

Nach dem ersten Öffnen funktioniert das Telefonbuch auch ohne Internet.

Beim allerersten Start führt eine kurze **Einrichtung** Schritt für Schritt durch Design-Wahl, Telefonliste, Home-Bildschirm und den optionalen Dienstplan. Mit „Überspringen“ oben rechts lässt sie sich jederzeit beenden und unter *Einstellungen → Über RKTel → „Einführung erneut ansehen“* wieder aufrufen.

## 2. Telefonbuch befüllen

Die Kontakte kommen aus der Telefonliste des Online Dienstplans.

1. Im **Online Dienstplan** anmelden.
2. Links **Downloads → Mitarbeiter** öffnen.
3. In der Zeile **Telefonnummern** die Liste wählen (z. B. *Dienststelle*) und den Filter (z. B. *alle*). „inkl. E-Mail-Adressen“ ist nicht nötig.
4. Auf das **PDF-Symbol rechts in der Zeile „Telefonnummern“** tippen (rot markiert) – *nicht* auf das Symbol der Geburtstagsliste darüber.
5. PDF speichern (iPhone: Teilen → „In Dateien sichern“; Android: Download-Ordner).
6. In RKTel unter **Einstellungen → Telefonliste importieren** das PDF auswählen.

![Online Dienstplan: Downloads → Mitarbeiter, PDF-Export der Telefonnummern (rot markiert)](docs/pdf-export-telefonnummern.png)

*Screenshot des Online Dienstplans (Logo entfernt), nur zur Orientierung.*

Für weitere Dienststellen einfach wiederholen: Kontakte werden anhand des Namens zusammengeführt, Telefonnummern ergänzt. Erkannt werden außerdem Dienststelle und Erstellungsdatum der Liste (in den Kontaktdetails sichtbar). E-Mail-Adressen und Qualifikationszusätze in Klammern, z. B. „(RS, SEF)“, werden verworfen. Die Verarbeitung passiert vollständig auf dem Gerät – das PDF wird nirgends hochgeladen. Auch über zwei Zeilen umbrochene Dienststellennamen in der Kopfzeile (z. B. „HARTBERG AMBULANZDIENSTE“) werden vollständig übernommen; bei einem erneuten Import derselben Liste wird ein früher abgeschnittener Name ersetzt.

Kommt die Meldung „Keine Kontakte erkannt“, stammt das PDF nicht aus diesem Export.

## 3. Im Alltag

- **Suchen** nach Name, Nummer oder Dienststelle; 📞 ruft an, 💬 öffnet WhatsApp.
- **Kontakt öffnen:** Tippen auf einen Namen öffnet die Kontaktkarte: farbiges Profilbild, Schnellaktionen (Anrufen, SMS, WhatsApp, Favorit), alle Nummern, Dienststellen, Notiz und – mit verbundenem Dienstplan – die **gemeinsamen nächsten Dienste**. Der grüne Hörer in der Liste ruft direkt an.
- **Favoriten:** in der Kontaktkarte auf den Stern „Favorit“ tippen. Favoriten stehen als Kacheln ganz oben.
- **Bedienung wie bei iOS:** nach rechts wischen führt zur vorherigen Seite zurück; erneutes Tippen auf den aktiven Tab bringt dich zur Hauptansicht des Tabs bzw. ganz nach oben – eine aktive Suche wird dabei zurückgesetzt. „Abbrechen“ neben der Suche leert und schließt sie, Enter öffnet bei genau einem Treffer den Kontakt. Über die A–Z-Leiste am rechten Rand springst du in langen Listen direkt zum Buchstaben.
- **Zu Gerätekontakten hinzufügen:** in der Kontaktkarte; erzeugt eine Kontaktdatei (vCard), die iPhone und Android direkt übernehmen. Formulare schließt du mit „Abbrechen“ oder durch Herunterwischen. Die iOS-Textgröße wird übernommen.
- **Nach Dienststelle filtern:** Stammen Kontakte aus mehreren Listen, erscheinen unter der Suche Chips („Alle“, je Dienststelle mit Anzahl). Der Filter wirkt zusammen mit der Suche; erneutes Tippen auf den Tab setzt beides zurück.
- **Doppelte Kontakte:** Einträge mit gleicher Nummer (egal ob `0660…`, `+43 660…` oder `0043 660…`) oder gleichem Namen in anderer Reihenfolge werden erkannt. Ein Hinweis in den Kontakten bzw. *Einstellungen → Daten & Datenschutz → Doppelte Kontakte prüfen* führt zur Übersicht: Namen wählen, „Zusammenführen“ – Nummern, Dienststellen, Notizen und Favorit werden vereint. „Keine doppelten Einträge“ blendet eine Gruppe dauerhaft aus.
- **Design:** unter *Einstellungen → Darstellung* zwischen **Klassisch** (Standard, dunkel mit roten Akzenten) und dem **iPhone-Design** wählen – wie System, hell oder dunkel. Bedienung und Funktionen sind überall gleich.
- **Kontakte** lassen sich auch von Hand anlegen, bearbeiten und löschen; *Einstellungen → Daten & Datenschutz* exportiert alles als JSON-Sicherung.
- Fahrzeuge und andere Einsatzmittel verwaltest du getrennt von den Personen-Kontakten im eigenen Tab – siehe [Einsatzmittel](#4-einsatzmittel).

## 4. Einsatzmittel

Fahrzeuge und andere Einsatzmittel (z. B. ein Kommandofahrzeug, eine Fixstation) verwaltest du getrennt von den Personen-Kontakten im Tab „Einsatzmittel“: eigene Liste, eigene Suche, Hinzufügen über „+“.

Pro Einsatzmittel lassen sich eintragen:

- **Name** (Funkrufname/Bezeichnung, z. B. „RTW Hartberg 1“).
- **Bezirk:** feste Auswahl aus den 17 Rotkreuz-Bezirksstellen der Steiermark.
- **Dienststelle:** Freitext; bereits verwendete Dienststellen werden gemerkt und beim Eintippen als Vorschlag angeboten (sortiert nach Häufigkeit).
- **Kurzwahl-ID:** ein kurzer Code (z. B. „1823“). Diese ID in der Einsatzmittel-Suche eingetippt und mit Enter bestätigt öffnet bei eindeutigem Treffer direkt die Seite des Einsatzmittels – von dort aus einfach den gewohnten Anruf-Button antippen. Eine separate Basisnummer gibt es nicht mehr.

Zusätzlich gibt es auf der Kontakte-Hauptseite, direkt vor den Favoriten in derselben Kachelreihe, eine eigene Kurzwahl-Kachel (nur sichtbar, sobald mindestens ein Einsatzmittel eine ID hat): ID eintippen und mit Enter bestätigen ruft direkt die erste hinterlegte Telefonnummer des passenden Einsatzmittels – ganz ohne Umweg über Suche oder Detailseite.
- **Mehrere benannte Telefonnummern** (z. B. „Diensthandy“, „Fixstation“) – mit Anruf- und WhatsApp-Button wie bei Kontakten.
- **ISSI (Funk):** Rufnummern im BOS-Digitalfunk (TETRA), ebenfalls benannt (z. B. „Mobilfunkgerät“, „Handfunkgerät“). ISSI ist ein eigenes Funknetz, kein Telefonnetz – ein Anruf darüber läuft über das Funkgerät, nicht über dieses Telefon. In der App sind ISSI-Nummern daher reine Anzeige-/Merkwerte zum Antippen-und-Kopieren, kein Anruf-Link.

### ISSI-Baukasten

Ein großer Teil der ISSI-Nummern lässt sich direkt aus Bezirk + Einheitentyp ableiten (z. B. Fixstation, Kommandofahrzeug, Bezirksrettungskommandant, FGG 1–7b). Im ISSI-Bereich des Einsatzmittel-Formulars schlägt „ISSI-Baukasten“ für den oben gewählten Bezirk die passende(n) Nummer(n) vor – zum direkten Übernehmen. Für Bereiche mit mehreren möglichen Fahrzeugen (RTW/SEW, BKTW, BKTW-R, Handfunkgeräte) wird bewusst keine Einzelnummer erfunden, sondern nur der gültige Nummernbereich angezeigt; die konkrete, euch zugewiesene Nummer trägst du selbst ein. Umgekehrt erkennt die App beim Eintippen einer ISSI automatisch, welchem Bezirk und Einheitentyp die Nummer entspricht, und zeigt das als kleinen Hinweis direkt unter dem Feld an.

Wichtig: Die App selbst enthält dafür **keinerlei** Bezirks-, Präfix- oder Rufnummerndaten – das wäre ja genau die nichtöffentliche Information. Der Baukasten bleibt so lange ausgeblendet, bis du ein ISSI-Schema importierst (siehe unten); danach funktioniert er wie beschrieben, rein auf Basis der lokal importierten Daten.

### Exportieren

Unter *Einstellungen → Einsatzmittel → Als JSON exportieren* lässt sich der aktuelle Bestand (alle Einsatzmittel inkl. ISSI, sowie ein geladenes ISSI-Schema) jederzeit wieder als Datei sichern oder auf ein anderes Gerät übertragen – im selben Format, das auch der Import erwartet (siehe unten), also direkt wieder importierbar.

### ISSI importieren

ISSI-Zuordnungen sind meist nicht öffentliche, organisationsinterne Daten – sie gehören nicht ins öffentliche Git-Repository, und auch der App-Quellcode selbst enthält keine davon. Unter *Einstellungen → Einsatzmittel → JSON-Liste importieren* lässt sich daher eine selbst erstellte JSON-Datei einspielen, die ausschließlich lokal auf dem Gerät gespeichert wird:

```json
{
  "einsatzmittel": [
    {
      "name": "RTW Musterbezirk 1",
      "bezirk": "Musterbezirk",
      "dienststelle": "RK Musterbezirk",
      "kurzwahlId": "1823",
      "phones": [{ "label": "Diensthandy", "number": "+43664XXXXXXX" }],
      "issi": [
        { "label": "Mobilfunkgerät", "number": "12345678" },
        { "label": "Handfunkgerät", "number": "87654321" }
      ]
    }
  ],
  "issiSchema": {
    "districts": [{ "name": "Musterbezirk", "mobil": "PPPPPP", "hand": "PPPPPP" }],
    "unitTypes": [
      { "key": "fixstation", "label": "Fixstation Bezirk", "mobilExact": "NN" },
      { "key": "rtwsew", "label": "RTW/SEW", "mobilRange": [11, 49], "handRange": [11, 49] }
    ],
    "special": [
      { "prefix": "PPPPPP", "bezirk": "Landesverband", "geraet": "Handfunkgerät", "offsets": { "NN": "Meldesammelstelle" } }
    ]
  }
}
```

Nur `"name"` ist bei einem Einsatzmittel-Eintrag Pflicht – alle anderen Felder können auch leer sein oder ganz fehlen. Beim (erneuten) Import wird nach Name zusammengeführt: Vorhandenes mit gleichem Namen wird aktualisiert (Nummern nach Bezeichnung + Nummer zusammengeführt statt dupliziert), neue Namen werden angelegt. Mehrfacher Import derselben Datei legt also nichts doppelt an.

Der Schlüssel `"issiSchema"` ist komplett optional und unabhängig von `"einsatzmittel"` – eine Datei kann nur Einsatzmittel, nur ein Schema, oder beides enthalten. `districts` listet Bezirk-Namen mit ihren ISSI-Präfixen, `unitTypes` die Einheitentypen (mit fixer Endung `*Exact` oder einem Bereich `*Range: [von, bis]`), `special` zusätzliche Zuordnungen außerhalb der Bezirks-Systematik (z. B. Landesverband-Funktionen), optional mit `offsets` für einzelne, exakt benannte Endungen. Ein erneuter Import ersetzt ein vorhandenes Schema vollständig; unter *Einstellungen → Einsatzmittel* lässt es sich auch separat wieder entfernen, ohne die Einsatzmittel-Liste anzutasten.

## 5. Optional: Dienstplan verbinden

Wer nur das Telefonbuch nutzt, kann hier aufhören. Ohne verbundenen Kalender ist der Dienstplan in der App komplett ausgeblendet.

### Was du bekommst

Ein Tab **„Dienste“** mit deinen kommenden Diensten aus dem Online Dienstplan: Datum, Zeit, Fahrzeug/Titel, Ort und die **eingeteilten Kollegen** – direkt mit 📞- und 💬-Button, sofern sie im Telefonbuch stehen. Die Kollegen werden unabhängig von Namensreihenfolge, Groß-/Kleinschreibung, Umlautschreibweise (ä/ae) und Titeln (Mag., Ing., …) gefunden. Ist der Dienstplan verbunden, startet die App direkt in diesem Tab.

Dienste sind nach Fahrzeug farbig markiert (z. B. RTW rot, KTW blau, NEF orange), „Heute“, „Morgen“ und „Läuft gerade“ heben sich farbig ab. **Kollegen antippen** öffnet ihr Profil. Steht jemand noch nicht im Telefonbuch, legt **„+ Anlegen“** den Kontakt mit dem Namen aus dem Dienstplan an – nur noch die Nummer eintragen, und die Person erscheint sofort mit Anruf- und WhatsApp-Button.

Optional öffnet ein Button **„Dienstplan ↗“** in jeder Dienstkarte den Tag im Online Dienstplan (siehe [Dienststellen](#dienststellen--links-ins-online-dienstplan)).

### Warum ein Cloudflare Worker?

Der Online Dienstplan stellt deinen Dienstplan als privaten Kalenderlink (`…/Calendar/…/Private.ics`) bereit. Browser dürfen diesen aber nicht direkt aus einer Web-App abrufen, weil der Server keine Freigabe dafür sendet (CORS). Das gilt für **alle** Browser gleichermaßen – Safari, Chrome, Firefox, Samsung Internet, auf iPhone wie auf Android –, da die Regel vom Server vorgegeben und von jedem Browser durchgesetzt wird. Ein kleiner, kostenloser **Cloudflare Worker** holt den Kalender daher serverseitig und gibt ihn nur an dich weiter.

So bleibt dein Kalender geschützt:

- Der private Kalenderlink liegt **nur** als verschlüsseltes Secret `ICS_URL` im Worker – nicht im Code, nicht im Repository, nicht in der App.
- Der Worker ruft ausschließlich diese eine Adresse ab (kein offener Proxy).
- Zugriff nur mit deinem zufälligen **Zugangsschlüssel** (Secret `ACCESS_TOKEN`, mind. 32 Zeichen), den du selbst in der App einträgst. Die Herkunftsprüfung (`ALLOWED_ORIGINS`) kommt nur zusätzlich dazu.
- Der Worker loggt nichts; Fehlermeldungen enthalten weder Link noch Schlüssel.

> Warum kein Cloudflare-Login (Access)? Der arbeitet mit Cookies, die Safari bei Abrufen aus einer anderen Domain blockiert – in der Home-Bildschirm-App wäre das unzuverlässig. Ein langer Zufallsschlüssel ist hier die robustere Wahl. Den Schalter „Protect with Cloudflare Access“ daher **aus** lassen.

### Einrichtung Schritt für Schritt

Alles geht im Browser, auch am Handy; keine eigene Domain nötig.

1. **Konto:** kostenlos auf [dash.cloudflare.com](https://dash.cloudflare.com) anlegen. Beim ersten Worker wird eine Adresse `<name>.workers.dev` vergeben.
2. **Worker anlegen:** *Workers & Pages → Erstellen → Worker → „Hello World“*, Name `rktel-dienstplan` → *Bereitstellen*.
3. **Code einfügen:** *Edit code* → den Inhalt von [`worker/src/index.js`](worker/src/index.js) vollständig einfügen → *Deploy*.
4. **Zugangsschlüssel erzeugen:** in RKTel unter *Einstellungen → Dienstplan → „Neuen Schlüssel erzeugen“* (wird kopiert).
5. **Variablen und Secrets** (*Settings → Variables and Secrets → Add*):
   - `ICS_URL` – Typ **Secret** – dein privater Kalenderlink aus dem Online Dienstplan
   - `ACCESS_TOKEN` – Typ **Secret** – der Schlüssel aus Schritt 4
   - `ALLOWED_ORIGINS` – Text – Adresse der App, z. B. `https://vitushg.github.io`
   - `UPSTREAM_HOST` – Text – der Servername aus deinem Kalenderlink (der Teil zwischen `https://` und dem ersten `/`)
6. **Logs aus:** *Settings → Observability* → Workers Logs deaktivieren. Unter *Domains & Routes* `workers.dev` aktiv lassen, Preview URLs deaktivieren.
7. **In RKTel verbinden:** *Einstellungen → Dienstplan* → Worker-Adresse (`https://rktel-dienstplan.<name>.workers.dev`) und Schlüssel eintragen → *Speichern & laden*.
8. **Prüfen:** `https://rktel-dienstplan.<name>.workers.dev/dienstplan.ics` im Browser muss `{"error":"unauthorized"}` zeigen.

Per Kommandozeile geht es alternativ im Ordner `worker/` mit `npx wrangler secret put ICS_URL`, `npx wrangler secret put ACCESS_TOKEN` und `npx wrangler deploy` (Konfiguration in `worker/wrangler.toml`).

**Schlüssel wechseln:** neuen Schlüssel erzeugen → Secret `ACCESS_TOKEN` im Worker ersetzen → in der App eintragen. Der alte ist sofort ungültig.

### Aktualisieren

Der Dienstplan wird geladen, wenn du die App öffnest oder wieder in den Vordergrund holst (höchstens alle 5 Minuten), mit dem **Aktualisieren-Symbol ↻** oben rechts oder indem du auf der Dienste-Seite **von oben nach unten ziehst**. Ohne Verbindung bleibt der zuletzt geladene Stand mit Hinweis sichtbar. Es gibt keine Hintergrundabfragen und keine Benachrichtigungen.

### Dienststellen & Links ins Online Dienstplan

Damit „Dienstplan ↗“ erscheint, braucht RKTel die **ID** der Dienststelle. Eintragen unter *Einstellungen → Dienstplan → Dienststellen* im Bereich „Neue Dienststelle“: Name, ID und optional Ausnahmeregeln. Zum Bearbeiten oder Löschen eine eingetragene Dienststelle antippen.

**Woher kommt die ID?** Im Online Dienstplan auf der **Startseite** in den **Tagesdienstplan** der Dienststelle klicken und auf die Adresszeile schauen – die Zahl ganz am Ende ist die ID:

![Adresszeile des Online Dienstplans mit markierter Dienststellen-ID am Ende](docs/dienststellen-id-url.png)

**Zuordnung von Ort zu Dienststelle:**

- Der Ort eines Dienstes wird mit dem Dienststellennamen verglichen; „RKZ“ und „West“ werden ignoriert („MINA RKZ“ → „MINA“), ebenso Groß-/Kleinschreibung und Akzente. Bei langen Namen wie „1 RKHE 05 - Sanitätshilfsstelle (SanHiSt)“ passen auch „Sanitätshilfsstelle“ und „SanHiSt“.
- **Ausnahmeregeln:** Passt die automatische Zuordnung nicht, trägst du bei der Dienststelle weitere Ortsbezeichnungen ein, z. B. „MINA West“ für die Dienststelle „MINA“. Ausnahmeregeln haben immer Vorrang.
- Ist die Zuordnung nicht eindeutig, erscheint kein Button – lieber kein Link als ein falscher.

Mehrere Dienststellen lassen sich auch als JSON importieren (wird mit vorhandenen zusammengeführt):

```json
{
  "abteilungen": [
    { "name": "MINA", "deptId": "57", "aliases": ["MINA West"] },
    { "name": "1 RKHE 05 - Sanitätshilfsstelle (SanHiSt)", "deptId": "276" }
  ]
}
```

Alternativ wird auch eine Liste unter dem Schlüssel `"dienststellen"` akzeptiert, bei der jede Ortsbezeichnung ein eigener Eintrag ist (z. B. ein Export aus einem anderen System). Mehrere Einträge mit gleicher `deptId` gehören dann zur selben Dienststelle – der kürzeste Name wird übernommen, die übrigen werden automatisch zu Aliasen. Weitere Felder wie `"address"` werden ignoriert:

```json
{
  "dienststellen": [
    { "name": "MINA", "deptId": "57", "address": "Münzgrabenstraße 151, 8010 Graz" },
    { "name": "MINA West", "deptId": "57", "address": "Straßganger Straße 384, 8054 Graz" }
  ]
}
```

Der Link öffnet den Tag des Dienstbeginns; im Online Dienstplan musst du angemeldet sein. Auf **iPhone/iPad** öffnet er standardmäßig Safari statt des eingebetteten App-Fensters, damit die Anmeldung erhalten bleibt (inoffizielles iOS-Schema `x-safari-https://`, ab iOS 17; abschaltbar unter *Einstellungen → Dienstplan*).

### Grenzen des kostenlosen Cloudflare-Tarifs

- 100.000 Anfragen pro Tag – bei persönlicher Nutzung praktisch unerreichbar. Bei Überschreitung zeigt die App bis zum Reset (00:00 UTC) den gespeicherten Stand.
- 10 ms Rechenzeit pro Anfrage; das Warten auf den Dienstplan-Server zählt nicht, ausgewertet wird am Handy. Kalender über 5 MB lehnt der Worker ab.
- Sollte der Dienstplan-Server Cloudflare-Adressen blockieren, meldet die App „Dienstplan-Server meldet einen Fehler“ – das ließe sich kostenlos nicht umgehen.
- `workers.dev`-Adressen sind öffentlich erreichbar; geschützt ist der Kalender allein durch den Schlüssel (daher mindestens 32 zufällige Zeichen).

## 6. Daten & Sicherheit

**Kurz gesagt:** RKTel kann grundsätzlich ohne Bedenken genutzt werden – es zeigt dir nur Daten, die du im Online Dienstplan ohnehin sehen darfst, und behält sie auf deinem Gerät. Weil es sich aber um Kontaktdaten und Dienstzeiten deiner Kolleginnen und Kollegen handelt, geh damit genauso sorgsam um wie mit der Original-Telefonliste.

Was RKTel dafür tut:

- Kontakte, Einsatzmittel (inkl. ISSI), Einstellungen und Dienstplandaten liegen **nur lokal** auf dem Gerät (Browser-Speicher). Es gibt keine Analyse- oder Tracking-Skripte und keinen Server, der diese Daten sieht.
- Einzige Verbindung nach außen ist – falls eingerichtet – der Abruf deines Dienstplans über **deinen eigenen** Worker. Zwischengespeichert werden nur die kommenden Termine (max. 1 Jahr), nie der vollständige Kalender.
- Der Offline-Speicher der App enthält nur App-Dateien, nie Kalenderdaten.

Was du tun solltest:

- Handy mit Code/Biometrie sperren.
- Telefonlisten-PDFs, JSON-Exporte (inkl. einer ISSI-Importdatei), den privaten Kalenderlink und den Zugangsschlüssel nicht weitergeben.
- Interne Vorgaben zum Umgang mit Mitarbeiterdaten gelten auch hier.
- Bei Gerätewechsel oder Ausscheiden die Daten löschen: *Einstellungen → Dienstplan → „Zugang entfernen“* und *Einstellungen → Daten & Datenschutz → „Alle Kontakte löschen“*. Bei Verdacht, dass Schlüssel oder Kalenderlink in fremde Hände geraten sind, den Schlüssel wechseln und – falls möglich – den Kalenderlink im Online Dienstplan neu erzeugen.

Hinweis iOS: Daten einer Home-Bildschirm-App bleiben erhalten. Bei reiner Nutzung im Safari-Tab kann iOS lokale Daten nach längerer Nichtnutzung löschen.

---

## Für Entwickler

Statische Dateien ohne Build-Schritt, geeignet für GitHub Pages:

- `index.html` – App inkl. eingebettetem [pdf.js](https://mozilla.github.io/pdf.js/) (Apache-2.0)
- `dienstplan.js` – Kalenderverarbeitung, Abruf, Zuordnung von Kollegen und Dienststellen
- `vendor/ical.min.js` – [ical.js](https://github.com/kewisch/ical.js) 2.2.1 (MPL-2.0): Zeitzonen, Wiederholungen, Ausnahmen, Absagen
- `sw.js`, `manifest.json` – Offline-Fähigkeit und Installation
- `worker/` – Cloudflare Worker (`src/index.js`, `wrangler.toml`)

### Von außen zur Suche verlinken

Ein Link mit Parameter `s` öffnet RKTel direkt im Tab „Kontakte“ und füllt die Suche, ein Link mit Parameter `ds` setzt stattdessen den Dienststellen-Filter (dieselben Filter-Chips wie unter der Suche). Beide lassen sich auch kombinieren.

```
https://vitushg.github.io/rktel/?s=Test-Thomas
https://vitushg.github.io/rktel/?ds=MINA
https://vitushg.github.io/rktel/?s=Test-Thomas&ds=MINA
```

- **Leerzeichen:** bitte regulär URL-kodiert übergeben (`Test%20Thomas` bzw. `Test+Thomas`) – das ist eindeutig und lässt echte Bindestriche unangetastet (wichtig z. B. bei „Dipl.-Ing.“ oder Doppelnamen wie „Mustermann-Huber“). Ein Bindestrich wird nicht automatisch durch ein Leerzeichen ersetzt; er zählt nur noch als zusätzliches Trennzeichen, falls der direkte Teilstring-Treffer scheitert (siehe nächster Punkt) – `Test-Thomas` findet also weiterhin denselben Kontakt wie `Test%20Thomas`, aber „Dipl.-Ing.“ bleibt in jedem Fall „Dipl.-Ing.“.
- **`s` – Titel und Reihenfolge:** Findet sich der Suchbegriff nicht direkt als Teilstring (z. B. weil Vor- und Nachname vertauscht sind), wird zusätzlich reihenfolge-, titel- und schreibweisetolerant verglichen – genau wie beim Dienstplan-Kollegenabgleich. `?s=Thomas-Test` findet also auch einen Kontakt, der als „Test Thomas, Prof. Ing. Mag.“ gespeichert ist.
- **`ds` – Dienststelle:** muss (abgesehen von Groß-/Kleinschreibung) einer vorhandenen Dienststelle entsprechen, z. B. „MINA“. Die Filter-Chips existieren ohnehin nur, sobald Kontakte aus mindestens zwei Dienststellen stammen; bei nur einer Dienststelle im Telefonbuch läuft `ds` daher ins Leere – es gäbe ja nichts herauszufiltern.
- **`ds` – per ID verknüpfte Dienststellen:** Sind unter *Einstellungen → Dienstplan → Dienststellen* mehrere Ortsbezeichnungen über dieselbe ID verknüpft (siehe [Dienststellen](#dienststellen--links-ins-online-dienstplan), z. B. „MINA“ = „MINA RKZ“ = „MINA West“), zählt das auch für diesen Filter: `?ds=MINA` findet dann auch Kontakte, die im Telefonbuch unter „MINA RKZ“ oder „MINA West“ einsortiert sind, selbst wenn kein Kontakt wörtlich „MINA“ trägt. Das gilt ebenso beim manuellen Antippen eines Filter-Chips in der App. Die Chips selbst bleiben dabei weiterhin getrennt und zeigen nur ihre eigene Kontaktanzahl an.
- Kennt RKTel die per `ds` übergebene Dienststelle gar nicht (auch nicht über eine ID-Verknüpfung), wird der Wert ersatzweise als normale Suche verwendet (außer es wurde zusätzlich ein eigener `s`-Parameter übergeben).
- Ergibt die Suche/der Filter keinen Treffer, wird trotzdem zu „Kontakte“ gesprungen und der Zustand entsprechend angezeigt („Keine Treffer“) – kein Fehler, kein Absturz.
- Die Parameter werden danach per `history.replaceState` aus der Adresszeile entfernt und bleiben nicht in der Browser-Historie hängen.

## Kontakt

Fragen oder Feedback: vitus[at]duck.com
