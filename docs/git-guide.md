# Guide Git officiel de HERITIA

## Objectif

Ce document présente le workflow Git officiel utilisé dans tous les repositories HERITIA.

Son objectif est de garantir une collaboration simple, cohérente et sécurisée entre tous les membres de l'équipe.

---

# Les branches principales

## main

* Contient uniquement du code stable.
* Représente la version officielle du projet.
* Toute modification passe obligatoirement par une Pull Request.

---

## develop

* Branche principale de développement.
* Toutes les nouvelles fonctionnalités y sont intégrées avant d'être publiées.

---

## Branches de travail

Chaque nouvelle tâche doit être développée dans une branche dédiée.

Exemples :

```text
feature/authentication
feature/profile-page

fix/login-error

docs/git-guide

refactor/api-users

test/authentication
```

---

# Workflow officiel

```text
Issue
   │
   ▼
Créer une branche
   │
   ▼
Développer
   │
   ▼
Tester
   │
   ▼
Commit
   │
   ▼
Push
   │
   ▼
Pull Request
   │
   ▼
Code Review
   │
   ▼
Fusion vers develop
   │
   ▼
Validation
   │
   ▼
Fusion vers main
```

---

# Convention des commits

Les messages de commit suivent le format :

```text
type: description
```

Les principaux types utilisés sont :

| Type     | Utilisation              |
| -------- | ------------------------ |
| feat     | Nouvelle fonctionnalité  |
| fix      | Correction d'un bug      |
| docs     | Documentation            |
| style    | Mise en forme            |
| refactor | Réorganisation du code   |
| test     | Tests                    |
| ci       | Workflows GitHub Actions |
| build    | Configuration de build   |
| chore    | Maintenance              |

Exemples :

```text
feat: add authentication
fix: resolve login issue
docs: update architecture guide
ci: add label synchronization workflow
```

---

# Pull Requests

Toute modification passe par une Pull Request.

Avant de demander une fusion :

* vérifier que le projet fonctionne ;
* relire son propre code ;
* compléter le modèle de Pull Request ;
* répondre aux commentaires éventuels de la revue.

---

# Revue de code

Une Pull Request est validée uniquement lorsque :

* le code respecte les standards du projet ;
* les tests nécessaires sont réalisés ;
* les remarques importantes ont été prises en compte.

---

# Protection des branches

Les branches `main` et `develop` sont protégées.

Aucun push direct n'est autorisé.

Les modifications passent obligatoirement par une Pull Request.

---

# Résolution des conflits

En cas de conflit Git :

1. récupérer les dernières modifications ;
2. résoudre le conflit localement ;
3. tester le projet ;
4. créer un nouveau commit ;
5. mettre à jour la Pull Request.

---

# Bonnes pratiques

* Faire des commits réguliers.
* Écrire des messages de commit explicites.
* Limiter une Pull Request à une seule fonctionnalité.
* Éviter les Pull Requests trop volumineuses.
* Garder sa branche synchronisée avec `develop`.

---

# Notre philosophie Git

Git est un outil de collaboration.

Chaque commit raconte une étape de l'évolution du projet.

Chaque Pull Request est une opportunité d'améliorer la qualité du code.

L'objectif n'est pas de travailler plus vite, mais de travailler ensemble.

---

# Conclusion

En suivant ce workflow, chaque membre de HERITIA contribue à construire un projet fiable, lisible et durable.

La cohérence des pratiques est aussi importante que la qualité du code lui-même.
