# Standards de développement HERITIA

## Objectif

Ce document définit les règles de développement utilisées dans tous les repositories HERITIA.

Chaque membre de l'équipe est invité à les respecter afin de garantir un code lisible, cohérent et facile à maintenir.

---

# Les 10 règles de HERITIA

## 1. Le code doit être compréhensible

Écrivez du code qu'un autre développeur pourra comprendre rapidement.

Privilégiez la simplicité à la complexité.

---

## 2. Une responsabilité par fichier

Un fichier doit avoir un objectif clair.

Évitez les fichiers qui regroupent plusieurs fonctionnalités sans lien direct.

---

## 3. Des noms explicites

Choisissez des noms qui décrivent clairement leur rôle.

Préférez :

* `UserProfile.tsx`
* `calculateTotal()`

Évitez :

* `test.ts`
* `data.js`
* `temp.ts`

---

## 4. Les commentaires expliquent le "pourquoi"

Le code doit expliquer le "comment".

Les commentaires servent à expliquer les décisions importantes, pas chaque ligne de code.

---

## 5. Respecter la structure du projet

Ajoutez les nouveaux fichiers dans les dossiers appropriés.

Ne créez pas de nouvelles structures sans validation de l'équipe.

---

## 6. Utiliser Git correctement

Chaque fonctionnalité est développée dans une branche dédiée.

Les Pull Requests sont obligatoires avant toute fusion.

---

## 7. Tester avant de livrer

Avant toute Pull Request :

* vérifier que le projet compile ;
* tester la fonctionnalité développée ;
* corriger les erreurs détectées.

---

## 8. Documenter les changements importants

Toute modification importante doit être accompagnée d'une mise à jour de la documentation concernée.

---

## 9. Respecter les standards communs

Les conventions définies dans **heritia-standards** s'appliquent à tous les repositories.

---

## 10. Améliorer sans casser

Lorsque vous améliorez une partie du projet, veillez à ne pas modifier le comportement des fonctionnalités existantes sans justification.

---

# Checklist avant une Pull Request

Avant de demander une revue de code, vérifiez que :

* [ ] le projet compile ;
* [ ] les tests nécessaires ont été réalisés ;
* [ ] le code respecte les conventions du projet ;
* [ ] aucun secret ou mot de passe n'a été ajouté ;
* [ ] la documentation est à jour si nécessaire.

---

# Notre philosophie

Nous privilégions :

* la qualité plutôt que la rapidité ;
* la simplicité plutôt que la complexité ;
* la collaboration plutôt que le travail isolé ;
* la documentation plutôt que les suppositions ;
* la progression continue plutôt que la perfection immédiate.

---

# Conclusion

Les standards de développement ne sont pas des contraintes.

Ils constituent un cadre commun qui permet à toute l'équipe de travailler efficacement, de faciliter les revues de code et d'assurer la pérennité de HERITIA.
