# Speed Dating Analysis — Bloc 2 (Exploratory Data Analysis)

Projet de certification **Jedha Bootcamp — Bloc 2 : Exploratory Data Analysis**.

## Objectif

Analyser les données d'expériences de **speed dating** pour identifier les facteurs qui influencent l'attraction et les *matchs* entre participants. Le dataset provient d'une étude académique de Columbia University.

## Structure du projet

```
tinder_bloc2/
├── data/
│   └── speed_dating_data.csv       # Dataset principal (Columbia University)
├── documentation/
│   └── Speed Dating Data Key.doc   # Description des variables
├── notebooks/
│   └── tinder_v2.ipynb             # Notebook principal
├── presentation/
│   └── Bloc 2 — Exploratory Data Analysis.pdf
├── requirements.txt
└── README.md
```

## Approche

1. **Chargement & nettoyage** — gestion de l'encodage ISO-8859-1, sélection des variables pertinentes
2. **Feature selection** — réduction à ~28 variables clés (décision, match, genre, âge, attractivité, intelligence, fun, ambition, intérêts communs, etc.)
3. **Analyse exploratoire** :
   - Distribution des matchs selon le genre et l'ethnie
   - Analyse des critères de sélection (attractivité, sincérité, intelligence, fun, ambition)
   - Corrélations entre les critères déclarés et les décisions réelles
   - Comparaison des auto-évaluations vs perceptions des partenaires
4. **Visualisations** — heatmaps, distributions, scatter plots

## Variables analysées

| Variable | Description |
|----------|-------------|
| `decision` / `match` | Décision individuelle et match mutuel |
| `attractivite`, `sincerite`, `intelligence` | Critères d'évaluation du partenaire |
| `self_attractivite`, `self_sincerite`... | Auto-évaluation du participant |
| `imp_attractivite`, `imp_fun`... | Importance accordée à chaque critère |

## Stack technique

| Outil | Usage |
|-------|-------|
| `pandas` / `numpy` | Manipulation des données |
| `matplotlib` / `seaborn` | Visualisation |
| `plotly` | Graphiques interactifs |

## Installation

```bash
pip install -r requirements.txt
```

Puis ouvrir le notebook :

```bash
jupyter notebook notebooks/tinder_v2.ipynb
```

> **Note** : le chemin vers le CSV dans le notebook est en chemin absolu Windows. Pensez à l'adapter à votre environnement.

## Dataset

- **Source** : Columbia Business School — étude académique de speed dating (2002–2004)
- **Taille** : ~8 000 observations, 195 variables originales

---

*Projet réalisé dans le cadre de la certification Exploratory Data Analysis — Jedha Bootcamp*
