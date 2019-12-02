| Entity                    | Eigenschaft  | Erlärung                                                                                                    |
|---------------------------|--------------|-------------------------------------------------------------------------------------------------------------|
| DementiellErkranktePerson |              | Wird für die Alarmierung der Angehörigen benötigt                                                           |
|                           | trackerId    | Wird von Service, der tracker anlegt, erstellt. Deshalb einfacher String                                    |
|                           | position     | Die zuletzt über Kafka übermittlete Position                                                                |
|                           |              |                                                                                                             |
| Alarmknopf                |              | Bei unserem Service ankommende Meldung                                                                      |
|                           | id           | Von Service, der Registrierung des Knopfes vornimmt, erstllt. Deswegen einfacher String                     |
|                           | position     | Position des Knopfes                                                                                        |
|                           |              |                                                                                                             |
| Alarmknopfdruck           |              | Bei unserem Service ankommende Meldung                                                                      |
|                           | alarmknopfId | eindeutige id für Knopf. Wird vom Controller zugewiesen. String, weil nicht von uns erstellt oder überprüft |
|                           |              |                                                                                                             |
| Position                  |              | Einbettbare Klasse, die Eigenschaften einer Position enthält                                                |
|                           | id           | von uns zugewiesene id. Deshalb UUID.                                                                       |
|                           | laengengrad  | Eigenschaft einer Position                                                                                  |
|                           | breitengrad  | Eigenschaft einer Position                                                                                  |
|                           |              |                                                                                                             |
| Laengengrad               |              | Kapsel für den Laengengrad                                                                                  |
|                           | laengengrad  |                                                                                                             |
|                           |              |                                                                                                             |
| Breitengrad               |              | Kapsel für den Breitengrad                                                                                  |
|                           | breitengrad  |                                                                                                             |

# Mapping von Kafka-Events auf die Entities
* Neue Position -> Update der letzten erfassten Position in DementiellErkranktePerson-Entity
* Knopfdruck -> Ausführung der Business-Logik und ggf. Erstellung eines [AlarmknopfHilferuf](https://github.com/Archi-Lab-FAE/fae-global-documentation/blob/master/2019-11-18-Glossary-Alarmknopf-Hilferuf.md).


