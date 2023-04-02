## Analyseren

Het visitekaartje wat ik in de eerste week heb gemaakt is leuk maar ik wil graag iets compleet anders gaan maken dit keer. Ik had er woensdag alleen niet genoeg tijd voor om een hele nieuwe te ontwerpen en bouwen dus heb er toen voor gekozen om mijn oude een beetje te verbeteren en met Node.js en Json op cyclic.sh te zetten. Nu heb ik wat meer tijd en heb ook heel veel zin om met Figma te gaan oefenen, ook had ik als feedback bij mijn assessment om meer te oefenen en leren over design, dus daar leek dit mij een goede gelegenheid voor.

## Ontwerpen

Bij het bedenken van ideëen heb ik eerst een aantal schetsen gemaakt, deze schetsen ben ik gaan uitwerken in Figma. Door dit te gaan uitwerken heb ik kunnen oefenen met shortcuts zoals ctr D (dupliceren). Ook heb ik gevonden hoe ik vormen kan samenvoegen tot een geheel. Ik ben erachter gekomen dat je foto's via [adobe](https://www.adobe.com/express/feature/image/convert/svg) gemakkelijk to een SVG kan converteren. Dit vond ik een leuk idee om te doen met een aantal foto's. Ook heb ik foto's gebruikt van the Hubble telescoop op de [Nasa](https://www.nasa.gov/mission_pages/hubble/multimedia/index.html) website. Ik vond het leuk en uitdagend om mijn ontwerpen uit te werken in figma. Bekijk hieronder mijn screenshots van wat ik heb gemaakt. Het is gelijk een soort van wireflow:

![image](https://user-images.githubusercontent.com/101579892/218269205-f184a330-665e-4079-b074-95cd225f8dc2.png)

![image](https://user-images.githubusercontent.com/101579892/218269224-eea9fd4b-883e-41ed-a8ef-12f5afc64eee.png)

![image](https://user-images.githubusercontent.com/101579892/218269255-22adc40f-ca29-4ec2-bfc1-460c2e706980.png)

![image](https://user-images.githubusercontent.com/101579892/218269317-2048edf0-7d3c-47ba-889e-c9a1346c68a4.png)

![image](https://user-images.githubusercontent.com/101579892/218269347-331b4790-adfa-4246-9d35-86243fa478ca.png)

![image](https://user-images.githubusercontent.com/101579892/218494391-c9054b03-1a3c-45d5-8311-8b15ea9d4dc4.png)


Het gaat een hele uitdaging worden om dit uit te werken in code.

## Bouwen

### position: relative; z-index
Ik had bij het bouwen van mijn designs al snel problemen. Gelukkig kon ik chatgpt vragen of die wist hoe ik het kon oplossen. Ik had namelijk een object dat ik maar niet achter een ander object verscholen kreeg met de z-index. Dit bleek te komen omdat ik het geen position: relative had gegeven. Nadat ik dit aan beide objecten had gegeven deed de z-index het wel:)

### remove()

Ik wilde graag met JS maken dat als je op de Ja knop drukte dat de Nee knop verdween. Dit is gelukt met de hulp van chatgpt. Bekijk de volgende code:

```JS
buttonNo.remove();
```

deze code had ik toegevoegd binnen de functie die in gang werd gezet als je op ja klikt.


### Z-index voor SVG's

De z-index werkte niet om een paar paths binnen de svg boven anderen te laten komen. Ik vroeg het aan chatgpt en die verteld emij dat het aan de volgorde in de markup ligt. Dus ik heb in de HTML de volgorde aangepast en dit werkte :)

### Social media iconen op Mars

Het is mij niet gelukt om de social media iconen met links naar mijn socialmedia toe te voegen. Ik kreeg problemen met mijn animaties van in en uit zoomen. Ik had bedacht om de text van de andere planeten en ook de iconen altijd precies in het midden te laten weergeven door lagen met div's toe te voegen en flexbox te gebruiken, maar helaas is dat nog niet gelukt.

## Integreren

Omdat ik al een visitekaartje met node.js had gemaakt, had ik bedacht om mijn nieuwe visitekaartje eerst zonder node.js te maken in een heel nieuw bestand. Dit deed ik ook voor het geval ik er niet tevreden genoeg mee zou zijn, dat ik het niet persé online zou hoeven te zetten. Maar ik ben op dit moment tevreden met wat ik heb gemaakt en heb de code in Node.js overgezet, en mijn andere visitekaartje heb ik in de comments gezet. Omdat het al geïntergreerd was met cyclic.sh werd het online automatisch aangepast toen het op github stond. 

## Testen

Bij het testen zag ik een aantal verbeterpunten. Bijvoorbeeld als je op de mobiele versie bent dat als je klikt op een planeet dat die eventjes een soort blauwe active kleur krijgt. Dat moet eigenlijk weggehaald worden, maar ik weet niet hoe. Ook denk ik dat de SVG's een beetje groot zijn waardoor de animatie op mijn telefoon vaak hapert. Dat zou ik graag beter hebben. En verder vind ik de tekst niet altijd netjes in binnen de planeet, en is de praatballon soms niet netjes. Dit zijn allemaal verbeterpunten waar ik nu niet aan ga werken omdat ik verder ga met de squadpage. Maar als ik ermee verder ga zou ik ook een accessibility test moeten doen.

### Lighthouse test

Ik heb nog geen handmatige accessibility test gedaan voor mijn visitekaart, maar ik heb wel al een lighthouse test gedaan en die kreeg een 100% score:

![image](https://user-images.githubusercontent.com/101579892/229353615-b0e1cc95-5dba-4d02-91fa-58e734ecc3ac.png)
