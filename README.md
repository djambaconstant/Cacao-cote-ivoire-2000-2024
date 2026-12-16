# Climat, prix et surfaces : production et exportations de cacao en Côte d'Ivoire (2000-2024)

Analyse exploratoire des facteurs associés à la production, au rendement et aux exportations de fèves de cacao en Côte d'Ivoire sur 25 ans, à partir de données FAOSTAT, de données climatiques satellitaires (NASA POWER) et de l'indice El Niño (NOAA).

**Auteur :** Djamba Constant Foksouna
**Date :** décembre 2026

> Étude exploratoire : 25 observations annuelles. Les résultats indiquent des associations, pas des causes.

## Accès rapide

| | |
|---|---|
| **Tableau de bord interactif (web)** | https://&lt;compte&gt;.github.io/&lt;depot&gt;/ |
| **Rapport complet (PDF)** | [`rapport/`](rapport.docx/) |
| **Tableau de bord Power BI** | [`tableau_de_bord/`](tableau_de_bord.pbit/) |
| **Code de l'analyse** | [`Nettoyage_Donnees.ipynb`](Nettoyage_Donnees.ipynb), [`Analyse_Exploratoire.ipynb`](Analyse_Exploratoire.ipynb) |

## Principaux résultats

| Question | Résultat |
|---|---|
| D'où vient la hausse de la production ? | +35 % entre 2000 et 2024, surtout grâce à l'extension des surfaces ; le rendement apparent baisse (surfaces imputées par la FAO depuis 2010, résultat fragile). |
| Le climat compte-t-il ? | Oui, par effet de seuil : quand la saison sèche (décembre-février) reçoit moins d'environ 75 mm, la production recule de 9 % en moyenne, contre +5,5 % les autres années. Le résultat tient pour des seuils de 70 à 90 mm et sans seuil. |
| La chaleur ou El Niño ? | Pas de lien visible avec les indicateurs annuels utilisés. |
| Valeur des exportations : prix ou volume ? | Le prix : volume exporté quasi stable (−5 %) alors que le prix unitaire à l'export est multiplié par 5. |
| La production réagit-elle au prix ? | Faiblement, avec un an de retard (r = +0,42, p = 0,048), sans confirmation en régression. |
| Rupture vers 2010-2012 ? | Oui pour la production, les exportations et le prix ; la rupture la plus marquée de la production est en 2017. |

## Contenu du dépôt

```
├── index.html                       tableau de bord web (GitHub Pages)
├── Nettoyage_Donnees.ipynb          préparation des données FAOSTAT
├── Analyse_Exploratoire.ipynb       climat, statistiques, tests et figures
├── faostat_cacao_production_CIV.csv données FAOSTAT brutes (production, surface, rendement)
├── faostat_cacao_commerce_CIV.csv   données FAOSTAT brutes (exportations)
├── data_brute/                      données climatiques NASA POWER téléchargées
├── data_propre.csv                  tableau nettoyé (FAOSTAT)
├── data_propre_complet.csv          tableau final : 25 années × 40 variables, avec climat
├── rapport/                         rapport PDF et figures
├── tableau_de_bord/                 tableau de bord Power BI
│   ├── tableau_de_bord_cacao.pbix   rapport Power BI (4 pages)
│   ├── cacao_CIV_powerbi.xlsx       données mises en forme pour Power BI
│   ├── mesures_DAX.txt              mesures DAX du modèle
│   ├── theme_cacao.json             thème de couleurs
│   └── GUIDE_tableau_de_bord.md     guide de construction page par page
├── requirements.txt                 bibliothèques Python nécessaires
├── LICENSE                          licence du code (MIT)
└── .gitignore                       fichiers exclus du dépôt
```

## Tableau de bord

Deux versions, avec les mêmes 4 pages (Vue d'ensemble, Surface et rendement, Climat, Hypothèses) et un filtre par période :

- **Web** (`index.html`) : s'ouvre dans n'importe quel navigateur, sur ordinateur ou téléphone, sans installation. Il est publié avec GitHub Pages à l'adresse indiquée plus haut.
- **Power BI** (`tableau_de_bord/tableau_de_bord_cacao.pbix`) : s'ouvre avec Power BI Desktop (gratuit, Windows).

## Reproduire l'analyse

```bash
git clone https://github.com/<compte>/<depot>.git
cd <depot>
pip install -r requirements.txt
jupyter notebook
```

Exécuter les notebooks dans l'ordre :

1. `Nettoyage_Donnees.ipynb` produit `data_propre.csv` ;
2. `Analyse_Exploratoire.ipynb` télécharge les données climatiques (NASA POWER) et l'indice El Niño (NOAA), produit `data_propre_complet.csv` et les figures dans `rapport/figures/`.

Les téléchargements nécessitent une connexion internet. Les fichiers déjà présents dans `data_brute/` ne sont pas retéléchargés.

## Sources des données

| Source | Contenu | Accès |
|---|---|---|
| [FAOSTAT](https://www.fao.org/faostat/) | Production, surface récoltée, rendement et commerce de fèves de cacao, Côte d'Ivoire, 2000-2024 | décembre 2026 |
| [NASA POWER](https://power.larc.nasa.gov/) | Pluie (PRECTOTCORR) et température à 2 m (T2M), mensuelles, 1990-2024, 5 points : Soubré, Daloa, Gagnoa, Divo, Abengourou | décembre 2026 |
| [NOAA CPC](https://www.cpc.ncep.noaa.gov/data/indices/) | Indice relatif d'El Niño (RONI) | décembre 2026 |

Les données restent soumises aux conditions d'utilisation de leurs producteurs.

## Méthodes

Statistiques descriptives par sous-période, décomposition logarithmique production = surface × rendement, corrélations de Spearman (en niveau, en variation et après retrait de la tendance), tests de Chow et de Mann-Whitney, décomposition de la variance de la valeur exportée, régressions de la croissance de la production avec erreurs robustes (HAC), tests de robustesse (retrait d'années extrêmes, variation du seuil, test de permutation).

## Limites

- Surfaces imputées par la FAO à partir de 2010 : rendement et décomposition surface/rendement fragiles après cette date.
- Petit échantillon (25 années).
- Climat issu d'une réanalyse (NASA POWER), pas de stations météo.
- Année civile utilisée à la place de la campagne cacaoyère (octobre-septembre).
- Données de broyage local, de prix bord champ et de stocks absentes.

## Citer ce travail

> Djamba, C. F. (2026). *Climat, prix et surfaces : ce qui a fait varier la production et les exportations de cacao en Côte d'Ivoire (2000-2024)*. Djamba Group. https://github.com/&lt;compte&gt;/&lt;depot&gt;

## Licence

Code sous licence MIT (voir [`LICENSE`](LICENSE)). Les données appartiennent à leurs producteurs (FAO, NASA, NOAA) et restent soumises à leurs propres conditions.
