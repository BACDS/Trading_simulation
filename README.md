# Simulation de Trading & Optimisation de Portefeuille (Multi-Actifs)

Ce projet explore la gestion quantitative de portefeuille et le backtesting de stratégies de trading algorithmique. Il se divise en deux parties principales : l'optimisation de l'allocation d'actifs selon la théorie moderne du portefeuille de Markowitz, et l'évaluation d'une stratégie de *Trend Following* (suivi de tendance).

## Fonctionnalités principales

1. **Ingestion de données financières multi-sources**
   - Extraction automatisée de séries temporelles historiques via l'API `yfinance`.
   - Couverture multi-actifs : Actions (ex: AAPL, MSFT), Forex (ex: EUR/USD), et Matières premières (ex: Or).
   - Nettoyage et structuration des données avec `pandas`.

2. **Optimisation de Portefeuille (Modèle de Markowitz)**
   - Calcul des rendements quotidiens, de la volatilité et de la matrice de covariance.
   - Utilisation de `scipy.optimize` pour déterminer l'allocation d'actifs optimale (maximisation du Ratio de Sharpe).
   - Visualisation de la frontière efficiente.

3. **Backtesting Algorithmique**
   - Implémentation d'une stratégie de croisement de moyennes mobiles (Golden Cross / Death Cross : SMA 50 vs SMA 200).
   - Génération des signaux d'achat/vente.
   - Calcul et suivi de l'équité du portefeuille (Portfolio Equity) au fil du temps.

4. **Analyse des Performances (Métriques clés)**
   - Rendement cumulé (Cumulative Return).
   - Volatilité annualisée.
   - Max Drawdown (Perte maximale historique).

## 🛠️ Stack Technique

- **Langage :** Python 3
- **Manipulation de données :** `pandas`, `numpy`
- **Finance & Data :** `yfinance`
- **Mathématiques & Optimisation :** `scipy`
- **Visualisation :** `matplotlib`, `seaborn`

## 🚀 Comment utiliser ce projet

1. Clonez ce dépôt sur votre machine locale :
   ```bash
   git clone [https://github.com/BACDS/Trading_simulation.git](https://github.com/BACDS/Trading_simulation.git)
```
2. Installez les dépendances requises :
  ```bash
  pip install pandas numpy scipy yfinance matplotlib seaborn jupyter
```
3. Lancez Jupyter Notebook et ouvrez le fichier broker_multi_actifs.ipynb
  ```bash
  jupyter notebook
```
**Projet réalisé dans le cadre de ma formation en Ingénierie Informatique (Majeure IA / Data Science) à l'ESIEA.**
