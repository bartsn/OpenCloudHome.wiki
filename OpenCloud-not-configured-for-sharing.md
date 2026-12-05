Datum: 5 december 2026

# Beschrijving/achtergrond

Na crash van aantal weken geleden omdat api te oud was, lijkt opencloud, ondanks waarschuwingen en een fout melding tijdens het opstarten, het wel te doen. Er kan geconnect worden met de pi-opencloud, maar de data op de aangesloten hdd wordt niet getoont, noch is er enig user bekend op het systeem, wat niet klopt.
[text](url)
Tijdens opstarten van de "opencloud docker", via docker compose, verschijnt de volgende melding:

`opencloud-1  | The service account id has not been configured for sharing. Make sure your /etc/opencloud config contains the proper values (e.g. by using 'opencloud init --diff' and applying the patch or setting a value manually in the config/corresponding environment variable).`

# Onderzoek

Googlen op vooral het eerste [stuk](https://www.google.com/search?client=firefox-b-d&hs=DGnB&sca_esv=3d29df6f18e7399b&sxsrf=AKL5yDiv2-_dlsyaTxBWsJFtU1QWKsUtlw:1796476565647&q=Opencloud+%22+The+service+account+id+has+not+been+configured+for+sharing.+Make+sure+your+/etc/opencloud+config+contains+the+proper+values+(%22&source=lnms&fbs=ACAhTvx0CAPB6TRWsNnItqaR7Zg8YMop1qWXKXLVBfyRbBalsWC4ZkmwBNhG79JoV6H2zUXymzPztmuc2CM59za9vp6zSvIMpx-L0Awo7sE9Q2yjnBYv8Hyl-q3UHREqbyr1vjopuGMieLQCQVeOhV2tMQ7FvjLWjqyRuSom__8aVJpp-pCg_6Zi8kZWWEZ86wO838Qmrwat&sa=X&ved=2ahUKEwjyiqvcrLyYAxWVJHMDHWB_K00Q0pQJegQIEhAB&biw=1495&bih=802&dpr=1.25) van bovenstaande melding geeft een aantal interessante treffers:

* https://www.reddit.com/r/opencloud/comments/1twe1jv/updating_to_700_error/

* https://forum.openmediavault.org/index.php?user-post-list/58883-aeternamens/

* https://forums.unraid.net/topic/187978-support-mcreekmore-opencloud-deprecated/page/6/


