# Integreren

## Basic layouts

### Basic 1
Link: https://daancarst.github.io/the-client-layout-in-css/src/basic/basic-layout-1.html
De eerste van de basic layout was op het begin nog een beetje kijken hoe grid precies werkt omdat ik het niet eerder heb gebruikt. hier heb ik in Column 4x fr gebruikt zodat ik aan de zijkanten nog wat extra legen ruimte heb, wat row betreft heb ik er 3 gebruikt omdat er 3 balken op elkaar staan.

### Basic 2
Link https://daancarst.github.io/the-client-layout-in-css/src/basic/basic-layout-2.html
Hier heb ik in column weer 4x fr gebruikt maar als ik erop terug kijk had ik beter 3x fr gebruiken aangezien alles onder elkaar staat. Row heb ik 4x fr gebruikt omdat alles op elkaar staat.

### Basic 3
Link: https://daancarst.github.io/the-client-layout-in-css/src/basic/basic-layout-3.html
Hier heb ik bij beide row en column 4x fr gebruikt omdat alles op elkaar staat en omdat er aan de onderkant twee blokken naast elkaar staan. In row ben ik ook begonnen met een 3fr zodat het bovenste blok een stuk groter is dan de andere 3.

### Basic 4
Link: https://daancarst.github.io/the-client-layout-in-css/src/basic/basic-layout-4.html
Bij basic 4 heb ik weer bij beide row en column 4x fr gebruikt, dit keer is wel bij de 2de van column 3fr zodat de 2 rechter blokken groter zijn dan de rest.

### Basic 5
Link: https://daancarst.github.io/the-client-layout-in-css/src/basic/basic-layout-5.html
Hier heb ik weer bij beide row en column 4x fr gebruikt alleen bij de eerste en laatste van row is het .5fr.

### Basic 6
Link: https://daancarst.github.io/the-client-layout-in-css/src/basic/basic-layout-6.html
Deze was wel even wat lastiger dan de 5 die hier voor kwamen. hier heb ik bij column 5x 1fr gebruikt omdat er op 1 punt 3 blokken naast elkaar moeten. Bij row heb ik gewoon nog 4x fr kunnen gebruiken.

### Basic 7 
Link: https://daancarst.github.io/the-client-layout-in-css/src/basic/basic-layout-7.html
Voor deze geld een beetje het zelfde als de vorige maar dan andersom, hier heb ik bij column gewoon 4x 1fr kunnen gebruiken maar heb ik bij row 5x 1fr moeten gebruiken omdat er op 1 punt 3 naast elkaar staan.

### Basic 8 
Link: https://daancarst.github.io/the-client-layout-in-css/src/basic/basic-layout-8.html
Deze was eigenlijk ook een beetje het zelfde als basic 7 omdat er 3 naast elkaar staan alleen heb ik hier 5x 1fr moeten gebruiken bij column.

### Basic 9
Link: https://daancarst.github.io/the-client-layout-in-css/src/basic/basic-layout-9.html
De laatste was best makkelijk, beide row en column heb ik 4x 1fr gegeven alleen heb ik bij row de laatste .5fr gemaakt zodat de onderste balk een stuk kleiner is en heb ik bij column de 3de 2fr gemaakt zodat het een groter blok is dan de rest.

## Advanced Layouts

### Advanced 1 
Link: https://daancarst.github.io/the-client-layout-in-css/src/advanced/advanced-layout-1.html
Op het begin dacht ik veel te moeilijk na over deze, ik kon namelijk niet bedenken dat dit met grid kon dus had ik hem met flexbox opgelost. Toen ik klaar was met alle advanced keek ik even terug naar alles en zag het weer en had toen pas door dat hij enorm makkelijk was en dat ik gewoon een paar vakken leeg moet houden. Daarom heb ik hem nu opgelost door bij columns 5x 1fr te gebruiken en bij row 4x en bij grid area dus naast elke balk 1 leeg blok.

### Advanced 2
Link: https://daancarst.github.io/the-client-layout-in-css/src/advanced/advanced-layout-2.html
Deze heb ik vind ik erg creatief opgelost, hier heb ik bij row 5x 1fr en heb ik eerst een leeg blok gevolgd door de header en de nav die ik op dezelfde grid area heb gezet met een rotate van 25 en 335 graden gevolgd door weer een leeg blok om zo plek voor het kruis te maken.

### Advanced 3 
Link: https://daancarst.github.io/the-client-layout-in-css/src/advanced/advanced-layout-3.html
Deze was relatief makkelijk ik had de hele rechter kan 1 object gemaakt en daar links van heb ik 3 andere objecten geplaatst, verolgens heb ik met **grid-column: 1/3;** gezorgd dat heb object overliep met het blok rechts.

### Advanced 4
Link: https://daancarst.github.io/the-client-layout-in-css/src/advanced/advanced-layout-4.html
Met deze had ik enorm veel moeite omdat ik niet echt makkelijk kon vinden hoe je een schuine lijn kon toevoegen aan zo'n object. Uiteindelijk had ik het wat rond gevraagd en had iemand me geholpen door te zeggen dat het kon met **clip-path: polygon**. Na een hele tijd daarmee te spelen is het me gelukt om een soort van gelijkenis erin te hebben.

### Advanced 5
Link: https://daancarst.github.io/the-client-layout-in-css/src/advanced/advanced-layout-5.html
Deze kostte mij heel veel moeite om te achterhalen hoeveel fr ik bij row en column nodig zou hebben. Ik was uitegkomen op 8x fr in column en 9x bij row. Bij deze was mij ook verteld door een andere eerste jaars dat het makkelijker is om bij elk element **grid-column & grid-row** tegebruiken omdat het wat overzichtelijker is dan dat je allemaal puntjes moet zetten in **grid-template-area**.

### Advanced 6 
Link: https://daancarst.github.io/the-client-layout-in-css/src/advanced/advanced-layout-6.html
Deze was achteraf best wel prima te doen aangezien ik net achter **z-index** ben gekomen en dat erg helpt om ervoor te zorgen dat bepaalde objecten voor andere komen te staan. Deze heb ik dus opgelost door de grid te tellen via de inspect op google en alles zo te plaatsen in zin row/column.

### Advanced 7
Link: https://daancarst.github.io/the-client-layout-in-css/src/advanced/advanced-layout-7.html
Deze was ook wel prima te doen aangezien ik het gevoel had dat hij een beetje het zelfde was als een andere maar dan met een **transform: rotate(25deg);** op sommige objecten en een andere placement. Hier heb ik 9x 1fr gebruikt voor row en 8x voor column. Hier heb ik ook weer z-index gebruikt om ervoor te zorgen dat alles achter de goede blokken stond.

### Advanced 8
Link: https://daancarst.github.io/the-client-layout-in-css/src/advanced/advanced-layout-8.html
Dit is de enige waar ik het gevoel bij het dat het me echt niet lukte omdat ik erg veel moeite had met het plaatsen van het blok rechts onder en links boven. Ik heb geprobeerd om de blokken weer een rotate te geven maar het is met nooit echt gelukt om deze goed te krijgen.

### Advanced 9 
Link: https://daancarst.github.io/the-client-layout-in-css/src/advanced/advanced-layout-9.html
Deze was erg makkelijk nadat ik iemand had gevraagd hope je de blokken rond krijgt, dit heb ik toen dus gefixed met **border-radius: 50%;**. Hier heb ik ook weer z-index gebruikt om alles op de goede volgorde te zetten.
