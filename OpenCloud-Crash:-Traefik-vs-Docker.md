# Aanleiding

Na enige tijd op zaterdag 9 oktober 2026 Opencloud weer eens opgestart, nadat ik enkele maanden ervoor begonnen met aanpassen van de configuratie van OpenCloud en de Pi waarop het draait. Doel van die actie was om OpenCloud alleenm binnen het eigen thuisnetwerk (lokaal) te laten draaien, in een poging DNS te omzeilen.

# Beschrijving:
Na updaten en upgraden van linux, krijg je bij het opstarten van OpenCloud de melding vanuit Docker Compose dat de API te oud is, met als gevolg een aantal fout meldingen en de weigering om te starten.

# Onderzoek probleem
Met als zoekterm een deel van de foutmelding is al snelduidelijk dat de versie van een clientsoftware deel van Traefik het probleem is.
Zoeken op hoe ik Traefik moet updaten, geeft Google AI dit antwoord:
<img width="609" height="559" alt="image" src="https://github.com/user-attachments/assets/6fd9e4f7-e88c-4bbc-b4ce-198b7b5dcf6b" />

Nader onderzoek geeft aan dat een update van Docker een probleem met deze versie veroorzaakt, dus moet de Traefik versie geupdate worden van v3.

# Poging tot fixen.
De wijze van fix volgens AI werkt niet. Meldingen dat de configuratie corrupt, zijn het gevolg. Na een kort onderzoek op Internet, valt het op dat mijn configuratie file altijd de laatste versie van traefik moet gebruiken. Daarom wijzig ik de configuratie van opencloud terug naar orignele staat en tik het volgende commando in de bash:

`docker compose pull`

Dat lijkt te werken: er volgen meldingen dat de versie van Traefik van v2 naar v3 wordt opgekrikt.

# OpenCloud zonder DNS

Dat gaat niet lekker. 
Google AI antwoord:
<img width="642" height="788" alt="image" src="https://github.com/user-attachments/assets/e22f4431-6152-4e46-a80f-04a0f9998576" />

Opm: laatste stuk configuratie valt ervan af, die is:
`mkcert -cert-file certs/opencloud.test.crt -key-file certs/opencloud.test.key "cloud.localhost" "collabora.localhost" "traefik.localhost"`

## uitvoering van bovenstaande
Zie hieronder staand voor de uitvoering van het eerste commando:
<img width="808" height="365" alt="image" src="https://github.com/user-attachments/assets/68fb0721-95d0-4fdb-a527-ac6926083791" />

Zie hieronder voor de uit het tweede commando:
<img width="818" height="338" alt="image" src="https://github.com/user-attachments/assets/3fc1ff34-90c3-43b4-9857-45d961bd77fc" />

Bovenstaande werkt bijna, zo lijkt, alleen zit er nog een oude verwijzing naar hopto in. Die moet ik er uit zien te krijgen.







