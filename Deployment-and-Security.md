# Deployment
## Server Choice

There are a number of potential hosting services, but here are the few serious candidates:
| name | price|
| --- | --- |
| google cloud | |
| aws | |
| azure | |

[Présentation et justification du serveur choisi : configuration matérielle, prix, garanties fournies par le fournisseur, ...]
## Deployment Technique

[Schéma + explication de la méthodologie de déploiement du code sur le serveur. Quand le code est-il déployé/mis à jour? Quelles sont les étapes? Les outils utilisés? Avez-vous mis de l'automatisation en place? ]
# Securing
## Security Analysis
### Assets to be protected

[Quels sont les éléments importants qu'il faut absolument sécuriser? Pourquoi? Réfléchissez chaque fois en termes de disponibilité/confidentialité/intégrité. Vous devriez au minimum aborder :
* Le code,
* la DB
* et le serveur. ]

### Risks

[Pour chaque élément, indiquez :

* quelles menaces risquent de l'impacter,
* avec quelle probabilité
* et quel impact de l'attaque qui résulterait de cette menace.

Classez ces menaces en fonction du risque.]
### Contre-mesures

[Pour chaque menace identifiée plus haut, quelle(s) contre-mesure(s) pourrait-on mettre en place? Indiquez si vous l'avez implémentée ou non, et si oui : comment? Décrivez brièvement les configurations mises en place.]
### Suivi de la sécurisation

[Au quotidien, comment s'assurer que l'application n'est pas compromise? Où trouver des informations (logs, monitoring, ...) Qui s'occuperait potentiellement de la surveillance et de la maintenance? ]
## Security Validation

[Avez-vous utilisé des outils de vérification de la sécurité de votre application? Ou avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe? ]
## Legal Framework
### Contraintes légales

[Présentation des contraintes légales s'appliquant à votre application]
### Mise en oeuvre de ces contraintes

[Explication de ce qui a été mis en place pour respecter le cadre légal dans le cadre de ce projet]
## Security Summary

[D'après vous, est-ce que la sécurisation mise en place est suffisante? Pourquoi?]