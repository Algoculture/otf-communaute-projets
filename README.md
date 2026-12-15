# Projets de la communauté Ouvre ta ferme

Ce dépôt recense les projets que des développeurs amateurs construisent autour d'[Ouvre ta ferme](https://ouvretaferme.org) : qui travaille sur quoi, où en est chaque projet, et lequel est actif. Le but est d'éviter que plusieurs d'entre nous refassent en double la même chose, et de repérer ce qu'on pourrait mettre en commun.

- **Participation volontaire** : vous décidez d'y figurer ou non, et de ce que vous montrez.
- **Activité mesurée** : pour un projet dont le code est public sur GitHub, le statut est calculé chaque lundi d'après le dernier commit (moins de 30 jours : actif ; 30 à 90 jours : en pause ; plus de 90 jours : sans activité). Pour les autres, il vient de la date de dernière relecture de la fiche.
- **Avancement** : une phrase écrite par vous. Aucun outil ne peut la deviner, merci de la mettre à jour quand elle change.
- **Aucune adresse électronique ni téléphone** dans les fiches.

Page web : https://algoculture.github.io/otf-communaute-projets/

Pour ajouter votre projet, lisez [CONTRIBUTING.md](CONTRIBUTING.md).

Si vous travaillez avec un assistant Claude, donnez-lui [CLAUDE-CONNECTER-UN-PROJET.md](CLAUDE-CONNECTER-UN-PROJET.md) : il y trouve les consignes pour relier votre projet au registre.

## Le registre

<!-- REGISTRE:DEBUT -->
_Mis à jour le 15/12/2026._

| Projet | Personnes | Activité | Étape | Avancement | Fonctions |
|---|---|---|---|---|---|
| [Appli d'irrigation simplifiée pour une ferme](https://github.com/lechampdelaurore-boop/appli-irrigation-ferme) | François | 🟢 actif<br><sub>sans commit depuis 7 jours</sub> | prototype | Code fini pour la météo, la pluie, le minuteur, le planning, les exports et le bilan de saison ; alertes météo en cours ; essais sur téléphone commencés. | besoin en eau, pluie et météo, planning d'arrosage, minuteur d'arrosage avec alarme, exports en tableur, bilan de saison |
| [Cumul : récolte et préparation des commandes](https://github.com/lechampdelaurore-boop/liste-recolte) | François | 🟢 actif<br><sub>sans commit depuis 3 jours</sub> | utilisable | En ligne et utilisé chaque semaine sur une ferme de maraîchage bio. Réglages des produits, comptage en unités et alerte du stock du magasin ajoutés. Pas encore essayé ailleurs. | liste de récolte, répartition par débouché, préparation des commandes, stock du magasin, quantités en colis, kilos ou unités, réglage des produits et des caisses, notification du stock du magasin, fonctionnement hors ligne |
| [Farm tasks](https://github.com/lechampdelaurore-boop/aurore-task) | François | 🟢 actif<br><sub>sans commit depuis 15 jours</sub> | utilisable | En ligne et utilisé chaque semaine sur une ferme de maraîchage bio : listes partagées, impression, rappel du matin, chronomètre et historique des tâches. Pas encore essayé ailleurs. | liste de tâches, astreintes, rappel du matin, impression des listes, chronomètre et historique des tâches, fonctionnement hors ligne |
| [Module d'irrigation pour Ouvre ta ferme](https://github.com/lechampdelaurore-boop/module-irrigation-otf-public) | François | 🟢 actif<br><sub>sans commit depuis 14 jours</sub> | utilisable | Besoin en eau, planning, réserve du sol et alertes gel en service ; gestion des pénuries d'eau en finition ; démo guidée ensuite. | besoin en eau, planning d'arrosage, réserve du sol, alertes gel, alertes cultures |

### Fonctions suivies par plusieurs projets

- **besoin en eau** : Appli d'irrigation simplifiée pour une ferme, Module d'irrigation pour Ouvre ta ferme
- **fonctionnement hors ligne** : Cumul : récolte et préparation des commandes, Farm tasks
- **planning d'arrosage** : Appli d'irrigation simplifiée pour une ferme, Module d'irrigation pour Ouvre ta ferme
<!-- REGISTRE:FIN -->

## Licence

Code et fiches : [PolyForm Shield 1.0.0](LICENSE), la même licence que le module d'irrigation. Chaque auteur de fiche garde le droit de la retirer à tout moment.
