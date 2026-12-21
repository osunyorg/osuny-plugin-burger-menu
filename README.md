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
  - osuny-plugin-burger-menu
  - osuny
```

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

