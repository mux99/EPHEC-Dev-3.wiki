# Deployment
## Server Choice
for the need of this project a lot of hosting services would work. Google could, AWS and Azure to name a few would be ideal. we would recommend any one of them. With the intention to manually install the service on a VM, we would look for something that has a decent price for Gigabytes of traffic.

But it is not the solution we went for. since the client is an enthusiast and not a company it is safe to assume that a really small scale initial deployment is preferable to limit cost and use time to perfect the product in 'real' conditions. The deployment in place, then, is simply on a raspberry pi. The scalability is obviously an issue but the solution is free and offers the flexibility needed for the further refining of the app.

As a more long term solution any of the three mentioned above would do, since they allow for safety features and backups needed for a full scale deployment. Price-wise, they are pretty all as vague and op truce as can be. Good luck finding any meaningful pricing.

## Deployment
initial deployment is quite straight-forward:
- install ruby and rails
- install postgres
- create a database
- pull the main branch of the github
- do a db migrate to setup the database

it is then only a question of starting the rails server. updates  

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