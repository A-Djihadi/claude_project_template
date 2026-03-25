# Template Setup

Ce guide permet de transformer ce dossier en vrai point de depart pour un nouveau repository.

## Etape 1

Renommer les placeholders :

- `A_PERSONNALISER_PROJET`
- `A_PERSONNALISER_OWNER`
- `A_PERSONNALISER_STACK`
- `A_PERSONNALISER_ENV`
- `A_PERSONNALISER_COMMANDE_DEV`
- `A_PERSONNALISER_COMMANDE_TEST`
- `A_PERSONNALISER_COMMANDE_LINT`
- `A_PERSONNALISER_COMMANDE_BUILD`

## Etape 2

Adapter les agents :

- supprimer les roles inutiles ;
- enrichir les roles critiques pour votre contexte ;
- ajouter des checklists specifiques si vous avez du paiement, de la sante, des donnees personnelles ou des workflows IA complexes.

## Etape 3

Brancher la stack :

- ajouter `package.json`, `pyproject.toml`, `pom.xml` ou equivalent ;
- ajouter `env.example` ;
- ajouter un pipeline CI ;
- ajouter les commandes dans les settings locaux.

## Etape 4

Ecrire la doc minimum :

- README produit ;
- architecture ;
- deploiement ;
- contribution ;
- securite.

## Etape 5

Verifications recommandees avant premier commit :

- aucun secret dans les fichiers ;
- placeholders critiques remplaces ;
- commandes locales testees ;
- structure du repo simplifiee ;
- documentation coherente avec la stack reelle.
