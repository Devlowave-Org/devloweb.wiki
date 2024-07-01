# Comment Devloweb est-il architecturé ?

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

## Stockage des sites des Juniors Associations
> la difficulté de ce projet est de savoir de quelle manière les sites web sont générés
- les sites peuvent etre compilé à la volé par du JS coté client, ou via Flask coté serveur.

### Avantage de JavaScript
- Ne prend pas de ressources serveurs

### Désavantages JS
- Moche
- Demande de coder beaucoup la page et n'est pas flexible

### Avantage Flask
- On le gère directement dans le backend en python
- Meilleur Flexibilitée
- Controle des données qui sortent
- Optimization du stockage

### Désavantages
- Ressources serveur :up: 
- Gestion des domaines plus complexe

### Conclusion
- On va partir pour un stockage dans le dossier /template unique, par asso
- Le fichier JSON et le static se feront à part.