# HR Data Analytics – Tableau Public

## Présentation du projet

Ce projet consiste à concevoir et développer un **tableau de bord interactif de gestion des ressources humaines (HR Analytics)** avec **Tableau Public**, à partir d'un jeu de données RH d'entreprise.

L'objectif est de transformer des données brutes en indicateurs clés de performance (KPI) et en visualisations interactives permettant d'analyser la composition des effectifs, la répartition géographique des employés, les recrutements et la structure démographique de l'entreprise.

## Aperçu du tableau de bord

![HR Analytics Dashboard](screenshots/hr-dashboard.png)

*Interactive HR Analytics Dashboard built with Tableau Public.*

## Publication

Le tableau de bord a été conçu avec **Tableau Public** et peut être publié en ligne afin de partager les résultats et permettre une exploration interactive des données.

[Consulter le tableau de bord interactif sur Tableau Public](https://public.tableau.com/shared/CDZRDCKJD?:display_count=n&:origin=viz_share_link)
## Objectifs du projet

- Analyser l'effectif total et le nombre d'employés actifs.
- Mesurer la répartition des employés par département.
- Visualiser la distribution géographique des effectifs.
- Étudier l'évolution des recrutements dans le temps.
- Analyser la répartition des employés par âge.
- Construire un tableau de bord interactif avec des filtres croisés.

## Technologies et outils

- **Tableau Public** – Création des visualisations et du tableau de bord.
- **Microsoft Excel / CSV** – Source des données.
- **Data Analytics & Visualization** – Analyse et interprétation des données.

## Structure des données

Le jeu de données RH contient les informations suivantes :

| Colonne | Description |
|---|---|
| ID | Identifiant unique de l'employé |
| Name | Nom de l'employé |
| Department | Département de rattachement |
| Employment Status | Statut professionnel (Active / Terminated) |
| State | État de résidence |
| City | Ville de résidence |
| Age | Âge de l'employé |
| Hire Date | Date d'embauche |
| Gender | Genre |

## Réalisations

### 1. Importation et préparation des données

- Importation du fichier Excel ou CSV dans Tableau Public.
- Vérification des types de données.
- Attribution des rôles géographiques aux champs `City` et `State`.
- Identification des dimensions et des mesures.
- Vérification des champs nécessaires aux calculs et visualisations.

### 2. Indicateurs clés de performance (KPIs)

Trois indicateurs principaux ont été créés pour présenter une vue synthétique de la situation RH.

| KPI | Description | Calcul |
|---|---|---|
| Total Employees | Nombre total d'employés | COUNT(ID) |
| Active Employees | Nombre d'employés actifs | COUNT(ID) avec filtre Active |
| Total Departments | Nombre de départements distincts | COUNTD(Department) |

### 3. Visualisations

Les visualisations suivantes ont été développées :

#### Effectif par département – Bar Chart
- Répartition des employés par département.
- Tri décroissant des effectifs.
- Affichage des valeurs sur les barres.

#### Distribution géographique – Map Chart
- Répartition des employés par État.
- Utilisation d'une carte géographique choroplèthe.
- Dégradé de couleurs selon le nombre d'employés.

#### Répartition par ville – Tree Map
- Visualisation des effectifs par ville.
- Taille des rectangles proportionnelle au nombre d'employés.

#### Évolution des recrutements – Line Chart
- Analyse du nombre de recrutements par année.
- Utilisation de la date d'embauche (`Hire Date`).
- Ajout d'une ligne de tendance pour observer l'évolution.

#### Distribution des âges – Histogram
- Analyse de la structure démographique des employés.
- Regroupement des âges en intervalles de 4 ou 10 ans.

### 4. Création du tableau de bord interactif

Les différentes feuilles ont été regroupées dans un dashboard unique.

Principales fonctionnalités :

- Présentation des trois KPI dans la partie supérieure.
- Organisation des graphiques dans une grille cohérente.
- Utilisation d'une taille de dashboard automatique.
- Activation des filtres croisés (*Use as Filter*).
- Mise à jour dynamique des KPI et des graphiques selon les sélections de l'utilisateur.

L'utilisateur peut ainsi sélectionner un département ou un État pour explorer les données correspondantes dans l'ensemble du tableau de bord.

## Compétences développées

Ce projet m'a permis de mettre en pratique les compétences suivantes :

- Data Analysis
- Data Visualization
- Tableau Public
- KPI Design
- Geographic Data Visualization
- Interactive Dashboards
- Data Exploration
- HR Analytics
