# Basis principes: Data sorteren, filteren en zoeken met API query parameters
- [Directus documentatie over query parameters](https://directus.io/docs/guides/connect/query-parameters#sort)
- [Directus: Sorteren](https://directus.io/docs/guides/connect/query-parameters#sort)
- [Directus: Filter Rules](https://directus.io/docs/guides/connect/filter-rules)
- [Directus: Zoeken](https://directus.io/docs/guides/connect/query-parameters#search)
***
## `Wat zijn query parameters?`
[Wiki documentatie: parameters & hoe werkt het (week 1)](https://github.com/Naddybsx/connect-your-tribe-profile-card/wiki/Basis-principes:-Data...)

Een `query parameter` is een stukje data dat je aan het einde van een URL koppelt, zodat je de API kan vertellen hoe je je data wil ontvangen. Dit kan je doen door de` parameter` toe te voegen na een vraagteken `(?)`. Als je meerdere parameters wilt gebruiken, scheid je die met een ampersand `(&)`.

`voorbeeld:`

```Ruby
https://fdnd.directus.app/items/person/?sort=name
```
Hier vertelt `sort=name` de API dat je de resultaten gesorteerd wil zien op basis van de `property name`.

<img width="600" alt="Scherm­afbeelding 2025-02-11 om 00 00 41" src="https://github.com/user-attachments/assets/f906f7e6-5285-4edb-8f2d-29c6be777afb" />


## `Sorteren`
### Wat betekent sorteren?
`Sorteren` betekent dat je de `volgorde` waarin de data wordt weergegeven kan aanpassen. Je kan bijvoorbeeld kiezen voor een alfabetische volgorde of op datum sorteren. Dit is handig als je snel inzicht wil krijgen in wie bovenaan of onderaan een lijst staan.

### Hoe pas je sortering toe in Directus?
Directus maakt het makkelijk om te sorteren via `de sort query parameter`. Je geeft de naam van het veld mee waarop gesorteerd moet worden.

- `Standaard sortering:`
Wanneer je de url opent, wordt de data getoond in de standaard volgorde.

```Ruby
https://fdnd.directus.app/items/person/
```

- `Alfabetische sorteren op naam:`
Als je de URL aanpast naar

```Ruby
https://fdnd.directus.app/items/person/?sort=name
```
dan wordt de lijst alfabetisch gesorteerd op de `name`. Hierdoor komt de persoon wiens naam als eerste komt in de alfabetische volgorde bovenaan te staan.

- `Sorteren op geboortedatum:`
Om te weten wie het oudst of het jongst is, kan je sorteren op de property `birthdate`.

```Ruby
https://fdnd.directus.app/items/person/?sort=birthdate
```
<img width="600" alt="Scherm­afbeelding 2025-02-11 om 00 03 28" src="https://github.com/user-attachments/assets/20406e82-0dc4-4e56-b3e1-4d8c9128d265" />

Door een minteken` (-)` voor je property te zetten kan je de volgorde omdraaien!

```Ruby
https://fdnd.directus.app/items/person/?sort=-birthdate
```
[Directus documentatie sorteren (-)](https://directus.io/docs/guides/connect/query-parameters#sort)
***

## `Filteren`
### Wat betekent filteren?
`Filteren` houdt in dat ik de resultaten kan `beperken tot een subset van de data` die voldoet aan bepaalde voorwaarden. In Directus geef je dit op als een JSON string via de `filter query parameter`.

### Hoe pas ik de filter toe in Directus?
- `Filteren op een specifieke waarde:`
Als je wilt weten welke personen als favoriete HTML tag body hebben ingevuld gebruik je:

```Ruby
https://fdnd.directus.app/items/person/?filter={"fav_tag":"<body>"}
```
Dit zorgt ervoor dat je alleen de personen ziet met body als favoriete tag.
<img width="1280" alt="Scherm­afbeelding 2025-02-11 om 00 07 32" src="https://github.com/user-attachments/assets/94c14d52-e47d-4a0f-bcf2-8bf40daacfcd" />


- `Filteren op kleur:`
Stel dat je wilt filteren op de favoriete kleur rood, dan moet je de volledige kleurcode meegeven. Omdat het # karakter niet rechtsreeks in de URL kan, vervang je het door `%23`. Bijvoorbeeld, als de kleurcode voor rood #FF0000 is:

```Ruby
https://fdnd.directus.app/items/person/?filter={"fav_color":"%23FF0000"}
```
Hierdoor krijg je alle personen met die kleurcode als favoriete kleur.

- `Filteren met operatoren:`
Je kan ook complexere filters toepassen. Bijvoorbeeld, als je alle personen wilt zien wiens naam begint met de letter "K", gebruik je:

```Ruby
https://fdnd.directus.app/items/person/?filter={"name":{"_starts_with":"K"}}
```
De operator `_starts_with` zorgt ervoor dat de API alleen data teruggeeft waar de name begint met "K".
<img width="600" alt="Scherm­afbeelding 2025-02-11 om 00 10 13" src="https://github.com/user-attachments/assets/6359938b-f023-466d-baf9-31f3138198c7" />


De [Directus filter rules documentatie](https://directus.io/docs/guides/connect/filter-rules) beschrijft dat je met verschillende operatoren zoals _ends_width, _contains, _eq en andere de filtering kan afstemmen.

***

## `Zoeken`
### Wat betekent zoeken?
`zoeken `is een manier om `snel data te vinden` door een `zoekterm` mee te geven die in alle velden van de data worden doorzocht. Dit is ideaal als je niet precies weet welk veld de informatie bevat die je zoekt.

### Hoe pas je zoeken toe in Directus?
- `Zoeken op een hobby:`
```Ruby
https://fdnd.directus.app/items/person/?search=frisbee
```
Dit zorgt ervoor dat alle velden doorzocht worden naar het woord frisbee.
<img width="600" alt="Scherm­afbeelding 2025-02-11 om 00 11 44" src="https://github.com/user-attachments/assets/8dabaa9c-cd56-4c27-9237-25b3518e278a" />


- `Zoeken op naam:`
Als ik op mijn eigen naam wil zoeken, vervang ik frisbee door Nadira
```Ruby
https://fdnd.directus.app/items/person/?search=Nadira
```
<img width="600" alt="Scherm­afbeelding 2025-02-11 om 00 13 20" src="https://github.com/user-attachments/assets/fef0b735-f152-48db-af38-a8a161763db3" />

***
## `Het combineren van sorteren, filteren en zoeken`
Je kan deze functionaliteiten `combineren in één API aanroep` om zo precies de data te krijgen die je nodig hebt. Dit doe je door de `query parameter` met een `ampersand (&)` te scheiden.

`Voorbeeld:`

Stel je wilt:
- De data alfabetisch sorteren op naam
- Alleen de personen wil zien wiens naam begint met "K"
- Wil zoeken naar het word frontend in alle velden

```Ruby
https://fdnd.directus.app/items/person/?sort=name&filter={"name":{"_starts_with":"K"}}&search=frontend
```
<img width="600" alt="Scherm­afbeelding 2025-02-11 om 00 14 38" src="https://github.com/user-attachments/assets/e1dd01d1-ac8f-4572-a93c-5a0eb9580eb5" />
