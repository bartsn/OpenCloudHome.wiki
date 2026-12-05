Datum: 5 december 2026

# Beschrijving/achtergrond

Na crash van aantal weken geleden omdat api te oud was, lijkt opencloud, ondanks waarschuwingen en een fout melding tijdens het opstarten, het wel te doen. Er kan geconnect worden met de pi-opencloud, maar de data op de aangesloten hdd wordt niet getoont, noch is er enig user bekend op het systeem, wat niet klopt.
[text](url)
Tijdens opstarten van de "opencloud docker", via docker compose, verschijnt de volgende melding:

`opencloud-1  | The service account id has not been configured for sharing. Make sure your /etc/opencloud config contains the proper values (e.g. by using 'opencloud init --diff' and applying the patch or setting a value manually in the config/corresponding environment variable).`

# Onderzoek

Googlen op vooral het eerste stuk van bovenstaande melding geeft een aantal interessante treffers:

* https://www.reddit.com/r/opencloud/comments/1twe1jv/updating_to_700_error/

* https://forum.openmediavault.org/index.php?user-post-list/58883-aeternamens/

* https://forums.unraid.net/topic/187978-support-mcreekmore-opencloud-deprecated/page/6/

* https://github.com/truenas/apps/issues/5027

De uiteindelijke fix
Na wat geklier is het gelukt. Hoe:
1. Het vinden van de juiste locatie configuratie bestand. De juiste locatie: /mnt/data/opencloud/config/opencloud.yaml. Toelichting: het vervelende is dat, opencloud.yaml, op een aantal locaties staat. Nog vervelender is dat die al die files ook qua inhoud op elkaar lijken. Per ongeluk zie een log melding waarin ook het hele pad van het configuratie bestand staat.
2. In deze [link](https://github.com/truenas/apps/issues/5027) staat de oplossing. Het bleek dat mijn config file inderdaad info mistte
3. Opnieuw opstarten en de boel werkt weer!

