# Lokaal testen van opencloud
Via onderstaande kwam ik op de site voor opencloud in combinatie met docker-compose, zie [bron](https://github.com/opencloud-eu/opencloud-compose)
Configuratie van docker compose gaat via een .env configuratie bestand. In dat configuratie bestand kun je domeinnamen instellen. Niets instellen resulteert in standaard domeinen. Ik had geen idee wat ik hiermee moest, anders dat de standaard naamgeving certifaat problemen genereerden, daartoe onderstaand onderzoek. De voornoemde verwijzing geeft echter aan hoe de standaard domeinen gebruikt kan worden voor lokaal testen. Onderstaande moet dan worden toegevoegd aan het `/etc/hosts` bestand:

```
127.0.0.1 cloud.opencloud.test
127.0.0.1 traefik.opencloud.test
127.0.0.1 keycloak.opencloud.test
```

# Creëren van certificaten voor lokaal testen

Reden: tijdens het opstarten van opencloud (na update van Traefik) volgende er foutmeldingen over het ongeldig zijn van certificaten. Daarom gezocht met de volgende zoekterm: "how to create test certificates for opencloud"

Onderstaande is plaatje van wat Google AI voorstel, maar de bron daarvan staat [hier](https://github.com/opencloud-eu/opencloud-compose)
<img width="670" height="825" alt="image" src="https://github.com/user-attachments/assets/82ac4b41-8e12-48d1-8c5b-b3701da78418" />




