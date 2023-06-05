# Overview of Tests

For our tests, we have only done integration tests as there is hardly anything that can be unit tested and we didn't have time to make e2e tests. For the testing framework, we used Rails built-in test helper and assertions.

## Unit tests: Review

N/A

## Integration tests: Review

The tests are organized as followed: endpoints for each http verb are grouped into one test, and there is firstly one or more test with valid parameters then a few tests with invalid parameters. What is tested: HTTP status code, return value format when applicable and record modification when applicable.
The choice for input value isn't very important as the behavior of the code doesn't change much depending on the value. The only differences are the results when inputting valid or invalid values. The behavior when the value is invalid does change depending on the endpoint however:  
* `GET`: only fails when the requested resource doesn't exist, in which case it will raise an `ActiveRecord::RecordNotFound` exception
* `POST`: failure depends on the endpoints, it can either be a 409 error code (if the resource created already exist), 401 code (bad password) or `ActiveRecord::RecordNotFound` exception
* `PUT`: `ActiveRecord::RecordNotFound` exception
* `DELETE`: `ActiveRecord::RecordNotFound` exception


## End-to-end tests: Review

N/A

## General results of the tests

[Analyse de la qualité de la validation du projet]

# Individual Tests

## Etudiant 1

_[Bilan personnel de la réalisation des tests, ce que l'étudiant a testé.]_

_[Lien vers le code de test produit par l'étudiant]_

_[Nombre de tests réalisés, avec des Tableaux de valeurs input/output utilisés pour comprendre la philosophie des tests]_

## Etudiant 2

## Etudiant 3

## Etudiant 4
