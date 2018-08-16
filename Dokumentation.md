# anythingSlider
Ein jQuery Slider für moziloCMS

## Funktionalität
Das anythingSlider Plugin generiert eine navigierbare Slideshow verschiedener Übergangseffekte aus beliebigem Inhalt. Normaler Text, HTML und Mozilosyntax können verwendet werden.

## Vorraussetzungen
Folgende Vorraussetzungen sind für das anythingSlider Plugin notwendig:
- moziloCMS ab Version 2.0
- Aktiviertes Javascript im Browser

## Download
[anythingSlider-master.zip](https://github.com/devmount-mozilo/anythingSlider/archive/master.zip) [~242 KB]

## Installation

#### moziloCMS Installer
Das Plugin kann im moziloCMS Backend unter _Plugins_ installiert werden. Dazu die gepackte Plugindatei auswählen (.zip-Datei mit exakt dem gleichen Namen wie das Plugin selbst) und mit _Install_ bestätigen. Das jetzt aufgeführte anythingSlider Plugin kann nun aktiviert und konfiguriert werden.

#### Manuell
Zur manuellen Installation des Plugins, wird ein Serverzugang wie FTP oder SSH benötigt.
- Die .zip-Datei entpacken und den Ordner anythingSlider in das Pluginverzeichnis: `<moziloroot>/plugins/` von Mozilo hochladen.
- Ordner- und Dateirechte (chmod) auf 777 für Ordner und 666 für Dateien setzen.
- Im Backend unter Plugins das jetzt aufgeführte anythingSlider Plugin aktivieren und die gewünschte Konfiguration setzen.

## Pluginsyntax

    {anythingSlider|<id>|<conf>|<content>}

Gibt den anythingSlider zurück.

1. Parameter `<id>`:
Ein eindeutiger Name für den Slider (wichtig, sobald mehrere Slider auf einer Inhaltsseite oder im Template eingebunden sind).
2. Parameter `<conf>`:
Die Slider-Konfiguration. Offiziell sind 59 Einzelkonfigurationen möglich, die detaillierte Dokumentation der Entwickler gibt es auf github: https://github.com/CSS-Tricks/anythingSlider/wiki/Setup#wiki-options
3. Parameter `<content>`:
Der Inhalt des Sliders. Einzelne Slides werden durch | getrennt. Es können beliebige Inhaltselement benutzt werden.

## Administratoreinstellungen
Folgende Administratoreinstellungen sind für dieses Plugin möglich:
#### Größe
- _Feste Breite in px_:
Hier kann für alle Slider eine feste, inhaltsunabhängige Breite definiert werden.
- _Feste Höhe in px_:
Hier kann für alle Slider eine feste, inhaltsunabhängige Höhe definiert werden.

## Beispiel 1

    {anythingSlider|beispielslider1|
    theme : "cs-portfolio",
    mode : "horizontal",
    resizeContents : true
    |
    Weit hinten, hinter den Wortbergen, fern der Länder Vokalien und Konsonantien leben die Blindtexte. Abgeschieden wohnen Sie in Buchstabhausen an der Küste des Semantik, eines großen Sprachozeans. Ein kleines Bächlein namens Duden fließt durch ihren Ort und versorgt sie mit den nötigen Regelialien.
    |
    [bild|@=Develop/moziloCMS/Plugins:anythingSlider_test.jpg=@]
    |
    [bildlinks|@=Develop/moziloCMS/Plugins:anythingSlider_small_test.jpg=@][html|<div style="width:350px; float:right;">Weit hinten, hinter den Wortbergen, fern der Länder Vokalien und Konsonantien leben die Blindtexte. Abgeschieden wohnen Sie in Buchstabhausen an der Küste des Semantik, eines großen Sprachozeans. Ein kleines Bächlein namens Duden fließt durch ihren Ort und versorgt sie mit den nötigen Regelialien. Es ist ein paradiesmatisches Land, in dem einem gebratene Satzteile in den Mund fliegen. Nicht einmal von der allmächtigen Interpunktion werden die Blindtexte beherrscht.</div>]
    }

Ausgabe:

![anythingslider](https://cloud.githubusercontent.com/assets/5441654/24381015/72493cae-134e-11e7-97a6-8ca15464d6aa.gif)

## Beispiel 2

    {anythingSlider|beispielslider3|
    theme : "construction",
    mode : "vertical",
    resizeContents : true,
    |
    Weit hinten, hinter den Wortbergen, fern der Länder Vokalien und Konsonantien leben die Blindtexte.

    Abgeschieden wohnen Sie in Buchstabhausen an der Küste des Semantik, eines großen Sprachozeans. Ein kleines Bächlein namens Duden fließt durch ihren Ort und versorgt sie mit den nötigen Regelialien.
    |
    [bild|@=Develop/moziloCMS/Plugins:anythingslider_test.jpg=@]
    |
    [bildlinks|@=Develop/moziloCMS/Plugins:anythingslider_small_test.jpg=@][html|<div style="width:250px; float:right;">Weit hinten, hinter den Wortbergen, fern der Länder Vokalien und Konsonantien leben die Blindtexte. Abgeschieden wohnen Sie in Buchstabhausen an der Küste des Semantik, eines großen Sprachozeans. Ein kleines Bächlein namens Duden fließt durch ihren Ort und versorgt sie mit den nötigen Regelialien.</div>]
    }

Ausgabe:

![anythingslider2](https://cloud.githubusercontent.com/assets/5441654/24381099/ce7623de-134e-11e7-8f7b-ccf24dd5435e.gif)

## Lizenz
Das Plugin steht unter der GNU General Public License (GPL) v3. Jegliche Hinweise auf Autor und Urheber müssen erhalten bleiben.

## Sonstiges

#### Quellen
Das Plugin basiert auf dem Anything Slider: anythingSlider jQuery Plugin von Chris Coyier.  
http://css-tricks.com/anythingSlider-jquery-plugin/  
https://github.com/CSS-Tricks/anythingSlider

Bildquelle für Beispielbild:  
http://windows.microsoft.com/de-de/windows/wallpaper

#### Sprachen
Frontend: Deutsch, Englisch  
Backend: Deutsch, Englisch

---

Falls dir dieses Plugin gefällt — ich freue mich immer über eine kleine Unterstützung:

<p align="center">
  <a href="https://www.buymeacoffee.com/devmount" target="_blank">
  <img alt="Spendiere mir einen Kaffee" title="Spendiere mir einen Kaffee" src="https://user-images.githubusercontent.com/5441654/44213163-60a91100-a16d-11e8-9d5d-7d862cae7b7c.png">
  </a>
</p>