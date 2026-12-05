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


