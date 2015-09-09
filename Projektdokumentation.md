# WBA2, Team 11
## Projekt: Viromark
Roman Seibt, Markus Ernst, Phuong Thuy Duong Vo


### Dokumentation

Diese Dokumentation gibt Einblick in das WBA2 Workshop-Projekt von Team 11.
Zunächst erläutert Sie die Aufgabenstellung und gegebene Anforderungen an das Ergebnis.
Es werden Ressourcen angegeben, spezifiziert und dargestellt. Weiter wird auf die Benutzung, den internen Aufbau, Einschränkungen und Funktionalität der Software eingegangen. Im Anschluss soll eine Reflexion des Erreichten und des Nicht-Erreichten in einem Fazit ausgeführt werden.


### Aufgabenstellung

Es soll ein Konzept für ein verteiltes System ausgearbeitet werden. Hierbei handelt es sich um ein REST-Konformen Dienstanbieter und einem Dienstnutzer. Die Aufgabe soll auf Grundlage von Node.js und erweiternden Modulen bewältigt werden. Ein Browser fungiert schließlich als Nutzungsschnittstelle. Arbeitsprozess und Arbeitsergebnisse sowie der Code des Systems sollen auf dem webbasierten Hosting-Dienst Github  bearbeitet werden.

![Referenzarchitektur](https://github.com/ivikiwi/WBA2SS15SeibtVoErnst/blob/master/Referenzarchitektur_workshop_klein.jpg)
### Exposé: Serien verwalten
#### Problemszenario: 

Julia schaut in ihrer Freizeit gerne Serien. Auf Netflix hat sie vor kurzem „Breaking Bad“ und „Better Call Saul“ angesehen, während sie auf Amazon Prime kostenlos „Revenge“ schauen kann. Im Fernsehen laufen diese Serien auch, ebenso wie „How I Met Your Mother“ und „Once Upon a Time“. Im Laufe der Zeit kommen immer mehr Serien hinzu, die sie auf verschiedenen Plattformen schaut. Heute möchte sich Julia „How I Met Your Mother“ im Internet anschauen, doch sie weiß nicht mehr, welche Folgen sie schon gesehen hat und welche sie zuletzt sah. Ebenso hat sie im Internet neulich einen Trailer von einer Serie mitgekriegt, die sie gerne anfangen möchte. Doch Julia weiß nicht mehr, wie diese Serie heißt. 
#####Lösungsansatz: Mit der Möglichkeit die Namen und Episodenzahl der Serien schnell und einfach zu verwalten und dessen Status zu markieren, soll das Problem gelöst werden. 
Dienstanbieter Dienste: – Anlegen von Serieninformationen in einer Seriendatenbank – Suche in der Seriendatenbank – Aktualisierung von Serieninformationen 
Dienstnutzer Anwendungslogik: – Verwaltung einer Liste mit eigenen Serien – Statusangaben der Serien und Episoden (Abgeschlossen, Abgebrochen, schaue ich gerade, werde ich schauen; welche Episode hat man schon gesehen) – Editieren der Serienliste und der Statusangaben – Anzeigen von Statistiken über Bewertungen.


###Use-Cases

1. Karl-Heinz schaut in seiner Freizeit, neben dem Job, gerne die eine oder andere Serie. Da sich Karl-Heinz mit verschiedenen Arbeitskollegen über Serien austauscht, schaut er häufig mehrere Serien an einem Tag. Einige seiner Arbeitskollegen lachen manchmal über ihn, weil er dabei häufig durcheinander kommt, und teilweise sogar die spannenden Staffelfinale verpasst, nur weil er dachte, er hätte sie schon gesehen. 
Bei unserem angebotenen Service kann er sich sein eigenes Profil anlegen und in seiner persönlichen Serienliste markieren, welche Serie er gerade schaut. Karl-Heinz gibt in der Suchleiste die Serie Game of Thrones an und findet eine Beschreibung der Serie mit Bild. Er fügt die Serie in seine persönliche Liste ein und gibt nun an, bei welcher Folge und bei welcher Staffel er aktuell ist. Nach Wochen und Monaten kann er in seine Liste schauen und sehen bei welcher Episode er bei der Serie ist und kann von dort aus weiterschauen.

2. Michael hat von seinen Freunden Serien empfohlen bekommen. Diese will Michael sich gerne anschauen, aber er hat momentan keine Zeit dazu. Nach ein paar Wochen hat er längst vergessen, wie die Serien, die er sich noch anschauen wollten, überhaupt hießen.  Hier kann er nun markieren, ob er die Serie entweder schon komplett gesehen hat, sie gerade schaut, sie noch schauen will, gerade eine Pause einlegt, oder die Serie abgebrochen hat. Michael wählt den Status aus: "werde ich schauen". Eine andere Serie, die er gerade angefangen hat, markiert er mit "schaue ich gerade". So hat Michael eine anschauliche Übersicht und kann so mehrere Serien anschauen, ohne durcheinander zu kommen.

3. Die User sollen in der Lage sein, eine Bewertung zu einer einzelnen Serie abzuspeichern.

4. Anna hat alle Serien, die sie bisher angefangen hat, bereits zu Ende geschaut. Nun will sie gerne eine neue Serie anfangen, doch sie weiß nicht recht, was es alles so an Serien aktuell gibt. Auf unserem angebotenen Service kann sie nicht nur alle Serien mitsamt Beschreibung aufgelistet einsehen, sie bekommt auch eine übersichtliche Statistik, in der sie sehen kann, welche Serien am meisten geguckt und welche Genres sie am liebsten schaut.


###Dienstservice
#### REST-Spezifikationen (Routes)

##### Serien

| Resource                | Methode | Semantik                                                                                    | Content-Type (req) | Content-Type (res) |
|-------------------------|---------|---------------------------------------------------------------------------------------------|--------------------|--------------------|
| /series                 | post    | Fügt eine neue Serie in die Datenbank ein                                                   |           application/json         |            application/json        |
| /series/:id             | get     | Gibt die Informationen einer Serie zurück                                                   |     text/plain               |        application/json            |
| /series/:id             | put     | Aktualisiert die Informationen einer Serie                                                  |     text/plain               |        application/json            |
| /series/:id             | delete  | Löscht eine Serie aus der Datenbank                                                         |        application/json            |        application/json            |
| /series                 | get     | Gibt alle Serien mitsamt relevanten Informationen zurück                                    |        text/plain            |          application/json          |
| /series/name/:id        | get     | Gibt nur den Namen einer bestimmten Serie zurück                                            |          text/plain          |           application/json         |
| /series/description/:id | get     | Gibt nur die Beschreibung einer bestimmten Serie zurück                                     |        text/plain            |           application/json         |
| /series/:sid/season     | post    | Fügt einer bestimmten Serie mithilfe der Serienid eine Staffel hinzu                        |       application/json             |        application/json            |
| /series/:sid/season/:id | get     | Gibt die Informationen einer bestimmten Staffel mithilfe der Serienid und der Staffelid aus |       text/plain             |             application/json       |
| /series/:sid/season/:id | put     | Aktualisiert die Informationen einer bestimmten Staffel                                     |        application/json            |        application/json            |
| /series/:sid/season/:id | delete  | Löscht eine bestimmte Staffel                                                               |         application/json           |        application/json            |
| /series/:sid/season     | get     |                                                                                             |        text/plain            |         application/json           |


##### User

| Ressource              | Methode | Semantik                                                                             | Content-Type (req) | Content-Type (res) |
|------------------------|---------|--------------------------------------------------------------------------------------|--------------------|--------------------|
| /user                  | post    | Fügt einen neuen Benutzer hinzu                                                      |            text/plain        |        application/json            |
| /user/:id              | get     | Gibt Informationen über einen bestimmten User zurück                                 |       text/plain             |          application/json          |
| /user/:id              | put     | Aktualisiert Informationen eines bestimmten Users                                    |      text/plain              |      application/json              |
| /user/:id              | delete  | Löscht einen bestimmten User                                                         |          application/json          |     application/json               |
| /user                  | get     | Gibt alle Benutzer mitsamt relevanter Informationen aus                              |      text/plain              |            application/json        |
| /user/:uid/watched     | post    | Fügt eine "angeschaute" Serie zum jeweiligen Benutzer hinzu                          |        application/json            |         application/json           |
| /user/:uid/watched/:id | get     | Gibt die Informationen einer bestimmten "angeschauten Serie" eines Benutzers zurück  |        text/plain            |         application/json           |
| /user/:uid/watched/:id | put     | Aktualisiert die Informationen einer bestimmten "angeschauten Serie" eines Benutzers |       application/json             |      application/json              |
| /user/:uid/watched/:id | delete  | Löscht eine "angeschaute Serie" eines Benutzers                                      |       application/json             |         application/json           |
| /user/:uid/watched     | get     | Gibt Informationen über alle geschauten/schauenden Serien eines bestimmten Benutzers und zusätzlich alle Infos zu den einzelnen Serie an                                                                                      |        text/plain            |        application/json            |

#### Wichtige Notizen zur Benutzung

##### JSON Serie

Zur korrekten und einheitlichen Befüllung der Datenbank haben wir ein Dummy-Script mit Hilfe des Tools Gulp geschrieben, das die Redis-Datenbank flusht und dann mit Dummy-Daten befüllt.
Das Gulp-Skript wird wie folgt benutzt.

######Anleitung:

Man gebe in die Konsole vor der Ausführung unserer Applikation im Browser ein:

**gulp db-flush** um die Datenbank zu leeren


und danach

**gulp db-dummy** um die Datenbank mithilfe des Gulp-skripts zu füllen

Eine einzelne Serie auf dem Server enthält folgende Informationen:
```json
{
      "bewertungssumme": 5,
      "id": "6",
      "bewertung": 5,
      "description": "Junger Drogendealer mit fotografischem Gedächtnis wird Anwalt",
      "genre": "Anwaltserie",
      "bewertungsanzahl": 1,
}
```
##### JSON Staffel

Die Anzahl von Staffeln einer Serie wird wie folgt eingetragen:
```json
{
	"episodes": "Anzahl an Episoden der Staffel"
}
```
Dabei wird auf folgenden Pfad zugegriffen: http://localhost:port/series/:serienid/season/:seasonid

Wie viele Staffeln eine Serie hat, könnte man anhand der Einträge mit dem key series:serienid:season:* auslesen.


##### JSON watched Serie

Eine angeschaute Serie wird wie folgt eingetragen:
```json
{
    "id": "1",
    "seriesid": "6",
    "season": "2",
    "episode": "4",
    "status": "Schaue ich gerade, Werde ich schauen, Abgeschlossen, Pause oder Abgebrochen",
  }
```  
Der Pfad zu einer angeschauten Serie: http://localhost:port/user/:userid/watched/:watchedid

##### JSON User

Ein User enthält folgende Informationen:

```json
{
"id":"1",
"name": "username"
}
```

###Dienstnutzer

Auf der Dienstnutzer Seite gehen wir davon aus, dass die Nutzer des Systems bereits eingeloggt sind. Das spiegelt sich auch in den gegebenen Ressourcen wieder.
Jede Ressource bezieht sich auf das eigene Profil http://localhost:3001/user/1/
Wie zum Beispiel 
http://localhost:3001/user/1/index
http://localhost:3001/user/1/allseries
http://localhost:3001/user/1/watched

Wir haben uns hierfür entschieden, da es uns einerseits besser ermöglicht hat eine Person zu den zugehörigen Serien, mit der sie interagieren will zuzuordnen. Andererseits gibt es einem System im Web auch einen niedrigen Grad an Sicherheit und Relevanz, da durch unerwünschte User/Bots eine Gefahr gegenüber dem System an sich und zum Beispiel einer richtigen Bewertung sein kann. Ein ausgefeiltes, sicheres Login/Registrierungssystem erscheint uns für diese Veranstaltung allerdings zu komplex und wurde aus Zeitgründen nicht angegangen.

#### Zu Use-Case 1 und 2

Beim Hinzufügen einer Serie von der kompletten Seriendatenbank in seine eigene persönliche Watchliste, muss der Dienstnutzer beachten, welcher Status ausgewählt wurde. Wird der Status "Schaue ich gerade" angewählt, muss es dem Nutzer möglich sein, die Staffel- und Episodenzahl anzugeben. Dabei werden Staffel- und Episodendaten vom Service geholt. Je nach Staffelzahl, muss die korrekte maximale Episodenanzahl angezeigt werden. Gibt der User eine höhere Zahl in das Feld an, als die verfügbare Episodenzahl, sollte ein Benachrichtigung ausgegeben werden, dass das nicht möglich ist. Gleichzeitig sollte es nicht möglich sein, auf "Abspeichern" zu klicken, wenn die Felder nicht korrekt gefüllt worden sind. In der eigenen persönlichen Watchliste soll der User einfach mit einem Klick auf ein Plus-Zeichen die Episodenzahl hochzählen können. Wenn die maximale Episodenzahl einer Staffel erreicht ist und der User trotzdem auf das Pluszeichen klickt, sollte die nächste Staffelzahl angezeigt werden und die Episodenzahl springt wieder auf 1. Sollte die Staffel bereits beendet sein und der User klickt bei der letzten Episodenzahl auf das Plus-Zeichen, soll der Status automatisch auf "Abgeschlossen" springen. Markiert der User beim Abspeichern der Liste die Serie als "Abgeschlossen", sollen die Felder für die Eingabe der Staffel- und Episodenanzahl verschwinden und in der Datenbank auf dem Service soll die maximale Episoden-, sowie Staffelanzahl in die Watchedlist des jeweiligen Users eingespeichert werden.

#### Zu Use-Case 3

Die durchschnittliche Gesamtbewertung und ein Bewertungszähler, der die Anzahl aller Bewertungen zu der jeweiligen Serie beinhaltet, werden aus der Datenbank über den Dienstgeber zum Dienstnutzer geschickt. Der Dienstnutzer nimmt die Einzelbewertung des Users zu der jeweiligen Serie auf und berechnet dann in einem Durchschnittsalgorithmus die neue Gesamtbewertung. Zusätzlich wird der Bewertungszähler um 1 erhöht. Dieser wird gemeinsam mit der neuen Gesamtbewertung wieder zum Service geschickt und dort in die Datenbank gespeichert. Bewerten kann der User nur, wenn er die Serie in seine persönliche Liste hinzugefügt hat und sie noch nicht bewertet hat. Jeder User kann also nur 1x bewerten.

#### Zu Use-Case 4
##### Unsere Statistik-Algorithmen
######1. Die beliebtesten Serien

Um die beliebtesten Serien zu ermitteln, verwenden wir die Rechnung des Bayesian Ratings.

![](https://github.com/ivikiwi/WBA2SS15SeibtVoErnst/blob/master/bayesian_rating.jpg)

```bayesian-rating
Bayesian-Rating = ( v * R + m * C ) / ( v + m )

R = durchschnittliche Bewertung des einzelnen Elements (eine Serie)
v = Anzahl der Bewertungen eines Elements (einer Serie)
m = minimale Anzahl Bewertungen um gelistet zu werden (eigens gesetzter Wert)
C = durchschnittliche Bewertung aller Elemente (aller Serien) 
```

Diese Rechnung haben wir dazu benutzt, um die beliebtesten Serien zu berechnen. Dabei haben wir für die Variable m (minimale Anzahl der Votes, um überhaupt gelistet zu werden) aus Demonstrationsgründen auf den Wert 3 gesetzt .

Bis auf die Variable C, die wir innerhalb der Callback-Funktion unserer Get-Methode mittels Funktion berechnet haben, konnten die anderen Werte aus der Datenbank geholt werden.

![](https://github.com/ivikiwi/WBA2SS15SeibtVoErnst/blob/master/mostpopular_code.png)

######2. User-Statistiken

Die User-Statistiken ließen sich mittels Zähler berechnen. Aus unserer Dienstgeber-Datenbank haben wir die relevanten Daten per Get-Request auf unseren Dienstnutzer geholt und von dort aus in Prozent umgerechnet oder die gesuchten Werte zusammengezählt und wiederum als neues JSON-Objekt an den Browser übergeben, der die verarbeiteten Daten auf der Seite "User-Profil" anzeigt.

Um die Diagramme anzuzeigen, haben wir Chart.js mittels Node-Modul bower eingebunden.
![](https://github.com/ivikiwi/WBA2SS15SeibtVoErnst/blob/master/screenshot_userprofil.png)

######2. Allgemeine-Statistiken
Um die Daten aller User zu einer Statistik zusammenzutragen, haben wir das Ein- und Auslesen einer externen JSON-Datei auf dem Dienstnutzer-Server verwendet. Beim Hinzufügen oder Bearbeiten einer Serie wird mit einem PUT der aktuelle Status mitgesendet. Auf dem Dienstnutzer-Server haben wir diese Daten in die JSON-Datei gepushed und haben somit einen Zähler auf dem Dienstnutzer-Server. 
Diese Daten konnten wir dazu nutzen, um eine Status-Statistik aller User zu erstellen und insbesondere, wie oft die Serie in den letzten 7 Tagen mit "Schaue ich gerade" markiert wurde.

Die Markierungen der letzten 7 Tage konnten mittels **Timestamps realisieren.**

Mit date.now() konnten wir die Zeit in Millisekunden vom 01.01.1970 00:00:00 UTC bis zum jetzigen Zeitpunkt ermitteln. Dann haben wir einen Timestamp erzeugt, der genau 7 Tage vor dem jetzigen Datum zurückliegt, erstellt, in dem wir ((date.now() in Millisekunden) - (7 Tage in Millisekunden)) gerechnet haben. Dann haben wir geguckt, ob die Timestamps, die beim Hinzufügen/Bearbeiten der Serie versehen wurden, größer sind und haben diese Serien dann in ein JSON-Objekt gefügt, dessen Informationen wir für die gewünschte Statistik benutzen konnten.

#####Suchfunktion

Wir gehen davon aus, dass das System möglicherweiße viel und häufig genutzt wird. Das bringt einige weitere Fragen mit sich. Auf der einen Seite muss man sich über Performance und Datenhaltung Gedanken machen. Auf der anderen Seite auch wie mit vielen Daten umgegangen wird. Dies betrifft auch Ergebnisse von Abfragen wie eine Suche, die viele Treffer mit sich bringt. Bei der Anfrage von Suchbegriffen haben wir keinen PUT oder POST verwendet. Wir haben lediglich GET benutzt und dabei den Suchbegriff in die URL gepackt, sodass wir mittels req.params den Suchbegriff in den GET-Request implementieren konnten.
Das folgende Schaubild zeigt die Funktion unserer Suche:

![](https://github.com/ivikiwi/WBA2SS15SeibtVoErnst/blob/master/Suchalgorithmus.jpg)

####Präsentationslogik

Die Präsentationslogik wird in diesem Arbeitsergebnis über JavaScript und Embedded JavaScript realisiert.
Über den Port spricht der Browser als Schnittstelle die Ressource des Dienstnutzers auf Basis von JavaScript an. Dieses wiederrum läd über "fs-readfile" die Embedded JavaScript und stellt sie im Browser dar.

Wir haben uns auf der Index-Seite für einen Teaser-Banner über die ganze Fensterbreite entschieden. Die Menu-Bar hängt fest am oberen Rand und der Inhalt ist auf drei Spalten aufgeteilt - Einführungstext, Die beliebtesten Serien und Angeschaute Serien der letzten 7 Tage. Die Serienlisten werden ebenfalls in Boxen auf der vollen Bildschirmbreite untereinander dargestellt. Der Menüpunkt Mein Profil zeigt 2 Boxen - Zweispaltig - mit unseren Statistiken.
Falls der Status einer Serie unter dem "Bearbeiten"-Button zu "Abgeschlossen" geändert wird, verschwinden die weiteren Optionen wie zum Beispiel "Staffel".
Zusätzlich muss die Suchfunktion auch mit Enter und Mausklick bestätigt werden können.

###### Startseite
Auf unserer Startseite haben wir zuerst einen Slider eingebaut, damit dem Nutzer klar ist, um welches Thema es sich bei der Anwendung handelt. 
![](https://github.com/ivikiwi/WBA2SS15SeibtVoErnst/blob/master/screenshots/screen1.png)

Darunter befinden sich die ersten "allgemeinen" Statistiken.
Die Statistik der beliebtesten Serien wurde, wie in der Dokumentation an anderer Stelle noch näher eingegangen wird, mit dem Bayesian Rating berechnet. Die Statistik der Angeschauten Serien der letzten 7 Tage wurde mittels Timestamps berechnet.
![](https://github.com/ivikiwi/WBA2SS15SeibtVoErnst/blob/master/screenshots/screen2.png)

Die Status-Statistik aller User insgesamt befindet sich direkt darunter auf der Startseite. Dort kann der User lesen, wie Serien insgesamt geschaut wurden, abgebrochen oder abgeschlossen, oder aber wie viele Serien, die User vor haben, zu schauen. Dies wurde mittels Counter, der in einer externen JSON-Datei auf dem Dienstnutzer angelegt wurde, realisiert.
![](https://github.com/ivikiwi/WBA2SS15SeibtVoErnst/blob/master/screenshots/screen3.png)

Insgesamt wurde für die Statistiken das Node-Modul Chart.js verwendet.

###### Alle Serien
Auf der Seite "Alle Serien" befindet sich eine Liste aller in der Datenbank angelegten Serien. Dort kann der User nach bestimmten Serien suchen oder einfach stöbern.
![](https://github.com/ivikiwi/WBA2SS15SeibtVoErnst/blob/master/screenshots/screen4.png)

Um eine Serie zu suchen, kann der User auch das Suchfeld rechts oben neben der Navigation benutzen. Groß- und Kleinschreibung ist unrelevant, ebenso entfernt unser Suchalgorithmus bei der Suche alle Leerzeichen.
![](https://github.com/ivikiwi/WBA2SS15SeibtVoErnst/blob/master/screenshots/screen5.png)

Klickt der User auf das Cover oder den Titel der Serie, gelangt er in die Serien-Detail-Ansicht. Dort hat der User die Möglichkeit, die Serie zu bewerten, hinzuzufügen, oder zu bearbeiten. Bewertet werden kann die Serie allerdings nur, wenn der User die Serie zu seiner persönlichen Liste hinzugefügt hat. Dies stellt sicher, dass User keine Serien bewerten, die sie noch gar nicht geguckt haben. Zudem kann jeder User nur genau 1 x bewerten.
![](https://github.com/ivikiwi/WBA2SS15SeibtVoErnst/blob/master/screenshots/screen6.png)

Beim Hinzufügen oder Bearbeiten der Serie, erscheint ein kleines Bootstrap-Modal. Damit kann der User eine Serie mit mehreren Optionen in seine eigene Liste hinzufügen, ohne dass die Seite neu laden muss. 
![](https://github.com/ivikiwi/WBA2SS15SeibtVoErnst/blob/master/screenshots/screen7.png)

Wählt der User keine Staffel aus, oder gibt er eine unzulässige Episodenzahl an (größer als die maximale Episodenzahl einer Staffel, eine negative Zahl oder Buchstaben/Sonderzeichen), erscheint eine Meldung.
![](https://github.com/ivikiwi/WBA2SS15SeibtVoErnst/blob/master/screenshots/screen8.png)

Die Auswahlfelder für Staffel und Episode erscheinen nur, wenn der User den Status "Schaue ich gerade" gewählt hat. 
![](https://github.com/ivikiwi/WBA2SS15SeibtVoErnst/blob/master/screenshots/screen9.png)

###### Meine Serienliste
Die persönliche Serienliste ist in vier verschiedenen Bereichen sortiert: Schaue ich gerade, Abgeschlossen, Werde ich schauen und Abgebrochen. Dort sieht der User in einer übersichtlichen Liste seine hinzugefügten Serien.
![](https://github.com/ivikiwi/WBA2SS15SeibtVoErnst/blob/master/screenshots/screen10.png)

Klickt der User auf das Pluszeichen erhöht sich automatisch die Episodenanzahl um 1 und speichert sich auch automatisch auf der Dienstgeber-Datenbank.
![](https://github.com/ivikiwi/WBA2SS15SeibtVoErnst/blob/master/screenshots/screen11.png)

Erreicht man die letzte Episode einer Staffel und klickt danach auf Plus...
![](https://github.com/ivikiwi/WBA2SS15SeibtVoErnst/blob/master/screenshots/screen12.png)

... erhöht sich die Staffelzahl und man springt zur ersten Episode der nächsten Staffel. Dies wird ebenfalls automatisch in der Dienstgeber-Datenbank gespeichert.
![](https://github.com/ivikiwi/WBA2SS15SeibtVoErnst/blob/master/screenshots/screen13.png)

Erreicht man die letzte Episode einer Staffel und klickt trotzdem auf das Plus-Zeichen...
![](https://github.com/ivikiwi/WBA2SS15SeibtVoErnst/blob/master/screenshots/screen14.png)

springt der Status der Serie sofort auf "Abgeschlossen". Dies wird ebenfalls automatisch in der Dienstgeber-Datenbank gespeichert.
![](https://github.com/ivikiwi/WBA2SS15SeibtVoErnst/blob/master/screenshots/screen15.png)

###### Userprofil
Im Userprofil findet der User noch drei (mit Chart.js dargestellten) Statistiken. Grafisch dargestellt werden die auf dem Dienstnutzer berechneten selbst geschauten Genres und Status-Statistiken in Prozent, bzw. als reine Zahlen.
![](https://github.com/ivikiwi/WBA2SS15SeibtVoErnst/blob/master/screenshots/screen16.png)

### Unvollständiges, Irrwege, Probleme oder Lösungsansätze bei der Umsetzung
1. Eine Hürde, auf die wir gestoßen sind, ist die asynchrone Bearbeitung von Prozessen. In der praktischen Anwendung war es am Anfang (als Anfänger) schwierig, festzustellen, dass die Ursache von Programmfehler asynchrone Aufrufe waren. Beim Holen der Daten aus der Datenbank oder vom Dienstgeber zum Dienstnutzer, wollten die aus der ursprünglichen Methode darauffolgenden Funktionen bereits die "geholten" Daten verarbeiten, doch diese waren noch gar nicht angekommen. Die Lösung für das Problem waren in unserem Fall ineinander verschachtelte Callback-Funktionen inklusive Zähler. Mit einem selbst angelegten Zähler haben wir geprüft, ob wirklich alle Funktionen, die die benötigten Daten aus der Datenbank geholt haben, abgelaufen sind, bevor dann die Rückgabe, bzw. Bearbeitung der Daten final in der innersten Methode erfolgte.

2. Das Anzeigen von zwei oder mehreren verschiedenen Ressourcen (bzw. zwei oder drei verschiedenen Keys der Redis-Datenbank) in einer EJS-Datei erwies sich für uns zunächst noch als Problem. Wir haben uns sehr lange damit aufgehalten, weil wir nicht sofort darauf gekommen sind, dass wir die zwei Ressourcen ja auf dem Dienstnutzer gleichzeitig requesten können. Deshalb haben wir am Anfang noch zwei Datenbank-Gets auf dem Dienstserver gemacht und eine unserer Ressourcen umgeändert. Natürlich ist dies keine schöne und hundertprozentig REST-konforme Lösung. Deshalb haben wir uns weiter damit beschäftigt und konnten letztendlich zwei Ressourcen unseres Dienstgebers innerhalb einer Get-Methode auf unserem Dienstnutzer aufrufen und in einer EJS-Datei anzeigen lassen. Das Problem, das wir damit hatten, war wieder die Asynchronität der Http-Requests, die wir diesmal mit einem Counter gelöst haben (ohne Verschachtelung).
Nachdem ein HTTP-Request vom Dienstnutzer zum Dienstgeber gesendet und die Daten des Dienstgebers empfangen wurden, wird ein vorher festgelegter Counter hochgezählt. Erst wenn alle Requests durchgegangen sind, wird der Response-Header geschrieben und wir bekommen unsere Daten in den Browser. Indem wir die Requests in eine rekursive Funktion geschrieben haben, haben wir sichergestellt, dass die finalen Methoden (res.write() usw) wirklich erst losgehen, wenn alle Requests abgearbeitet und alle Daten empfangen wurden.

3. Eine weitere Hürde, auf die wir stießen, war das Anzeigen von EJS-Dateien im Browser, sobald eine bestimmte Variable nicht in der Datenbank verfügbar ist. Haben wir beispielsweise eine Ressource in JSON-Form, die folgendermaßen aussieht: 
```json
{
      "seriesid": "1",
      "id": 1,
      "season": "2",
      "status": "schaue ich gerade",
      "episode": "4"
    }
```

und wir in der EJS-Datei beispielsweise den Status mithilfe von <%= status %> anzeigen wollten, tauchte das Problem auf, dass ein Laufzeitfehler aufkam, sobald in der Datenbank der Punkt "status" fehlte. Die EJS-Datei wurde also nur fehlerfrei angezeigt, sobald der Service die Daten in der Ressource auch genau in der Form bot. Da wir nur Menschen sind und beim Befüllen eines Keys technisch keine Beschränkung gegeben ist, kann es zum Fehler kommen, dass eine Ressource nicht richtig befüllt ist. Mit einer if-Abfrage konnten wir das Problem begrenzt lösen. Mit:
<% if (typeof(unserkey) !== 'undefined') { %>
  <span><%= key %></span>
  <% } else { %>
  <span>Alternative Nachricht</span>
<% } %>
konnten wir dem Laufzeitfehler Einhalt gebieten. Doch diese Abfrage bei jedem Key zu machen ist aufwendig und wurde nur mit Keys gemacht, die man beim Befüllen der Datenbank eher leichter vergessen kann. Keys, wie z.b. "Name", oder "Beschreibung" wurden in unserem Projekt ohne if-Abfrage aufgerufen, da wir in unserem Projekt erstmal davon ausgehen, dass wir beim Befüllen an diese Kernpunkte denken. Doch durch das Weglassen der if-Abfragen bei einigen Keys macht es unser Programm im Bereich der Fehlerbehandlung unsicher und es kann leicht abstürzen. In Sachen Fehlerbehandlung haben wir durch das Problem gemerkt, dass man sich mit diesem Thema noch intensiver beschäftigen müsste, wenn man ein robustes, lauffähiges Programm in dieser Form mit REST, Node, Express und EJS realisieren möchte. Im Rahmen dieser Veranstaltung lassen wir das Programm so, doch wenn man es zur realen Benutzung freigeben würde, wäre dies alleine deswegen nicht möglich, weil die Befüllung der Datenbank uneingeschränkt ist. Als Lösungsansatz könnte man eine Art Benutzeroberfläche einrichten und die freie Befüllung mit Programmen, wie beispielsweise Rest-Clients verbieten und die Befüllung nur in Form von Formularen mit Pflichtfeldern zulassen. Doch wir finden, dass dieses Thema noch einmal spezieller und recht umfangreich wirkt, weswegen wir weitere Lösungsansätze, als den, den wir nun eingesetzt haben, unter anderem aus Zeitgründen nicht weiter angehen.

Ein weiterer Lösungsansatz, war das flushen der Redis-DB und das Befüllen von Dummy-Daten via Script, um eine korrekte Befüllung bei Demonstrationen zu gewährleisten. Umgesetzt haben wir dies in dem Modul Gulp, mit dem wir einfache Befehle in die Konsole eingeben können und diese Befehle dann bestimmte JS-Befehle ausführen.

Die Login-Funktionalität ist ein teil unseres Systems, welches wir Aufgrund von Zeitmangel nicht umsetzen konnten.
Wir wussten bereits im Vorfeld, dass nicht alles umsetzbar sein wird. Deshalb mussten wir abwägen, welche Funktion unser System zeigen muss, welche unser System auszeichnen und Kern unserer Arbeit sein soll.
Deshalb haben wir uns bewusst dafür entschieden davon auszugehen, dass ein User eingeloggt sein muss um mit dem System interagieren zu können. 
Dies imitieren wir indem man den Pfad direkt anwählt: http://localhost:3001/user/:id/index


4. 

Ein großer Irrweg befand sich bei anfänglichen Definitionen aller Ressourcen unseres Dienstgebers. Da das gesamte Team noch komplett unerfahren mit REST war, war uns anfangs nicht bewusst, wie der Dienstnutzer später auf die Daten zugreifen würde. Aus diesem Grund haben wir Ressourcen definiert, die beispielweise einzelne Attribute einer Ressource, wie z.B. Username, aufrufen sollte. Doch diese Ressourcen haben wir später nicht mehr gebraucht. Erst beim Realisieren des Dienstnutzers haben wir den Aufbau, Sinn und Zweck der Ressourcen auf dem Dienstgeber besser verstanden.

###Fazit

Die Projektarbeit in dem Modul Web-basierte Anwendungen hat uns sehr gut die Technologien moderner Anwendungen aufgezeigt. In der Eigenarbeit des Projektes haben wir weitere Tools und zusätzliche Module neben Node.js kennengelernt, die uns sehr geholfen haben Hürden zu meistern und die Materie besser zu verstehen. Hierzu gehört zum Beispiel Gulp. Wir haben gemerkt, dass es noch zahlreiche Node-Module gibt und die Möglichkeiten fast unbegrenzt scheinen. Bei der Arbeit ist uns aufgefallen, dass wir noch sehr viel dazulernen können und müssen. Zu Beginn fiel es uns schwer den Hintergrund, die Technologie und das System zu verstehen. Hierbei hat es uns sehr geholfen schrittweise vorzugehen. Zunächst war es unsere Aufgabe Über Use-Cases mögliche Ressourcen festzulegen und diese auch in Form der REST-Architektur auszuarbeiten. Nachdem wir diese Ressourcen komplett in unserem Dienstservice realisiert haben, hatten wir auch auf der Seite des Dienstnutzers Verständnisprobleme. In der weiteren Ausarbeitung unserer Funktionalitäten der Anwendung bekamen wir nach und nach das endgültige Verständnis der Arbeit. Die Zusammenhänge des Dienstnutzers und Dienstservice hat uns im Gesamtbild sehr dabei geholfen. In der Endphase konnten wir uns dann vollkommen auf die Kernfunktionen konzentrieren.
Insgesamt lässt sich sagen, dass das Modul unser Interesse an Web-Anwendungen weiter gestärkt hat, wir sehr gezielt an diese Herangeführt wurden und auch viel über dieses Thema gelernt haben. Trotz der Tatsache, dass keines unserer Teammitglieder Vorwissen hatte, waren wir in der Lage die meisten unserer Ziele zu erreichen.
Mitnehmen können wir vor allem, dass wir strukturierter und sauberer an der Art unserer Programmierung arbeiten müssen, damit wir "cleaner" Code zustande bringen können. Ebenso haben wir gemerkt, dass wir mehr üben müssen mit asynchronen Callback-Funktionen zu arbeiten. Wir hatten insgesamt zu wenig Erfahrung, um unseren Code professionell zusammenzufassen und kurz zu gestalten.
Alles in allem war unsere Zusammenarbeit sehr gut, sehr förderlich für die ganze Gruppe und das Ergebnis unseres Projekts.

#####Arbeitsmatrix

#####Problemstellung Ideenfindung
Phuong Thuy Duong: 33; Markus: 33, Roman: 33

#####Dienstgeber Server
Phuong Thuy Duong: 33, Markus: 33, Roman: 33

#####Dienstnutzer Server
Phuong Thuy Duong: 33, Markus 33, Roman: 33

#####Frontend
Phuong Thuy Duong: 33, Markus 33, Roman: 33

#####Bugs fixen
Phuong Thuy Duong: 33, Markus: 33, Roman: 33

#####Inhalte, wie Texte, Bilder usw aufbereiten
Phuong Thuy Duong: 33, Markus: 33, Roman: 33

#####Datenbankbefüllung
Phuong Thuy Duong: 33, Markus: 33, Roman: 33

#####Testing
Phuong Thuy Duong: 33, Markus: 33, Roman: 33

#####Dokumentation
Phuong Thuy Duong: 33, Markus: 33, Roman: 33

#####Insgesamt
Phuong Thuy Duong: 33, Markus: 33, Roman: 33