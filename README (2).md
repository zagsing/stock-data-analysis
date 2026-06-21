# 📈 Extraction et visualisation de données boursières

Projet final du cours **Python Project for Data Science** (IBM, via Coursera). Il met en situation un analyste de données dans une entreprise d'investissement : extraire des données financières de sources hétérogènes, les nettoyer, puis les restituer dans un tableau de bord interactif pour repérer des tendances entre le cours d'une action et ses revenus.

## 🎯 Objectifs

- Extraire l'historique des cours de bourse via une API financière (`yfinance`).
- Extraire les revenus trimestriels par **web scraping** d'une page HTML (`requests` + `BeautifulSoup`).
- Nettoyer et structurer les données dans des `DataFrame` pandas.
- Construire un tableau de bord interactif (cours + revenus) avec **Plotly**.

## 🏢 Actions analysées

Tesla (`TSLA`) et GameStop (`GME`) — la même démarche est transposable à Amazon (`AMZN`) ou AMD (`AMD`) en changeant le ticker et l'URL source.

## 🛠️ Technologies

| Catégorie | Outils |
|---|---|
| Langage | Python |
| Extraction API | `yfinance` |
| Web scraping | `requests`, `BeautifulSoup` (bs4) |
| Manipulation de données | `pandas` |
| Visualisation | `Plotly` (`graph_objects`, `make_subplots`) |
| Environnement | Jupyter Notebook |

## 📂 Contenu du dépôt

| Fichier | Description |
|---|---|
| `Projet_Boursier_demarche.ipynb` | Notebook complet et commenté — chaque étape explique la démarche avant le code. |

## 🧭 Étapes du projet

1. **Cours Tesla** — extraction via `yfinance`, réinitialisation de l'index.
2. **Revenus Tesla** — web scraping et nettoyage du tableau HTML.
3. **Cours GameStop** — même méthode d'extraction API.
4. **Revenus GameStop** — web scraping et nettoyage.
5. **Tableau de bord Tesla** — superposition cours / revenus.
6. **Tableau de bord GameStop** — idem pour GME.

## ▶️ Exécution

```bash
pip install yfinance bs4 pandas plotly
```

Ouvrir le notebook puis exécuter les cellules dans l'ordre (*Run All*).

## 💡 Compétences mises en pratique

- Extraction de données depuis une API et par web scraping
- Nettoyage et transformation de données (`pandas`)
- Visualisation de séries temporelles financières
- Structuration d'un projet d'analyse reproductible

---

*Projet réalisé dans le cadre de la spécialisation IBM Data Science (Coursera).*
