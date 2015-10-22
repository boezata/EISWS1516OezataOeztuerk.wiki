###EIS-Projekt

###Marktrecherche

http://www.stadt-koeln.de/leben-in-koeln/verkehr/parken/
<br> http://www.koeln.de/apps/parken/ <br>

###Kommunikationsmodell

<b>Zielgruppe </b>
<br>
Die Zielgruppe sind die Studenten, Professoren, Wissenschaftlichen Mitarbeitern und die Besucher der TH - Gummersbach die freie Parkplätze suchen. Hierbei soll es den Autofahren möglich sein schneller einen freien Parkplatz zu suchen/bekommen.  <br><br>

<b>Kommunikationsparadigmen</b>
<br><br>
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

