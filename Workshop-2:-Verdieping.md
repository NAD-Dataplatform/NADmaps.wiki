Nu we de basis onder de knie hebben, gaan we dieper in op de functionaliteiten die we in de basis workshop gezien hebben.

Na deze 2e workshop kun je:
* Items binnen een laag
* Attributen bekijken (data achter de visuele representatie)
* Opmaak wijzigen
* Schaal en rotatie wijzigen

## Items binnen een laag

Vorige keer hebben we gezien dat je een hele laag kunt toevoegen of verwijderen. Vaak is een laag opgebouwd uit losse items die je ook afzonderlijk aan en uit kunt zetten.

Laten we kijken hoe dit er in QGIS uitziet.

* Start QGIS
* Laad de achtergrondkaart in
* Laad het thema 'Riolering'

Afhankelijk van hoe ver je bent ingezoomd, zie je nu wel of geen riolering. Om te voorkomen dat er heel veel data wordt ingeladen, gaat QGIS pas data binnenhalen als er ver genoeg ingezoomd is.

* Zoom totdat de riolering zichtbaar wordt.

Dat ziet er als volgt uit:

<img width="1049" height="712" alt="image" src="https://github.com/user-attachments/assets/8b0d0bc7-8373-4869-b58f-11ce2f5782fd" />

Als je in het lagenpaneel de lagen uitklapt dan ziet het er als volgt uit:

<img width="289" height="552" alt="image" src="https://github.com/user-attachments/assets/82860fe9-b75b-438b-a304-0433f26b1184" />


* Zet wat items uit en zie dat dit direct zichtbaar wordt op de kaart

## Attributen

Veel kaartlagen hebben naast het visuele aspect ook aanvullende informatie. Dit noemen we attributen, denk hierbij aan:
* Bouwjaar
* Hoogte
* Lengte
* Eigenaar
* Etc.

Standaard staat de muis ingesteld op het 'handje'. Hiermee gebruik je de muis om heen en weer te bewegen over de kaart.

<img width="241" height="42" alt="image" src="https://github.com/user-attachments/assets/0e41ac13-8ea1-4009-a84c-7d89dc0590ef" />

Als we informatie willen bekijken van bijvoorbeeld een rioolput dan moet eerst deze instelling aangepast worden.
* Klik op het icoontje met de i en een cursor (zie hieronder)

<img width="226" height="46" alt="image" src="https://github.com/user-attachments/assets/51a0e8f4-12e4-451d-8e36-a7fd8a9ceb77" />

Met deze instelling kan per laag informatie opgevraagd worden. Let er hierbij op dat je eerst de laag van je informatie wil zien, actief maakt.
* Klik eenmaal op de laag 'Rioolput' in het lagenpaneel. Deze is nu actief gemaakt.
* Klik nu eenmaal op een cirkel van een rioolput. Er opent nu een extra schermpje.

<img width="475" height="553" alt="image" src="https://github.com/user-attachments/assets/a50f825c-c481-4891-ab87-317b31bfd934" />

In dit scherm wordt alle informatie getoond die voor die specifieke put is opgeslagen.

* Maak nu de laag 'Rioolleiding' actief
* Klik nogmaals op de plek van de put

In het schermpje wordt nu informatie van de leiding getoond omdat deze laag actief is gemaakt.

## Opmaak

Op basis van de data die in een kaartlaag zit, kan verschillende opmaak gekozen worden. Een mooi voorbeeld hiervan zijn de kaartlagen van CBS. Hier gaan we in dit onderdeel mee aan de slag.

* Verwijder de riolering (Rioolput en Rioolleiding) uit het lagenpaneel.
* Laad nu de laag 'CBS wijken 2019'

Over de achtergrondkaart is nu een laag met de contouren van wijken getoond.

<img width="913" height="683" alt="image" src="https://github.com/user-attachments/assets/65868b49-2802-4fa3-9318-38234f759cf5" />

De kaartlaag van het CBS bevat nog veel meer informatie dan alleen de grenzen van wijken.
* Schakel weer over naar de attributen cursor en klik een wijk aan (vergeet niet om de CBS laag te selecteren in het lagenpaneel).

Er verschijnt een nieuw venster:

DLP VIOLATION



asdf

* Opmaak (kaartlaag met verschillende opmaak opties)
* Attributen
* Themaset verdieping (Opslaan, favoriet, plugin vs gebruiker)
* Kaartlaagtype
* Coördinatenstelsel
* Schaal
* Rotatie
* ...