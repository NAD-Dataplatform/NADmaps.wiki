In deze workshop verkennen we de basisfunctionaliteiten van QGIS en de NAD plugin.

Benodigdheden:
* Een laptop waarop QGIS geïnstalleerd is. [Hier te downloaden](https://qgis.org/download/)
* Een werkende internetverbinding.
* Een externe muis (dit werkt vaak prettiger dan een touchpad).

Na deze workshop kun je:
* Gebruik maken van de NAD plugin.
* Kaartlagen toevoegen vanuit de NAD plugin.
* Een export maken naar afbeelding of pdf.

# Plugin installeren

Er zijn verschillende manieren om kaartlagen te openen in QGIS. Voor deze workshop gaan we gebruik maken van de NAD plugin.

1. Open QGIS
2. Ga naar de plugin manager:
3. Klik bovenin op 'Plug-ins' > 'Plug-ins beheren en installeren ...'

<img width="718" height="176" alt="image" src="https://github.com/user-attachments/assets/3bf48af5-e597-4a05-a991-30728d5d7e9c" />

De Plug-in manager wordt geopend, dit ziet er als volgt uit

<img width="748" height="303" alt="image" src="https://github.com/user-attachments/assets/3a4b1b8f-1613-4cb9-8031-4a28208fb208" />

4. Klik linksboven op 'Alles'

<img width="745" height="314" alt="image" src="https://github.com/user-attachments/assets/547f8686-82c1-412d-ab2f-dccb539cdb2e" />

5. Typ in de zoekbalk 'NAD waterketen kaarten'. Er blijft 1 zoekresultaat over.

<img width="566" height="228" alt="image" src="https://github.com/user-attachments/assets/1983d027-7857-4448-815e-9bd9fbc5a218" />

6. Selecteer de NAD plugin.
7. Klik rechtsonderin op 'Plugin installeren'.

<img width="232" height="118" alt="image" src="https://github.com/user-attachments/assets/6ff6f9e4-1321-4c64-a24f-4e3e2d558206" />

8. Je wordt gevraagd om een werkmap te kiezen. Deze werkmap is de plek op je computer waar je onder andere je afbeeldingen opslaat. Browse op je computer en kies een goede locatie.

Er is nu een NAD knopje toegevoegd.

<img width="43" height="36" alt="image" src="https://github.com/user-attachments/assets/92cfe449-389f-4826-9ebf-408016dc7714" />

9. Klik hierop om de plugin te starten.

10. Aan de rechterkant van het scherm zou nu de plugin moeten verschijnen. Als er boven of onder de plugin nog een ander paneel geopend is dan kun je deze sluiten. Aan de linkerkant zou alleen het 'Lagen' paneel zichtbaar moeten zijn.

# Aan de slag!

## Help functie
Nog even vooraf: In de plugin is rechts bovenin een vraagtekentje zichtbaar, als je hierop klikt dan wordt de Wiki geopend waar uitleg te vinden is.

<img width="509" height="94" alt="image" src="https://github.com/user-attachments/assets/ee376bd9-3f52-4946-acc3-272bd806c723" />

## Je eerste kaart inladen
Nu de plugin succesvol is geïnstalleerd, kunnen we een kaart inladen.
1. Open het tabblad 'Alle kaartlagen'. Hier staat een grote lijst met allemaal kaartlagen die publiek beschikbaar zijn.

<img width="509" height="287" alt="image" src="https://github.com/user-attachments/assets/935f109a-10de-462a-900a-5975f0837465" />

2. Voor nu laden we alleen een achtergrondkaart in. Dubbelklik op 'Achtergrondkaart'. De kaart van Nederland wordt nu zichtbaar. Hier kun je op inzoomen (er zijn zoomknopen in QGIS, maar je kan ook het scroll-wieltje van de muis gebruiken) en heen en weer bewegen (sleep de kaart heen en weer met je linkermuis-knop ingedrukt).

- Zoomknoppen: <img width="94" height="31" alt="image" src="https://github.com/user-attachments/assets/577d0074-c3ad-47d0-bbbc-8af6660ae2f6" /> 
- Slepen: <img width="25" height="28" alt="image" src="https://github.com/user-attachments/assets/0241aba1-7e03-45bf-9d53-8e201404fbba" /> 

In het tabblad 'Actieve lagen' is nu te zien dat deze laag is ingeladen. Later zullen we dit tabblad gebruiken om een andere opmaak te kiezen, op te slaan of te verwijderen.

<img width="508" height="172" alt="image" src="https://github.com/user-attachments/assets/0364c276-2b32-489c-8c98-fdb71d0ff457" />


## Lagen

De achtergrondkaart is een voorbeeld van een laag die is ingeladen. In QGIS kun je inzichten creëren door verschillende kaartlagen over elkaar heen te leggen. Bijvoorbeeld de achtergrondkaart met daarop alle putten van een rioolstelsel. 

Binnen QGIS kun je in het 'Lagen' paneel regie houden over alle lagen. Hier zie je het overzicht van alle ingeladen kaartlagen. 

**Let op! De volgorde van lagen is ook de volgorde zoals het zichtbaar is in het canvas.** Soms is een laag niet zichtbaar omdat hij 'verstopt' zit achter een andere laag. Door de laag in het lagenpaneel naar boven te slepen wordt hij zichtbaar.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/b6b02023-ecc0-466d-82c0-ecb863c7ea47" />

1. De opmaak aanpassen van een geselecteerde laag
2. Een geselecteerde laag verwijderen
3. De legenda van een laag open- of dichtklappen
4. Een laag zichtbaar of onzichtbaar maken

Verwijder de achtergrondkaart door eenmaal op de naam te klikken en dan op het symbooltje met het vierkant met rode vakje rechtsonder te klikken. Het scherm met de kaart is nu weer wit omdat er geen laag is om weer te geven. Later zullen we verder op de mogelijkheden voor lagen ingaan.


## Een locatie zoeken

Naast inzoomen en schuiven op de kaart is het ook mogelijk om een locatie te zoeken via de zoekbalk die altijd zichtbaar is in de plugin.

Zodra je begint met typen, verschijnen er suggesties in beeld. Door een suggestie aan te klikken of op 'Ga naar' te klikken, zoomt QGIS naar de gekozen locatie.
1. Laad eerst weer een achtergrondkaart in. Ga naar het tabblad 'Alle kaartlagen' en dubbelklik op de 'Achtergrondkaart'.
2. Type in de bovenste zoekbalk (_Typ de naam van een gemeente of buurt..._) een gemeente/ plaats/ adres naar keuze. In dit voorbeeld vulden we het adres in van de Gemeentewerf Pijnacker-Nootdorp:

<img width="507" height="186" alt="image" src="https://github.com/user-attachments/assets/d4c8b493-60e7-48b4-a8c7-9329fc6db4a4" />


## Themasets

Om het makkelijk te maken, zijn er in de plugin Themasets beschikbaar. Het is dan niet nodig om zelf meerdere lagen te openen en een geschikte opmaak te kiezen. Een themaset is een verzameling van lagen en een opmaak per laag. In het plaatje hieronder is te zien welke thema's er beschikbaar zijn, op basis van wensen en behoeften kunnen deze algemene themasets uitgebreid worden. 

<img width="509" height="378" alt="image" src="https://github.com/user-attachments/assets/256b182b-7a1b-42d0-9e3b-3fcd3a27ce0c" />

1. Selecteer de 'Gemalen' themaset. Als je op een thema klikt dan verschijnt onderin beeld welke lagen en opmaak er in het thema zitten.

<img width="484" height="206" alt="image" src="https://github.com/user-attachments/assets/0ff349ca-1782-4360-b8a5-77a0ebe0b04a" />

2. Dubbelklik op 'Gemalen'. De elementen van de themaset worden nu ingeladen.

<img width="900" alt="image" src="https://github.com/user-attachments/assets/aa6c8d5a-51c0-4ea5-81ad-03f9a06c28fe" />


## Exporteren

[De exportfunctie wordt uitgebreid uitgelegd in dit onderdeel van de wiki](https://github.com/NAD-Dataplatform/NADmaps/wiki/2.-Gebruik-plugin#exporteren)

In deze workshop gaan we een afbeelding maken van de gemalen-kaart op de gewenste locatie. 
1. Ga naar 'Exporteren' tabblad
2. Stel instellingen in

<img width="502" height="499" alt="image" src="https://github.com/user-attachments/assets/05f2834f-89e3-47d6-abdb-d1637e8e08d8" />

3. Zoek het bestand op in de werkmap en controleer het resultaat

<img width="800" alt="gemalen" src="https://github.com/user-attachments/assets/3ce4313a-479e-4acf-9079-71043186da51" />


## Instellingen

Tot slot is er een tabblad met Instellingen. Niet sexy, wel handig. Hier kun je onder andere:
* De werkmap wijzigen
* Een werkgebied kiezen
* De plugin automatisch laten starten

Het tabblad ziet er als volgt uit:

<img width="508" height="585" alt="image" src="https://github.com/user-attachments/assets/5bbe9459-00bf-4805-abe0-51b9ee4644ab" />

Voor deze workshop beperken we ons tot het tabje 'Werkgebied' en 'Automatisch opstarten'.

**Werkgebied**

Het is meestal niet nodig om een kaart van heel Nederland in te laden. Met deze optie kun je een standaard werkgebied opslaan en vervolgens een vinkje aanzetten om hier naartoe te zoomen als de plugin wordt gestart.

1. Zoek bovenin naar een locatie en bevestig de zoekopdracht (QGIS zoomt nu naar deze locatie).
2. Klik vervolgens bij 'Werkgebied' op 'Opslaan' de zoekopdracht wordt nu overgenomen in het tekstveld.
3. Zet nu het vinkje 'Zoom naar dit gebied bij opstarten aan'

De volgende keer dat je de NAD plugin opstart, zal de plugin automatisch zoomen naar de opgeslagen locatie.

**Automatisch opstarten**

Deze spreekt voor zich. Als je het vinkje aanzet dan zal de plugin automatisch openen nadat QGIS opgestart is.
1. Zet het vinkje aan.

# Afronding

We hebben de volgende onderwerpen behandeld:

* Installatie van de NAD plugin
* Zoeken in kaartlagen
* Lagen toevoegen
* Themasets
* Exports maken
* Plugin instellingen

<img width="300" alt="image" src="https://github.com/user-attachments/assets/ae57a95b-62d3-451b-85cb-a845a3db5857" />

[Ga verder met workshop 2](https://github.com/NAD-Dataplatform/NADmaps/wiki/Workshop-2:-Verdieping)