## Grid areas definiëren
Om een layout met grid-template-areas te kunnen maken moet ik eerst de elementen een naam geven. Dit doe ik met grid-area. Om het makkelijk te houden heb ik de grid areas dezelfde naam gegeven als de elementen

![image](https://github.com/gitazeinstra/layout-in-css/assets/40466580/fd06d717-dcf0-45c9-a942-7d4732015900)

## Grid-template-areas
Bij alle basic layouts heb ik gebruik gemaakt van grid-template-areas. Dit werkte het beste. Ik heb ook gebruik gemaakt van 'fr'. Eerst deed ik dat niet. Ik gebruikte voor de grid-template-columns wel 1fr, maar voor de grid-template-rows niet. Mijn gedachte gang was namelijk, als ik maar 1fr heb dan moet ik bijvoorbeeld wel 10 keer main onder elkaar zitten om een grotere oppervlakte te definiëren met grid. Ik gebruikte rem om de lengte te creëren. Hoewel dit ik ook werkte heb ik toen ik erachter kwam dat ik ook bijvoorbeeld 5fr kon gebruiken, heb ik alle rem er uit gehaald. De pagina werd namelijk langer terwijl de vakjes leeg zijn, dus dat is niet nodig. Met fr kon ik de ruimte precies opdelen. 

### Basic layout 1
![image](https://github.com/gitazeinstra/layout-in-css/assets/40466580/e4614c0d-ad50-433f-8bc7-df0b4ece7f5a)

### Basic layout 2
![image](https://github.com/gitazeinstra/layout-in-css/assets/40466580/0924e538-9a68-4877-a04c-3fd68f41542c)

### Basic layout 3
![image](https://github.com/gitazeinstra/layout-in-css/assets/40466580/21715f7a-54db-4b9a-9233-7fd54568864e)

### Basic layout 4
![image](https://github.com/gitazeinstra/layout-in-css/assets/40466580/f8fe234f-b10c-4214-b156-4aae54ee0920)

### Basic layout 5
![image](https://github.com/gitazeinstra/layout-in-css/assets/40466580/eb3a5ba5-fd25-4a9c-86ca-ba5570208d84)

### Basic layout 6
![image](https://github.com/gitazeinstra/layout-in-css/assets/40466580/798a5bc8-6f14-45b2-9543-47cb03dadc40)

### Basic layout 7
![image](https://github.com/gitazeinstra/layout-in-css/assets/40466580/e928d329-462e-49b1-a8d8-6a457cbd4fbf)

### Basic layout 8
![image](https://github.com/gitazeinstra/layout-in-css/assets/40466580/eab4b464-00af-4596-8db1-746d34afd9db)

### Basic layout 9
![image](https://github.com/gitazeinstra/layout-in-css/assets/40466580/50e55615-13fb-4f62-923d-6e15cd3c176d)

### Advanced layout 1
![image](https://github.com/gitazeinstra/layout-in-css/assets/40466580/b4432be0-b8b1-4910-9682-81da88da8657)

## Grid-row, grid-column & repeat
Vanaf hier kwam ik er achter dat het beter was om bij grid-template-columns/rows repeat(5,1fr) te gebruiken. Sommige grids werden ook zo groot dat er anders wel 20x 1fr achter elkaar kwam te staan. Dit is een makkelijkere manier om fr toe te voegen of aan te passen. Ook ben ik gestopt met gebruik maken van grid-template-areas. Sommige grid items moesten elkaar namelijk overlappen. Ik vond het makkelijk om dat met grid-column en grid-row te doen. Via inspecteren kon ik precies zien welke lijn ik nodig had. 

### Advanced layout 2
Om een kruis te maken heb ik een 2 lege rijen, header en nav op dezelfde rij en daaronder weer 2 lege rijen gemaakt. Dit heb ik gedaan zodat header en nav de ruimte hadden om te roteren. Anders overlappen ze main en footer of verdwijnen ze aan de bovenkant. Om header en nav te roteren heb ik transform: rotate(); gebruikt. 

![image](https://github.com/gitazeinstra/layout-in-css/assets/40466580/1596001c-4fdc-4160-95ff-540bec3312cd)

## z-index & clip-path: polygon()
Voor een aantal layouts die hier onder komen heb ik gebruik gemaakt van z-index clip path. Dit omdat sommige grid items elkaar moesten overlappen. Het grid item die boven op moest kreeg een hogere cijfer dan het grid item er onder. 

Clip-path: polygon() heb ik gebruikt om stukjes van een grid item af te knippen. Zo kon ik bepaalde vormen maken, zoals een layout met een schuine lijn. Ik had een tool online gevonden waarmee ik de vorm die ik wilde kon namaken en die code kon ik overnemen in mijn eigen code.

### Advanced layout 3
![image](https://github.com/gitazeinstra/layout-in-css/assets/40466580/4f5660a2-cac8-4488-af3b-30be518f047e)

### Advanced layout 4
Om precies die lijn in het midden te krijgen heb ik bij alle vier de clip-path: polygon() op elkaar afgestemd. Je ziet bijvoorbeeld bij één deel 80%, dat betekende dat ik bij het grid item die er onder moest komen een deel 20% moest zijn. Zo kwam ik op de 100%. Door dat er stukjes van het grid-item worden afgeknipt, ontstond er een grote ruimte tussen de grid items. Ik heb dit opgelost door ze op dezelfde grid-row en grid-column te laten eindigen en starten. Door dat ze precies tegenovergesteld 'geknipt' waren vielen ze precies als puzzelstukjes in elkaar. 

![image](https://github.com/gitazeinstra/layout-in-css/assets/40466580/97ed0cfc-7027-4543-abcb-e1a6e339614a)

### Advanced layout 5
![image](https://github.com/gitazeinstra/layout-in-css/assets/40466580/3926e3bf-b13f-4239-8563-5bb3d2108059)

### Advanced layout 6
![image](https://github.com/gitazeinstra/layout-in-css/assets/40466580/5774e99c-2b50-470d-bf1e-d7bcb9c8f629)

### Advanced layout 7
De rede dat ik gebruik heb gemaakt van max-width en margin is omdat de layout eigenlijk voor een rechtopstaande device is. Ik vond het heel lelijk als ik het gewoon in de browser opende, Het was namelijk helemaal uitgerekt. 

![image](https://github.com/gitazeinstra/layout-in-css/assets/40466580/0bd22c63-c081-4a89-a076-877ede312e93)

### Advanced layout 8
![image](https://github.com/gitazeinstra/layout-in-css/assets/40466580/f487f265-1139-478e-bd93-9e37b4c985ef)

### Advanced layout 9
Om rondjes te maken heb ik border-radius: 50% gebruikt.

![image](https://github.com/gitazeinstra/layout-in-css/assets/40466580/bd4e6404-0e5d-41c5-a2e1-c7bd2d09350f)


