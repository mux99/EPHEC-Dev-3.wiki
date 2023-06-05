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
* Database:
The database should be safeguarded against SQL injections and unauthorized access. To achieve this:
Implement strict input validation and parameterization techniques to prevent SQL injection attacks.
Use secure authentication mechanisms and access controls to limit access to authorized personnel only.
Regularly update and patch the database management system to address any known vulnerabilities.

* Server: The server hosting the application must have standard security measures in place to ensure the protection of data and resources. Key security aspects include: Generate and configure HTTPS (HTTP over SSL/TLS) to encrypt communications and protect the confidentiality of data transmitted between the server and clients.
 Implement a firewall to manage and control access to the API, allowing only authorized and legitimate connections while blocking unauthorized access attempts.

By implementing these security measures, the database will be protected against SQL injection attacks and unauthorized access. Additionally, the server will have standard security features such as HTTPS encryption and a firewall to manage API access. These measures will help safeguard the assets and enhance the overall security posture of the project.

### Risks
**Database:**

Threats:
1. SQL Injection: An attacker may attempt to inject malicious SQL queries into the application, potentially gaining unauthorized access to or modifying the database.
2. Unauthorized Access: Unauthorized individuals may attempt to gain access to the database, either through exploiting vulnerabilities or bypassing authentication mechanisms.

Probability:
1. SQL Injection: Moderate probability, as it is a common and well-known attack vector.
2. Unauthorized Access: Moderate probability, as unauthorized individuals may attempt to exploit weaknesses in the system.

Impact:
1. SQL Injection: High impact, as it can lead to data breaches, unauthorized disclosure of sensitive information, or database manipulation.
2. Unauthorized Access: High impact, as it can result in data breaches, unauthorized disclosure, or modification of sensitive information.

Risk:
Considering the probability and impact, the risks associated with the database are classified as significant. Protecting against SQL injection and unauthorized access is crucial to mitigate these risks.

**Server:**

Threats:
1. Man-in-the-Middle (MitM) Attacks: Attackers may attempt to intercept and manipulate the communication between the server and clients, compromising the confidentiality and integrity of the data transmitted.
2. Unauthorized API Access: Malicious actors may try to gain unauthorized access to the API, potentially exploiting vulnerabilities or attempting unauthorized actions.

Probability:
1. Man-in-the-Middle Attacks: Moderate probability, especially in scenarios where communication occurs over untrusted networks or without proper encryption.
2. Unauthorized API Access: Moderate probability, as API endpoints can be targeted by attackers seeking to exploit vulnerabilities or gain unauthorized control.

Impact:
1. Man-in-the-Middle Attacks: High impact, as it can lead to data leakage, unauthorized access to sensitive information, or manipulation of data.
2. Unauthorized API Access: Moderate to high impact, depending on the nature and sensitivity of the actions that can be performed via the API.

Risk:
Considering the probability and impact, the risks associated with the server are also classified as significant. Implementing HTTPS encryption and a firewall to manage API access are essential to mitigate these risks.

Overall Risk Ranking:
1. SQL Injection (Database)
2. Man-in-the-Middle Attacks (Server)
3. Unauthorized Access (Database)
4. Unauthorized API Access (Server)

By identifying and prioritizing these risks, appropriate security measures can be implemented to protect the assets, minimize vulnerabilities, and ensure the overall security of the project.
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