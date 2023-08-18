# All-in-one functions to init a project

## Validation

- [ ] Une fonction générique (par exemple `lozen::new_project_all(config = "config.yaml")`) peut prendre un fichier de configuration de type YAML en entrée dans lequel on peut spécifier nos options personnelles. Par défaut, il contient les options pour ThinkR et permet de générer toutes les fonctions de démarrage de projet avec {lozen}.
Ainsi:  
    - [ ] Je peux créer un nouveau projet, synchronisé sur GitLab au format R package (ou golem ou book), avec le CI en place et fonctionnel, le dépôt GitLab (ou GitHub) et la totalité de ses modalités recommandées par ThinkR avec `lozen::new_project_all(config = "config_gitlab_pkg.yaml")`
    - [ ] Je peux modifier le contenu de ce projet avec toutes les autres fonctions de {lozen} en complément, si je le souhaite, après avoir cloné en local manuellement mon projet.
    - [ ] Il existe aussi une version permettant de déployer l'app Shiny du golem sur Connect `lozen::new_project_all(config = "config_gitlab_golem_connect.yaml")`

## Dev

- Le fichier de config pourrait contenir les différents paramètres suivants. Chaque utilisateur peut utiliser son propre fichier de configuration à chaque nouveau projet

```yaml
forge: gitlab # or github
forge_url: https://gitlab.com
gitlab_token: GITLAB_TOKEN
project_type: package # or book, golem
name_licence: Bob
# ... # Everything needed to start
```

## Road map

- [x] Un fichier de config général qui contient tout est dispo dans "inst/"
- [ ] La fonction `new_project_all()` permet de gérer:
    - [x] gitlab + pkg + ci check/pkgdown
    - [x] gitlab + book + ci master/prod html sur pages
    - [x] gitlab + golem + ci check/pkgdown
    - [ ] gitlab + golem + ci check/pkgdown + app sur connect
    - [ ] github + pkg + ci check/pkgdown
    - [ ] github + book + ci master/prod html sur pages
    - [ ] github + golem + ci check/pkgdown
    - [ ] github + golem + ci check/pkgdown + app sur connect
- [ ] Un fichier de config pour les différentes variantes: gitlab/github + pkg/golem/book