# GWSW Apps

<style>
  .symbolSmall{width:20px;height:20px;margin-right:1em;vertical-align:middle}
  .symbol{width:30px;height:30px;margin-right:1em;vertical-align:middle}
</style>

# Inleiding

Stichting RIONED is initiatiefnemer en eigenaar van dit GitHub-project, Eric Oosterom is de verantwoordelijk projectmanager. 

Vragen over deze website en het GWSW kunt u stellen via gwsw@rioned.org. 

# Gegevensgebruiksniveaus

## Inleiding
Een vraag die vaak door beheerders wordt gesteld is: "Wat moet ik (kunnen) registreren in mijn rioolbeheerpakket, zodat ik de gegevens kan gebruiken voor *<vul in> de ontsluiting naar PDOK/hydraulisch modelleren/....etc.* ?"

Gegevensgebruiksniveaus (GGN's) zijn bedoeld als handvat voor beheerders en applicatieleveranciers van rioolbeheerpakketten en laten zien wat er in het rioolbeheerpakket moet worden geregistreerd in relatie tot een bepaalde toepassing (PDOK, modelleren, etc.). 

De GGN's zijn een beschrijving van objecttypen en de eigenschappen (kenmerken) voor diverse beheeraspecten. De (technische) restricties op objecttypen, relaties, kenmerken en waardentypen, noodzakelijk voor een goede werking van GWSW-toepassingen worden conformiteitsklassen (CFK's) genoemd en dit zijn (technische) aanscherpingen van de GGN's.
Zie hiervoor [Conformiteitsklassen](#conformiteitsklassen).

## Aanleiding en werkgroep
Het GWSW-Basis is een subset van het GWSW, gericht op processen die basisrioleringsgegevens nodig hebben. Hieraan lagen de contouren van de Minimale Dataset (uit 2014/2015) ten grondslag. Sindsdien zijn de rioolbeheerpakketten sterk verbeterd o.a. in de aansluiting op het GWSW en zijn ook de aangeleverde datasets van gemeenten steeds vollediger geworden. 

Hierdoor ontstond de behoefte aan een meer algemene kwaliteitstoets op gegevens en datamodellen in de gangbare rioolbeheerpakketten. 
Met die reden is Stichting RIONED in 2023 gestart met de werkgroep Gegevensgebruiksniveaus. De werkgroep bestaat uit:
- Jafeth Heining (Jafeth Heining advies)
- Nico Jonker (gemeente Schagen)
- Jordie Netten (Stichting RIONED/Netten Wateradvies, Projectleider)
- Frank Ramaekers (gemeente Helmond)
- Freek Verhoef (gemeente Den Haag)
- Marinus Vonhof (Stichting RIONED, GWSW-modelleur)
- Heino Welman (gemeente Nijmegen)
- Bob Zwartendijk (Nectaerra)

## Proces en keuzes
De werkgroep heeft in het proces een aantal keuzes gemaakt over wat er wel en wat er niet in de gegegevensgebruiksniveaus moest worden opgenomen. 

Eén belangrijke daarvan was de keuze voor "Fysieke Objecten" en hun kenmerken. Deze keuze is gemaakt omdat er in het rioolbeheerpakket hoofdzakelijk fysieke objecten worden vastgelegd. 
Deze keuze levert beperkingen op, zoals het ontbreken van andere concepten zoals  "Ruimte" en het ontbreken van relaties ("Composities") tussen objecten. 
Hierdoor is het nu nog niet mogelijk om het datamodel van het rioolbeheerpakket en de gegevens te valideren voor voor het maken van afvalwaterprognoses (GWSW Kengetallen). 
De validatie op "Composities" zijn opgenomen in de conformiteitsklassen (CFKs).

Een andere belangrijke keuze was voor welke toepassingen er een gegevensgebruiksniveau moest komen. De keuze is gebaseerd op de meest gebruikte datatoepassingen 
(onstluiten van gegevens naar bijvoorbeeld PDOK, het gebruiken van de gegevens voor het hydraulisch modelleren en voor reinigen en inspecteren van de riolering. 
Naar aanleiding van de ervaringen uit de Monitor Stedelijke Watertaken 2024 is dit als extra gegevensgebruiksniveau toegevoegd. 
Omdat er naast de fysieke objecten uit voorgenoemde toepassingen ook andere objecten vaak worden geregistreerd in het rioolbeheerpakket is hiervoor een uitgebreider gegevensgebruiksniveau toegevoegd. 
Mogelijk dat het aantal gegevensgebruiksniveaus in de toekomst wordt uitgebreid met andere toepassingen.

Wat er wel en wat er niet is opgenomen in de verschillende gegevensgebruiksniveaus is bepaald door de werkgroepleden op basis van hun kennis en ervaring. 
Als een fysiek object of een bijbehorend kenmerk niet is opgenomen, dan is dat omdat de werkgroepleden dat als niet belangrijk genoeg achtten om het op 
te nemen in het betreffende gegevensgebruiksniveau en/of dat het elders (zoals bijvoorbeeld in de Basisregistratie Ondergrond (BRO)) wordt geregistreerd. 
Indien u van mening bent dat een bepaald fysiek onterecht wel of niet is opgenomen, dan horen we dat graag via gwsw@rioned.org. 

## Ontwerp
De volgende gegevensgebruiksniveaus zijn gedefinieerd:

| Niveaunaam | Omschrijving                                                                                                                             |
|------------|------------------------------------------------------------------------------------------------------------------------------------------|
| Ligging    | Ligging en globale objectinformatie van hoofdriolering (fysieke objecten op hoofdlijnen, voor bijvoorbeeld in PDOK)                      |
| Modelleren | Hydraulisch modelleren (hydraulisch relevante fysieke objecten, meer detail)                                                             |
| R&I        | Reiniging en inspectie vrijverval riolering (fysieke objecten, waar beheer op nodig is)                                                  |
| Monitor    | Monitor Stedelijke Watertaken van Stichting RIONED (beperkte hoeveelheid fysieke objecten, globaal niveau: gebieden, systemen, stelsels) |
| Uitgebreid | Uitgebreide set aan fysieke objecten die door beheerders vaak worden geregistreerd                                                       |

Voor elk gegevensgebruiksniveau is er - door de werkgroep - een lijst van benodigde fysieke objecten ('voorkomens') en benodigde kenmerken opgesteld aan de hand van onderstaande codering. 
Deze lijst kan worden opgevraagd via GWSW Apps. Dit wordt in de volgende paragraaf toegelicht.

Bij de voorkomens van fysieke objecten:  

| code | omschrijving                                                                                   |
|------|------------------------------------------------------------------------------------------------|
| g    | Het objecttype (de klasse) is relevant, valt binnen het gegevensgebruiksniveau                 |
| f    | Het objecttype valt binnen het gegevensgebruiksniveau maar is te abstract, gebruik een subtype |
| -    | Het objecttype is niet relevant, valt buiten het gegevensgebruiksniveau                        |

Bij de eigenschappen (kenmerken) van fysieke objecten:

| code | omschrijving                                                                     |
|------|----------------------------------------------------------------------------------|
| g    | Het kenmerk is noodzakelijk binnen het gegevensgebruiksniveau (moet bekend zijn) |
| o    | Het kenmerk is optioneel binnen het gegevensgebruiksniveau (kan bekend zijn)     |
| -    | Het kenmerk is niet relevant, valt buiten het gegevensgebruiksniveau             |

## Eisenlijst

Met <a href="https://apps.gwsw.nl/item_publish_ggn" target="_blank">GWSW Apps</a> kan - bijvoorbeeld door een rioleringsbeheerder - van het vigerende GWSW datamodel automatisch een 
eisenlijst worden samengesteld wat er in het datamodel en in de gegevensset van een rioolbeheerpakket moet zitten om de gegevens te kunnen gebruiken voor een bepaalde toepassing (gegevensgebruik).

Deze eisenlijst wordt samengesteld op basis van de door de persoon gekozen (één of meerdere) gegevensgebruiksniveaus. 
Als de beheerder met de rioleringsgegevens bijvoorbeeld een hydraulische doorrekening wil laten maken en ook een fatsoenlijke gegevenspresentatie voor PDOK wil leveren, 
dan kiest deze persoon voor de gebruiksniveaus *Modelleren* en *Ligging*.

Bij de aanbesteding of inkoop van een (nieuw) rioolbeheerpakket of andersoortige applicatie kan de opdrachtgever verwijzen naar de gegevensgebruiksniveaus 
als specificatie van de eisen waar de applicatie aan dient te voldoen. De leverancier zal dat dan moeten (kunnen) aantonen.

Daarnaast maken de gegevensgebruiksniveaus onderdeel uit van de applicatietoetsing.

## Notatie in datamodel

Het GWSW-datamodel wordt voor de gegevensgebruiksnviveaus gefilterd op de CoF-code (collection of facts). Zie ook 
[details deelmodellen](https://stichtingrioned.github.io/GWSW_Ontologie_RDF/#details-deelmodellen). De volgende tabel bevat de gehanteerde CoF'en per gebruiksniveau.

| Niveaunaam | CoF                 | CFK-nr |
|------------|---------------------|--------|
| Ligging    | TOP MDS BAS         | 10     |
| Modelleren | TOP HYD             | 11     |
| R&I        | TOP MDS             | 12     |
| Monitor    | TOP MDS BAS         | 15     |
| Uitgebreid | TOP MDS BAS HYD DMO | 14     |

Binnen het filter op CoF's worden de gegevensgebruiksniveau-definitie verder aangescherpt met zogenaamde Conformiteitsklasse-notaties (CFK-notaties). 
Deze CFK-notaties kunnen bijvoorbeeld markeren dat het objecttype niet relevant is of te abstract is.
De CFK-notaties staan in het GWSW-datamodel, zie ook [validity context](https://stichtingrioned.github.io/GWSW_Ontologie_RDF/#validity-context).

# Conformiteitsklassen

Waar gegevensgebruiksniveaus vooral de beschrijving en eigenschappen van fysieke objecten definiëren passend bij het gebruik van de gegevens voor (beheer-)toepassingen, 
geven conformiteitsklassen (CFKs) de technische restricties daarvan binnen (GWSW-)toepassingen.
Kort gezegd: Gegevensgebruiksniveaus bepalen **of** het object of het kenmerk in de gegevens zit en Conformiteitsklassen bepalen **hoe** (met welke kwaliteit) 
het object of kenmerk in de gegevens zit.

Die "kwaliteit" zijn de eisen die gesteld worden aan kenmerken en relaties, noodzakelijk voor een goede werking van (GWSW-)toepassingen.

## Kenmerken
In de volgende tabel staan de kwaliteitsmaatstaven voor de kenmerken. Als een kwaliteitsmaatstaf niet is ingevuld, dan is het kenmerk niet verplicht in de conformiteitsklasse. 

### Legenda: Kwaliteit kenmerken

Kwaliteitsmaatstaf | Code                                   | Omschrijving
-------------------|----------------------------------------|-----------------------------------------------
laag               | <strong style="color:green">L</strong> | De kwaliteit is niet of nauwelijks van invloed
Neutraal           | **N**                                  | De kwaliteit is van invloed
Hoog               | <strong style="color:red">H</strong>   | De kwaliteit is van doorslaggevend belang

### Maatstaven: Kwaliteit kenmerken

Concept       | Kenmerk                          | Nauwkeurigheid               | MdsPlan | MdsProj | Hyd
--------------|----------------------------------|------------------------------|----|----|----
Kenmerk       | Wijze van inwinning              | Waarde in collectie
Kenmerk       | Datum inwinning                  |                              
Put           | Materiaal put                    | Waarde in collectie          | <strong style="color:red">H</strong>   | <strong style="color:red">H</strong>   | <strong style="color:red">H</strong>  
Put           | Horizontale afmetingen           | 300 <= Waarde <= 4000 mm     | **N**                                  | **N**                                  | <strong style="color:red">H</strong> 
Put           | Hoogte put                       | 500 <= Waarde <= 4000 mm     | **N** 
Put           | Vorm put                         | Waarde in collectie          | **N**                                  | **N**                                  | <strong style="color:red">H</strong>  
Put           | Lengte putdeel                   |                              
Put           | Putoriëntatie / Positie / X      | -7000 <= Waarde <= 300000 m  | **N**                                  | **N**                                  | <strong style="color:red">H</strong> 
Put           | Putoriëntatie / Positie / Y      | 289000 <= Waarde <= 629000 m | **N**                                  | **N**                                  | <strong style="color:red">H</strong> 
Put           | Maaiveld put                     | -20 <= Waarde <= 300 m       | **N**                                  |                                        | <strong style="color:red">H</strong> 
Put           | Z-coördinaat                     | -20 <= Waarde <= 300 m       
Put           | Maaiveldschematisering           | Waarde in collectie          |                                        |                                        | <strong style="color:red">H</strong> 
Put           | Bergend oppervlak                |                              |                                        |                                        | <strong style="color:red">H</strong> 
Put           | Grondwaterniveau                 |                              |                                        |                                        | **N** 
Put           | Afvoerend oppervlak              |                              |                                        |                                        | <strong style="color:red">H</strong>
Deksel        | Vorm deksel                      | Waarde in collectie           
Deksel        | Materiaal deksel                 | Waarde in collectie
Deksel        | Dekseloriëntatie (niveau)        | -20 <= Waarde <= 300 m       | **N** 
Deksel        | Breedte deksel                   |                              
Deksel        | Lengte deksel                    |                              
Put/Lei       | Einddatum                        |                              
Put/Lei       | Begindatum                       |                              | <strong style="color:green">L</strong> | <strong style="color:green">L</strong> 
Put/Lei       | Datum maatregel                  |                              
Bouwwerk      | Bouwwerkoriëntatie / Positie / X | -7000 <= Waarde <= 300000 m  | **N**                                  | **N**                                  | <strong style="color:red">H</strong> 
Bouwwerk      | Bouwwerkoriëntatie / Positie / Y | 289000 <= Waarde <= 629000 m | **N**                                  | **N**                                  | <strong style="color:red">H</strong> 
Bouwwerk      | Materiaal bouwwerk               | Waarde in collectie          | <strong style="color:red">H</strong>   | <strong style="color:red">H</strong>   | <strong style="color:red">H</strong>  
Bouwwerk      | Breedte bouwwerk                 |                              | **N**                                  | **N**                                  | <strong style="color:red">H</strong> 
Bouwwerk      | Lengte bouwwerk                  |                              | **N**                                  | **N**                                  | **N**                                  
Bouwwerk      | Hoogte bouwwerk                  |                              | **N** 
Compart.      | Onderdeeloriëntatie              |                              |                                        |                                        | <strong style="color:red">H</strong> 
Compart.      | Breedte compartiment             |                              |                                        |                                        | <strong style="color:red">H</strong> 
Compart.      | Lengte compartiment              |                              |                                        |                                        | **N**                               
Compart.      | Hoogte compartiment              |                              |        
Compart.      | Vorm compartiment                | Waarde in collectie          |                                        |                                        | <strong style="color:red">H</strong>  
Compart.      | Afvoerend oppervlak              |                              |                                        |                                        | **N**
Leiding       | Leidingoriëntatie / Positie / X  | -7000 <= Waarde <= 300000 m  | **N**                                  | **N**                                  | <strong style="color:red">H</strong> 
Leiding       | Leidingoriëntatie / Positie / Y  | 289000 <= Waarde <= 629000 m | **N**                                  | **N**                                  | <strong style="color:red">H</strong> 
Leiding       | Leidingoriëntatie begin/eind     |                              | <strong style="color:red">H</strong>   | <strong style="color:red">H</strong>   | <strong style="color:red">H</strong> 
Leiding       | Maaiveld beginpunt leiding       | -20 <= Waarde <= 300 m       
Leiding       | Maaiveld eindpunt leiding        | -20 <= Waarde <= 300 m       
Leiding       | B.o.b. beginpunt leiding         | -20 <= Waarde <= 300 m       | <strong style="color:red">H</strong>   | <strong style="color:red">H</strong>   | <strong style="color:red">H</strong> 
Leiding       | B.o.b. eindpunt leiding          | -20 <= Waarde <= 300 m       | <strong style="color:red">H</strong>   | <strong style="color:red">H</strong>   | <strong style="color:red">H</strong> 
Leiding       | Lengte leiding                   | 1 <= Waarde <= 75 m          | <strong style="color:red">H</strong>   | <strong style="color:red">H</strong>   | <strong style="color:red">H</strong>  
Leiding       | Lengte buisdeel                  |                              
Leiding       | Materiaal leiding                | Waarde in collectie          | <strong style="color:red">H</strong>   | <strong style="color:red">H</strong>   | <strong style="color:red">H</strong> 
Leiding       | Wanddikte                        |                              |                                        |                                        | **N** 
Leiding       | SDR waarde (kunststof leiding)   |                              |                                        |                                        | <strong style="color:red">H</strong>
Leiding       | Hoogte leiding                   | 63 <= Waarde <= 4000 mm      | **N**                                  | **N**                                  | <strong style="color:red">H</strong> 
Leiding       | Breedte leiding                  | 63 <= Waarde <= 4000 mm      | **N**                                  | **N**                                  | <strong style="color:red">H</strong> 
Leiding       | Vorm leiding                     | Waarde in collectie          | **N**                                  | **N**                                  | <strong style="color:red">H</strong> 
Leiding       | Verbindingstype                  | Waarde in collectie
Leiding       | Afvoerend oppervlak              |                              |                                        |                                        | <strong style="color:red">H</strong>
Lining        | Soort lining                     | Waarde in collectie          |                                        |                                        | <strong style="color:red">H</strong> 
Lining        | Materiaal lining                 | Waarde in collectie          |                                        |                                        | <strong style="color:red">H</strong> 
Project       | Projectreferentie opdrachtgever  |                              | **N**                                  | <strong style="color:red">H</strong> 
Project       | Projectreferentie opdrachtnemer  |                              | **N**                                  | <strong style="color:red">H</strong> 
Straat        | Verhardingstype                  | Waarde in collectie
Ovs.drempel   | Onderdeeloriëntatie              |                              |                                        |                                        | <strong style="color:red">H</strong> 
Ovs.drempel   | Drempelniveau                    | -20 <= Waarde <= 300 m       |                                        |                                        | <strong style="color:red">H</strong> 
Ovs.drempel   | Drempelbreedte                   |                              |                                        | <strong style="color:red">H</strong> 
Ovs.drempel   | Afvoercoëfficient                |                              |                                        | <strong style="color:red">H</strong> 
Ovs.drempel   | Stromingsrichting                | Waarde in collectie          |                                        |                                        | <strong style="color:red">H</strong> 
Stuwmuur      | Onderdeeloriëntatie              |                              |                                        |                                        | <strong style="color:red">H</strong> 
Stuwmuur      | Drempelniveau                    | -20 <= Waarde <= 300 m       |                                        |                                        | <strong style="color:red">H</strong> 
Stuwmuur      | Drempelbreedte                   |                              |                                        | <strong style="color:red">H</strong> 
Stuwmuur      | Afvoercoëfficient                |                              |                                        | <strong style="color:red">H</strong> 
Stuwmuur      | Stromingsrichting                | Waarde in collectie          |                                        |                                        | <strong style="color:red">H</strong> 
Doorlaat      | Onderdeeloriëntatie              |                              |                                        |                                        | <strong style="color:red">H</strong> 
Doorlaat      | Doorlaatniveau                   |                              |                                        |                                        | <strong style="color:red">H</strong> 
Doorlaat      | Contractiecoëfficient doorlaat   |                              |                                        |                                        | <strong style="color:red">H</strong> 
Doorlaat      | Maximale capaciteit doorlaat     |                              |                                        |                                        | <strong style="color:red">H</strong> 
Doorlaat      | Stromingsrichting                | Waarde in collectie          |                                        |                                        | <strong style="color:red">H</strong> 
Doorlaat      | Breedte opening                  |                              |                                        |                                        | <strong style="color:red">H</strong> 
Doorlaat      | Hoogte opening                   |                              |                                        |                                        | **N**
Doorlaat      | Vorm opening                     | Waarde in collectie          |                                        |                                        | <strong style="color:red">H</strong>  
Pomp          | Onderdeeloriëntatie              |                              |                                        |                                        | <strong style="color:red">H</strong> 
Pomp          | Pompcapaciteit                   |                              |                                        |                                        | <strong style="color:red">H</strong> 
Pomp          | Aanslagniveau benedenstrooms     |                              |                                        |                                        | **N** 
Pomp          | Afslagniveau benedenstrooms      |                              |                                        |                                        | **N**
Pomp          | Aanslagniveau bovenstrooms       |                              |                                        |                                        | **N**
Pomp          | Afslagniveau bovenstrooms        |                              |                                        |                                        | **N**
Uitl.constr.  | Uitlaat (punt)                   |                              |                                        |                                        | <strong style="color:red">H</strong> 
Hulpstuk      | Hulpstukoriëntatie               |                              |                                        |                                        | <strong style="color:red">H</strong> 

## Relaties

In de volgende tabel staan de kwaliteitsmaatstaven “Relaties” (ookwel: Äantal voorkomens" genoemd), in hoeverre zijn de relaties tussen concepten consistent. 
Als een kwaliteitsmaatstaf niet is ingevuld, dan is de relatie niet verplicht in de conformiteitsklasse.
In databases voor Stedelijk Water Systemen is de netwerkdefinitie belangrijk, in de conformiteitsklassen MdsProj en Hyd wordt hierop gecontroleerd.

### Legenda: Kwaliteit relaties

Kwaliteitsmaatstaf | Code                                   | Omschrijving
-------------------|----------------------------------------|-----------------------------------------------
laag               | <strong style="color:green">L</strong> | De kwaliteit is niet of nauwelijks van invloed
Neutraal           | **N**                                  | De kwaliteit is van invloed
Hoog               | <strong style="color:red">H</strong>   | De kwaliteit is van doorslaggevend belang

### Maatstaven: Kwaliteit relaties

Subject                 | Soort relatie    | Object                  | Aantal | MdsPlan                                | MdsProj                                | Hyd
------------------------|------------------|-------------------------|--------|----------------------------------------|----------------------------------------|-------------------------------------
Leidingoriëntatie       | heeft als deel   | Beginpunt               | 1      | <strong style="color:red">H</strong>   | <strong style="color:red">H</strong>   | <strong style="color:red">H</strong>
Leidingoriëntatie       | heeft als deel   | Eindpunt                | 1      | <strong style="color:red">H</strong>   | <strong style="color:red">H</strong>   | <strong style="color:red">H</strong>
Kolkaansluiting         | heeft als deel   | Kolk                    | 1      | <strong style="color:red">H</strong>   | <strong style="color:green">L</strong> |
Vrijverval rioolstelsel | heeft als deel   | Rioolput                | 1-n    | <strong style="color:red">H</strong>   | <strong style="color:green">L</strong> | **N**
Vrijverval rioolstelsel | heeft als deel   | Vrijverval rioolleiding | 1-n    | <strong style="color:red">H</strong>   | <strong style="color:green">L</strong> | **N**
Gescheiden stelsel      | heeft als deel   | Hemelwaterstelsel       | 1      | <strong style="color:green">L</strong> | <strong style="color:green">L</strong> | **N**
Gescheiden stelsel      | heeft als deel   | Vuilwaterstelsel        | 1      | <strong style="color:green">L</strong> | <strong style="color:green">L</strong> | **N**
Beginpunt leiding       | heeft verbinding | Put                     | 1      | <strong style="color:red">H</strong>   |                                        | <strong style="color:red">H</strong>
Eindpunt leiding        | heeft verbinding | Put                     | 1      | <strong style="color:red">H</strong>   |                                        | <strong style="color:red">H</strong>

# SWchat

**AI voor Stedelijk Water**

Een GWSW-applicatie voor gesprekken over Stedelijk Water, gebaseerd op AI-technologie.  
SWchat levert informatie op basis van het Gegevenswoordenboek Stedelijk Water (GWSW), de beschrijving van voorzieningen en activiteiten voor de discipline Stedelijk Water.

Dankzij de dialoogvorm kan SWchat het gesprek voeren, vervolgvragen beantwoorden en kritisch reageren op verkeerde veronderstellingen of onderwerpen buiten de GWSW-context.  
De AI ondersteuning daarvoor wordt geleverd door Mistral AI.

## Inleiding

SWchat is gebaseerd op "Retrieval-augmented generation" (RAG), een techniek waarmee informatie wordt toegevoegd aan Large Language Models (LLMs). 
Zo'n LLM is de basis van AI-chatbots.
Met RAG zal een LLM alleen vragen beantwoorden op basis van de toegevoegde documenten. Dit voorkomt zoveel mogelijk "hallucinaties" van de chatbot.
De toegevoegde gegevens vormen uitbreiding van de trainingsdata voor een LLM . 
Daarmee helpen we LLM-gebaseerde chatbots om antwoorden te genereren op basis van beproefde data zoals die van het GWSW.

## De context

De geleverde informatie (het naslagwerk) is deelmodel Totaal van het GWSW Datamodel, de belangrijkste gegevens daarvan zijn opgenomen in de brondata van SWchat:

* Definities en beschrijvingen per concept (voorzieningen en activiteiten).
* De opbouw per concept (de samenstelling, inclusief "kardinaliteit").
* Functie, doel, toepassing, uitvoering, enzo per concept (discriminatoren of "onderscheidende kenmerken").
* Eigenschappen per concept (kenmerken/attributen).
* Eenheden en waarde-bereik van eigenschappen (min/max).
* Domeinwaarden van eigenschappen (collecties).

Van het domein Stedelijk Water definieert het GWSW de voorzieningen (assets, fysieke en ruimtelijke objecten) en activiteiten (projecten, maatregelen).
SWchat kan niets zeggen over:
- dataset van gemeenten en waterschappen
- juridische aspecten van stedelijk-water-beheer

## Hoe helpt een semantisch datamodel

- taxonomie: beschrijving op basis discriminatoren
- meronomie: deel/geheel relaties
- topologie: koppel relatie, uitvoering-beschrijving 

## Capaciteit SWchat

Redeneren:
- Selecteer voorzieningen, hier helpt de expliciete definitie
  - Beantwoord bijvoorbeeld: Hoe kan ik regenwater afvoeren naar de bodem?
  - Afhankelijk van de vraag, op basis van functie, constructie, enzo
- Analiseer de verschillen tussen voorzieningen, hier helpt de expliciete definitie
  - Op basis van functie, constructie enzo

Vraag-gebaseerde rapportage met indeling, samenvatting, overzichten, afbeeldingen 

# Meldingen van de RibX Validator

De validator controleert een RibX-bestand en geeft per gevonden punt een melding, met het regelnummer in het bestand waar het om gaat. Lees de melding, zoek de regel op in het bestand en pas de gegevens aan in het systeem waarmee het bestand is gemaakt.

| Soort | Betekenis |
| --- | --- |
| **Algehele fout** | Het bestand kon niet (helemaal) gecontroleerd worden. Los dit eerst op en valideer opnieuw. |
| **Fout** | Het bestand voldoet op dit punt niet aan de RibX-afspraken en moet worden aangepast. |
| **Waarschuwing** | Mogelijk niet juist. Controleer het; als het klopt, hoeft u niets te doen. |

In de meldingen staan de RibX-elementen met hun code. Bij waarnemingen (ZC) gaat het om:

| Element | Betekenis |
| --- | --- |
| A | Hoofdcode |
| B, C, O | Karakterisering 1, 2 en 3 |
| D, E | Kwantificering 1 en 2 |
| F | Opmerking |
| G, H | Klokstand 1 en 2 |
| I | Afstand (meters) |
| J | Code doorlopend defect (bijv. A1, B1, C1) |
| L | Beschreven plaats |
| M | Fotoreferentie |
| N | Videoreferentie (`bestand.ext\|uu:mm:ss`) |

## Algehele fouten

| Melding | Betekenis | Wat te doen |
| --- | --- | --- |
| Geen validator beschikbaar voor bestand type '…' | Het bestand is geen RibX 1.5.1 (element A6). | Lever een RibX 1.5.1-bestand aan. |
| Bestand type niet gevonden in xml bestand | Element A6 (bestandstype) ontbreekt. | Zorg dat A6 is ingevuld. |
| Ongeldige XML op regel … | Het bestand is geen geldige XML, bijv. een niet afgesloten element. | Herstel het bestand op die regel, of maak het opnieuw aan. |
| Exception tijdens validatie: … | Er ging iets mis in de validator zelf. | Meld dit via "Meld een bug", met het bestand. |

## Opbouw van het bestand

Deze meldingen gaan over de vorm van het bestand: welke elementen er mogen staan en hoe waarden geschreven moeten worden.

| Melding | Betekenis | Wat te doen |
| --- | --- | --- |
| Root element moet 'DATA' zijn | Het bestand begint niet met het element DATA. | Controleer of het een RibX-bestand is. |
| Onbekend element / Onverwacht element '…' | Dit element bestaat niet in RibX of staat op de verkeerde plek. | Verwijder het element of zet het op de juiste plek. |
| Verplicht element … ontbreekt | Een verplicht gegeven ontbreekt. | Vul het gegeven in. |
| Element … mag maximaal … keer voorkomen | Het gegeven staat er te vaak in. | Laat de dubbele weg. |
| Element … is leeg | Een element zonder waarde, zoals `<ABC></ABC>`. | Vul een waarde in of laat het element weg. |
| … heeft ongeldige waarde '…'. Toegestaan: … | De waarde staat niet in de codelijst. | Kies een van de genoemde waarden. |
| … heeft waarde 'Z', maar ontbreekt verplicht attribuut | Bij "Anders" (Z) hoort een omschrijving. | Vul de omschrijving in. |
| … moet exact … teken(s) bevatten / voldoet niet aan het vereiste formaat | De lengte of schrijfwijze klopt niet. | Pas de waarde aan het gevraagde formaat aan. |
| … bevat geen geldige datum / tijd | Datum of tijd is onjuist geschreven of bestaat niet. | Gebruik `jjjj-mm-dd` voor een datum en `uu:mm:ss` voor een tijd. |
| … moet een geheel / decimaal getal zijn | De waarde is geen getal. | Vul een getal in. |
| … gebruikt een komma als decimaal scheidingsteken | Decimalen zijn met een komma geschreven. | Gebruik een punt, bijv. `12.5`. |
| Decimaal element … mag maximaal 3 decimalen bevatten (waarschuwing) | Er staan meer dan 3 cijfers achter de punt. | Rond af op 3 decimalen. |
| 'gml:pos' / 'gml:posList' … | De coördinaten zijn onjuist geschreven. | Schrijf X en Y met een spatie ertussen en een punt als decimaalteken. |

## Objecten en verwijzingen[](../../RibX.Validator.Core/XsdValidator/)

| Melding | Betekenis | Wat te doen |
| --- | --- | --- |
| Meerdere stortbonnen / calamiteiten / stagnaties met zelfde referentie | Een referentie komt twee keer voor. | Geef elke stortbon, calamiteit en stagnatie een eigen referentie. |
| Datum-Tijd aankomst / vertrek van calamiteit ligt voor … | De volgorde melding, aankomst, vertrek klopt niet. | Controleer de datums en tijden van de calamiteit. |
| … bevat geen stortbon / stagnatie / calamiteit met referentie '…' | Er wordt verwezen naar iets dat niet in het bestand staat. | Neem het ontbrekende onderdeel op of corrigeer de verwijzing. |
| Verplicht element … ontbreekt bij geïnspecteerde / gereinigde leiding, put of kolk | Bij een behandeld object ontbreekt een verplicht gegeven. | Vul het gegeven in. |
| Optioneel element … ontbreekt (waarschuwing) | Een gewenst, maar niet verplicht gegeven ontbreekt, bijv. de BOB. | Vul het in als het bekend is. |
| … heeft element …XD (niet behandeld) maar heeft wel waarnemingen | Het object is als niet behandeld gemeld, maar heeft toch waarnemingen. | Controleer of het object behandeld is. |
| Element … (Breedte) ontbreekt terwijl vorm niet rond is | Bij een niet-ronde vorm hoort ook een breedte. | Vul de breedte in. |
| Soort lining is aanwezig, maar materiaal lining ontbreekt (of andersom) | Lining en liningmateriaal horen samen. | Vul beide in, of geen van beide. |
| Knooppuntreferentie … heeft geen locatie gegevens | De leiding verwijst naar een knooppunt zonder coördinaten. | Neem de locatie van het knooppunt op. |
| Beginknooppunt komt niet overeen met knooppuntreferentie 1 of 2 | Het beginknooppunt is geen van beide knooppunten van de leiding. | Corrigeer het beginknooppunt. |
| Element …BA (Norm) … komt niet overeen met 'EN 13508-2:2003+A1:2011 \| Leidraad RIONED' (waarschuwing) | Er is een andere norm opgegeven dan de Leidraad RIONED. | Controleer of de juiste norm is gebruikt. |
| Andere kolk in bestand aanwezig binnen 0,3m van kolk (waarschuwing) | Twee kolken liggen vrijwel op dezelfde plek. | Controleer of het om een dubbele kolk gaat. |

## Waarnemingen

### Code en karakteriseringen

| Melding | Betekenis | Wat te doen |
| --- | --- | --- |
| Onbekende hoofdcode '…' | De hoofdcode bestaat niet bij dit soort object (leiding, put, kolk). | Gebruik een geldige hoofdcode. |
| Karakterisering 1/2/3 is verplicht | Bij deze code hoort een karakterisering; de melding noemt de mogelijke codes. | Vul een van de genoemde codes in. |
| Karakterisering … is niet toegestaan | Bij deze code hoort geen (tweede of derde) karakterisering. | Laat de karakterisering weg. |
| '…' is geen geldige karakterisering … | De code hoort niet bij deze hoofdcode of karakterisering 1. | Kies een van de genoemde codes. |
| Waarneming '…' is niet toegestaan bij dit object | De waarneming past niet bij het object, bijv. bij het materiaal van de leiding. | Controleer de waarneming en de gegevens van het object. |

### Waarden bij de waarneming

| Melding | Betekenis | Wat te doen |
| --- | --- | --- |
| Verplicht element 'I' (Afstand) ontbreekt | Bij leidingen en putten hoort bij elke waarneming een afstand. | Vul de afstand in. |
| Afstand 'I' … is groter dan de verwachte inspectielengte ABQ (waarschuwing) | De waarneming ligt voorbij de opgegeven inspectielengte. | Controleer de afstand en de inspectielengte. |
| Kwantificering 1/2 is verplicht / niet toegestaan / hier niet van toepassing | Bij deze waarneming hoort wel of juist geen waarde. | Vul de waarde in of laat haar weg. |
| Kwantificering … ligt onder het minimum / boven het maximum | De waarde valt buiten het toegestane bereik. | Controleer de waarde. |
| Kwantificering … heeft … decimalen | Er staan meer cijfers achter de punt dan toegestaan. | Rond af. |
| Kwantificering … is geen geldig getal / bevat een komma | De waarde is geen getal of heeft een komma. | Vul een getal in met een punt als decimaalteken. |
| Kwantificering … moet … zijn / komt niet overeen met … | Er wordt een vaste waarde verwacht, of de waarde moet gelijk zijn aan een gegeven van het object. | Neem de genoemde waarde over. |
| Kwantificering: kan '…' niet beoordelen — headerveld ontbreekt (waarschuwing) | Er ontbreekt een gegeven van het object om de waarde te kunnen controleren. | Vul het gegeven van het object in. |
| Element 'G' (Klokstand 1/2) is niet toegestaan / is een verplichte waarde | Bij deze waarneming hoort wel of juist geen klokstand. | Vul de klokstand in of laat haar weg. |
| Element 'F' (Opmerking) is verplicht | Bijv. bij "Anders" (Z) hoort een toelichting. | Vul een opmerking in. |
| Verplicht element 'L' (Beschreven plaats) ontbreekt | Bij deze waarneming hoort een beschrijving van de plaats. | Vul de plaats in. |

### Foto en video

| Melding | Betekenis | Wat te doen |
| --- | --- | --- |
| Element 'M' (Fotoreferentie) is verplicht | Bij deze waarneming hoort een foto. | Voeg de fotoreferentie toe. |
| Element 'M' (Fotoreferentie) is verplicht …: kwantificering 1 (D) is …, een foto is verplicht vanaf … | Bij deze waarde is een foto verplicht; de melding noemt de ingevulde waarde en de grens, bijv. "kwantificering 1 (D) is 25 %, een foto is verplicht vanaf 10 %". | Voeg de fotoreferentie toe, of controleer de kwantificering. |
| Minimaal één waarneming … met foto is verplicht in deze inspectie | Van deze waarneming moet in de inspectie minstens één keer een foto zijn. | Voeg bij ten minste één van deze waarnemingen een foto toe. |
| Element 'M' (Fotoreferentie) is niet toegestaan | Bij deze waarneming hoort geen foto. | Laat de foto weg. |
| Fotoreferentie … heeft geen bestandsnaam / geen extensie / een onbekende extensie | De bestandsnaam van de foto klopt niet. | Gebruik een bestandsnaam met een toegestane extensie, zoals `.jpg`. |
| Verplicht element 'N' (Referentievideo) ontbreekt | Bij inspecties van leidingen en putten hoort een videoreferentie. | Voeg de videoreferentie toe. |
| Referentievideo … heeft een onjuist formaat | De videoreferentie is niet als `bestand.ext\|uu:mm:ss` geschreven. | Schrijf bijv. `Video1.mp4\|00:05:33`. |
| Referentievideo … heeft geen bestandsnaam / geen extensie / een onbekende extensie | De bestandsnaam van de video klopt niet. | Gebruik een bestandsnaam met een toegestane extensie, zoals `.mp4`. |

### Doorlopende defecten

Een doorlopend defect begint met een aanmelding (A1), kan wijzigingen hebben (C1) en eindigt met een afmelding (B1).

| Melding | Betekenis | Wat te doen |
| --- | --- | --- |
| Ongeldige code '…' bij Doorlopend defect code 'J' | De code begint niet met een hoofdletter A, B of C. | Gebruik A, B of C (hoofdletter) gevolgd door een nummer. |
| Element 'J' … is ongeldig — moet beginnen met A, B of C, gevolgd door een nummer | Het nummer ontbreekt. | Voeg het nummer toe, bijv. A1. |
| Doorlopend defect '…' heeft geen afsluitende waarneming (B…) | Er is een aanmelding of wijziging zonder afmelding. | Voeg de afmelding toe. |
| Doorlopend defect '…' heeft geen openende waarneming (A…) | Er is een afmelding of wijziging zonder aanmelding. | Voeg de aanmelding toe. |
| Doorlopend defect … ligt op … m, vóór de aanmelding | Een afmelding of wijziging ligt voor de aanmelding. | Controleer de afstanden. |
| Doorlopend defect wijziging … ligt op … m, ná de afmelding | Een wijziging ligt na de afmelding. | Controleer de afstanden. |
| Doorlopend defect '…' heeft hoofdcode …, maar de aanmelding A… heeft hoofdcode … | Aanmelding, wijziging en afmelding horen bij hetzelfde defect en hebben dezelfde hoofdcode. | Corrigeer de hoofdcode of het nummer. |
| Doorlopend defect code '…' komt meer dan 1x voor | Een aanmeldings- of afmeldingsnummer is dubbel gebruikt. | Geef elk doorlopend defect een eigen nummer. |

### Combinatiewaarnemingen

Sommige waarnemingen vragen om een tweede waarneming op dezelfde plek, bijv. een instekende inlaat om een inlaat (aansluiting) op dezelfde afstand en klokstand. Een klokstand van 12 tot 12 geldt als rondom.

| Melding | Betekenis | Wat te doen |
| --- | --- | --- |
| Combinatie waarneming bij …, geen bijbehorende … waarneming aanwezig | De bijbehorende waarneming ontbreekt. Bij "en" (+) noemt de melding welke ontbreekt. | Voeg de genoemde waarneming toe op dezelfde afstand. |
| Combinatie waarneming … gevonden op … m, maar klokstand … overlapt niet met klokstand … | De bijbehorende waarneming is er wel, maar op een andere klokstand. | Controleer de klokstanden. |
| Combinatie waarneming … gevonden maar niet op exacte afstand (waarschuwing) | De bijbehorende waarneming ligt tot 0,25 m verderop. | Controleer de afstanden. |

# Details GWSW Apps

## Aandachtspunten export OroX-bestand

Deze analyse is gebaseerd op:
* de verslaggeving van Diet van Wendel (mailing dd najaar 2017) 
* de verslaggeving van Gwendolijn Vugs (notitie dd 20180124, kenmerk N002-1260650GBV-V01-hgm-NL)
* de meldingen van de GWSW Adviseurs (vanaf februari 2018 tot heden)

### Tips voor leveranciers:

* De hoofdriolering en aansluitingen zo veel mogelijk scheiden, ook de erfafscheidingsputten in dataset_Aansluitingen zetten (het netwerk = hoofdriolering) (20240226/mv).
* In het OroX-bestand de gestapelde kenmerken "unblanken" (geef ze een URI). Dan wordt SHACL rapport beter bruikbaar, de focusNode is herleidbaar (20240226/mv).
* In het OroX-bestand bij relining de begindatum-lining meegeven, niet de begindatum-leiding aanpassen (20240226/mv).
* In het OroX-bestand ook bij putten (niet alleen bij leidingen) het stelsel benoemen (gwsw:isPartOf) (case Heusden, Almere, ...) (20240209/mv).
* Verduidelijk de handelingen voor de exportfunctie van GWSW.orox zodat de juiste omzetting van alle gegevens uit de native-database geborgd is.
* Geef in een logbestand op heldere wijze aan welke gegevens zijn omgezet en welke aannames daarbij zijn gedaan. Anders blijven ook automatische "verbeteringen" verborgen.
* Beperk de native database gaandeweg steeds meer conform de GWSW ontologie, begin bijvoorbeeld met voorgeschreven stelseltypes, puttypes, leidingtypes.
- Hulppunt als puttype op termijn verwijderen (<span style="color:red">Obsurv</span>)
- Randvoorziening specificeren naar bijvoorbeeld Lamellenfilter, Retentievoorziening (<span style="color:red">Obsurv</span>)
- MechanischRioolstelsel, VrijvervalRioolleiding en Deksel specificeren naar bijvoorbeeld Drukriolering enzovoort. (<span style="color:red">Kikker</span>)
* Neem ontbrekende kenmerken niet mee in het GWSW.orox bestand, ook niet zonder inhoud. De relatie gwsw:hasAspect niet opnemen. (<span style="color:red">Kikker</span>)
* Neem puttypes zonder onderscheidende functie op als extra typering (maak ze "multiparent"). Bijvoorbeeld een blinde put is zowel een type gwsw:Inspectieput als gwsw:BlindePut. 
Idem voor bijvoorbeeld verdekte put. (<span style="color:red">Obsurv, Kikker</span>)
* Typeer onbekende objectsoorten altijd zo globaal mogelijk, bijvoorbeeld puttype "onbekend" omzetten naar gwsw:Rioolput ipv gwsw:Inspectieput. Dan signaleert de nulmeting het 
onbekende (te globale) type.
* Neem uitgevoerde maatregelen zoals gwsw:VisueelInspecterenVrijvervalLeiding correct mee in de orox-export. De maatregel heeft de relatie gwsw:hasInput met het object, 
zie de beschrijving van GWSW.orox. (<span style="color:red">Kikker</span>: "gwsw:hasInput" ontbreekt, alle maatregelen zijn "inspectie") (<span style="color:red">Obsurv</span>: maatregelen ontbreken nog) (melding Leendert, 20180702)
* Verwijder de spatie uit het top-concept "Stedelijk gebied" in GWSW.orox versie 1.4, wordt StedelijkGebied. Nog mooier is Rioleringsgebied, 
heeft dan als deel één óf meer Rioolstelsels. (<span style="color:red">Kikker</span>, diverse cases, meldingen in sep 2018)
* Prefixes in GWSW.orox versie 1.4, gebruik gwsw: voor gwsw-concepten, gebruik : (blank) voor gemeente-concepten (<span style="color:red">Kikker</span>, diverse cases, meldingen in sep 2018) 
* Lining komt niet mee in .orox bestand (<span style="color:red">Kikker</span>, case Haarlemmermeer, melding Rob, 20180910). Lining kan met de relatie "hasPart" aan de leiding worden gekoppeld.
* Ook grote GML-linestring records (met veel punten) toestaan, breekt nu af op 24000 karakters (<span style="color:red">Kikker</span>, case HHNK_Persleidingen, 20180911)
* Denk aan notatie van quotes in een string-literal, "Naam "met quotes" " kan niet, "Naam \\"met quotes\\" " kan wel (<span style="color:red">Kikker</span>, case HHNK_Persleidingen, 20180911).

### Tips voor gegevensbeheerders/adviseurs:
* Hanteer, indien het beheersysteem dit al niet verplicht stelt, alleen de GWSW objecttypes. Vooral belangrijk voor de soorten Stelsel, Put en Leiding.
* Toets de vulling van de kenmerken aan de voorwaarden van de conformiteitsklassen (verplichte vulling, grenswaarden)
* Vermijd typeringen zoals "onbekend", vul aan op basis van revisies of inspecties (<span style="color:red">Kikker</span>)
* Vermijd typeringen zoals "hulppunt", specificeer naar bijvoorbeeld t-stuk, ontstoppingsstuk (<span style="color:red">Obsurv</span>)
* Stem af met de leveranciers hoe speciale constructie conform GWSW beschreven dienen te worden (bijvoorbeeld "doorlaat" in <span style="color:red">Obsurv</span> (case Zwolle) of 
"spindelschuif" in <span style="color:red">Kikker</span> (melding Jafeth, 20180713)

## Aandachtspunten upload OroX-bestand

Deze analyse is gebaseerd op:
* de verslaggeving van Diet van Wendel (mailing dd najaar 2017) 
* de verslaggeving van Gwendolijn Vugs (notitie dd 20180124, kenmerk N002-1260650GBV-V01-hgm-NL)
* de meldingen van de GWSW Adviseurs (vanaf februari 2018 tot heden)

### Geconstateerd tijdens upload GWSW.orox

Tip: de foutmeldingen en het vermelde regelnummer ("[line nnn]") zijn niet altijd traceerbaar in het .orox-bestand. Parse het bestand met het beheersysteem voor een aanvullende analyse.

Response: "RDF Parse Error: IRI included an unencoded space: '32' [line 13]" (20171031)
<span style="color:blue">_Oorzaak: bug in Obsurv versie 2.0. In IRI bestandsnaam (metagegevens) kan geen spatie voorkomen. (regelnummer van de melding kan dus iets afwijken van 
die in het .orox bestand)_</span>

Response: "RDF Parse Error: Expected ':', found '\r' [line nnnn]" (20171031)
<span style="color:blue">_Oorzaak: bug in Obsurv versie 2.0. In IRI gwsw-concept ":Buiten gebruik"staan spaties. Concept-IRI moet zijn :LozeLeiding._</span>

Response: "RDF Parse Error: Illegal predicate value: \"xxx\"^^ [line nnn]" (20171031)
<span style="color:blue">_Oorzaak: bug in Kikker. In IRI bim-concept Stelsel staan spaties._</span>

Response: "RDF Parse Error: Unexpected end of file" (20171101)
<span style="color:blue">_Oorzaak: mogelijke bug in Obsurv, laatste regel is geen afgeronde triple._</span>

Response GWSW Server: "fout bij decoding … geen utf-8 ?" (20171101)
<span style="color:blue">_Oorzaak: mogelijke bug in Kikker. GWSW Server is gevoelig voor bestandsformaat, moet UTF-8 zijn (zonder BOM / Signature). Dat geldt ook wanneer er een 
enkel niet-UTF-8-karakter voorkomt. Dan het bestand expliciet opnieuw opslaan in UTF-8 (lukt nog niet met Notepad++, wel met Visual Studio)._</span>

Upload geslaagd, alleen geen putten en leidingen zichtbaar (20180906, Haarlemmermeer)
<span style="color:blue">_Oorzaak: In de Kikker-export conform GWSW-OroX versie 1.4 waren de prefixes voor GWSW-concepten en Gemeente-objecten juist gedefinieerd, maar omgedraaid 
toegepast in het GWSW.orox bestand._</span>

## Evaluatie Nulmeting

De juiste interpretatie van de nulmeting-resultaten vraagt kennis van het gehele proces. De GWSW Nulmeting dient alleen door daarin getrainde adviseurs uitgevoerd te worden. 
Algemene informatie over de GWSW Nulmeting is te vinden in:
* Het document GWSW Nulmeting Beschrijving (download op [apps.gwsw.nl](https://apps.gwsw.nl) )

### Procedure meting gegevenskwaliteit
* Vul de GWSW Dataset: upload een GWSW.orox export
* Start de nulmeting: toets de dataset aan de gekozen conformiteitsklasse, bijvoorbeeld "MdsPlan" 
* Voer de nulmeting uit en analyseer de resultaten
* Doe eerst een "quick-scan". Als er veel onbekende of te globale typeringen zijn, is de overige kwaliteitsmeting niet betrouwbaar. Breng dan eerst de database voor wat betreft 
de typering op orde. Daarmee voorkom je dat er twee keer een “zwaar” metingtraject wordt doorlopen. (ervaring met case Tholen)
* Gebruik de GWSW-Geoserver (via het WFS protocol) om de grafische presentatie te vergelijken met die van het Beheersysteem
* Voer de nulmeting opnieuw uit en herleid de foutmeldingen:
	- Oorzaak in native database? (dus beheersysteem nodig bij de analyse) = melden bij beheerder
	- Oorzaak in de exportfunctie Orox ? (opbouw/mapping GWSW.orox bestand onvoldoende)  = melden bij softwareleverancier (altijd via RIONED)
	- Oorzaak in de nulmeting (foute werking) = melden bij RIONED
	- Oorzaak in de ontologie (GWSW algemeen of de CFK, bijvoorbeeld: bepaalde types ontbreken nog) = melden bij RIONED

### Eerdere analyse van de werking
(oktober 2017 - januari 2018)

**Inrichting conformiteitsklassen**
Op de websites de kwaliteit van de conformiteitsklassen (bijvoorbeeld [MdsPlan](https://apps.gwsw.nl/MdsPlan)) controleren:
* Zijn alle soorten vermeld?
	- Zijn ze niet te globaal?
	- Zijn ze niet te gedetailleerd?
* Zijn alle kenmerken vermeld?
	- Zijn ze terecht verplicht? ("exact = 1")
	- Zijn ze terecht optioneel?

**Document GWSW Nulmeting Beschrijving controleren:**
* Is het leesbaar voor buitenstaanders?
* Is het volledig?
	
**De rapportage van de nulmetingen (vooralsnog in platte csv-vorm) controleren:**
* Is het leesbaar voor buitenstaanders?
* Staat er voldoende informatie in om conclusies te kunnen trekken?
* Welke vervolgrapportage (met die conclusies) moet er komen?
