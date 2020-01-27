## Programmiersprache

Da die Wartung der Software durch SeaWatch selbst erfolgen soll, sollte eine Programmiersprache verwendet werden, die das spätere Wartung- und Betriebsteam beherrscht. Zur Auswahl stehen Python und Node.js. Da der Entwicklungszeitraum für die Software eher gering ist und Python in Kombination mit Django einem bereits viele Features für eine schnelle Entwicklung bereitstellt hat das Team sich für Python in Kombination mit Django entschieden.

## Deploymentumgebung

Da SeaWatch keine eigenen Server besitzt, soll die Anwendung später in einer Cloud laufen. Für die Phase der Entwicklung hat sich das Team für Heroku entschieden, da Heroku einfach aufgesetzt werden kann und in kleinem Umfang kostenfrei genutzt werden kann. Heroku in der kostenfreien Version kann jedoch nicht als spätere Produktionsumgebung dienen, da die Datenbanken nicht verschlüsselt sind. Dies ist jedoch gegen Aufpreis möglich.

## Datenschutz

Die Anwendung muss DSGVO konform sein. Dazu muss gemeinsam mit SeaWatch ein Konzept ausgearbeitet werden. 

## Datensicherheit

Ebenso sollten die Datenbanken verschlüsselt sein. Sensible Daten, wie z.B. Adressen und Passkopien sollen nur in einem System hinter einem VPN verschlüsselt abgelegt werden. Ebenfalls muss für die Produktion ein Backup und Recovery Konzept erstellt werden.