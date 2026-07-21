# Spec — Tableau de suivi de candidatures (Vue 3)

> Mini-projet d'apprentissage, budget 10–15 h. Issu d'une session de cadrage du 20 juillet 2026.
> Voir aussi : `CONTEXT.md` (glossaire), `docs/adr/` (décisions structurantes), `NOTES-REACT-VS-VUE.md` (journal d'apprentissage).

## Problem Statement

Je suis développeuse full-stack React/TypeScript (front) et Node/Express (back). Je vais postuler à une annonce de développeuse **front Vue 3 + Composition API**. Le poste n'est pas acquis : il y aura un entretien technique où un développeur Vue jugera si mon code est du Vue idiomatique ou du React déguisé.

Deux problèmes se cumulent :

1. **Je n'ai rien à montrer en Vue.** Aucun projet, aucun code, aucune preuve que je peux être productive sur cette stack.
2. **Je n'ai pas de modèle mental de Vue.** Je connais React en profondeur, mais je ne sais pas encore où les deux frameworks divergent — donc je ne saurais pas répondre à « venant de React, qu'est-ce qui vous a surpris en Vue ? », qui est la question la plus probable de l'entretien.

Contrainte dure : **10 à 15 heures disponibles** (un week-end). Tout périmètre qui dépasse ce budget produira un projet inachevé, ce qui envoie un plus mauvais signal que pas de projet du tout.

Par ailleurs, je gère actuellement mes candidatures sans outil dédié, ce qui rend difficile de savoir où j'en suis avec chaque entreprise.

## Solution

Un **Tableau** de suivi de candidatures : une application web mono-page qui affiche mes **Candidatures** réparties dans quatre **Colonnes** (Postulé, Entretien, Offre, Refusé), que je peux créer, éditer, supprimer et déplacer d'une colonne à l'autre. Les données persistent localement dans le navigateur — aucun compte, aucun serveur.

Le thème n'est pas décoratif : il a exactement le squelette technique d'un Kanban (listes → items déplaçables → détail éditable), mais il raconte une histoire au recruteur — l'outil a été construit pendant la recherche d'emploi, et il sert réellement.

Le projet a un **second livrable, aussi important que le code** : un document `NOTES-REACT-VS-VUE.md` écrit au fil de la construction, qui recense chaque divergence React/Vue rencontrée. Il transforme le projet de « j'ai suivi un tutoriel » en « j'ai un modèle mental de Vue », et sert de fiche de révision avant l'entretien.

## User Stories

### Consulter le Tableau

1. En tant que chercheuse d'emploi, je veux voir mes Candidatures réparties en quatre Colonnes, afin de saisir d'un coup d'œil où j'en suis dans mon processus.
2. En tant que chercheuse d'emploi, je veux que chaque Colonne affiche son nom, afin de savoir ce que représente chaque étape.
3. En tant que chercheuse d'emploi, je veux voir le nombre de Candidatures par Colonne, afin de mesurer mon volume d'activité sans compter à la main.
4. En tant que chercheuse d'emploi, je veux voir sur chaque carte l'entreprise et le poste, afin d'identifier une Candidature sans avoir à l'ouvrir.
5. En tant que chercheuse d'emploi, je veux voir la date de candidature sur chaque carte, afin de repérer celles qui traînent sans réponse.
6. En tant que chercheuse d'emploi, je veux qu'une Colonne vide affiche un message explicite plutôt qu'un blanc, afin de comprendre que c'est normal et non un bug.
7. En tant que chercheuse d'emploi, je veux que le Tableau soit lisible sur un écran d'ordinateur portable, afin de l'utiliser dans mes conditions réelles.

### Créer une Candidature

8. En tant que chercheuse d'emploi, je veux ajouter une Candidature en saisissant l'entreprise et le poste, afin d'enregistrer une nouvelle démarche.
9. En tant que chercheuse d'emploi, je veux renseigner un lien vers l'annonce, afin de retrouver l'offre d'origine plus tard.
10. En tant que chercheuse d'emploi, je veux renseigner la date de candidature, afin de savoir depuis quand j'attends.
11. En tant que chercheuse d'emploi, je veux que la date du jour soit pré-remplie, afin de ne pas la saisir dans le cas le plus fréquent.
12. En tant que chercheuse d'emploi, je veux ajouter des notes libres, afin de consigner le nom d'un contact ou le retour d'un entretien.
13. En tant que chercheuse d'emploi, je veux qu'une nouvelle Candidature arrive dans la Colonne *Postulé*, afin qu'elle démarre au bon endroit sans que j'aie à le préciser.
14. En tant que chercheuse d'emploi, je veux être empêchée de créer une Candidature sans entreprise ni poste, afin de ne pas polluer le Tableau avec des cartes vides.
15. En tant que chercheuse d'emploi, je veux que le formulaire se vide après validation, afin d'enchaîner plusieurs saisies.
16. En tant que chercheuse d'emploi, je veux pouvoir annuler une saisie en cours, afin de renoncer sans conséquence.

### Modifier et supprimer

17. En tant que chercheuse d'emploi, je veux éditer une Candidature existante, afin de corriger une erreur ou compléter une information.
18. En tant que chercheuse d'emploi, je veux que le formulaire d'édition soit pré-rempli avec les valeurs actuelles, afin de ne modifier que ce qui change.
19. En tant que chercheuse d'emploi, je veux enrichir mes notes après un entretien, afin de garder une trace de ce qui s'est dit.
20. En tant que chercheuse d'emploi, je veux supprimer une Candidature, afin de retirer une démarche abandonnée ou saisie par erreur.
21. En tant que chercheuse d'emploi, je veux confirmer avant une suppression, afin de ne pas perdre des notes d'un clic accidentel.

### Déplacer une Candidature

22. En tant que chercheuse d'emploi, je veux déplacer une Candidature vers une autre Colonne, afin de refléter l'avancement réel du processus.
23. En tant que chercheuse d'emploi, je veux déplacer une carte via des contrôles explicites (boutons ou sélecteur), afin que ça fonctionne même sans glisser-déposer.
24. En tant que chercheuse d'emploi, je veux que le déplacement soit animé, afin de voir où la carte est partie et de ne pas la perdre du regard.
25. En tant que chercheuse d'emploi, je veux ne pas pouvoir déplacer une carte vers la Colonne où elle est déjà, afin d'éviter une action sans effet.
26. En tant que chercheuse d'emploi, je veux pouvoir glisser-déposer une carte d'une Colonne à l'autre, afin d'un geste plus direct. *(optionnel — étape 5, time-boxée)*
27. En tant que chercheuse d'emploi, je veux pouvoir réordonner les cartes à l'intérieur d'une Colonne, afin de mettre en tête les candidatures prioritaires. *(optionnel — vient avec le glisser-déposer)*

### Persistance

28. En tant que chercheuse d'emploi, je veux retrouver mon Tableau intact après avoir rechargé la page, afin de ne pas ressaisir mes données.
29. En tant que chercheuse d'emploi, je veux que chaque modification soit sauvegardée automatiquement, afin de ne jamais avoir à cliquer sur « Enregistrer ».
30. En tant que chercheuse d'emploi, je veux qu'un premier lancement affiche un Tableau vide et fonctionnel, afin de démarrer sans configuration.
31. En tant que chercheuse d'emploi, je veux que des données locales corrompues ou obsolètes ne cassent pas l'application, afin de ne jamais me retrouver devant un écran blanc.

### Rechercher et filtrer *(optionnel — étape 4)*

32. En tant que chercheuse d'emploi, je veux rechercher par nom d'entreprise ou de poste, afin de retrouver une Candidature quand le Tableau devient long.
33. En tant que chercheuse d'emploi, je veux que la recherche s'applique à toutes les Colonnes simultanément, afin de ne pas chercher colonne par colonne.
34. En tant que chercheuse d'emploi, je veux que les cartes non correspondantes soient masquées sans que la structure du Tableau bouge, afin de garder mes repères visuels.
35. En tant que chercheuse d'emploi, je veux effacer ma recherche d'un geste, afin de revenir à la vue complète.

### Objectifs d'apprentissage et de candidature

36. En tant que développeuse venant de React, je veux que chaque notion Vue me soit présentée comme la traduction de son équivalent React, afin de m'appuyer sur ce que je maîtrise déjà.
37. En tant que développeuse venant de React, je veux comprendre pourquoi Vue permet de muter les données là où React l'interdit, afin de ne pas écrire du React déguisé en Vue.
38. En tant que développeuse venant de React, je veux avoir manipulé `ref`, `computed` et `watch`, afin de pouvoir les comparer à `useState`, `useMemo` et `useEffect` en entretien.
39. En tant que développeuse venant de React, je veux avoir écrit un composant qui reçoit des props et émet des événements, afin d'expliquer pourquoi Vue remonte des événements là où React fait descendre des callbacks.
40. En tant que développeuse venant de React, je veux avoir utilisé `v-model` sur un composant que j'ai écrit, afin de maîtriser l'idiome Vue qui n'a aucun équivalent React.
41. En tant que développeuse venant de React, je veux avoir écrit un store Pinia, afin de le comparer à Redux (ni action, ni reducer, ni dispatch, ni immutabilité).
42. En tant que développeuse venant de React, je veux avoir utilisé `<style scoped>`, afin d'expliquer ce que Vue offre nativement là où React exige CSS Modules ou styled-components.
43. En tant que développeuse venant de React, je veux consigner chaque divergence rencontrée dans un document dédié, afin d'avoir une fiche de révision avant l'entretien.
44. En tant que candidate, je veux déployer le projet en statique, afin de mettre un lien cliquable dans ma candidature.
45. En tant que candidate, je veux un README qui explique mes choix et assume ce que je n'ai pas fait, afin de montrer que mes arbitrages sont délibérés et non subis.

## Implementation Decisions

### Stack

- **Vue 3, Composition API, `<script setup>`** — imposé par l'annonce, et c'est la variante dont le mapping mental avec les hooks React est le plus direct.
- **TypeScript** — déjà maîtrisé par la développeuse : c'est un point d'appui pendant l'apprentissage d'un framework inconnu, pas une charge supplémentaire. Fait au passage découvrir `defineProps<T>()` et `defineEmits<T>()`.
- **Vite**, via le scaffolder officiel.
- **Pinia**, syntaxe *setup store* — mapping immédiat depuis Redux, et un setup store *est* un composable, donc les deux notions s'apprennent d'un seul geste.
- **`<style scoped>` natif**, pas de framework CSS ni de bibliothèque de composants — zéro configuration, et c'est une fonctionnalité que React n'a pas nativement.
- **Aucun backend.** Le poste visé est un poste front ; une API Express ne prouverait rien sur Vue et consommerait un tiers du budget.

⚠️ Le scaffolding ne doit pas être lancé directement à la racine : le dépôt contient déjà des répertoires (skills vendorisés, configuration outillage) et le générateur officiel propose d'effacer un dossier non vide. Générer à côté puis recopier.

### Modèle de domaine

Décision structurante, documentée en ADR : **la Colonne possède ses Candidatures** (tableaux imbriqués), plutôt qu'une liste plate de Candidatures portant chacune un champ `statut`.

```ts
type Candidature = {
  id: string
  entreprise: string
  poste: string
  lien?: string
  dateCandidature: string   // ISO
  notes?: string
}

type Colonne = {
  id: 'postule' | 'entretien' | 'offre' | 'refuse'
  nom: string
  candidatures: Candidature[]
}
```

Motif : `vuedraggable` et `<TransitionGroup>` attendent un **tableau réel et mutable** branché en `v-model`. Une liste dérivée par `computed` est en **lecture seule** — la bibliothèque de glisser-déposer ne pourrait pas y écrire. C'est précisément là que le réflexe React induit en erreur : en React, la bibliothèque de DnD passe par un callback `onDragEnd` et ne touche jamais aux données, donc le modèle plat convient parfaitement ; en Vue, la bibliothèque mute le tableau directement.

Conséquences assumées :

- Le **statut est déduit** de la Colonne qui contient la carte — il n'est pas stocké sur la Candidature.
- L'**ordre est l'ordre du tableau** — pas de champ `ordre`.
- **Aucun historique** : une Candidature sortie d'*Entretien* puis remise n'y retrouve pas sa position d'origine. Comportement Trello, délibéré.
- Les quatre Colonnes sont **fixes** : ni création, ni renommage, ni suppression de Colonne.

### Modules

- **Store du Tableau (Pinia)** — détient l'état des Colonnes et expose les opérations métier : ajouter, éditer, supprimer, déplacer une Candidature entre Colonnes. Seule source de vérité. C'est aussi le seam désigné (voir Testing Decisions).
- **Persistance locale** — un `watch` profond sur l'état du store sérialise vers le stockage navigateur à chaque mutation ; lecture et réhydratation à l'initialisation, avec repli sur un Tableau vide si les données stockées sont absentes ou illisibles.
- **Composant Tableau** — dispose les quatre Colonnes.
- **Composant Colonne** — itère sur ses Candidatures, porte l'animation de groupe, expose un slot pour rester générique.
- **Composant Carte** — présentation pure : reçoit une Candidature en prop, émet des événements (éditer, supprimer, déplacer) sans jamais toucher au store directement.
- **Composant Formulaire** — création et édition, piloté par `v-model` / `defineModel`.

### Interactions

- Le déplacement se fait **par contrôles explicites** (boutons ou sélecteur) dans le périmètre de base. Le glisser-déposer est une amélioration progressive, ajoutée seulement s'il reste du budget, et **strictement time-boxée à 2 h** : au-delà, on conserve les contrôles explicites.
- L'animation de repositionnement utilise `<TransitionGroup>` — gratuite en Vue, là où React exigerait Framer Motion. C'est le meilleur rapport impact/temps du projet.
- **Collision anticipée entre recherche et glisser-déposer** : filtrer via une `computed` produirait une liste en lecture seule inutilisable par la bibliothèque de DnD. Décision : **masquer les cartes non correspondantes avec `v-show`** plutôt que filtrer le tableau. Le tableau reste intact et mutable, et l'écart `v-if` / `v-show` est appris au passage.

### Ordre de construction (time-boxé, on coupe par le bas)

| # | Étape | Budget |
|---|---|---|
| 0 | Scaffold + Pinia + modèle + persistance | ~1 h |
| 1 | Noyau : afficher, créer, éditer, supprimer, déplacer par boutons | ~7 h |
| 2 | Animation `<TransitionGroup>` | ~1 h |
| 3 | `NOTES-REACT-VS-VUE.md` | ~1 h |
| 4 | Recherche et filtre | ~2 h |
| 5 | Glisser-déposer | ~2 h **strictes** |
| 6 | Routage et page de détail | ~1 h 30 |

Les étapes **0 à 3 sont non négociables** — elles suffisent à un projet présentable. La ligne de coupe attendue se situe à l'étape 5 ou 6. Le routage est le premier sacrifié : c'est ce qui apporte le moins d'apprentissage, l'API étant très proche de React Router.

### Règle de méthode

Toute explication produite pendant l'implémentation suit trois temps : **équivalent React → traduction Vue → écart irréductible**. La règle vaut aussi pour le debug : quand un comportement Vue surprend, repartir de ce que React aurait fait. Chaque écart identifié alimente directement `NOTES-REACT-VS-VUE.md`.

## Testing Decisions

**Aucun test automatisé ne sera écrit dans ce périmètre.** C'est une décision délibérée, pas un oubli, et elle sera assumée explicitement dans le README. Motif : avec 10 à 15 h et zéro marge, trois tests bâclés envoient un plus mauvais signal à un recruteur qu'une absence de tests explicitement justifiée.

**Seam désigné : le store Pinia du Tableau.** C'est le point d'accroche unique, et il est déjà en place par construction — aucun seam nouveau n'est à créer. Il expose la totalité du comportement métier (ajouter, éditer, supprimer, déplacer, persister) en logique pure, sans DOM ni montage de composant.

Ce qui ferait un bon test à ce seam, si des tests sont ajoutés plus tard :

- Tester le **comportement observable** — « après déplacement, la Candidature est dans la Colonne cible et absente de la Colonne d'origine » — jamais la forme interne de l'état.
- Piloter le store **uniquement par ses opérations publiques**, sans écrire dans l'état à la main.
- Ne pas tester les composants de présentation : ils n'ont pas de logique propre et changeront souvent.

Aucun art antérieur dans ce dépôt : le projet est vierge.

**Vérification effective, manuelle, en navigateur :**

1. L'application démarre et affiche les quatre Colonnes.
2. Créer une Candidature → elle apparaît dans *Postulé*.
3. L'éditer → les modifications sont visibles sur la carte.
4. La déplacer vers *Entretien* → elle change de Colonne et l'animation se déclenche.
5. La supprimer après confirmation → elle disparaît.
6. **Recharger la page → l'état est intact** (preuve que la persistance fonctionne).
7. Vider le stockage local → l'application redémarre sur un Tableau vide sans erreur.
8. Vérification de types sans erreur, et build de production réussi.
9. Déploiement statique → un lien cliquable à joindre à la candidature.

## Out of Scope

- **Tout backend** : pas d'API, pas de base de données, pas de fausse API simulée.
- **Authentification et multi-utilisateur** : les données vivent dans un seul navigateur.
- **Synchronisation entre appareils**, export, import, sauvegarde.
- **Colonnes personnalisables** : les quatre Colonnes sont figées.
- **Historique et audit** : aucune trace des déplacements passés, aucun « annuler ».
- **Pièces jointes** (CV, lettres), rappels, notifications, échéances.
- **Statistiques et graphiques** (taux de réponse, entonnoir de conversion).
- **Internationalisation** : interface en français uniquement.
- **Optimisation mobile** : cible = écran d'ordinateur portable.
- **Accessibilité approfondie** : on garde du HTML sémantique correct, sans audit complet.
- **Tests automatisés** (voir Testing Decisions).
- **Étapes 5 et 6** (glisser-déposer, routage) : livrées seulement s'il reste du budget, jamais au détriment des étapes 0 à 3.

## Further Notes

**Le vrai critère de réussite n'est pas la complétude fonctionnelle.** C'est qu'un développeur Vue lisant ce code ne puisse pas dire « c'est du React déguisé ». Une application volontairement réduite mais idiomatique bat une application riche écrite avec des réflexes React.

**`NOTES-REACT-VS-VUE.md` est un livrable de premier rang**, prioritaire sur la recherche, le glisser-déposer et le routage. Il doit être écrit **au fil de l'eau** — trois lignes à chaque blocage — et non reconstitué à la fin, moment où les surprises auront été oubliées. Axes déjà identifiés :

- Réactivité par Proxy et mutation, contre immutabilité et `setState` — et pourquoi cela change la façon de structurer les données
- `ref`, `.value`, `reactive`, et la perte de réactivité au déstructurage (`toRefs`)
- `computed` ≈ `useMemo`, mais en lecture seule et bien plus central en Vue
- `watch` / `watchEffect` ≈ `useEffect`, et l'option `deep` qui n'a pas d'équivalent React
- Props descendantes et **événements remontants** (`emit`), contre callbacks passés en props
- `v-model` — l'idiome sans équivalent React (`value` + `onChange`)
- Slots contre `children` et render props
- `<style scoped>` natif contre CSS Modules et styled-components
- Pinia contre Redux : ni action, ni reducer, ni dispatch, ni immutabilité
- Cache serveur : hors du périmètre de Pinia → TanStack Query ou Pinia Colada. Question probable en entretien, même si le projet n'a pas de backend.

**Documents complémentaires à produire** : un `CONTEXT.md` à la racine (glossaire : Tableau, Colonne, Candidature — sans détail d'implémentation) et un ADR consignant la décision « la Colonne possède ses Candidatures », qui est structurante, coûteuse à inverser, et contre-intuitive pour quiconque a un réflexe de modélisation en base de données.
