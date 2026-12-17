# DevOps — Lab 2 · Workflow Git collaboratif

[Énoncé MLIAEdu](https://mliaedu.toubkalit.com/student/courses/16/labs/420) · [Dépôt public](https://github.com/KOSYSH/mon-projet-collaboratif)

Deux copies locales simulent deux développeurs sur la même application JavaScript. Git gère les branches et leurs fusions. GitHub conserve les pull requests et leurs différences.

## 1 à 4 — Préparer le projet et publier `main`

Créer le dépôt public GitHub avec un README, relier la copie locale à `origin`, puis récupérer `main` avant de publier le premier `app.js`.

![Configuration Git et historique initial dans le terminal intégré de VS Code](captures/01-vscode-initial.png)

VS Code affiche le dépôt distant, le commit du README et celui de l’application. `node app.js` confirme que le programme de départ s’exécute.

![Dépôt public GitHub avant les branches de fonctionnalité](captures/02-github-main-initial.png)

La page GitHub montre la visibilité **Public**, la branche `main` et les deux fichiers de départ.

## 5 à 7 — Créer les branches et simuler deux développeurs

Dév 1 ajoute `saluer(nom)` sur `feature/salutation`. Dév 2 clone le dépôt dans un dossier distinct et ajoute `compterMots(texte)` sur `feature/compteur`.

![Deuxième copie locale et exécution du compteur de mots dans VS Code](captures/03-vscode-dev2.png)

Le terminal du second clone affiche sa branche et confirme que « Bonjour le monde » contient trois mots.

![Branches locales et distantes dans le terminal intégré de VS Code](captures/04-vscode-branches.png)

Après `git fetch origin`, Dév 1 peut voir `origin/feature/compteur`. Le graphe montre que les deux fonctionnalités ont été développées à partir du même commit de `main`.

## 8 — Provoquer et résoudre un conflit de fusion

La [PR du compteur](https://github.com/KOSYSH/mon-projet-collaboratif/pull/1) est fusionnée en premier afin que `main` contienne une modification concurrente. Dév 1 met à jour `main` avec `git pull --ff-only`, revient sur `feature/salutation` et lance `git merge main`.

![Conflit réel dans app.js et statut Git UU affichés dans VS Code](captures/05-vscode-conflit.png)

Les deux branches modifient les mêmes lignes de `app.js`. Le statut `UU` et les marqueurs montrent le conflit. La résolution conserve les deux fonctions et les trois affichages, puis un commit de fusion enregistre la résolution.

## 9 à 11 — Ouvrir, relire et fusionner les pull requests

La [PR de la salutation](https://github.com/KOSYSH/mon-projet-collaboratif/pull/2) cible `main` depuis `feature/salutation`. Les différences sont relues et les sorties sont vérifiées avec Node.js. Les deux clones sont simulés avec un seul compte GitHub. La revue est donc une auto-revue sans approbation indépendante.

![Onglet Files changed de la pull request de salutation dans Chrome](captures/06-github-revue.png)

La différence montre la fonction `saluer` ajoutée et le compteur conservé après la résolution.

![Pull request de salutation fusionnée sur GitHub dans Chrome](captures/07-github-pr-fusionnee.png)

GitHub confirme l’intégration dans `main` par un commit de fusion. L’historique du lab conserve les branches et leurs commits.

## 12 et 13 — Nettoyer et valider le résultat

Après vérification des fusions, supprimer uniquement les branches intégrées et synchroniser les deux copies avec `main`.

![Historique Git final et résultat de node app.js dans VS Code](captures/08-vscode-validation.png)

Le graphe conserve les deux fusions. Le programme affiche les salutations d’Alice et de Bob ainsi que `Nombre de mots : 3`. La vérification finale confirme que les deux fonctionnalités sont présentes sur `main`.
