# Comment Devloweb est architecturé ?

## Flask
- Tout d'abord il faut savoir que Devloweb utilise **Flask** (python) afin de générer les sites web etc...
- On a donc `devloapp.py` qui gère tous les liens
- Les fichiers HTML du site sont stockés dans `templates`
- Le fonctionnement du **backend** se trouve dans `App` avec un dossier `utils` pour les utilitaires
- Les tests unitaires se trouvent dans `App/tests`

## Base de données
- La base de donnée de Devloweb contient : 
  * liste des utilisateur
  * systeme de *sécurité*
  * liste des sites web

