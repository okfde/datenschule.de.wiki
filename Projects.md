## Neues Projekt anlegen

Erstelle eine Text-Datei im Ordner 

**_projects** 

mit dem Namensformat

**[Datei-Titel].md**

Der Datei-Titel darf keine Umlaute, Emojis oder ähnliches enthalten, aus Kleinbuchstaben bestehen und anstelle von Leerzeichen muss das Minus "-" verwendet werden.

Beispiel: **_projects/mein-projekt.md**

Am Anfang in der Datei muss ein Textblock mit den Metainformationen, dann folgt der Inhalt.

## Bilder

Das Titelbild für das Projekt soll in den Pfad 
**files/projects/**
gelegt und zu git hinzugefügt werden. Alternativ kann man sie im entsprechenden Pfad direkt über GitHub hochladen über "Upload files" (Knopf rechts oben). Die Bilder können dann in Metainformationen als ein Hauptbild oder im Text verwendet werden. (siehe unten)

Keine zu großen Dateien (maximal 1 MB) hochladen, bitte bedenke dass die Projekte auch über langsame Mobilverbindungen gelesen werden.

## Projekt-Metainformationen

Die Metainformation müssen am Anfang der Datei stehen und von zwei Zeilen mit "---" umschlossen werden.
```
---
title: Storyhunt.de
picture:
  src: /files/projects/storyhunt_flyer.png
  title: Storyhunt.de
  license: Wird in einer Zeile unter dem Bild angezeigt
  license_url:
subtitle_en: "The Story Hunt: Uncover the EU"
topics_en:
  - data expedition
  - finance data
  - subsidies  
subtitle: "The Story Hunt: Uncover the EU"
topics:
  - Data Expedition
  - Finanzdaten
  - Subventionen
text: |- 

    ### Lorem Ipsum als Marksdown...
text_en: |-

    ### Lorem Ipsum in English als Markdown
---
```
### title
Der Title des Projektes wird in der Projektübersicht in der Mitte des Vorschaubildes angezeigt

### picture src
Die (relative) Pfad des Bildes

z.B. `/files/projects/dateiname.png`

Bitte _nicht_ die volle Adresse angeben (http:/datenschule.de/files/projects/dateiname.png), da sonst bei https://datenschule.de die Datei eben nicht über https übertragen wird.

### picture title
Dieser Text wird beim Mouse-Over gezeigt und blinden Menschen vorgelesen.

Bitte _nicht_ nur den Dateinamen z.B. "OERcamp-Logo-300px.jpeg" eintragen, sondern eine kurze Beschreibung was auf dem Bild zu sehen ist z.B. `"OERCamp Logo"`.

### picture license
Wird in einer Zeile unter dem Bild angezeigt, kann Markdown enthalten.

### picture license_url
URL zur angegeben Lizenz

### subtitle
Kurztext der unter dem Projektbild in der Übersicht angezeigt wird.

### subtitle_en
Übersetzung des Kurztexts in Englisch

### topics
Auflistung der Themen das Projektes. Jeder Auflistungspunkt beginnt immer mit "-"

### topics_en
Übersetzung der Themen

### text
Der Text der auf der Detailseite angezeigt wird, kann Markdown enthalten

### text_en
Die Übersetzung des Textes für die Projektseite
