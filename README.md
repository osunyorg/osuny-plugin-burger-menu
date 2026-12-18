# Osuny Burger Menu

## Installation

### Ajouter le submodule

```
cd themes
git submodule add git@github.com:osunyorg/osuny-plugin-burger-menu.git
```

### Appeler le plugin

Dans `config/_default/config.yaml` :
```yaml
theme: 
  - osuny
  - osuny-plugin-burger-menu
```

L'ordre compte : le plugin doit être déclaré après `osuny` pour pouvoir surcharger ou compléter le thème.


### Appeler le fichier

Dans `assets/sass/main.sass` : 

```sass
@import "_theme/hugo-osuny"
@import "osuny-plugin-burger-menu"
```

L'import du plugin doit venir après celui du thème.

### Options

```
params:
  osuny-plugin-burger-menu:
    menu:
      id: burger
```

