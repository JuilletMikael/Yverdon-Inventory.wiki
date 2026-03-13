# se placer dans le bon dossier
Ouvrez votre gestionaire de fichier et allez dans le dossier yverdon-inventory. 

Sur windows : 
- faire un click droit -> ouvrir dans le terminal
- Ouvrir WSL 
```shell
wsl
```
Tu est dans wsl pour la majorité des commandes et principalement GIT. 

Si tu doit run docker tu peu faire un exit puis revenir sur wsl.

- Quitter WSL
```shell
exit
```

Sur mac : 
- fait "command" + "option" + "P" avec le clavier 

Tu devrais voir une barre en bas du finder : 
![mac-finder](./images/mac-finder-root.png "mac finder root")

- Fait click droit sur le dernier dossier
- Puis ouvrir dans le terminal

# git
On travail sur la branche develop.
- `main` : code prêt pour la production
- `develop` : branche de développement principale
- `feature/*` : nouvelles fonctionnalités

## Mode Classique 

1. se déplacer sur develop
```shell
git checkout develop
```

2. pull pour être sur que tu as la dernière verssion
```shell
git pull
```

### Créer une branche
Quand tu dois ajouter une fonctionalité.
```shell
git checkout -b feature/nom-de-la-feature
```

Ensuite tu peu modifier le code que tu veux. 

### Ajouter des modifications 

Ajouter un fichier précis
```shell
git add dossier/fichier
```

Ajouter un dossier entier
```shell
git add dossier/
```

Tout ajouter
```shell
git add .
```

Creer un message définisant vos modifications avec un type de modification (voir exemeple).

```shell
git commit -m "type: mon messsage"
```

Exemples : 
```
git commit -m "feat: add login functionality"
```
```
git commit -m "docs: update API documentation"
```
Types :
- `feat` : nouvelle fonctionnalité
- `fix` : correction de bug
- `docs` : modifications de la documentation
- `style` : modifications du style du code (formatage, etc.)
- `refactor` : refactorisation du code
- `test` : ajout ou modification de tests
- `chore` : tâches de maintenance

Une fois tout ajouter, push les ficher. 
```shell
git push
```

Si vous avez un message comme ça : 
```shell
fatal: The current branch feature/doc has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin feature/doc

To have this happen automatically for branches without a tracking
upstream, see 'push.autoSetupRemote' in 'git help config'.
```
C'est normal c'est que la branche n'existe pas à distance, il suffit de faire. 

```shell
git push --set-upstream origin feature/doc
```


# Lancer le projet
Une fois que vous êtes sur la bonne branche vous pouvez démarer le serveur.

## docker
1. Lancer votre application docker desktop.

Lancez le docker : 

```shell
docker compose up -d
```

Eteindre 
```shell
docker compose down
```


Eteindre et SUPPRIMER les fichiers
```shell
docker compose down -v
```

# paramétrer VS-Code

Ajouter la base de donnée comme suer l'image : 
![paramettre image](./images/base-de-donnee-param.png "parametre image")