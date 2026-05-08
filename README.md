
# ☕ Coffee Shop Sales Analysis - Excel Dashboard

## Présentation du Projet
Ce projet consiste en une analyse de données complète (End-to-End) réalisée sur Excel. L'objectif est de transformer des données de ventes brutes d'une enseigne de café en un outil de pilotage stratégique (Dashboard) permettant d'analyser la performance commerciale sur la période 2019-2022.

L'analyse couvre les dimensions clés du business : **la rentabilité, la segmentation client (fidélité) et la performance géographique.**

## Méthodologie

### 1. Préparation et Nettoyage des Données (ETL)
* **Modélisation Relationnelle :** Consolidation de 3 tables sources (`Orders`, `Customers`, `Products`) pour créer une table de faits unique.
* **Fonctions Avancées :** Utilisation de **`RECHERCHEX` (XLOOKUP)** pour automatiser la récupération des informations clients et des prix unitaires.
* **Calculs de Mesures :** Création de colonnes calculées pour le Chiffre d'Affaires (`Sales`) et gestion des formats de produits (0.2kg à 2.5kg).

### 2. Analyse de la Rentabilité et KPIs
* **Analyse du Profit :** Utilisation de la colonne Profit pour identifier les produits générant la meilleure marge.
* **Tableaux Croisés Dynamiques (TCD) :** Agrégation des données pour calculer l'évolution mensuelle des revenus par type de café.

### 3. Data Visualization & Interactivité
* **Dashboard Interactif :** Création d'un centre de commande visuel avec graphiques dynamiques.
* **Segments (Slicers) :** Mise en place de filtres interactifs par Date, Type de Café et surtout par **`Loyalty Card`** pour comparer le comportement des clients membres du programme de fidélité.

## Insights Business (Analyses extraites)

* **Performance Globale :** Le chiffre d'affaires total sur la période s'élève à **45 134,25 $**.
* **Leader du Marché :** Les **États-Unis** dominent largement les ventes avec **35 638,88 $** (environ 79% du CA total).
* **Mix Produit :** Le café de type **Arabica** est le best-seller constant sur les 4 années.
* **Fidélisation :** L'analyse via le segment "Loyalty Card" confirme que les membres du programme de fidélité présentent une meilleure récurrence d'achat.
* **Top Client :** Identification de **Allis Wilmore** comme le client le plus important (317,07 $ de CA).

## Aperçu du Dashboard
*(Ajoutez une capture d'écran de votre dashboard ici)*
![Capture d'écran du Dashboard](dashboard_main.png)

## 📂 Structure des fichiers
* `MadaniCHAIB_CoffeeShop_Project.xlsx` : Fichier principal (Données + TCD + Dashboard).
* `orders.csv` : Historique des transactions (Table de faits).
* `products.csv` : Référentiel produits et prix.
* `customers.csv` : Base de données clients et fidélité.

## ℹ️ Source des données
Le jeu de données utilisé pour ce projet est **fictif**. Il a été conçu pour simuler un environnement business réel. Pour cela, je me suis aidé de la plateforme**[Kaggle](https://www.kaggle.com/)**.
