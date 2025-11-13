# Architecture et Sources des Données

## Source Principale

L'application fonctionne en interrogeant l'API Open Data V'Lille, maintenue par la Métropole Européenne de Lille (MEL).

* **API :** API V3 - V'Lille
* **Lien :** [Portail Open Data de la MEL](https://data.lillemetropole.fr/accueil/)
* **Format :** Les données sont récupérées au format JSON.

## Composants Techniques

* **Backend & Web App :** [Dash (Plotly)](https://dash.plotly.com/)
* **Manipulation de données :** [Pandas](https://pandas.pydata.org/)
* **Visualisations :** Plotly Express, Dash Core Components.
* **Collecte de données (Scraping) :** Stockage période des données