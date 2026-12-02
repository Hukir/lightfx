# lightfx

Famille d'opérateurs TouchDesigner **LightFX** : effets lumineux sur POP (attribut `Color`), déclenchables, pour installations LED.

## Contenu

- `lightfx.tox` : le composant famille (TDFam v1.0.1). Il lit les opérateurs dans `ops/`.
- `ops/<groupe>/` : un `.tox` par effet, un sous-dossier par groupe. Le sous-dossier devient le groupe dans le menu TAB.
- `LICENSE-TDFam`, `NOTICE` : licence Apache-2.0 de TDFam, à garder avec le composant.

## Effets

Chaque effet est une section (`in_` → GLSL POP → `out_`) avec un bouton `Trigger` (pulse) et `Duration`, `Intensity`, `Color`, `Color 2` sur sa page Settings, puis seulement les réglages qu'il utilise. Un effet = un opérateur : pas de menu de styles.

- **S'ajoutent** au `Color` entrant (on peut les chaîner et les déclencher en même temps) : `wave`, `onde_user`, `onde_foret`, `magic`.
- **Remplacent** la couleur de toute l'installation, avec fondu d'entrée/sortie (`Fade`) : `takeover`.

### `wave`

| Effet | Ce qui se passe |
|---|---|
| `wave_sphere` | Front sphérique qui part d'un point, grandit et s'éteint |
| `wave_sweep` | Plan qui balaie l'espace dans une direction, avec traînée |
| `wave_ripple` | Anneaux concentriques amortis |
| `wave_rise` | Lumière qui monte le long des lianes, décalée par liane (`seed_liane`) |
| `wave_noise` | Front irrégulier déformé par du bruit, deux couleurs |

### `onde_user` / `onde_foret`

Ondes orientées par section. `onde_user_*` : du champignon (la personne qui parle) dans le sens de la flèche calibrée. `onde_foret_*` : du fond de la section vers le champignon.

| Effet | Ce qui se passe |
|---|---|
| `*_comete` | Tête blanche et longue traînée qui scintille et change de couleur |
| `*_eclair` | Traceur irrégulier liane par liane, flash stroboscopique puis rémanence |
| `*_pluie` | Au passage du front, des gouttes tombent le long des lianes |
| `*_spirale` | Vortex de bandes colorées autour de l'axe de propagation |
| `*_supernova` | Implosion vers l'origine, flash, explosion avec débris |

Les ondes ont un paramètre **Calibration** (POP, page Settings) : un flux qui contient `section`, `section_champi` et `Wavedir` (direction calibrée sur le point champignon), dans le même ordre de points que l'entrée. Dans TOV : `config/calibration/out_`. Un `select_calibration` interne le lit, donc pas de fil à tirer. `Section` choisit la section, `Aim From Section` recalcule Origin, Direction et Reach.

### `takeover`

| Effet | Ce qui se passe |
|---|---|
| `takeover_battement` | Double battement de cœur qui part du centre et se propage |
| `takeover_aurore` | Voiles d'aurore boréale qui ondulent sur toutes les lianes |
| `takeover_lucioles` | Nuit bleue, des points isolés s'allument et s'éteignent |
| `takeover_radar` | Faisceau qui tourne autour du centre, avec traîne |
| `takeover_maree` | Dégradé de deux couleurs qui coule du haut vers le bas en tournant |

### `magic`

| Effet | Ce qui se passe |
|---|---|
| `magic_eclosion` | Une pousse lumineuse monte dans chaque liane depuis le centre, puis fleurit au sommet |
| `magic_etoiles` | Des points s'allument un à un et scintillent comme un ciel étoilé |
| `magic_poussiere` | Des grains d'or scintillants tombent le long des lianes |
| `magic_convergence` | La lumière converge vers le centre, flash, puis explose vers l'extérieur |
| `magic_respiration` | La lumière monte et redescend au rythme d'un souffle lent |

`Center` (takeover et magic) : le point d'où partent les effets radiaux.

## Utiliser dans un projet

1. Ajouter ce dépôt (par ex. en sous-module dans `03_COMPONENTS/lightfx`).
2. Créer une Base COMP, mettre `External .tox` sur `lightfx.tox` et activer `Enable External .tox`. Le dossier `ops/` est calculé à partir de ce chemin.
3. Page Family : activer `Install`. La famille LightFX apparaît dans le menu TAB.

Pour mettre à jour : `git pull`, puis Re-Init Network sur le composant.

Built with TDFam, an open-source TouchDesigner operator-family framework created by Lyell Hintz / dotsimulate and Dan Molnar / function.str.
