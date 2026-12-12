# 🎲 OBS MINI-BINGO Overlay & Steuerung

Ein interaktives, browserbasiertes Bingo-Overlay für Livestreams (OBS Studio, Streamlabs etc.) mit integrierter Echtzeit-Fernsteuerung über Browser oder Smartphone – komplett ohne Backend-Server.

##  Hauptfunktionen & Features

### OBS-Integration & Live-Synchronisation
* **Nahtloser OBS-Modus:** Blendet das gesamte Steuerungsmenü aus und schaltet den Hintergrund vollständig transparent – ideal als OBS-Browser-Quelle.
* **Echtzeit-Sync:** Änderungen an der Karte (Klicks, Mischen, Titel, Farbe, Schriftgröße) werden sofort über WebRTC (PeerJS) an OBS übertragen – auch geräteübergreifend (z. B. Steuerung per Smartphone am Stream-PC).
* **Teilbare URL-States:** Kartentitel, Begriffe, Spielfeldgröße, Schriftgröße, Farbe und Raum-ID werden direkt in den generierten OBS- und Fernsteuerungs-Links kodiert.
* **Diskretes OBS-Menü:** Im OBS-Modus erscheint beim Hovern in der oberen rechten Ecke ein kleines Zahnrad-Symbol, um bei Bedarf direkt ins Konfigurationsmenü zurückzukehren.

### Spielfeld & Gameplay
* **Flexible Spielfeldgröße (4×4 & 5×5):** Wechsel per Klick zwischen einem klassischen **4×4-Raster** (16 Begriffe, 10 Gewinnlinien) und einem **5×5-Raster** (24 Begriffe + Joker, 12 Gewinnlinien).
* **Automatischer Joker (5×5-Modus):** Das mittlere Feld wird im 5×5-Modus automatisch als **★ JOKER ★** festgelegt und zählt unsichtbar als abgehakt, ohne durch ein X verdeckt zu werden.
* **X-Markierungen:** Anklickbare Felder werden mit einem animierten, schwarzen X markiert.
* **Automatische Bingo-Erkennung:** Erkennt Reihen, Spalten und Diagonalen automatisch, hebt Gewinnlinien farblich hervor und löst Konfetti sowie dynamische Banner (*BINGO!*, *DOPPEL-BINGO!*, *FULL HOUSE!*) aus.

### Anpassung & Verwaltung
* **Custom Schriftgröße:** Stufenlose Anpassung der Wortgröße auf den Kacheln per Schieberegler oder direkter Pixel-Eingabe (`8px`–`36px`) inklusive *Auto*-Reset.
* **Individuelles Farb-Design:** 6 vordefinierte Farb-Themes (Rot, Lila, Blau, Grün, Gold, Carbon) sowie ein freier Farbwähler inklusive automatischer Schattierungsberechnung für Rahmen und Text.
* **Eigener Kartentitel & Begriffspool:** Frei wählbarer Kartentitel und eigene Begriffslisten (1 Begriff pro Zeile) mit automatischer Duplikat-Filterung und Live-Zähler.
* **Vorlagen-System (Presets):** Speichern, Laden und Löschen eigener Bingo-Vorlagen im lokalen Browser-Speicher (`localStorage`), inkl. integrierter Dashcam-/Verkehrs-Standardvorlage.
* **Darkmode & Lightmode:** Umschaltbare Benutzeroberfläche für das Steuerungs-Panel mit automatischer Erkennung der Systemeinstellung.

### Einbindung in OBS Studio

1. Öffne die `index.html` im Browser (oder über GitHub Pages).
2. Passe Titel, Spielfeldgröße, Farbe und Begriffe an und klicke auf **„Zufällig mischen“**.
3. Klicke auf **„🔗 OBS-Link kopieren“**.
4. Füge in OBS Studio eine neue **Browser-Quelle** hinzu, füge den kopierten Link ein und stelle die Größe auf **Breite: `520`**, **Höhe: `600`**.
5. Sobald die Statusanzeige im Browser auf **„OBS / Gerät live“** springt, ist die Live-Verbindung aktiv.
