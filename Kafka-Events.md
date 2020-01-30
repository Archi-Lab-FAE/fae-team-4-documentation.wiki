# Wir Konsumieren die Events zu Trackern, um unsere Datenbank aktuell zu halten.
Ggf. konsumieren wir auch die Events zur Person, je nachdem, wie die Events von Team 1 aufgebaut werden.

# AlarmknopfHilferuf wird von uns emittelt 
Topic: **alarmknopfhilferuf**  

Das Event sieht folgendermaßen aus:
```json
{
  "id" : "0c16e256-1961-4d20-a57e-2ce09b09e6f2",
  "key" : "a07af240-7fea-4deb-bdd4-fc4a7dcf6ba9",
  "version" : 1,
  "timestamp" : "2020-01-18T01:46:59.806",
  "type" : "alarmknopf-hilferuf-ausgeloest",
  "payload" : {
    "trackerId" : "myTestTrackerId",
    "id" : "a07af240-7fea-4deb-bdd4-fc4a7dcf6ba9"
  }
}
```
