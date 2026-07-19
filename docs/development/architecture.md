# Architecture de HERITIA

## Objectif

Ce document présente l'architecture générale de HERITIA et explique comment les différents repositories collaborent entre eux.

L'objectif est de permettre à tout membre de l'équipe de comprendre rapidement le fonctionnement global de la plateforme.

---

# Vue d'ensemble

HERITIA est construite sous la forme de plusieurs projets indépendants.

Chaque projet possède une responsabilité unique et communique avec les autres uniquement par des interfaces clairement définies.

Cette approche facilite :

* la maintenance ;
* le travail en parallèle des équipes ;
* les tests ;
* le déploiement ;
* l'évolution du projet.

---

# Les composants principaux

| Composant                 | Repository        | Responsable                    |
| ------------------------- | ----------------- | ------------------------------ |
| Interface utilisateur     | heritia-web       | Frontend                       |
| API                       | heritia-api       | Backend                        |
| Base de données           | heritia-database  | Database                       |
| Intelligence artificielle | heritia-ai        | AI                             |
| Documentation             | heritia-docs      | Documentation                  |
| Standards                 | heritia-standards | Infrastructure & Documentation |
| Design System             | heritia-design    | Design                         |

---

# Flux principal des données

```text
                Utilisateur
                     │
                     ▼
           heritia-web (Frontend)
                     │
                     ▼
             heritia-api (Backend)
              │                 │
              │                 ▼
              │          heritia-ai
              │
              ▼
      heritia-database
```

Le Frontend échange uniquement avec l'API.

L'API centralise toute la logique métier et communique avec la base de données, les services d'intelligence artificielle et les autres services si nécessaire.

Aucun composant n'accède directement à la base de données sans passer par l'API.

---

# Communication entre les repositories

| Repository        | Communique avec              |
| ----------------- | ---------------------------- |
| heritia-web       | heritia-api                  |
| heritia-api       | heritia-database, heritia-ai |
| heritia-ai        | heritia-api                  |
| heritia-design    | heritia-web                  |
| heritia-docs      | Tous les repositories        |
| heritia-standards | Tous les repositories        |

---

# Principes d'architecture

## Une responsabilité par repository

Chaque repository possède une mission clairement définie.

---

## Communication via des interfaces

Les échanges entre repositories passent uniquement par des API, des contrats ou une documentation officielle.

---

## Faible couplage

Chaque projet doit pouvoir évoluer indépendamment sans casser les autres composants.

---

## Documentation avant implémentation

Les nouvelles fonctionnalités importantes doivent être documentées avant leur développement.

---

## Standards communs

Tous les repositories appliquent les conventions définies dans **heritia-standards**.

---

# Cycle de développement

```text
Recherche
     │
     ▼
Documentation
     │
     ▼
Conception
     │
     ▼
Développement
     │
     ▼
Tests
     │
     ▼
Validation
     │
     ▼
Déploiement
```

Chaque étape doit être validée avant de passer à la suivante.

---

# Vision d'évolution

L'architecture de HERITIA est pensée pour évoluer progressivement.

De nouveaux services pourront être ajoutés sans remettre en cause les composants existants, à condition de respecter les standards et les interfaces définis par le projet.

---

# Conclusion

L'architecture de HERITIA repose sur une organisation simple, modulaire et évolutive.

Chaque équipe connaît son périmètre d'action, chaque repository possède une responsabilité claire et les échanges entre composants restent maîtrisés.

Cette approche permet au projet de grandir tout en conservant une base technique cohérente et facile à maintenir.
