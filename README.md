# SimsEngine

Des créatures 2D qui apprennent à se déplacer seules : leur corps est simulé avec
[pymunk](https://www.pymunk.org), leur cerveau est un réseau de neurones évolué par **NEAT**,
implémenté de zéro. Projet de TER de Master 1, inspiré des créatures de Karl Sims.

![Évolution en direct dans la démo](rapport/figures/demo_live.png)

- **5 créatures** décrites en YAML : ver, serpent, quadrupède, sauteur, bipède
- **5 scénarios** : marche, nage, nourriture, ballon, fuite devant un rocher
- une **démo interactive** : replay des champions et évolution en direct

Le fonctionnement, les choix de conception et les résultats sont détaillés dans le
[rapport](rapport/rapport.pdf).

## Installation

Python 3.11 ou plus récent.

```bash
git clone https://github.com/tristan24217/simsengine.git
cd simsengine
python3 -m venv .venv && source .venv/bin/activate
make install
```

## Utilisation

```bash
make demo                                                  # la démo
python -m scripts.run_evolution bodies/worm.yaml --scenario swim
python -m scripts.replay results/worm_swim_seed0.json      # revoir le champion
```

`make help` liste les autres commandes : vérifications, expériences et analyse des résultats.

## Ajouter une créature ou un scénario

- **Créature** : un fichier YAML dans `bodies/` (segments, articulations, butées, moteurs).
  Exemples dans ce dossier ; `python -m scripts.show_body bodies/mon_corps.yaml` pour le vérifier.
- **Scénario** : une classe dérivée de `Scenario` dans `src/simsengine/sim/scenarios.py`,
  ajoutée au dictionnaire `SCENARIOS`.

Les deux apparaissent automatiquement dans la démo, les expériences et les tests.
