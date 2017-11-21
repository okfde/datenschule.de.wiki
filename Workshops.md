## Neuen Workshop anlegen

Erstelle eine Text-Datei im Ordner 

**_workshops** 

mit dem Namensformat

**[Datei-Titel].md**

Der Datei-Titel darf keine Umlaute, Emojis oder ähnliches enthalten, aus Kleinbuchstaben bestehen und anstelle von Leerzeichen muss das Minus "-" verwendet werden.

Beispiel: **_workshops/mein-workshop.md**

Am Anfang in der Datei muss ein Textblock mit den Metainformationen, dann folgt der Inhalt.

## Bilder

Das Titelbild soll in den Pfad 
**files/projects/workshops**
gelegt und zu git hinzugefügt werden. Alternativ kann man sie im entsprechenden Pfad direkt über GitHub hochladen über "Upload files" (Knopf rechts oben). Die Bilder können dann in Metainformationen als ein Hauptbild oder im Text verwendet werden. (siehe unten)

Keine zu großen Dateien (maximal 1 MB) hochladen, bitte bedenke dass die Projekte auch über langsame Mobilverbindungen gelesen werden.

## Testimonial-Metainformationen

Die Metainformation müssen am Anfang der Datei stehen und von zwei Zeilen mit "---" umschlossen werden.
```
---
layout: workshop
title: Excel Magic
title_en: Excel/ LibreOffice-Magic
slogan: Tipps für die einfache Analyse & Visualisierung von Daten
sloagan_en: Tips for working with Excel / LibreOffice
text_short: >
    Viele Organisationen nutzen täglich Excel oder Libre Office für 
    Projektplanungen, Analysen & Recherchen. Mit einigen Tricks lassen sich 
    viele Abläufe vereinfachen und Datensätzen tiefer analysieren...
text_short_en: >
    Many organisations use Excel or Libre Office for project planning, analysing 
    or research in their daily work. A few tricks help to simplify  many tasks, 
    and analyse datasets more thoroughly.
text_long: >
    Viele gemeinnützige Organisationen nutzen täglich Excel oder die freie 
    Software Libre Office für die Projektplanung, Recherche und Budgetierung.<br/><br /> 
    Mit vielen einfachen Tipps und Tricks kann man mit den etablierten 
    Programmen viel mehr anstellen: bspw. externe Tabellen aus Webseiten 
    importieren, Pivot-Funktionen für einen besseren Daten-Überblick nutzen, 
    erhobene Umfragedaten analysieren und Visualisierungen für den Projektbericht anlegen. 
    Dabei spart man nicht nur Zeit, sondern erledigt viele kleine Aufgaben direkt im Team.<br /><br />
    In diesem Workshop erweiterst du deine Excel/ LibreOffice -Kenntnisse um nützliche Funktionen für deine alltägliche Arbeit. 
    Du lernst, wie man Daten in Tabellenform richtig befragt, um daraufhin kleinere Analysen und Visualisierungen zu erarbeiten.
text_long_en: >
    Many non-profit organisations use Excel or free software such as Libre Office for project planning, researching and budgeting in 
    their daily work. <br /><br />   
    With some easy tricks and hints you can get a lot more out of these well-known programs such as: Importing tables from websites 
    directly into spreadsheets, using pivot-tables to get an overview of your dataset and analysing and visualising survey data 
    for a project report. You not only save time but can also distribute tasks easily within your team. <br /><br />
    This workshop enhances your Excel/Libre-Office skills for your daily work. You will learn, how to question table data correctly to 
    do your own (small) analyses and visualizations. <br /><br />
tags:
    - Excel
    - Libre-Office
    - Datenanalyse
tags_en:
    - Excel
    - Libre-Office
    - data analysis
learning_goals:
    - Datensätze einfach analysieren
    - Abläufe mit Formeln vereinfachen
learning_goals_en:
    - analysing datasets easily
    - simplify tasks with formula
image:
  src: /files/workshops/excel-magic.jpg
  license: whatever
trainer:
   - Helene Hahn
   - Moritz Neujeffski
curriculum_disclaimer: >
    Für jeden Workshop setzen wir einen Fokus zu Themen wie: Parteispenden & Nebentätigkeiten, Umweltverschmutzung, Menschenrechte oder 
    Armut. Gerne passen wir das Thema vorab auch an Deine Bedürfnisse an.
curriculum:
    -
        name: Daten sauber einlesen
        duration: 30
        content:
            - xls. und csv-Dateien importieren
            - Spaltentypen auswählen
            - Trennzeichen für den Import anpassen
            - "HTML-Dokumente importieren: mit html-import"
            - Text in Spalten aufteilen
    [...]
curriculum_en:
    -
        name: ENGLISH VERSION!!!!
        duration: 30
        content:
            - xls. und csv-Dateien importieren
            - Spaltentypen auswählen
            - Trennzeichen für den Import anpassen
            - HTML-Dokumente importieren: mit html-import
            - Text in Spalten aufteilen
prequisites:
  - Laptop
  - installiertes Tabellenkalkulationsprogramm (Excel, Open Office, Libre Office etc.)
ressources:
    -
        name: "Lernmaterial: DS-Datenanalyse"
        link: "http://link.com"
    -
        name: "Lehrmaterial: DS-Pivottabellen (Excel & Google-Sheets)"
        link: "http://link.com"
    -
        name: Datenanalyse von Kopf bis Fuß
        link: "https://www.oreilly.de/buecher/120211/9783897219595-datenanalyse-von-kopf-bis-fu%C3%9F.html"
ressources_en:
    -
        name: ENGLISH!!!!
        link: "http://link.com"
    -
        name: "Lehrmaterial: DS-Pivottabellen (Excel & Google-Sheets)"
        link: "http://link.com"
    -
        name: Datenanalyse von Kopf bis Fuß
        link: "https://www.oreilly.de/buecher/120211/9783897219595-datenanalyse-von-kopf-bis-fu%C3%9F.html"
register_link: "http://eventbrite.com"
duration: 5 Stunden
costs: 600
level: Einsteiger/innen
level_en: Beginner
---
```
### layout
gibt an, dass die Seite als Workshopseite gerendert wird.

### title
Der Titel des Workshops wird in der Übersichts- und der Detailseite angezeigt

### title_en
Übersetzung des Titels

### slogan
Untertitel des Workshops

### slogan_en
Übersetzung des Untertitels

### text_short
Kurztext der auf der Übersichtsseite angezeigt wird

### text_short_en
Übersetzung des Kurztextes

### text_long
Lange version der Workshopbeschreibung der auf der Detailseite angezeigt wird

### text_long_en
Übersetzung der langen Beschreibung des Workshops

### tags
Kategorisierung des Workshops. Jeder Eintrag beginnt mit einem "-"

### tags_en
Übersetzung der Kategorien

### learning goals
Die Lernziele des Workshops. Jeder Eintrag beginnt mit einem "-"

### learning_goals_en
Übersetzung der Lernziele

### image src
Die (relative) Pfad des Bildes

z.B. `/files/testimonials/dateiname.png`

Bitte _nicht_ die volle Adresse angeben (http:/datenschule.de/files/testimonials/dateiname.png), da sonst bei https://datenschule.de die Datei eben nicht über https übertragen wird.

### image title
Dieser Text wird beim Mouse-Over gezeigt und blinden Menschen vorgelesen.

Bitte _nicht_ nur den Dateinamen z.B. "OERcamp-Logo-300px.jpeg" eintragen, sondern eine kurze Beschreibung was auf dem Bild zu sehen ist z.B. `"OERCamp Logo"`.

### image license
Wird in einer Zeile unter dem Bild angezeigt, kann Markdown enthalten.

### image license_url
URL zur angegeben Lizenz

### trainer
Angabe der Namen der Trainer. Die Metainformationen für Trainer stehen unter _data/trainer
_Trainer werden momentan noch nicht angezeigt_

### curriculum_disclaimer (optional)
Disclaimer der in der Curriculum Sektion angezeigt werden kann

### curriculum_disclaimer_en
Übersetzung des Disclaimers

### curriculum
Enthält die wichtigsten abschnitte des Workshops jeder Abschnitt beginnt mit einem "-"

### curriculum name
Der Name des Abschnitts

### curriculum duration
Die Länge des Abschnitts

### curriculum content 
Unterpunkte des Abschnitts die behandelt werden. Jeder Eintrag beginnt mit einem "-"

### curriculum_en
Übersetzung des Curriculums

### prequisites
Vorraussetzungen, die die Teilnehmer mitbringen müssen. Jeder Eintrag beginnt mit einem "-"

### ressources
Nützliche Links im Zusammenhang mit dem Workshop

### duration
Länge des Workshops