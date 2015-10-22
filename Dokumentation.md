###EIS-Projekt

###Marktrecherche

<br> http://www.stadt-koeln.de/leben-in-koeln/verkehr/parken/
<br> http://www.koeln.de/apps/parken/ <br>

###Kommunikationsmodell

<b>Zielgruppe </b>
<br><br>
Die Zielgruppe sind die Studenten, Professoren, Wissenschaftlichen Mitarbeitern und die Besucher der TH - Gummersbach die freie Parkplätze suchen. Hierbei soll es den Autofahren möglich sein schneller einen freien Parkplatz zu suchen/bekommen.  <br><br><br>

<b>Kommunikationsparadigmen</b>
<br><br>
Die Application beruht auf synchronen und asynchronen Datenübertragungsvorängen.
Synchron: die übertragen der Route, die zum nächsten freien Parkplatz führt. 
Asynchron: Datenübertragung finden man bei push notifications, die erscheinen, sobald 
auf einem beobachteten Parkplatz wieder ein Platz frei wird.
<br><br>
<b> Ressourcen: </b>
<br>
GET: <br> 
PUT: <br>
POST: <br>
DELETE: Löschen <br>
<br>
Es werden folge Ressourcen für das Parkplatzsystem benötigt: <br>

<table>
<tr><td>Ressourcen</td><td>HTTP-Methoden</td></tr>
<tr><td>GPS Standort der Parkplätze</td><td>GET,POST</td></tr>
<tr><td>Parkplätze</td><td>GET,POST</td></tr>
<tr><td>Parkpreise</td><td>GET,PUT,POST</td></tr>
<tr><td>Parkzeiten</td><td>GET,PUT,POST</td></tr>
<tr><td>Platzstatus</td><td>GET,PUT</td></tr>
<tr><td>User</td><td></td></tr>
<tr><td>Sensor</td><td>GET,PUT</td></tr>
</table>

