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
url: https://storyhunt.de/
ended: no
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

