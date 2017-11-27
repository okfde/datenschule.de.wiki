Um dem Eventkalender neue Einträge hinzuzufügen muss die Datei 

**_data/events.yaml** 

geändert werden.

Ein Beispielevent sieht wie folgt aus:

```
- name: Friedrich-Ebert-Stiftung
  place: Werftstr. 3, 10557 Berlin
  date: 2016-08-06
  featured: false
  text: >
    Mit den Stipendiat/innen der Stiftung haben wir im Podium über die "Datengesellschaft" diskutiert.
```

### name
Der Name des Events

### place
wo findet das Event statt

### date
wann findet das Event statt

### featured
Gibt an wo das Event gelistet wird:
* **True**: das Event wird auf der Startseite als kommendes Event gelistet
* **False**: das Event wird als vergangenes Event auf [https://datenschule.de/eventarchiv/](https://datenschule.de/eventarchiv/) gelistet
