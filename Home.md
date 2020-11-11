# Welcome
Welcome to the vogelkast monitor wiki!

De vogelkast monitor is een systeem ontworpen om video opnames te kunnen maken van het inwendige van een vogelkast en deze vervolgens toegankelijk
te stellen aan de eigenaar via een wifi verbinding. Hier bovenop worden ook nog temperatuur metingen gemaakt die samen met de vids ook toegankelijk gemaakt worden. De hele opstelling word ook gevoed met een batterij uitgeruste zonne-cell.
## Onderdelen
De volgende componenten zullen nodig zijn voor het project:
* Raspberry pi 4 B
* micro SD card van 16GB of meer
* Raspberry Pi Noir Camera V2
* PIR sensor
* 2x DHT11 sensors
* Solar Power Manager For 12V Lead-Acid Battery
* Victron Solar Panel 30W-12V Poly 655x350x25mm
* A 12V lead-acid battery with a maximum of 4A (BP20-12-B1)

[De hardware](https://github.com/StefIIDuce/vogelkastMonitor/wiki/Onderdelen)
## Opbouw
De opstelling op de RPi bestaat uit de camera, PIR- en DHT sensoren. De camera is aangesloten op de connector op de RPi en de andere componenten zijn verbonden met de GPIO pinnen. Voor het verbindingsschema volg de link.

[Schema en aansluiting](https://github.com/StefIIDuce/vogelkastMonitor/wiki/Opbouw)
# Installatie
## Het programma
Het python programma is opgedeeld in vijf delen. Het eerste is initialisatie van variabelen en declaraties. Het tweede maakt de opnames en slaat deze op in een folder. Het derde maakt de temperatuur metingen en slaat hun resultaten op in een tekst file. Het vierde update alle variabelen en formatteert de opnames. Het laatste is de main lus, deze plaatst ook alle files en vid's in de web server folder.

Er is dan ook nog het support programma. Deze heeft de enige functie van het up to date houden van een tekst file voor de temperatuur meting.

[Main Python Programma](https://github.com/StefIIDuce/vogelkastMonitor/blob/main/Vogelkast/Vogelkast.py)

[Python Support Programma](https://github.com/StefIIDuce/vogelkastMonitor/blob/main/Vogelkast/temptime.py)
## File sharing
Voor het toegankelijk maken van de files wordt gebruik gemaakt van apache2 server software. De reden hiervoor is de eenvoudigheid van de opstelling. Na installatie worden files die in de web folder geplaatst worden onmiddellijk toegankelijk voor download.
## Wifi netwerk
De reden voor een wifi verbinding is omdat de opstelling in een afgelegen gebied moet kunnen functioneren waar Ethernet niet toepasbaar is. De meet data en video's moeten ook van de RPi gehaald kunnen worden zonder het nest te storen. Een GSM verbinding wordt niet gebruikt omdat de pakketten te groot zijn.
## script
Het installeren van de software vereist niet veel werk. Het meeste werk zit zich meer in het voorbereiden van het RPi os. Het installatie script zelf regelt alles van installeren van software, maken van folders en plaatsen van config files op een deel na. Dit is het aanpassen van de crontab folder, omdat deze beveiligd is moet deze manueel aangepast worden. Voor meer informatie zie de README file in de Code tab boven of de link onder.

[README.md](https://github.com/StefIIDuce/vogelkastMonitor/blob/main/README.md)