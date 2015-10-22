###EIS-Projekt

###Marktrecherche

http://www.stadt-koeln.de/leben-in-koeln/verkehr/parken/
<br> http://www.koeln.de/apps/parken/ <br>

###Kommunikationsmodell

<b>Zielgruppe </b>
<br>
Die Zielgruppe sind die Studenten, Professoren, Wissenschaftlichen Mitarbeitern und die Besucher der TH - Gummersbach die freie Parkplätze suchen. Hierbei soll es den Autofahren möglich sein schneller einen freien Parkplatz zu suchen/bekommen.  <br><br>

<b>Kommunikationsparadigmen</b>
<br>
Die Application beruht auf synchronen und asynchronen Datenübertragungsvorängen.<br>
<u>Synchron:</u> die übertragen der Route, die zum nächsten freien Parkplatz führt. <br>
<u>Asynchron:</u> Datenübertragung finden man bei push notifications, die erscheinen, sobald 
auf einem beobachteten Parkplatz wieder ein Platz frei wird.
<br><br>
<b> Ressourcen: </b>
<br><br>
GET: <br> 
PUT: <br>
POST: <br>
DELETE: Löschen <br>
<br>
Es werden folge Ressourcen für das Parkplatzsystem benötigt: <br>

<table>
<tr><td><b>Ressourcen</b></td><td><b>HTTP-Methoden</b></td></tr>
<tr><td>GPS Standort der Parkplätze</td><td>GET,POST</td></tr>
<tr><td>Parkplätze</td><td>GET,POST</td></tr>
<tr><td>Parkpreise</td><td>GET,PUT,POST</td></tr>
<tr><td>Parkzeiten</td><td>GET,PUT,POST</td></tr>
<tr><td>Platzstatus</td><td>GET,PUT</td></tr>
<tr><td>User</td><td></td></tr>
<tr><td>Sensor</td><td>GET,PUT</td></tr>
</table>

<br><b>Topics</b> <br>
<table>
<tr><td><b>Topics</b></td></tr>
<tr><td>Stadt</tr></td>
<tr><td>Stadtteil</tr></td>
<tr><td>Einzelner Parkplatz</tr></td>
</table>
<br><br>
Der User kann sich hier entscheiden, in welchem Umfang er einen Parkplatz suchen möchte.
Beim Starten der Applikation wird auf der Startseite Standtorte in seiner Nähe angezeigt. Durch das Suchfeld kann der User aber auch nach Parkplätzen an anderen Orten suchen. Die Suchfunktion könnte man einfach mit in das von google gegebene Suchfeld eingeben. 
<br><br>

<b>Kommunikationsmodell</b> <br>

Unser Kommunikationsmodell zeigt die synchrone und asynchrone Kommunikation zwischen dem Parkplatz suchendem (Anwender) und unserem Parkplatz System. <br><br>

/Users/Selin/Desktop/EISWS1516OezataOeztuerk/MS2/Abbildung1.pdf
Abbildung: Kommunikationsmodell
<br><br>
Unser Parkplatz System Modell sollte einem Parkplatz Sucher (Autofahrer) ermöglichen in seiner nähren Umgebung freie Parkplätze zu finden. Die freien Parkplätze kann der Autofahrer nach unserem Topic Filter umso noch genauere Auswahl der Parkplätze zu bekommen. <br>
Belegte Parkplätze sollte der Autofahrer abonnieren können und bei frei werden eine Rückmeldung bekommen. Das anzeigen, filtern und abonnieren der Parkplätze sollte mit synchroner Kommunikation funktionieren und mit der Asynchronen Kommunikation die update Funktion, die den Autofahrer über neu frei gewordene Parkplätze informiert. <br>
Bei Aufrufen des Apps bekommt der Anwender direkt eine Übersicht über alle Parkplätze die sich in seiner nähren Umgebung befinden. Die Entfernung zu den Parkplätzen ist auf zwei Kilometer Luftlinie eingestellt. Im App hat der Anwender auch die Möglichkeit unter der Suchfunktion eine Adresse einzugeben und bekommt die in der Nähe der eingegebenen Adresse befindenden Parkplätze angezeigt. Durch das Starten des App´s oder durch starten einer Suche wird direkt die Parkplätze die sich in der Nähe befinden abonniert. 
Über die Asynchrone Kommunikation wird der Anwender immer auf den neuesten Stand gehalten, wie viele Parkplätze „belegt“ und „frei“ sind. 