Nu we de basis onder de knie hebben, gaan we dieper in op de functionaliteiten die we in de basis workshop gezien hebben.

Na deze workshop kun je:
* Objecten tonen of verbergen via de legenda
* Attributen bekijken (data achter de visuele representatie)
* Opmaak wijzigen
* Schaal en rotatie wijzigen


# Legenda-objecten
Vorige keer hebben we gezien dat je een hele laag kunt toevoegen of verwijderen. Vaak is een laag opgebouwd uit met een legenda. De objecten in de legenda kan je ook afzonderlijk aan en uitzetten.

Laten we kijken hoe dit er in QGIS uitziet.

1. Start QGIS
2. Laad de achtergrondkaart in
3. Laad het thema 'Riolering'
4. Zoom totdat de riolering zichtbaar wordt. Afhankelijk van hoe ver je bent ingezoomd, zie je nu wel of geen riolering. Om te voorkomen dat er heel veel data wordt ingeladen, gaat QGIS pas data binnenhalen als er ver genoeg ingezoomd is.

Dat ziet er als volgt uit:

<img width="1049" height="712" alt="image" src="https://github.com/user-attachments/assets/8b0d0bc7-8373-4869-b58f-11ce2f5782fd" />

Als je in het lagenpaneel de lagen uitklapt dan ziet die er zo uit:

<img width="289" height="552" alt="image" src="https://github.com/user-attachments/assets/82860fe9-b75b-438b-a304-0433f26b1184" />

5. Zet in de legenda wat items uit en zie dat deze objecten niet meer zichtbaar zijn op de kaart


# Attributen
Veel kaartlagen hebben naast het visuele aspect ook aanvullende informatie. Dit noemen we attributen, denk hierbij aan:
* Bouwjaar
* Hoogte
* Lengte
* Eigenaar
* Etc.

Standaard staat de muis ingesteld op het 'handje'. Hiermee gebruik je de muis om heen en weer te bewegen over de kaart.

<img width="241" height="42" alt="image" src="https://github.com/user-attachments/assets/0e41ac13-8ea1-4009-a84c-7d89dc0590ef" />

Als we informatie willen bekijken van bijvoorbeeld een rioolput dan moet eerst deze instelling aangepast worden.
1. Klik op het icoontje met de i en een cursor (zie hieronder)

<img width="226" height="46" alt="image" src="https://github.com/user-attachments/assets/51a0e8f4-12e4-451d-8e36-a7fd8a9ceb77" />

Met deze instelling kan per laag informatie opgevraagd worden. Let er hierbij op dat je eerst de laag actief maakt waarvan je informatie wil zien.
2. Klik eenmaal op de laag 'Rioolput' in het lagenpaneel. Deze is nu actief gemaakt.
3. Klik nu eenmaal op een cirkel van een rioolput. Er opent een extra schermpje.

<img width="475" height="553" alt="image" src="https://github.com/user-attachments/assets/a50f825c-c481-4891-ab87-317b31bfd934" />

In dit scherm wordt alle informatie getoond die voor die specifieke put is opgeslagen.

4. Maak nu de laag 'Rioolleiding' actief
5. Klik nogmaals op de plek van de put

In het schermpje wordt nu informatie van de leiding getoond omdat deze laag actief is gemaakt.


# Opmaak
Op basis van de data die in een kaartlaag zit, kunnen verschillende opmaakopties gekozen worden. Een mooi voorbeeld hiervan is een CBS kaartlaag. Hier gaan we in dit onderdeel mee aan de slag.

1. Verwijder alle lagen **behalve** de achtergrondkaart
2. Laad nu de laag 'CBS wijken 2019'

Over de achtergrondkaart is nu een laag met de contouren van wijken getoond.

<img width="913" height="683" alt="image" src="https://github.com/user-attachments/assets/65868b49-2802-4fa3-9318-38234f759cf5" />

De kaartlaag van het CBS bevat nog veel meer informatie dan alleen de grenzen van wijken.

3. Schakel weer over naar de attributen cursor 
4. Maak de CBS laag actief door er eenmaal op te klikken
5. Klik op een wijk. Er verschijnt een nieuw venster:

<img width="506" height="117" alt="image" src="https://github.com/user-attachments/assets/b13163d8-5459-487f-a4cb-d7293f0d7ce0" />

6. Deze informatie is niet makkelijk leesbaar omdat QGIS probeert een HTML weergave te tonen. Klik op de tekst 'HTML' en kies voor 'Object'

<img width="497" height="482" alt="image" src="https://github.com/user-attachments/assets/d6f736d1-ba4e-482c-9a36-f45dbe339c2d" />

Nu is zichtbaar welke informatievelden er allemaal beschikbaar zijn. Tot zover niets nieuws, we hebben al eerder attribuutinformatie bekeken. Om nu de overstap naar opmaak te maken, gaan we de opmaak aanpassen op basis van attribuutinformatie. 

7. Selecteer in het tabblad 'Actieve lagen' de CBS laag
8. Onderin komt nu de optie beschikbaar om een opmaak te kiezen
9. Klik op de tekst 'Default' en kies een andere opmaak uit de lijst
10. Bevestig de opmaak door op 'Opmaak laden' te klikken. In het voorbeeld hieronder is gekozen voor 'Wijk aantal inkomensontvangers'

<img width="857" height="617" alt="image" src="https://github.com/user-attachments/assets/1dd72713-6024-4b39-a953-441f24f27d09" />

Sommige kaartlagen hebben deze opmaakopties beschikbaar en andere niet. Als er geen opmaak gekozen kan worden dan is er nog de mogelijkheid om zelf de opmaak aan te passen.

11. Verwijder alle kaartlagen behalve de achtergrondkaart
12. Laad de laag 'Pijnacker-Nootdorp: Rioolleiding' vanuit het tabblad 'Alle kaartlagen'
13. Zoom naar een locatie in Pijnacker-Nootdorp

<img width="927" height="676" alt="image" src="https://github.com/user-attachments/assets/bc19c7e5-999c-4148-8c35-b8b87f145ea5" />

Je ziet dat de rioolleiding nu bijna niet zichtbaar is, zelfs als je inzoomt naar een straat. Hieronder een voorbeeld na het inzoomen naar een straat. Je ziet dat er twee leidingen naast elkaar liggen maar in de opmaak is geen onderscheid gemaakt in wat voor type leiding het is. Waarschijnlijk is er 1 leiding voor vuilwater en 1 leiding voor hemelwater.

<img width="813" height="384" alt="image" src="https://github.com/user-attachments/assets/e8f0d9ce-7a4f-4ff2-968d-06d090c31d9e" />

14. Schakel de cursor weer van het handje naar de attributen cursor
15. Klik een leiding aan. Je ziet dat er een veld voor 'Stelseltype' is (in het voorbeeld hieronder is het een vuilwaterriool)

<img width="560" height="553" alt="image" src="https://github.com/user-attachments/assets/eeb38fb0-413d-4b7d-82ee-1213454f3293" />

De informatie in de velden kunnen we gebruiken om de opmaak van de lijntjes aan te passen. Dat gaan we nu doorvoeren.

16. Dubbelklik op de laag 'Pijnacker-Nootdorp: Rioolleiding'
17. Er verschijnt een venster met extra informatie over de laag

<img width="1100" height="293" alt="image" src="https://github.com/user-attachments/assets/378adc52-3e64-4ed8-9da0-0ade24d494b1" />

18. Klik op het tabblad 'Symbologie'
19. Bovenin staat nu 'Enkel symbool'. Wijzig dit naar 'Categorieën'
20. Bij 'Waarde' kun je nu een veld kiezen. Kies voor 'Stelseltype'

Om alle variaties uit te lezen, klik je onderin op 'Classificeren'. Heel even geduld ...
Nu zie je dat de verschillende opties zijn verschenen en automatisch een onderscheidende kleur hebben gekregen

21. Dubbelklik op de tekst onder de kolom 'Legenda' om de tekst aan te passen
22. Dubbelklik op het kleurtje in de kolom 'Symbool' om de kleur en breedte aan te passen
23. Klik onderin op 'Toepassen'

<img width="789" height="390" alt="image" src="https://github.com/user-attachments/assets/5956fa5f-5b17-4e8f-b5c1-12daaa843ee3" />

# Schaal en rotatie

Als de juiste kaartlagen zijn ingeladen, de lagen de juiste opmaak hebben gekregen en het juiste gebied in beeld is, is het soms handig om hier een export van te maken. Dat hebben we in de eerste workshop al gedaan. Er worden hier nog 2 extra opties toegelicht.

Standaard is het noorden aan de bovenkant en wordt de schaal dynamisch aangepast afhankelijk van hoever je inzoomt. Het is mogelijk om dit handmatig aan te passen zodat je bijvoorbeeld een rotatie van 45 graden hebt en een schaal van 1:2500. Gebruik hiervoor de balk onderin QGIS.

<img width="850" height="30" alt="image" src="https://github.com/user-attachments/assets/6bee8ccb-ccaa-461b-a5a4-db825e2bca5f" />

Als je nu een export maakt met een Noordpijl dan zul je zien dat deze 45 graden is meegedraaid zodat deze nog steeds naar het noorden wijst. Ook de schaal heeft nu een 'nette' verhouding.

## Afronding

Je kunt nu:

* Objecten tonen en verbergen
* Attriubuutvelden bekijken
* Opmaak van lagen aanpassen
* De schaal en rotatie aanpassen

<img width="300" alt="image" src="https://github.com/user-attachments/assets/7da451a5-4c49-4603-a746-dee35694a2ce" />

[Ga verder met workshop 3](https://github.com/NAD-Dataplatform/NADmaps/wiki/Workshop-3:-Geavanceerd)
