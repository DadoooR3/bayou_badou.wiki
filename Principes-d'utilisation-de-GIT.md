# Règles de documentation des développements en s'appuyant sur GIT

source: [https://nvie.com/posts/a-successful-git-branching-model/](https://nvie.com/posts/a-successful-git-branching-model/)

Auteur:  Vincent Driessen, publié le 05 janvier 2010 

Je trouve la manière de faire expliquée par Vincent Driessen très intéressante. La documentation complète du code est ainsi assurée. 

Github propose des automatismes de versionnement transparents que je n'ai pas encore totalement compris.
Ce que j'apprécie dans GITHUB c'est la possibilité de PROPOSER et de DISCUTER des changements dans les "pull requests

J'aimerais bien comprendre github de manière à comprendre si la politique de Vincent Driessen est proprement applicable dans github.

## Structuration des branches

- branches principales (branches existant de base):
  - [ ] une branche "master" (existante)
  - [ ] une branche "develop" = branche de support (pour les développements successifs du programme).
    - Contenu des branches de support:
      - [ ] branches "feature"
        - elle est créée au besoin depuis la branche "develop"
        - elle doit être fusionnée dans "develop"
        - Convention de dénomination des branches "feature": tout sauf: "master", "develop", "release-*", "hotfix-*"
      - [ ] branches "release"
        - elle est créée au besoin depuis la branche "develop"
        - elle doit être fusionnée dans "develop" ou "master"
        - Convention de dénomination des branches "feature": seulement "release-*"
      - [ ] branche "hotfixes"
        - elle est créée au besoin depuis la branche "master"
        - elle peut être fusionnée dans la branche "master" ou "develop"
        - Convention de dénomination des branches "hotfixes": seulement "hotfix-*"

## Dans la branche "origin/master":
- Branche principale où le code source de HEAD reflète toujours un état prêt à la production.

## Dans la branche "orgin/develop"
- Branche principale où le code source de HEAD reflète toujours un état avec les dernières modifications de développement livrées pour la prochaine version.
- C'est à partir de cette branche que sont construites toutes les compilations automatiques journalières.

## Crééer une branche "feature" dans la branche "develop":

`$ git checkout -b myfeature develop`

    Switched to a new branch "myfeature"

### Incorporer la branche feature à la branche "develop" (développement terminé)

`$ git checkout develop`

    Switched to branch 'develop'

`$ git merge --no-ff myfeature`

    Updating ea1b82a..05e9557

    (Summary of changes)

`$ git branch -d myfeature`

    Deleted branch myfeature (was 05e9557).

`$ git push origin develop`

# Travailler sur une branche "release"

## Créer une branche "release"

`$ git checkout -b release-1.2 develop`

    Switched to a new branch "release-1.2"

`$ ./bump-version.sh 1.2`

    Files modified successfully, version bumped to 1.2.

`$ git commit -a -m "Bumped version number to 1.2"`

    [release-1.2 74d9424] Bumped version number to 1.2

    1 files changed, 1 insertions(+), 1 deletions(-)

## Terminer la branche "release"

### Merge dans la branche "master"

`$ git checkout master`

    switched to branch 'master'

`$ git merge --no-ff release-1.2`

    Merge made by recursive.

    (Summary of changes)

`$ git tag -s -a 1.2`

_**-s pour signer numériquement le tag (optionnel)**_

### Merge dans la branche "develop", pour garder une trace dans git
`$ git checkout develop`

    Switched to branch 'develop'

`$ git merge --no-ff release-1.2`

    Merge made by recursive.

    (Summary of changes)

### Supprimer la branche

`$ git branch -d release-1.2`

    Deleted branch release-1.2 (was ff452fe).

# Travailler sur les "hotfix"

## Créer une branche "hotfix"

`$ git checkout -b hotfix-1.2.1 master`

    Switched to a new branch "hotfix-1.2.1"

`$ ./bump-version.sh 1.2.1`

    Files modified successfully, version bumped to 1.2.1.

`$ git commit -a -m "Bumped version number to 1.2.1"`

    [hotfix-1.2.1 41e61bb] Bumped version number to 1.2.1

    1 files changed, 1 insertions(+), 1 deletions(-)

_**Ne pas oublier d'ajouter le numéro de version après avoir créé la branche!**_

### Corriger le bogue (en plusieurs phases si nécessaire

`$ git commit -m "Fixed severe production problem"`

    [hotfix-1.2.1 abbe5d6] Fixed severe production problem
    5 files changed, 32 insertions(+), 17 deletions(-)

## Terminer la branche "hotfix"

### Merge dans la branche "master" et marquer la version

`$ git checkout master`

    Switched to branch 'master'

`$ git merge --no-ff hotfix-1.2.1`

    Merge made by recursive.
    (Summary of changes)

`$ git tag -s -a 1.2.1`

_**-s pour signer numériquement le tag (optionnel)**_

### Merge dans la branche "develop", pour garder une trace de la correction.

`$ git checkout develop`

    Switched to branch 'develop'

`$ git merge --no-ff hotfix-1.2.1`

    Merge made by recursive.
    (Summary of changes)

### Supprimer la branche.

`$ git branch -d hotfix-1.2.1`

    Deleted branch hotfix-1.2.1 (was abbe5d6).