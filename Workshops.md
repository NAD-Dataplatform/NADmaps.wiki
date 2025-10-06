# De basis

In deze workshop verkennen we de basisfunctionaliteiten van QGIS en de NAD plugin.

Benodigdheden:
* Een laptop waarop QGIS geïnstalleerd is. [Hier te downloaden](https://qgis.org/download/)
* Een werkende internetverbinding.
* Een muis (dit werkt vaak prettiger).

Na deze workshop kun je:
* Gebruik maken van de NAD plugin.
* Kaartlagen toevoegen vanuit de NAD plugin.
* Een export maken van het canvas.

## Plugin installeren

Er zijn verschillende manieren om kaartlagen te openen in QGIS. Voor deze workshop gaan we gebruik maken van de NAD plugin.

**Open QGIS**

Ga naar de plugin manager:
* Klik bovenin op 'Plug-ins' > 'Plug-ins beheren en installeren ...'

<img width="718" height="176" alt="image" src="https://github.com/user-attachments/assets/3bf48af5-e597-4a05-a991-30728d5d7e9c" />

De Plug-in manager wordt geopend, dit ziet er als volgt uit

<img width="748" height="303" alt="image" src="https://github.com/user-attachments/assets/3a4b1b8f-1613-4cb9-8031-4a28208fb208" />

Klik linksboven op 'Alles'

<img width="745" height="314" alt="image" src="https://github.com/user-attachments/assets/547f8686-82c1-412d-ab2f-dccb539cdb2e" />

* Typ in de zoekbalk 'NAD waterketen kaarten'.
* Er blijft 1 zoekresultaat over.

<img width="566" height="228" alt="image" src="https://github.com/user-attachments/assets/1983d027-7857-4448-815e-9bd9fbc5a218" />

* Selecteer de plugin.
* Klik rechtsonderin op 'Plugin installeren'.

<img width="232" height="118" alt="image" src="https://github.com/user-attachments/assets/6ff6f9e4-1321-4c64-a24f-4e3e2d558206" />

Er is nu een NAD knopje toegevoegd.

<img width="43" height="36" alt="image" src="https://github.com/user-attachments/assets/92cfe449-389f-4826-9ebf-408016dc7714" />

* Klik hierop om de plugin te starten.

Werkmap kiezen nog toevoegen

## Je eerste kaart inladen

Nu de plugin succesvol is geïnstalleerd, kunnen we een kaart inladen.
* Open het tabblad 'Alle kaartlagen'.

Dat ziet er als volgt uit:

<img width="509" height="287" alt="image" src="https://github.com/user-attachments/assets/935f109a-10de-462a-900a-5975f0837465" />

Voor nu laden we alleen een achtergrondkaart in.
* Dubbelklik op 'Achtergrondkaart'.

De kaart van Nederland wordt nu zichtbaar. Hier kun je op inzoomen en heen en weer bewegen.

In het tabblad 'Actieve lagen' is nu te zien dat deze laag is ingeladen:

<img width="508" height="172" alt="image" src="https://github.com/user-attachments/assets/0364c276-2b32-489c-8c98-fdb71d0ff457" />

Later zullen we dit tabblad gebruiken om een andere opmaak te kiezen, op te slaan of te verwijderen.

**Een locatie zoeken**

Naast inzoomen en schuiven op de kaart is het ook mogelijk om een locatie te zoeken via de zoekbalk dit altijd zichtbaar is in de plugin.

Zodra je begint met typen, verschijnen er suggesties in beeld. Door een suggestie aan te klikken of op 'Ga naar' te klikken, zoomt QGIS naar de gekozen locatie.
* Probeer dit uit met een gemeente/ plaats/ adres.

Voorbeeld: Gemeentewerf Pijnacker-Nootdorp

<img width="507" height="186" alt="image" src="https://github.com/user-attachments/assets/d4c8b493-60e7-48b4-a8c7-9329fc6db4a4" />

## Lagen

De achtergrondkaart is een voorbeeld van een laag die is ingeladen. QGIS wordt vooral handig als je meerdere lagen over elkaar heen legt. Bijvoorbeeld de achtergrondkaart met daarop alle putten van een rioolleiding.

Binnen QGIS kun je in het 'Lagen' paneel regie houden over alle lagen. Je kunt hier onder andere:
* Een overzicht zien van alle lagen.
* Een laag toevoegen/ verwijderen.
* Een laag zichtbaar/ onzichtbaar maken.
* De opmaak aanpassen.

Het venster is nu nog overzichtelijk omdat we alleen achtergrond kaart hebben ingeladen:

<img width="294" height="216" alt="image" src="https://github.com/user-attachments/assets/63c74fae-1325-429a-b618-938be6f673f3" />

Verwijder deze laag door eenmaal op de naam te klikken en dan op het symbooltje met het vierkant met rode vakje rechtsonder te klikken.
Het canvas is nu leeg want er is geen laag meer om te tonen.

Later zullen we verder op de mogelijkheden voor lagen ingaan.

## Themasets

Om het makkelijk te maken, zijn er in de plugin Themasets beschikbaar. Het is dan niet nodig om zelf meerdere lagen te openen en een geschikte opmaak te kiezen. Een themaset is een verzameling van lagen en een opmaak per laag. In het plaatje hieronder is te zien welke thema's er beschikbaar zijn, op basis van wensen en behoeften kunnen deze algemene themasets uitgebreid worden.

<img width="509" height="378" alt="image" src="https://github.com/user-attachments/assets/256b182b-7a1b-42d0-9e3b-3fcd3a27ce0c" />

Als je op een thema klikt dan verschijnt onderin beeld welke lagen en opmaak er in het thema zitten.

<img width="479" height="200" alt="image" src="https://github.com/user-attachments/assets/26d3c6f7-9eff-4adc-954f-3d60eb156da5" />

* Laad een thema in door er dubbel op te klikken.

Hier een voorbeeld van de BRT achtergrondkaart

<img width="1096" height="741" alt="image" src="https://github.com/user-attachments/assets/6378444b-5089-4a52-ac1b-8102071e54ff" />

## Attributen


