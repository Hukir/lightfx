# lightfx

Famille d'opérateurs TouchDesigner **LightFX** : effets lumineux sur POP (attribut `Color`), déclenchables, pour installations LED.

## Contenu

- `lightfx.tox` : le composant famille (TDFam v1.0.1). Il lit les opérateurs dans `ops/`.
- `ops/` : un `.tox` par effet.
- `LICENSE-TDFam`, `NOTICE` : licence Apache-2.0 de TDFam, à garder avec le composant.

## Effets

Chaque effet est une section (`in_` → `glsl_wave` → `out_`) qui **ajoute** sa lumière au `Color` entrant : on peut les chaîner et les déclencher en même temps. Page Settings : `Trigger` (pulse), `Duration`, `Intensity`, `Color`, puis les réglages propres à l'effet.

| Effet | Ce qui se passe |
|---|---|
| `wave_sphere` | Front sphérique qui part d'un point, grandit et s'éteint |
| `wave_sweep` | Plan qui balaie l'espace dans une direction, avec traînée |
| `wave_ripple` | Anneaux concentriques amortis |
| `wave_rise` | Lumière qui monte le long des lianes, décalée par liane (`seed_liane`) |
| `wave_noise` | Front irrégulier déformé par du bruit, deux couleurs |
| `onde_champi_fond` / `onde_fond_champi` | Ondes orientées champignon → fond (ou l'inverse, `Reverse`), 5 styles : Comète, Éclair, Pluie, Spirale, Supernova |

Les `onde_*` ont une **deuxième entrée** : un flux qui contient `section`, `section_champi` et `Wavedir` (direction calibrée sur le point champignon), dans le même ordre de points que l'entrée 1. Dans TOV : `config/calibration/out_`.

## Utiliser dans un projet

1. Ajouter ce dépôt (par ex. en sous-module dans `03_COMPONENTS/lightfx`).
2. Créer une Base COMP, mettre `External .tox` sur `lightfx.tox` et activer `Enable External .tox`. Le dossier `ops/` est calculé à partir de ce chemin.
3. Page Family : activer `Install`. La famille LightFX apparaît dans le menu TAB.

Pour mettre à jour : `git pull`, puis Re-Init Network sur le composant.

Built with TDFam, an open-source TouchDesigner operator-family framework created by Lyell Hintz / dotsimulate and Dan Molnar / function.str.
