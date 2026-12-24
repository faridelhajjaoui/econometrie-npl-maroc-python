# Impact des Variables Macroéconomiques sur les Créances en Souffrance (NPL) au Maroc 📊🏦

Étude économétrique réalisée sous **Python (`statsmodels`)** visant à mesurer l'impact des principaux indicateurs macroéconomiques (**PIB**, **inflation**, **taux directeur** et **chômage**) sur le **risque de crédit bancaire au Maroc**, mesuré par le taux de créances en souffrance (**NPL**), sur la période **2005–2026** ($N = 22$).

## Objectifs du projet
* Construire et analyser un jeu de données macroéconomiques et bancaires (`npl_maroc_data.csv`).
* Tester la stationnarité des séries temporelles via le test **ADF (Augmented Dickey-Fuller)**.
* Estimer un modèle de **régression linéaire multiple (OLS)**.
* Valider la robustesse statistique via les tests de diagnostic : **VIF** (multicolinéarité), **Breusch-Pagan** (homoscédasticité), **Durbin-Watson** (autocorrélation) et **Jarque-Bera** (normalité des résidus).

## Technologies & Bibliothèques
* **Langage :** Python 3
* **Économétrie & Statistiques :** `statsmodels`, `NumPy`, `Pandas`
* **Visualisation :** `Matplotlib`, `Seaborn`

## Modèle économétrique estimé (OLS)

$$\widehat{\text{NPL}}_t = 3{,}4998 - 0{,}1858\,\text{PIB}_t + 0{,}1014\,\text{INF}_t + 0{,}6736\,\text{TAUX}_t + 0{,}2946\,\text{CHOM}_t$$

| Variable | Coefficient ($\hat{\beta}$) | Écart-type | Statistique $t$ | $p$-value | Significativité |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Constante (`const`)** | 3,4998 | 0,870 | 4,025 | 0,001 | Significatif à 1 % |
| **Croissance (`PIB`)** | **-0,1858** | 0,027 | -6,827 | **0,000** | Significatif à 1 % |
| **Inflation (`INF`)** | **+0,1014** | 0,052 | 1,941 | **0,069** | Significatif à 10 % |
| **Taux directeur (`TAUX`)** | **+0,6736** | 0,162 | 4,169 | **0,001** | Significatif à 1 % |
| **Chômage (`CHOM`)** | **+0,2946** | 0,061 | 4,841 | **0,000** | Significatif à 1 % |

* **Pouvoir explicatif :** $R^2 = 0{,}854$ | $R^2$ ajusté $= 0{,}819$
* **Significativité globale :** $F = 24{,}80$ ($p = 6{,}63 \times 10^{-7}$)

## Tests de diagnostic
* **Stationnarité (ADF) :** `PIB` ($I(0), p=0{,}0000$) et `INF` ($I(0), p=0{,}0426$) stationnaires en niveau ; `NPL` ($p=0{,}1752$), `TAUX` ($p=0{,}4442$) et `CHOM` ($p=0{,}9781$) non stationnaires en niveau. *(Perspective méthodologique : extension vers un modèle ARDL / cointégration).*
* **Multicolinéarité (VIF) :** Tous < 5 (`PIB` : 1,20 | `INF` : 1,40 | `CHOM` : 1,55 | `TAUX` : 1,58).
* **Homoscédasticité (Breusch-Pagan) :** $p = 0{,}7218 > 0{,}05$ (validée).
* **Autocorrélation (Durbin-Watson) :** $2{,}278$ (absence d'autocorrélation).
* **Normalité des résidus (Jarque-Bera) :** $JB = 0{,}598$, $p = 0{,}742 > 0{,}05$ (validée).

## Structure du projet
* `econometrie_npl_maroc.py` : Script Python complet (statistiques descriptives, ADF, OLS, diagnostics et graphiques).
* `npl_maroc_data.csv` : Données macroéconomiques simulées (2005–2026).
* `fig1_evolution_npl.png` : Évolution du taux de créances en souffrance (300 DPI).
* `fig2_matrice_correlation.png` : Matrice de corrélation des variables macroéconomiques (300 DPI).
* `fig3_npl_observes_vs_estimes.png` : Ajustement du modèle (NPL observés vs estimés, 300 DPI).

## Auteur
**EL HAJJAOUI FARID**  
Master d'Excellence : Banque, Finance et Actuariat (BFA) — USMBA Fès, Maroc
