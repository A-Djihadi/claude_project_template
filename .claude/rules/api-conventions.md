# API Conventions

## Principes

- utiliser des noms de ressources coherents ;
- versionner les changements cassants ;
- renvoyer des erreurs structurees ;
- eviter les reponses ambigues ;
- documenter authentication, quotas et cas d'erreur.

## Convention minimale

- `200` pour lecture ou action reussie ;
- `201` pour creation ;
- `204` pour suppression sans contenu ;
- `400` pour entree invalide ;
- `401` pour non authentifie ;
- `403` pour interdit ;
- `404` pour introuvable ;
- `409` pour conflit ;
- `422` pour validation semantique ;
- `500` uniquement pour erreur inattendue.
