# Structure des repositories HERITIA

## Objectif

Ce document présente l'organisation des repositories de HERITIA et leur rôle. Il permet à chaque membre de savoir immédiatement où travailler et comment les différents projets s'articulent.

---

# Vue d'ensemble

Chaque repository possède une responsabilité unique.

Un repository ne doit pas contenir plusieurs projets différents.

Cette séparation facilite la maintenance, les tests, les déploiements et la collaboration entre les équipes.

---

# Repositories officiels

## heritia-standards

**Responsable :** Infrastructure & Documentation

Contient :

* Standards de développement
* Guides Git
* Templates GitHub
* Workflows
* Labels
* Documentation commune

Aucun développement fonctionnel n'est réalisé dans ce repository.

---

## heritia-web

**Responsable :** Frontend

Contient :

* Interface utilisateur
* Pages
* Composants
* Navigation
* Internationalisation
* Expérience utilisateur

Communique uniquement avec l'API.

---

## heritia-api

**Responsable :** Backend

Contient :

* API REST
* Authentification
* Logique métier
* Validation
* Gestion des utilisateurs
* Intégrations externes

Communique avec la base de données et les autres services.

---

## heritia-database

**Responsable :** Database

Contient :

* Schémas
* Migrations
* Sauvegardes
* Scripts
* Documentation de la base de données

Aucune logique métier n'est développée dans ce repository.

---

## heritia-ai

**Responsable :** AI

Contient :

* Modèles d'intelligence artificielle
* Traitement des données
* Services IA
* Prompts
* Documentation technique liée à l'IA

Communique avec l'API.

---

## heritia-design

**Responsable :** Design

Contient :

* Maquettes Figma
* Design System
* Icônes
* Illustrations
* Assets graphiques

Ne contient aucun code applicatif.

---

## heritia-docs

**Responsable :** Documentation

Contient :

* Documentation utilisateur
* Documentation technique
* Guides
* Tutoriels
* Documentation API

---

# Communication entre les repositories

Chaque repository possède une responsabilité précise.

Les échanges entre repositories doivent toujours passer par des interfaces clairement définies (API, contrats, documentation ou fichiers partagés).

Aucun repository ne doit dépendre directement du code interne d'un autre.

---

# Bonnes pratiques

* Travailler uniquement dans le repository concerné.
* Respecter les standards définis dans **heritia-standards**.
* Utiliser les Pull Requests pour toute modification.
* Documenter les changements importants.
* Éviter la duplication de code entre plusieurs repositories.

---

# Conclusion

Une organisation claire des repositories permet à chaque équipe de travailler de manière autonome tout en conservant une vision commune du projet.

Chaque repository constitue une pièce d'un même écosystème : HERITIA.
