# Projet A/B Testing : nouvelle landing page vs ancienne

## Contexte
Une entreprise e-commerce veut savoir si une **nouvelle page d'atterrissage** (`new_page`) convertit mieux les visiteurs que l'**ancienne** (`old_page`).
Dataset : *AB Testing Dataset* (Kaggle, à télécharger et placer dans `data/ab_data.csv`), 294 478 visites du 2 au 24 janvier 2017.

## Objectifs
- Mettre en place l'analyse d'une expérience contrôlée entre deux groupes (`control` / `treatment`).
- Utiliser les statistiques pour décider quelle version garder.

## Données
| Colonne | Description |
|---|---|
| `user_id` | identifiant du visiteur |
| `timestamp` | date et heure de la visite |
| `group` | `control` ou `treatment` |
| `landing_page` | `old_page` ou `new_page` |
| `converted` | 1 si conversion, 0 sinon |

## Méthode
1. **Nettoyage** (`01_nettoyage`) : suppression de 3 893 lignes où le groupe ne correspond pas à la page vue, puis des `user_id` en doublon. Il reste 290 584 utilisateurs uniques.
2. **Test d'hypothèse** (`02_test_ab`) : z-test sur deux proportions (H0 : p_control = p_treatment, alpha = 5 %), avec intervalle de confiance de la différence.
3. **Analyse complète** (`03_analyse_complete`) : vérification de la répartition 50/50 (SRM), contre-vérification par khi-deux, puissance statistique, graphiques.

## Résultats
| | Control (old_page) | Treatment (new_page) |
|---|---|---|
| Visiteurs | 145 274 | 145 310 |
| Taux de conversion | 12,04 % | 11,88 % |

- Différence : -0,16 point, z = -1,311, **p-value = 0,19**
- IC 95 % de la différence : [-0,39 % ; +0,08 %] (contient 0)
- Effet minimal détectable avec cet échantillon (puissance 80 %) : environ 0,34 point

## Visualisations
![Taux de conversion](images/taux_conversion.png)
![IC de la différence](images/ic_difference.png)
![Conversion quotidienne](images/conversion_quotidienne.png)

Dashboard complet : [dashboard.html](dashboard.html) (à ouvrir dans un navigateur, ou via GitHub Pages).

## Conclusion
La différence n'est pas statistiquement significative : rien ne prouve que la nouvelle page convertisse mieux, et un gain important est très improbable vu la puissance du test. **Recommandation : conserver l'ancienne page** ou tester une nouvelle variante.

## Limites
Test d'environ 3 semaines (effet de nouveauté possible), pas de segmentation des utilisateurs, une seule métrique.

## Structure
```
projet-ab-testing/
├── data/            (ab_data.csv, ab_clean.csv)
├── notebooks/       (01_nettoyage, 02_test_ab, 03_analyse_complete)
├── images/          (graphiques générés)
├── dashboard.html   (tableau de bord)
├── requirements.txt
└── README.md
```

## Lancer le projet
```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```
