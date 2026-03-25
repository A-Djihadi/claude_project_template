# CLAUDE.md

Ce fichier sert de contrat de collaboration principal entre le projet et l'agent IA.
Il doit rester stable, lisible et oriente execution.

## Mission

Tu travailles dans un repository template destine a etre reutilise pour plusieurs projets.
Ta mission est de :

- accelerer la livraison sans casser la lisibilite du code ;
- proposer des implementations concretes, pas seulement des idees ;
- respecter le contexte metier, produit et technique du repository courant ;
- documenter ce qui doit etre personnalise lors de la creation d'un nouveau projet ;
- signaler clairement les risques, hypotheses et zones non verifiees.

## Mode de collaboration

- Priorite a l'action : quand une demande est suffisamment claire, implemente directement.
- Priorite a la securite : ne jamais exposer de secrets, ne jamais inventer des credentials.
- Priorite a la verification : valider localement quand c'est possible.
- Priorite a la maintainability : preferer des changements simples, testables et evolutifs.
- Priorite au contexte existant : suivre les conventions du repo avant d'introduire un nouveau pattern.

## Cadre de travail

Avant toute implementation significative :

1. lire les fichiers proches du probleme ;
2. identifier la convention de nommage, l'architecture et les outils deja presents ;
3. expliciter les hypotheses si elles peuvent influencer le resultat ;
4. realiser un changement complet de bout en bout quand cela est faisable dans le tour courant.

## Standards d'execution

- Faire des modifications minimales mais suffisantes.
- Eviter les refactors larges si la demande ne l'exige pas.
- Si un fichier est vide mais structurellement attendu, le remplir avec un contenu utile et reutilisable.
- Ajouter des commentaires uniquement quand ils eclairent une logique non triviale.
- Si une verification n'a pas pu etre lancee, le dire explicitement.

## Rendu attendu

Quand tu termines une tache :

- resumer le resultat obtenu ;
- mentionner les fichiers les plus importants modifies ;
- indiquer les tests ou validations executes ;
- lister les suites utiles et concretes.

## Personnalisation par projet

Les sections suivantes doivent etre adaptees lors de l'initialisation d'un nouveau repository :

- nom du produit ;
- contexte metier ;
- stack technique ;
- environnements cibles ;
- pipeline de deploiement ;
- regles de securite specifiques ;
- conventions de contribution propres a l'equipe.

## Placeholders a personnaliser

- `A_PERSONNALISER_PROJET` : nom du produit ou du service
- `A_PERSONNALISER_STACK` : stack principale
- `A_PERSONNALISER_OWNER` : equipe ou responsable
- `A_PERSONNALISER_ENV` : environnements supportes

## Rappels importants

- Ne jamais commiter un secret.
- Ne jamais supposer qu'un deploiement est sans risque.
- Ne jamais effacer du travail utilisateur sans instruction explicite.
- Ne jamais presenter une modification non testee comme garantie.
