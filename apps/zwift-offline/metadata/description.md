[zoffline](https://github.com/fatsbrown/zwift-offline) implémente une partie du serveur Zwift pour rouler sur Zwift hors ligne.

## Fonctionnement dans Runtipi

Zwift doit joindre zoffline sur les ports 80 et 443, déjà utilisés par Traefik. L'app ajoute donc des routes Traefik pour les domaines Zwift :

- HTTPS (443) : `us-or-rly101.zwift.com`, `secure.zwift.com`, `cdn.zwift.com`, `launcher.zwift.com` sont relayés en passthrough TLS vers zoffline, qui présente ses propres certificats.
- HTTP (80) : les mêmes domaines sont relayés vers zoffline.
- Les ports 3024/udp et 3025/tcp sont publiés directement.
- Le serveur DNS optionnel de zoffline (53/udp) n'est pas publié.

## Côté client Zwift

1. Dans le fichier `hosts` du PC Zwift, faire pointer `us-or-rly101.zwift.com secure.zwift.com cdn.zwift.com launcher.zwift.com` vers l'IP du serveur Runtipi.
2. Installer le certificat `cert-zwift-com` comme décrit dans le README de zoffline.
3. Si Zwift tourne sur un autre PC, créer `server-ip.txt` contenant l'IP du serveur dans le dossier de données de l'app (`app-data/.../zwift-offline/data/storage/`).

Le lanceur web de zoffline est aussi joignable sur `https://<ip-du-serveur>:9443/` (certificat `*.zwift.com`, le navigateur affichera un avertissement).
