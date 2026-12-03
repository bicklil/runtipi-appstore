[Hermes Agent](https://github.com/NousResearch/hermes-agent) est un agent IA open source de Nous Research. Il tourne en passerelle (Telegram, Discord, etc.) et propose un tableau de bord web.

## Tableau de bord

Il est servi sur le port 9119 et protégé par l'identifiant et le mot de passe choisis à l'installation. Cette authentification simple convient à un réseau local de confiance, pas à une exposition directe sur internet.

## Premier lancement

Il faut configurer le fournisseur de modèle et les clés d'API, soit depuis le tableau de bord, soit en ligne de commande :

```
docker exec -it <conteneur-hermes> hermes setup
```

## Données

La configuration, la mémoire et les sessions sont dans le dossier de données de l'app (`/opt/data` dans le conteneur).

L'API compatible OpenAI (port 8642) n'est pas activée.
