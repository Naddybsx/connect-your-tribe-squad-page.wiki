# HTTP verzoeken, POST methoden & formulieren

***
## Wat is een HTTP verzoek?
Een HTTP verzoek is de manier waarop de browser (client) met een server communiceert. 

### Hoe werkt een HTTP verzoek?

1. De client (browser) stuurt een verzoek naar de server.
2. De server ontvangt het verzoek en leest wat er gevraagd wordt.
3. De server verwerkt de aanvraag en stuurt een antwoord terug.

### Belangrijke onderdelen van een HTTP verzoek
Een HTTP verzoek bestaat uit 3 belangrijke onderdelen:
`1. De Request line`
Dit is de eerste regel van het verzoek en bevat 3 elementen:
1. De HTTP methode -> wat je wilt doen (bvb, GET of POST)
2. De URL -> waar de actie moet gebeuren (bvb, /berichten)
3. De HTTP versie -> Hoe de communicatie verloopt (bvb, HTTP/1.1)

Voorbeeld van een request line

```Bash
POST /berichten HTTP/1.1
```

Dit betekent:
- Ik wil data versturen (POST)
- Ik verstuur de data naar de route /berichten
- Ik gebruik de HTTP/1.1 standaard

`2. Headers`
Headers zijn extra instructies voor de server. Ze geven informatie over het verzoek, zoals:

- Welke data wordt verstuurd?
- Hoe groot is de data?
- Welke browser wordt gebruikt?

`3. Body (alleen bij POST)`
Bij een POST verzoek bevat de body de daadwerkelijke data die je verstuurt, zoals een ingevuld formulier.

