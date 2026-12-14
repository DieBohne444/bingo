# BOHNES MINI-BINGO

Ein kleines, browserbasiertes Bingo für Livestreams. Erstelle eine Bingo-Karte mit eigenen Begriffen, binde sie transparent in **OBS Studio** ein und steuere sie bequem vom PC oder Smartphone.

**Direkt starten:** [bingo.diebohne444.de](https://bingo.diebohne444.de)

## Das kann MINI-BINGO

- **Zwei Spielfeldgrößen:** 4×4 oder 5×5.
- **Joker im 5×5-Modus:** Das mittlere Feld zählt automatisch als erfüllt.
- **Eigene Begriffe und Titel:** Begriffe zeilenweise eintragen, Duplikate werden herausgefiltert.
- **Karte mischen oder Reihenfolge übernehmen:** Erzeuge eine zufällige Karte oder verwende die Reihenfolge deiner Liste.
- **Bingo-Erkennung:** Reihen, Spalten und Diagonalen werden erkannt und hervorgehoben. Bei mehreren Treffern gibt es passende Banner und Konfetti.
- **Design anpassen:** Verschiedene Farb-Themes, eigene Farbe und einstellbare Schriftgröße.
- **Vorlagen:** Eigene Bingo-Vorlagen im Browser speichern, laden und löschen.
- **Darkmode und Lightmode:** Für das Steuerungsmenü.
- **Fernsteuerung:** Die Karte lässt sich live von einem zweiten Gerät aus bedienen.

## Schnellstart

1. Öffne [bingo.diebohne444.de](https://bingo.diebohne444.de).
2. Wähle **4×4** oder **5×5**.
3. Passe Titel, Begriffe und Design an.
4. Klicke auf **„Zufällig mischen“** oder **„Begriffsliste übernehmen“**.
5. Markiere während des Streams die passenden Felder einfach per Klick.

Du brauchst keine Installation und kein Benutzerkonto. Das MINI-BINGO läuft direkt im Browser.

## Einbindung in OBS Studio

1. Richte deine Bingo-Karte im Browser ein.
2. Klicke auf **„OBS-Link kopieren“**.
3. Öffne OBS Studio und füge eine neue **Browser-Quelle** hinzu.
4. Füge den kopierten OBS-Link als URL ein.
5. Als Startgröße kannst du **520 × 600 Pixel** verwenden. Passe Breite und Höhe bei Bedarf an dein Szenenlayout an.

Der OBS-Link öffnet die Karte im Overlay-Modus: Das Steuerungsmenü wird ausgeblendet und der Hintergrund ist transparent. So kannst du die Karte über dein Stream-Bild legen.

Die Karte bleibt mit der Steuerungsseite synchronisiert. Änderungen wie Markierungen, Mischen, Titel oder Design werden übertragen, solange die Verbindung besteht.

## Fernsteuerung per Smartphone oder Zweitgerät

Du kannst die Karte auf dem Stream-PC in OBS anzeigen lassen und sie gleichzeitig von einem anderen Gerät steuern:

1. Öffne MINI-BINGO auf dem Gerät, mit dem du die Karte verwalten möchtest.
2. Richte deine Karte ein.
3. Klicke auf **„Fernsteuerungs-Link kopieren“**.
4. Sende diesen Link an dein Smartphone oder öffne ihn dort.
5. Lass den OBS-Link in deiner OBS-Browser-Quelle geöffnet.

Markierungen und Änderungen werden über die Live-Verbindung zwischen den Geräten synchronisiert. Beide Geräte benötigen eine Internetverbindung.

### Wichtig: Links nicht verwechseln

- **OBS-Link:** Für die Browser-Quelle in OBS. Er zeigt die Karte im Overlay-Modus und ist zum Anzeigen gedacht.
- **Fernsteuerungs-Link:** Für dein Steuerungsgerät. Er enthält einen geheimen Zugriffsschlüssel und ermöglicht die Bedienung der Karte.

Behandle den Fernsteuerungs-Link wie ein Passwort und teile ihn nur mit Personen, denen du die Steuerung anvertrauen möchtest. Wer den Link besitzt, kann die Bingo-Karte beeinflussen.

## Vorlagen und gespeicherte Einstellungen

Eigene Vorlagen kannst du über das Vorlagen-Menü speichern, laden und löschen. Sie enthalten unter anderem Titel, Begriffe, Spielfeldgröße, Farbe und Schriftgröße.

Die Vorlagen werden im **lokalen Speicher deines Browsers** abgelegt. Sie stehen deshalb nicht automatisch auf anderen Geräten oder in einem anderen Browser zur Verfügung.

## Wenn etwas nicht funktioniert

- **OBS zeigt keine aktuelle Karte:** Prüfe, ob der OBS-Link verwendet wird und die Browser-Quelle geladen ist.
- **Fernsteuerung synchronisiert nicht:** Prüfe die Internetverbindung auf beiden Geräten und lade die Seiten gegebenenfalls neu.
- **Vorlage fehlt auf einem anderen Gerät:** Vorlagen werden lokal im jeweiligen Browser gespeichert und nicht zwischen Geräten synchronisiert.
- **PeerJS-Verbindung kommt nicht zustande:** Die Live-Synchronisation benötigt eine Internetverbindung und den Zugriff auf die eingebundene PeerJS-/Verbindungsinfrastruktur.

## Technik

BOHNES MINI-BINGO ist eine kleine statische Web-Anwendung mit HTML, CSS und JavaScript. Die Seite wird ohne eigenes Backend über GitHub Pages bereitgestellt. Für die geräteübergreifende Live-Synchronisation kommt [PeerJS](https://peerjs.com/) zum Einsatz.

Der normale Kartenbetrieb und die lokalen Vorlagen benötigen kein Benutzerkonto. Die Live-Synchronisation zwischen Geräten ist dagegen auf eine funktionierende Internetverbindung angewiesen.

---

Ein kleines Hobby-Projekt für den Stream – viel Spaß beim BINGO! 🎉
