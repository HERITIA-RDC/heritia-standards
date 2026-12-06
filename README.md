# HERITIA Standards

![Version](https://img.shields.io/badge/version-1.0.0-2563EB)
![Documentation](https://img.shields.io/badge/Documentation-Standards-2563EB)
![Governance](https://img.shields.io/badge/Governance-HERITIA-2563EB)
![GitHub](https://img.shields.io/badge/Workflow-GitHub-181717)
![License](https://img.shields.io/badge/License-HPSL%201.0-orange)

## Présentation

HERITIA Standards est le référentiel officiel des conventions, des standards techniques, des procédures de gouvernance et des bonnes pratiques de développement de l'organisation HERITIA.

HERITIA est un écosystème numérique consacré à la découverte, à la préservation, à la transmission et à la valorisation du patrimoine historique, culturel et éducatif de la République démocratique du Congo.

Ce dépôt centralise les règles communes permettant aux équipes techniques, créatives, scientifiques et administratives de travailler dans un environnement cohérent.

Il ne contient pas le code métier des applications. Il rassemble les documents, modèles, configurations et procédures nécessaires à leur développement, leur maintenance et leur évolution.

Site officiel : [heritia.org](https://heritia.org)

Organisation GitHub : [HERITIA-RDC](https://github.com/HERITIA-RDC)

## Table des matières

- [Mission et objectifs](#mission-et-objectifs)
- [Écosystème HERITIA](#écosystème-heritia)
- [Première version](#première-version)
- [Structure du dépôt](#structure-du-dépôt)
- [Documentation de référence](#documentation-de-référence)
- [Standards de développement](#standards-de-développement)
- [Architecture commune](#architecture-commune)
- [Standards de design](#standards-de-design)
- [Organisation Git](#organisation-git)
- [Gestion de projet](#gestion-de-projet)
- [Organisation GitHub](#organisation-github)
- [Intégration et déploiement continus](#intégration-et-déploiement-continus)
- [Infrastructure et DevOps](#infrastructure-et-devops)
- [Qualité et stratégie de tests](#qualité-et-stratégie-de-tests)
- [Sécurité](#sécurité)
- [Protection des données](#protection-des-données)
- [Offline-first et faible connectivité](#offline-first-et-faible-connectivité)
- [Gouvernance](#gouvernance)
- [Cadre juridique](#cadre-juridique)
- [Intégration des collaborateurs](#intégration-des-collaborateurs)
- [Modèles officiels](#modèles-officiels)
- [Gestion de la documentation](#gestion-de-la-documentation)
- [Versionnement](#versionnement)
- [Contributions](#contributions)
- [Licence](#licence)
- [Contact](#contact)

## Mission et objectifs

HERITIA Standards établit une base commune permettant aux équipes de travailler selon des principes partagés, indépendamment de leur domaine d'intervention.

Ses principaux objectifs sont les suivants :

- Maintenir une architecture cohérente entre les applications.
- Définir des conventions de développement communes.
- Faciliter l'intégration des nouveaux collaborateurs.
- Organiser les responsabilités techniques et fonctionnelles.
- Améliorer la qualité et la maintenabilité du code.
- Standardiser les procédures de test et de validation.
- Assurer la cohérence de la documentation.
- Encadrer la sécurité et la protection des données.
- Organiser les processus de déploiement.
- Préserver la continuité technique et organisationnelle du projet.

Les standards doivent faciliter le travail des équipes sans introduire de complexité administrative inutile.

## Écosystème HERITIA

HERITIA repose sur plusieurs projets indépendants qui partagent une vision, des conventions techniques et une infrastructure commune.

| Projet | Responsabilité | Dépôt |
| :--- | :--- | :--- |
| HERITIA Web | Plateforme publique, exploration culturelle et expérience des joueurs | [heritia-web](https://github.com/HERITIA-RDC/heritia-web) |
| HERITIA Admin | Administration, institutions et professionnels | [heritia-admin](https://github.com/HERITIA-RDC/heritia-admin) |
| HERITIA API | Authentification, services métier et gestion des données | [heritia-api](https://github.com/HERITIA-RDC/heritia-api) |
| HERITIA Docs | Documentation technique, fonctionnelle et documentaire | [heritia-docs](https://github.com/HERITIA-RDC/heritia-docs) |
| HERITIA Standards | Conventions, gouvernance et standards communs | [heritia-standards](https://github.com/HERITIA-RDC/heritia-standards) |
| HERITIA Infrastructure | Infrastructure, configurations et automatisation des déploiements | Dépôt prévu |

HERITIA Standards accompagne l'ensemble des projets sans se substituer à leur documentation spécifique.

```mermaid
flowchart TD
    S[HERITIA Standards]

    W[HERITIA Web]
    A[HERITIA Admin]
    API[HERITIA API]
    D[HERITIA Docs]
    I[HERITIA Infrastructure]

    S -. Standards .-> W
    S -. Standards .-> A
    S -. Standards .-> API
    S -. Standards .-> D
    S -. Standards .-> I

    W --> API
    A --> API
```

## Première version

**Version de référence : 1.0.0**

La première version de HERITIA Standards établit les fondations organisationnelles, techniques et juridiques nécessaires à l'évolution de l'écosystème.

Le périmètre de cette version comprend :

- L'organisation des dépôts GitHub.
- Les conventions de développement.
- Les standards de qualité du code.
- Le workflow Git commun.
- Les modèles d'Issues et de Pull Requests.
- La gestion centralisée des labels.
- Les procédures d'intégration des collaborateurs.
- Les principes de gouvernance.
- La stratégie de sécurité.
- Les conventions de documentation.
- La stratégie DevOps.
- Les principes de validation et de déploiement.
- Le cadre juridique propriétaire HPSL 1.0.

Certains documents et mécanismes sont introduits progressivement selon les besoins des équipes.

Les standards sont destinés à évoluer avec les applications, les retours d'expérience et les exigences institutionnelles de HERITIA.

## Structure du dépôt

La structure cible du référentiel est organisée de la manière suivante :

```text
heritia-standards/
│
├── .github/
│   ├── ISSUE_TEMPLATE/
│   ├── workflows/
│   ├── CODEOWNERS
│   └── PULL_REQUEST_TEMPLATE.md
│
├── labels/
│
├── docs/
│   ├── development/
│   ├── architecture/
│   ├── design/
│   ├── devops/
│   ├── security/
│   ├── testing/
│   ├── governance/
│   ├── management/
│   ├── onboarding/
│   └── product/
│
├── legal/
│
├── templates/
│
├── CHANGELOG.md
├── CONTRIBUTING.md
├── SECURITY.md
├── LICENSE.md
└── README.md
```

Les nouveaux répertoires et documents sont ajoutés progressivement selon leur disponibilité.

### Responsabilités des répertoires

| Répertoire | Responsabilité |
| :--- | :--- |
| `.github/` | Modèles GitHub, automatisation et responsabilités techniques |
| `labels/` | Classification commune des Issues et Pull Requests |
| `docs/development/` | Standards de développement et conventions Git |
| `docs/architecture/` | Principes architecturaux communs |
| `docs/design/` | Standards graphiques et expérience utilisateur |
| `docs/devops/` | Infrastructure, CI/CD et déploiement |
| `docs/security/` | Sécurité et protection des données |
| `docs/testing/` | Méthodes de test et critères de validation |
| `docs/governance/` | Organisation et gouvernance |
| `docs/management/` | Gestion et suivi des projets |
| `docs/onboarding/` | Intégration des collaborateurs |
| `docs/product/` | Organisation fonctionnelle et références produit |
| `legal/` | Documents juridiques publics et modèles autorisés |
| `templates/` | Modèles réutilisables pour les différents projets |

## Documentation de référence

### Développement

La documentation de développement définit les pratiques techniques communes.

Elle couvre notamment :

- L'organisation des dépôts.
- L'architecture des applications.
- Les conventions de nommage.
- Le formatage du code.
- La gestion des dépendances.
- Le guide Git.
- La communication entre applications.
- La gestion des erreurs.
- Les procédures de revue du code.

### Architecture

La documentation architecturale présente les responsabilités des différentes applications et leurs relations.

Elle définit les principes communs concernant :

- Les applications frontend.
- Les services backend.
- Les bases de données.
- Les contrats API.
- Les mécanismes d'authentification.
- Les services de stockage.
- Les communications entre modules.
- L'évolution de l'infrastructure.

### Gouvernance

La documentation de gouvernance couvre :

- Le manifeste HERITIA.
- La vision et les objectifs.
- La charte de gouvernance.
- L'organisation des équipes.
- Les responsabilités.
- Les conventions de collaboration.
- Le code de conduite.
- Les principes de propriété intellectuelle.
- Les processus de prise de décision.

### Gestion de projet

La documentation de gestion définit les méthodes utilisées pour organiser les activités.

Elle couvre notamment :

- Le choix des technologies.
- La préparation des fonctionnalités.
- Le workflow de recherche.
- La planification.
- La validation technique.
- La gestion des dépendances.
- Le suivi des corrections.
- La préparation des versions.

### Onboarding

La documentation d'intégration accompagne les nouveaux collaborateurs autorisés.

Elle comprend :

- La présentation de HERITIA.
- Le guide du premier jour.
- L'installation de l'environnement.
- L'accès aux outils de collaboration.
- Le workflow de développement.
- Les règles de communication.
- Les responsabilités du collaborateur.
- Les documents à consulter avant toute contribution.

### Produit

La documentation produit présente les orientations fonctionnelles de l'écosystème.

Elle couvre :

- Les modules.
- Les parcours utilisateurs.
- Les espaces institutionnels.
- Les fonctionnalités administratives.
- Les objectifs pédagogiques.
- Les mécanismes interactifs.
- La roadmap.
- Les références fonctionnelles.

## Standards de développement

Le développement de HERITIA repose sur des principes de simplicité, de lisibilité, de modularité et de maintenabilité.

Les choix techniques doivent répondre à des besoins identifiés et rester proportionnés à la complexité des fonctionnalités.

### Qualité du code

Les collaborateurs doivent respecter les principes suivants :

- Utiliser des noms explicites.
- Séparer les responsabilités.
- Privilégier les composants et services réutilisables.
- Éviter les duplications inutiles.
- Limiter les dépendances non nécessaires.
- Traiter les erreurs et les cas limites.
- Respecter les contrats entre applications.
- Maintenir la compatibilité des fonctionnalités existantes.
- Documenter les décisions techniques importantes.

### Formatage du code

Le code doit être organisé de manière verticale, avec des lignes courtes et lisibles.

Les expressions complexes doivent être réparties sur plusieurs lignes lorsque cela améliore leur compréhension.

Les configurations de formatage propres à chaque dépôt doivent être respectées.

### Commentaires

Les commentaires techniques doivent être rédigés en français, dans un langage naturel, clair et professionnel.

Ils doivent expliquer les comportements importants, les responsabilités des composants et les décisions techniques qui nécessitent une clarification.

Les commentaires évidents, les dessins, les emojis et les éléments décoratifs doivent être évités.

### TypeScript

Pour les projets utilisant TypeScript :

- Privilégier le typage strict.
- Éviter les utilisations inutiles de `any`.
- Ne pas utiliser `@ts-ignore` sans justification.
- Définir des types cohérents avec les modèles métier.
- Maintenir des contrats compatibles entre frontend et backend.
- Vérifier les types avant l'intégration des modifications.

### Gestion des dépendances

Chaque projet doit conserver un fichier de verrouillage correspondant à son gestionnaire de packages.

Pour les projets utilisant npm :

```text
package.json
package-lock.json
```

Le fichier `package-lock.json` doit être versionné afin de garantir la reproductibilité des installations.

Lorsque le fichier de verrouillage est disponible, les environnements d'intégration continue doivent privilégier :

```bash
npm ci
```

Le répertoire `node_modules/` ne doit jamais être versionné.

Les nouvelles dépendances doivent être examinées selon leur utilité, leur maintenance, leur sécurité et leur compatibilité juridique.

## Architecture commune

HERITIA adopte une séparation claire entre les interfaces utilisateur, les services métier et la persistance des données.

```mermaid
flowchart TD
    W[HERITIA Web]
    A[HERITIA Admin]
    API[HERITIA API]
    PA[Player Auth]
    AA[Admin Auth]
    S[Services métier]
    DB[(PostgreSQL)]

    W --> API
    A --> API

    API --> PA
    API --> AA
    API --> S

    PA --> DB
    AA --> DB
    S --> DB
```

### Applications frontend

Les applications frontend sont responsables de :

- La présentation des informations.
- La navigation.
- Les interactions utilisateur.
- La validation initiale des formulaires.
- La gestion des états d'interface.
- La communication avec HERITIA API.

Elles ne doivent pas accéder directement à la base de données.

Les contrôles réalisés dans le navigateur ne remplacent jamais les vérifications de sécurité du backend.

### Backend

HERITIA API centralise :

- L'authentification.
- Les autorisations.
- La validation des données.
- La logique métier.
- Les opérations de persistance.
- Les communications avec les services externes.
- Les mécanismes de sécurité.
- Les services de synchronisation.

### Authentification

L'architecture distingue deux domaines d'authentification :

| Domaine | Responsabilité |
| :--- | :--- |
| Player Auth | Utilisateurs et joueurs de HERITIA Web |
| Admin Auth | Administrateurs, institutions et professionnels |

Ces deux domaines doivent rester distincts au niveau des accès et des autorisations.

### Base de données

PostgreSQL constitue la source de vérité des données persistantes.

Les applications ne doivent pas présenter une opération comme réussie tant que le backend n'a pas confirmé son enregistrement.

Les simulations locales restent réservées au développement et ne doivent pas remplacer silencieusement les services de production.

### Communication entre applications

Les échanges entre HERITIA Web, HERITIA Admin et HERITIA API doivent reposer sur des contrats clairement documentés.

Toute modification susceptible d'affecter plusieurs applications doit être coordonnée entre les équipes concernées.

Les changements incompatibles doivent faire l'objet d'une procédure de migration ou de versionnement adaptée.

## Standards de design

Les applications HERITIA partagent une identité visuelle commune tout en répondant à des objectifs différents.

### HERITIA Web

L'expérience publique privilégie :

- L'exploration culturelle.
- La narration.
- L'immersion.
- L'accessibilité.
- L'interactivité.
- La découverte pédagogique.

### HERITIA Admin

L'expérience administrative privilégie :

- La productivité.
- La clarté.
- La gestion.
- La lisibilité des données.
- La cohérence des interfaces.
- L'efficacité des opérations.

### Principes communs

Les interfaces doivent respecter :

- L'identité visuelle officielle.
- La cohérence des couleurs.
- La cohérence typographique.
- Les espacements définis.
- La hiérarchie des informations.
- Les composants partagés.
- L'accessibilité.
- Les adaptations responsive.

Les composants existants doivent être réutilisés lorsqu'ils répondent aux besoins de la fonctionnalité.

### Navigation

Le Menu et le Breadcrumb constituent des composants stratégiques de l'expérience HERITIA.

Ils doivent permettre à l'utilisateur de comprendre sa position dans l'application, les sections auxquelles il peut accéder et le contexte dans lequel il travaille.

Toute nouvelle fonctionnalité doit préserver la cohérence de ces mécanismes de navigation.

### Responsive

Les interfaces doivent être conçues pour les ordinateurs, les tablettes et les appareils mobiles selon les besoins de chaque application.

Une adaptation responsive ne doit pas dégrader inutilement une interface déjà validée sur une autre taille d'écran.

## Organisation Git

HERITIA adopte une convention commune de gestion des branches.

| Branche | Responsabilité |
| :--- | :--- |
| `main` | Version stable et production |
| `develop` | Développement et intégration |
| `feature/*` | Nouvelles fonctionnalités |
| `fix/*` | Corrections des anomalies |
| `hotfix/*` | Corrections urgentes en production |
| `release/*` | Préparation des versions |
| `docs/*` | Modifications documentaires |
| `refactor/*` | Réorganisation du code |

La branche `main` constitue la branche par défaut des dépôts officiels.

La branche `develop` est utilisée pour intégrer et valider les modifications avant leur publication.

Les dépôts exclusivement documentaires peuvent adopter un workflow simplifié lorsque cela est justifié.

### Workflow standard

```mermaid
flowchart LR
    F[Feature ou Fix]
    PR[Pull Request]
    D[Develop]
    T[Tests et validation]
    M[Main]
    R[Release]

    F --> PR
    PR --> D
    D --> T
    T --> M
    M --> R
```

Les modifications importantes doivent être développées dans des branches dédiées.

Les intégrations doivent respecter les procédures de revue et les vérifications applicables au dépôt concerné.

### Convention de nommage des branches

Exemples :

```text
feature/institution-affiliation
feature/admin-messaging
fix/authentication-session
fix/mobile-navigation
hotfix/api-availability
docs/update-readme
release/v1.0.0
refactor/shared-components
```

Les noms doivent rester courts, explicites et cohérents avec l'objectif de la modification.

### Messages de commit

HERITIA adopte une convention permettant d'identifier la nature des modifications.

| Préfixe | Utilisation |
| :--- | :--- |
| `feat` | Nouvelle fonctionnalité |
| `fix` | Correction d'une erreur |
| `docs` | Modification documentaire |
| `style` | Modification de présentation ou de formatage |
| `refactor` | Réorganisation du code |
| `test` | Ajout ou modification des tests |
| `perf` | Amélioration des performances |
| `build` | Modification du processus de compilation |
| `ci` | Modification des workflows CI/CD |
| `chore` | Maintenance générale |
| `security` | Modification liée à la sécurité |
| `revert` | Annulation d'une modification |

Exemples :

```text
feat: add institution affiliation service
fix: correct administrative messaging
docs: update development standards
refactor: improve shared navigation
test: validate institution permissions
ci: improve Docker build workflow
security: strengthen authentication checks
```

Chaque commit doit correspondre à une modification cohérente et identifiable.

## Gestion de projet

Les activités de HERITIA sont organisées autour de tâches, de responsabilités et de critères de validation clairement définis.

### GitHub Issues

Les Issues représentent les unités de travail technique.

Une Issue doit préciser :

- Le contexte.
- L'objectif.
- Le comportement attendu.
- Les dépendances.
- Les critères de validation.
- Les éventuelles contraintes techniques.

Les anomalies doivent également préciser les étapes permettant de reproduire le problème.

### Workflow de suivi

```mermaid
flowchart LR
    B[Backlog]
    R[Ready]
    P[In Progress]
    V[In Review]
    T[Testing]
    D[Done]

    B --> R
    R --> P
    P --> V
    V --> T
    T --> D
    T --> P
```

| État | Signification |
| :--- | :--- |
| Backlog | Travail identifié mais non planifié |
| Ready | Tâche prête à être commencée |
| In Progress | Travail en cours |
| In Review | Modification en cours de revue |
| Testing | Fonctionnalité en cours de validation |
| Done | Travail terminé et validé |
| Blocked | Tâche bloquée par une dépendance ou un problème |

Une tâche ne doit pas être considérée comme terminée uniquement parce que son implémentation est disponible.

Les vérifications correspondant à ses critères de validation doivent également être réalisées.

### Dépendances entre projets

Lorsqu'une fonctionnalité dépend d'un autre dépôt, cette dépendance doit être identifiée.

Exemples de situations :

- Une interface administrative attend une route API.
- Une fonctionnalité publique dépend d'un service d'authentification.
- Une migration de données affecte plusieurs applications.
- Une modification documentaire dépend d'une décision technique.

Les équipes concernées doivent coordonner les changements avant leur intégration.

## Organisation GitHub

GitHub constitue l'environnement principal de gestion du code source, des versions et des activités techniques de HERITIA.

### Visibilité des dépôts

HERITIA adopte un modèle de code source publiquement consultable sous licence propriétaire.

Les dépôts destinés à la consultation publique ne doivent contenir aucune information confidentielle.

La visibilité publique ne signifie pas que les applications sont Open Source.

Les contributions officielles restent réservées aux collaborateurs autorisés.

### GitHub Teams

Les équipes peuvent être organisées selon leurs responsabilités :

- Développement frontend.
- Développement backend.
- Infrastructure et DevOps.
- Design et expérience utilisateur.
- Documentation.
- Sécurité.
- Validation et tests.
- Administration du projet.

Les droits d'accès doivent correspondre aux responsabilités réellement attribuées.

### GitHub Projects

GitHub Projects permet d'organiser les Issues, les Pull Requests, les priorités et les dépendances entre les différents dépôts.

Il constitue un outil de suivi technique complémentaire aux autres outils de collaboration utilisés par les équipes.

### Labels

Les labels communs sont centralisés dans le répertoire :

```text
labels/
```

Ils permettent de classifier les tâches selon leur nature, leur priorité, leur domaine fonctionnel et leur état.

Les catégories peuvent notamment couvrir :

- Fonctionnalités.
- Anomalies.
- Documentation.
- Sécurité.
- Infrastructure.
- Dépendances backend.
- Priorités.
- Tests.
- Maintenance.

Les configurations de labels doivent rester cohérentes entre les dépôts.

Les workflows de synchronisation permettent d'automatiser cette organisation lorsque leur configuration est disponible.

### CODEOWNERS

Le fichier `CODEOWNERS` permet d'identifier les équipes ou personnes responsables de certaines parties d'un dépôt.

Il facilite l'organisation des revues et l'attribution des responsabilités techniques.

Le fichier doit être placé dans un emplacement reconnu par GitHub pour être utilisé dans le dépôt concerné.

### Pull Requests

Une Pull Request doit présenter :

- L'objectif de la modification.
- Les fonctionnalités concernées.
- Les principales modifications.
- Les dépendances éventuelles.
- Les vérifications réalisées.
- Les résultats des tests.
- Les risques de non-régression.

Les informations sensibles ne doivent jamais apparaître dans les descriptions publiques.

### Protection des branches

Les branches principales doivent bénéficier de règles adaptées à leur importance.

Les configurations recommandées comprennent :

- La revue des Pull Requests.
- Les vérifications automatiques applicables.
- La protection contre les suppressions accidentelles.
- La limitation des modifications directes.
- La restriction des force pushes.

Le niveau de protection doit rester adapté aux besoins du dépôt et aux responsabilités des équipes.

## Intégration et déploiement continus

HERITIA utilise GitHub Actions pour automatiser les vérifications et les opérations de déploiement.

Les workflows doivent être adaptés à la nature de chaque dépôt.

### Applications

Pour les applications frontend et backend, les vérifications peuvent comprendre :

1. Récupération du code source.
2. Installation reproductible des dépendances.
3. Vérification des types.
4. Analyse de la qualité du code.
5. Exécution des tests disponibles.
6. Compilation.
7. Analyse des vulnérabilités.
8. Construction des images Docker.
9. Publication des versions validées.
10. Vérification du déploiement.

### Dépôts documentaires

Les dépôts documentaires ne nécessitent pas systématiquement un environnement Node.js ou une compilation applicative.

Les workflows doivent uniquement exécuter les opérations pertinentes, notamment :

- Validation Markdown.
- Vérification des liens.
- Contrôle de la structure documentaire.
- Synchronisation des labels.
- Vérification des modèles GitHub.
- Publication de la documentation.

Un workflow ne doit pas exiger un fichier `package-lock.json` dans un dépôt qui n'utilise pas npm.

### Modifications documentaires

Les modifications concernant uniquement les README, licences et documents ne doivent pas systématiquement déclencher des compilations ou des déploiements applicatifs.

Les filtres GitHub Actions doivent être configurés en tenant compte des vérifications obligatoires afin de ne pas bloquer les Pull Requests.

### Registre des images

HERITIA prévoit l'utilisation de GitHub Container Registry pour centraliser les images Docker des applications.

Convention de référence :

```text
ghcr.io/heritia-rdc/heritia-api:<version>
ghcr.io/heritia-rdc/heritia-admin:<version>
ghcr.io/heritia-rdc/heritia-web:<version>
```

Les images destinées à la production doivent être associées à des versions identifiables.

La visibilité des images doit être définie indépendamment de celle des dépôts de code source.

## Infrastructure et DevOps

La stratégie DevOps de HERITIA vise à garantir une infrastructure maintenable, évolutive et adaptée aux besoins de l'écosystème.

### Infrastructure de référence

| Service | Fournisseur ou technologie |
| :--- | :--- |
| HERITIA Web | Render |
| HERITIA Admin | Render |
| HERITIA API | DigitalOcean |
| Système serveur | Ubuntu LTS |
| Base de données | DigitalOcean Managed PostgreSQL |
| Cache et files d'attente | DigitalOcean Managed Valkey |
| Répartition de charge | DigitalOcean Load Balancer |
| Stockage des fichiers | Cloudflare R2 |
| DNS et CDN | Cloudflare |
| Messagerie professionnelle | Zoho Mail |
| Emails transactionnels | Resend |
| Gestion du code source | GitHub |
| Automatisation | GitHub Actions |
| Registre des images | GitHub Container Registry |
| Conteneurisation | Docker et Docker Compose |

Cette infrastructure constitue la configuration cible de HERITIA.

Les services sont provisionnés progressivement selon les besoins, le budget et les résultats des validations techniques.

### Environnements

| Environnement | Responsabilité |
| :--- | :--- |
| Development | Développement et tests locaux |
| Staging | Intégration et validation |
| Production | Exploitation officielle |

Chaque environnement doit disposer de configurations et de secrets adaptés.

Les données personnelles de production ne doivent pas être directement utilisées dans les environnements de test.

### Configuration des domaines

| Service | Adresse cible |
| :--- | :--- |
| HERITIA Web | `https://heritia.org` |
| HERITIA Admin | `https://admin.heritia.org` |
| HERITIA API | `https://api.heritia.org` |
| HERITIA Docs | `https://docs.heritia.org` |
| Ressources publiques | `https://assets.heritia.org` |

Ces adresses dépendent de l'activation et de la configuration des services associés.

### Sauvegardes

Les services contenant des données persistantes doivent disposer d'une stratégie de sauvegarde adaptée.

Les sauvegardes doivent être :

- Régulières.
- Protégées.
- Documentées.
- Isolées de l'environnement principal lorsque cela est possible.
- Vérifiées par des tests de restauration.

Les procédures de récupération doivent permettre de rétablir les services après un incident.

## Qualité et stratégie de tests

La qualité constitue une responsabilité commune à l'ensemble des équipes HERITIA.

Une fonctionnalité ne peut pas être considérée comme entièrement opérationnelle uniquement parce que son code compile.

### Types de tests

| Type | Objectif |
| :--- | :--- |
| Tests unitaires | Vérifier les comportements isolés |
| Tests d'intégration | Vérifier les interactions entre composants |
| Tests API | Vérifier les routes et contrats HTTP |
| Tests fonctionnels | Vérifier les parcours utilisateurs |
| Tests de sécurité | Vérifier les protections et autorisations |
| Tests responsive | Vérifier les interfaces sur différents écrans |
| Tests de non-régression | Préserver les fonctionnalités existantes |
| Tests de charge | Évaluer les performances |
| Tests de restauration | Vérifier la récupération des données |

### Tests entre applications

Les scénarios impliquant plusieurs applications doivent être validés de bout en bout.

Exemple :

```mermaid
flowchart TD
    W[Inscription sur HERITIA Web]
    API[Traitement par HERITIA API]
    DB[(Persistance PostgreSQL)]
    A[Demande dans HERITIA Admin]
    V[Validation institutionnelle]
    R[Actualisation du compte joueur]

    W --> API
    API --> DB
    DB --> A
    A --> V
    V --> R
```

Les tests doivent vérifier la cohérence des données, des permissions, des notifications et des changements de statut.

### Suivi des résultats

Les résultats doivent distinguer clairement :

- Les fonctionnalités vérifiées.
- Les fonctionnalités partiellement opérationnelles.
- Les anomalies identifiées.
- Les corrections réalisées.
- Les fonctionnalités manquantes.
- Les tests restant à effectuer.

Une fonctionnalité non vérifiée ne doit pas être présentée comme définitivement validée.

## Sécurité

HERITIA applique des principes communs de sécurité à l'ensemble de ses applications et services.

### Principes fondamentaux

- Utiliser HTTPS en production.
- Valider les données côté serveur.
- Séparer l'authentification de l'autorisation.
- Appliquer le principe du moindre privilège.
- Vérifier les permissions sur les ressources.
- Isoler les espaces institutionnels.
- Protéger les sessions.
- Limiter les opérations sensibles.
- Maintenir les dépendances à jour.
- Documenter les incidents de sécurité.

### Gestion des secrets

Les informations suivantes ne doivent jamais être publiées dans les dépôts GitHub :

- Mots de passe.
- Clés privées.
- Secrets JWT.
- Identifiants de bases de données.
- Tokens GitHub.
- Clés Cloudflare R2.
- Identifiants DigitalOcean.
- Clés API Resend.
- Configurations confidentielles.
- Identifiants des comptes administratifs.

Les secrets doivent être conservés dans les mécanismes de configuration appropriés.

Les fichiers `.env.example` doivent contenir uniquement des exemples sans valeurs confidentielles.

Lorsqu'un secret a été exposé dans un dépôt, sa suppression du fichier ne suffit pas. Il doit également être révoqué ou renouvelé, et son exposition dans l'historique Git doit être examinée.

### Sécurité des dépendances

Les dépendances doivent être évaluées selon :

- Leur maintenance.
- Leur provenance.
- Leur sécurité.
- Leur compatibilité.
- Leur licence.
- Leur nécessité technique.

Les mécanismes automatiques de détection des vulnérabilités doivent être utilisés lorsque cela est approprié.

### Signalement des vulnérabilités

Toute vulnérabilité doit être signalée de manière responsable à :

[security@heritia.org](mailto:security@heritia.org)

Les détails sensibles d'une vulnérabilité non corrigée ne doivent pas être publiés dans une Issue publique.

Les procédures complémentaires sont définies dans le fichier `SECURITY.md` lorsqu'il est disponible.

## Protection des données

HERITIA accueille des utilisateurs individuels, des élèves, des étudiants, des institutions et des professionnels.

La collecte et le traitement des données doivent rester proportionnés aux besoins fonctionnels.

### Données publiques

Les informations destinées à la consultation publique doivent être identifiées et publiées selon les autorisations applicables.

### Données confidentielles

Les informations suivantes nécessitent une protection particulière :

- Données personnelles.
- Informations relatives aux mineurs.
- Documents institutionnels.
- Diplômes et certifications.
- Justificatifs administratifs.
- Communications privées.
- Informations financières.
- Données d'authentification.
- Journaux contenant des informations sensibles.
- Documents juridiques signés.

Ces informations ne doivent jamais être intégrées dans les dépôts publics, les exemples de code ou les collections de test publiques.

Les données utilisées pour les tests doivent être fictives ou correctement anonymisées.

## Offline-first et faible connectivité

HERITIA prend en compte les conditions d'accès à Internet en République démocratique du Congo.

Les applications doivent évoluer vers des architectures capables de fonctionner dans des environnements où la connexion est limitée, instable ou coûteuse.

### Principes communs

- Réduire le volume des données transférées.
- Optimiser les ressources multimédias.
- Utiliser des mécanismes de cache adaptés.
- Permettre la conservation locale des contenus autorisés.
- Prévoir la reprise des opérations interrompues.
- Synchroniser les données lorsque la connexion est disponible.
- Prévenir les duplications.
- Gérer les conflits de synchronisation.
- Préserver l'intégrité des données.

Les mécanismes hors connexion doivent respecter les exigences de sécurité et de confidentialité.

Les opérations administratives critiques doivent rester soumises à une validation effective du serveur.

L'approche Offline-first constitue un axe stratégique d'évolution et doit être validée dans des conditions réelles de connectivité.

## Gouvernance

HERITIA repose sur une organisation collaborative dans laquelle les responsabilités sont définies selon les compétences, les besoins du projet et les engagements applicables.

### Principes de gouvernance

- Clarté des responsabilités.
- Respect des engagements.
- Transparence organisationnelle.
- Reconnaissance des contributions.
- Communication professionnelle.
- Documentation des décisions importantes.
- Continuité du projet.
- Respect des droits de propriété intellectuelle.

Les décisions techniques doivent tenir compte de leur impact sur les autres applications.

Les décisions stratégiques doivent être prises conformément aux responsabilités et aux documents de gouvernance applicables.

### Décisions architecturales

Les décisions importantes peuvent être conservées sous forme d'Architecture Decision Records.

Un ADR doit notamment présenter :

- Le contexte.
- Le problème identifié.
- Les solutions étudiées.
- La décision retenue.
- Les raisons du choix.
- Les conséquences techniques.

Cette documentation permet de comprendre l'évolution de l'architecture et d'éviter la répétition de discussions déjà résolues.

### Collaboration entre équipes

Les équipes techniques, scientifiques, créatives et administratives doivent travailler autour d'objectifs communs.

Les désaccords doivent être traités de manière professionnelle, en privilégiant les besoins du projet, la qualité des résultats et le respect des responsabilités.

## Cadre juridique

HERITIA adopte un modèle propriétaire permettant la consultation publique du code source tout en réservant les droits d'exploitation à leurs titulaires légitimes.

Le cadre juridique prévoit plusieurs documents complémentaires.

| Document | Responsabilité |
| :--- | :--- |
| HERITIA Proprietary Software License | Conditions de consultation et d'exploitation du code |
| Accord de confidentialité | Protection des informations non publiques |
| Accord de propriété intellectuelle | Organisation des droits relatifs aux créations |
| Convention de contribution | Conditions de participation des collaborateurs |
| Politique de protection de la marque | Utilisation du nom et de l'identité visuelle |
| Charte de gouvernance | Organisation et responsabilités |

Les documents publics et modèles vierges autorisés ont vocation à être centralisés dans :

```text
legal/
```

Les contrats signés, annexes confidentielles, signatures, informations personnelles et accords financiers doivent être conservés dans un environnement privé.

Les documents juridiques soumis à validation ne doivent pas être présentés comme officiellement approuvés avant l'accomplissement des démarches nécessaires.

### Propriété intellectuelle

La participation à HERITIA doit respecter les droits des auteurs et les accords de propriété intellectuelle applicables.

Les collaborateurs ne doivent pas intégrer de ressources provenant de tiers sans vérifier leurs conditions d'utilisation.

Les licences des dépendances externes demeurent applicables indépendamment de la licence propriétaire HERITIA.

### Protection de la marque

Le nom HERITIA, les logos, les personnages, les illustrations, les modèles 3D et les autres créations originales peuvent faire l'objet de protections distinctes.

La consultation publique d'un dépôt ne constitue pas une autorisation générale d'exploitation de ces éléments.

HERITIA ne revendique aucun monopole sur les connaissances historiques, les cultures, les traditions ou les éléments appartenant au domaine public.

## Intégration des collaborateurs

L'intégration officielle des collaborateurs repose sur une invitation ou une autorisation délivrée par les responsables habilités de HERITIA.

### Processus d'intégration

1. Identification du rôle et des responsabilités.
2. Présentation de l'écosystème HERITIA.
3. Consultation des documents de référence.
4. Lecture des standards techniques.
5. Signature des accords applicables.
6. Attribution des accès nécessaires.
7. Configuration de l'environnement de travail.
8. Présentation des outils de collaboration.
9. Attribution des premières tâches.
10. Accompagnement et validation des contributions initiales.

### Outils de collaboration

| Outil | Responsabilité |
| :--- | :--- |
| GitHub | Gestion du code, des Issues et des Pull Requests |
| GitHub Projects | Suivi des activités techniques |
| Slack | Communication interne |
| Trello | Organisation et planification des tâches |
| Figma | Conception des interfaces et collaboration graphique |
| Docker | Standardisation des environnements |
| Postman | Exploration et validation des services API |

L'utilisation des outils dépend des responsabilités du collaborateur.

Les accès doivent rester proportionnés aux besoins de sa mission.

### Fin de collaboration

Lorsqu'une collaboration prend fin, les accès réservés doivent être réévalués ou révoqués.

Les connaissances et documents nécessaires à la continuité du projet doivent être transmis conformément aux accords applicables.

Les obligations de confidentialité et de propriété intellectuelle demeurent régies par les documents signés.

## Modèles officiels

Le répertoire `templates/` centralise les modèles destinés à maintenir une présentation et une organisation homogènes entre les différents projets.

### Modèles documentaires

| Modèle | Utilisation |
| :--- | :--- |
| `README.md` | Présentation et documentation principale |
| `CONTRIBUTING.md` | Conditions et procédures de contribution |
| `SECURITY.md` | Politique de sécurité |
| `LICENSE.md` | Licence propriétaire HERITIA |
| `CHANGELOG.md` | Historique des versions |
| `THIRD_PARTY_LICENSES.md` | Mentions relatives aux composants tiers |

### Modèles GitHub

Les modèles GitHub comprennent notamment :

- Signalement d'anomalie.
- Proposition de fonctionnalité.
- Demande documentaire.
- Tâche technique.
- Dépendance backend.
- Pull Request.

Les modèles doivent faciliter la compréhension des tâches sans imposer des informations inutiles.

### Modèles de décision et de validation

Le référentiel peut également centraliser :

- Les modèles ADR.
- Les fiches de test.
- Les rapports de non-régression.
- Les notes de publication.
- Les procédures de déploiement.
- Les comptes rendus techniques.
- Les modèles de documentation fonctionnelle.

## Gestion de la documentation

La documentation fait partie intégrante du développement de HERITIA.

Elle doit évoluer avec les fonctionnalités et les décisions techniques.

### Répartition des responsabilités

| Emplacement | Contenu |
| :--- | :--- |
| HERITIA Standards | Règles et conventions communes |
| HERITIA Docs | Documentation transversale de l'écosystème |
| README des applications | Présentation et installation des projets |
| Documentation interne des dépôts | Implémentations et fonctionnalités spécifiques |
| Espaces privés | Informations confidentielles et documents signés |

Les mêmes informations ne doivent pas être dupliquées inutilement dans plusieurs dépôts.

Les documents doivent privilégier les liens vers les références officielles.

### Rédaction

La documentation doit être :

- Naturelle.
- Claire.
- Structurée.
- Professionnelle.
- Accessible aux équipes concernées.
- Cohérente avec les implémentations réelles.

Les documents techniques doivent éviter les formulations promotionnelles, les répétitions et les informations non vérifiées.

Les README doivent privilégier les informations utiles à la compréhension, à l'installation et à la maintenance des projets.

### Mise à jour des standards

Toute modification importante d'un standard doit être documentée.

Elle doit prendre en compte :

- Les projets concernés.
- Les conséquences techniques.
- Les éventuelles incompatibilités.
- Les adaptations nécessaires.
- Les conditions de mise en application.

Les standards doivent évoluer avec les besoins réels de HERITIA.

## Versionnement

HERITIA adopte le versionnement sémantique pour identifier les versions officielles de ses projets.

```text
MAJOR.MINOR.PATCH
```

| Composant | Signification |
| :--- | :--- |
| MAJOR | Modification majeure pouvant introduire une incompatibilité |
| MINOR | Ajout ou évolution compatible |
| PATCH | Correction ou amélioration compatible |

Exemples :

```text
1.0.0
1.1.0
1.1.1
2.0.0
```

Les versions officielles peuvent être identifiées par des tags Git.

```text
v1.0.0
v1.1.0
v1.1.1
```

Les modifications importantes du référentiel doivent être consignées dans le fichier `CHANGELOG.md` lorsqu'il est disponible.

Les applications et le référentiel de standards peuvent évoluer selon des cycles de versionnement indépendants.

## Contributions

HERITIA adopte un modèle de collaboration contrôlée.

Le code source et les documents publics sont accessibles à des fins de consultation, de transparence et de compréhension.

Cette visibilité ne constitue pas une invitation générale à contribuer au développement officiel.

Les contributions sont réservées aux collaborateurs expressément invités ou autorisés par les responsables habilités de HERITIA.

### Procédure de contribution

Avant de proposer une modification :

1. Consulter les standards applicables.
2. Identifier la tâche autorisée.
3. Vérifier les dépendances.
4. Créer une branche appropriée.
5. Réaliser les modifications.
6. Effectuer les vérifications nécessaires.
7. Mettre à jour la documentation concernée.
8. Ouvrir une Pull Request.
9. Demander une revue.
10. Intégrer les modifications après validation.

Les règles complémentaires sont définies dans le fichier `CONTRIBUTING.md`.

### Partenariats

HERITIA reste ouvert aux collaborations scientifiques, académiques, culturelles, institutionnelles et technologiques.

Des autorisations spécifiques peuvent être accordées dans le cadre de conventions particulières.

Les demandes de collaboration peuvent être adressées à :

[contact@heritia.org](mailto:contact@heritia.org)

## Licence

HERITIA Standards est soumis à la **HERITIA Proprietary Software License (HPSL 1.0)** pour les éléments propriétaires relevant de son champ d'application.

HERITIA adopte un modèle propriétaire dont le code source est publiquement consultable.

Les dépôts HERITIA ne constituent pas des projets Open Source.

Toute réutilisation, redistribution ou exploitation des éléments propriétaires en dehors des permissions expressément accordées nécessite une autorisation écrite du titulaire des droits.

Les contributions officielles sont réservées aux collaborateurs invités ou autorisés.

Les permissions accordées par les conditions d'utilisation de GitHub demeurent applicables.

Les ressources et composants provenant de tiers restent soumis à leurs propres licences.

Les documents faisant l'objet de conditions d'utilisation spécifiques restent régis par ces conditions.

Consulter la licence :

[HERITIA Proprietary Software License 1.0](./LICENSE.md)

## Contact

| Information | Coordonnées |
| :--- | :--- |
| Organisation | HERITIA |
| Site officiel | [heritia.org](https://heritia.org) |
| Organisation GitHub | [HERITIA-RDC](https://github.com/HERITIA-RDC) |
| Contact général | [contact@heritia.org](mailto:contact@heritia.org) |
| Assistance | [support@heritia.org](mailto:support@heritia.org) |
| Sécurité | [security@heritia.org](mailto:security@heritia.org) |

## HERITIA

Préserver, transmettre et valoriser le patrimoine congolais à travers la technologie.

HERITIA Standards accompagne cette mission en établissant un environnement de travail cohérent, responsable, maintenable et durable.

**Copyright © 2026 HERITIA. Tous droits réservés.**

HERITIA Proprietary Software License, version 1.0.
