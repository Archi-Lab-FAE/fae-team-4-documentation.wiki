# Wir Konsumieren die Events zu Trackern, um unsere Datenbank aktuell zu halten.
Ggf. konsumieren wir auch die Events zur Person, je nachdem, wie die Events von Team 1 aufgebaut werden.

# AlarmknopfHilferuf wird von uns emittet 
Topic: **alarmknopfhilferuf**  

Neben den Attributen aus der Global decision enthält das Event:
1. id: Standart UUID als String
1. trackerId: Id des gemeldeten Trackers