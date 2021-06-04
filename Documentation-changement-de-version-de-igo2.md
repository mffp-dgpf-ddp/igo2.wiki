# Changement de version de l'assemblage igo2

Étapes à suivre pour faire le changement de version de l'assemblage igo2.


# 1 - Pull request

Pour obtenir les changements les plus récents du dépôt [infra-geo-ouverte/igo2](https://github.com/infra-geo-ouverte/igo2), il faut premièrement créer un pull request de la branche master de ce dépôt vers la branche vers la branche master de [mffp-dgpf-ddp/igo2](https://github.com/mffp-dgpf-ddp/igo2). Pour y arriver, vous n'avez qu'à vous rendre au lien suivant:  https://github.com/mffp-dgpf-ddp/igo2/compare/master...infra-geo-ouverte:master et de créer la pull request.

## 1.1 - Merge conflicts

Si il y a des merge conflits lors du pull request mentionné en ci-haut, vous n'avez qu'à remplacer les fichiers en conflits de la branche master de [mffp-dgpf-ddp/igo2](https://github.com/mffp-dgpf-ddp/igo2) avec ceux de [infra-geo-ouverte/igo2](https://github.com/infra-geo-ouverte/igo2). 

## 1.2 - Ajout de nos changements à la nouvelle version

Premièrement, il faut créer une nouvelle branche dans le dépôt  [mffp-dgpf-ddp/igo2](https://github.com/mffp-dgpf-ddp/igo2)  à partir de la branche la plus à jour (celle avec tout nos changements). Ensuite, à partir de TortoiseGit, faire un pull de la master à partir de cette branche. Si il y a des merge conflicts, voir 1.1.

**Note**: Prenez en note quels étaient les fichiers en conflits et regarder dans la branche la plus à jour si il y avait des commits importants à ajouter dans les fichiers qui ont été remplacés.

**Note**: Seulement les fichiers du répertoire _mffp-dgpf-ddp/igo2/src_ seront comparés entre les deux branches (car la branche master n'a pas de répertoire projects) lors du pull request, c'est pourquoi il est important de toujours garder les fichiers de _mffp-dgpf-ddp/igo2/src_ à jour avec les fichiers de _mffp-dgpf-ddp/igo2/projects/geo/src_ pendant le développement.

### 1.2.1 - Transfert des fichiers mergé du répertoire _mffp-dgpf-ddp/igo2/src_ vers le répertoire _mffp-dgpf-ddp/igo2/projects/geo/src_.

Pour y arriver, vous n'avez qu'à lancer la commande:
	`npm run geo-lib`

Cette commande prends les fichiers du répertoire _mffp-dgpf-ddp/igo2/src_ et les copies vers le répertoire _mffp-dgpf-ddp/igo2/projects/geo/src_.

### 1.2.2 - Vérification des commits
 Pour s'assurer que tout les changements que nous avions précédemment apportés sont encore présent, vérifier que les tout les commits qui ont été fait dans l'ancienne branche la plus à jour de [mffp-dgpf-ddp/igo2](https://github.com/mffp-dgpf-ddp/igo2) sont dans le répertoire _mffp-dgpf-ddp/igo2/projects/geo/src_.

**Note**: La commande `npm run geo-lib` causera assurément des problèmes avec certains fichiers .scss au moment de build l'assemblage. Si vous ne voyez pas comment résoudre les problèmes avec les anciens commits, il s'agit seulement d'ajouter ".scss" à la fin des lignes en erreur.

# 2 - Officialisation de la nouvelle version
Après vérification du bon fonctionnement des changements apportés, vous pouvez aller changer la version officiel de l'assemblage dans _mffp-dgpf-ddp/igo2/projects/geo/package.json_. Le champs "version" doit correspondre à la nouvelle version de [infra-geo-ouverte/igo2](https://github.com/infra-geo-ouverte/igo2).

**Example**: Si la nouvelle version de [infra-geo-ouverte/igo2](https://github.com/infra-geo-ouverte/igo2) est 1.7.3 le champ "version" sera 1.7.300 pour la version initiale de notre librairie.

# 3 - Commit et push des changements
Après vérification du bon fonctionnement des changements apportés, il ne reste plus qu'à commit et push dans la branche **main** du dépôt.

**Note**: Attention de ne pas push dans la branche master. La branche master ne doit jamais être modifier autre à un autre moment que au #1.
