# ♻️ Comparateur de Cycle de Vie CO₂ des Sources d'Énergie

> **Projet portfolio — Génie Chimique | Python Data Science**  
> Analyse de Cycle de Vie (ACV) des principales sources d'électricité, basée sur les données du GIEC AR6 (2022).

---

## Présentation du projet

Ce projet implémente un **comparateur d'empreinte carbone sur l'ensemble du cycle de vie** (*Life Cycle Assessment*, LCA) pour 6 sources d'électricité majeures. L'objectif est de dépasser la simple question "quelle énergie émet du CO₂ en fonctionnant ?" pour répondre à la question plus juste : **quelle énergie émet le moins de CO₂ de sa construction à son démantèlement ?**

L'analyse couvre trois phases :
- **Construction** : extraction des matières premières, fabrication des équipements, transport et installation
- **Exploitation** : production d'électricité pendant toute la durée de vie opérationnelle
- **Fin de vie** : démantèlement, gestion des déchets, recyclage ou enfouissement

---

## Sources d'énergie analysées

| Source | Catégorie | Durée de vie | Total (g CO₂eq/kWh) |
|--------|-----------|-------------|---------------------|
| Éolien (onshore) | Renouvelable | 25 ans | ~13 |
| Nucléaire (PWR) | Faible carbone | 60 ans | ~16 |
| Hydraulique | Renouvelable | 80 ans | ~24 |
| Solaire PV | Renouvelable | 30 ans | ~48 |
| Gaz naturel (CCGT) | Fossile | 30 ans | ~466 |
| Charbon | Fossile | 40 ans | ~830 |

---

## Données utilisées

**Source officielle :** GIEC — Groupe d'Experts Intergouvernemental sur l'Évolution du Climat  
**Rapport :** AR6 (Sixth Assessment Report, 2022) — Annexe III, Tableau A.III.2  
**Unité :** grammes de CO₂ équivalent par kilowattheure produit (g CO₂eq/kWh)

Le **CO₂ équivalent (CO₂eq)** est une unité unifiée qui convertit tous les gaz à effet de serre (dioxyde de carbone CO₂, méthane CH₄, protoxyde d'azote N₂O…) en une valeur comparable sur la base de leur potentiel de réchauffement global (PRG) sur 100 ans.

> Les valeurs utilisées sont les **médianes** des estimations disponibles dans la littérature scientifique. Une large variabilité existe selon les pays, les technologies et les conditions locales.

---

## Résultats principaux

### Classement du plus propre au plus polluant (émissions totales)

```
Éolien       ████ 13 g CO₂eq/kWh
Nucléaire    █████ 16 g CO₂eq/kWh
Hydraulique  ████████ 24 g CO₂eq/kWh
Solaire PV   ████████████████ 48 g CO₂eq/kWh
Gaz naturel  ████████████████████████████████████████████████ 466 g CO₂eq/kWh
Charbon      ████████████████████████████████████████████████████████████████████████████████ 830 g CO₂eq/kWh
```

**Le charbon est 64× plus émetteur que l'éolien** sur l'ensemble du cycle de vie.

### Insight par phase

| Source | Phase dominante | Part dans le total |
|--------|----------------|-------------------|
| Charbon | Exploitation | ~99% |
| Gaz naturel | Exploitation | ~99% |
| Solaire PV | Construction | ~73% |
| Éolien | Construction | ~62% |
| Hydraulique | Construction | ~75% |
| Nucléaire | Exploitation + Construction | ~50% / ~50% |

Pour les **fossiles**, l'enjeu est l'arrêt de la combustion.  
Pour les **renouvelables**, le levier est l'optimisation de la chaîne de fabrication des équipements.

---

## Technologies utilisées

| Outil | Rôle |
|-------|------|
| **Python 3.11** | Langage de programmation principal |
| **pandas** | Manipulation et analyse du tableau de données |
| **plotly** | Visualisation interactive (graphiques dynamiques) |
| **Jupyter Notebook** | Environnement de développement interactif |

---

## Structure du projet

```
LCA-Energy-Comparator/
│
├── LCA_Energy_Comparator.ipynb   ← Notebook principal (analyse + graphiques)
├── lca_energy_data.csv           ← Données exportées (généré à l'exécution)
└── README.md                     ← Ce fichier
```

---

## Installation et lancement

### Prérequis

```bash
# Installer les dépendances (depuis un terminal)
pip install pandas plotly jupyter
```

### Lancer le notebook

```bash
# Se placer dans le dossier du projet
cd LCA-Energy-Comparator

# Lancer Jupyter
jupyter notebook LCA_Energy_Comparator.ipynb
```

Puis exécuter les cellules dans l'ordre avec `Shift + Entrée`.

---

## Limites et perspectives

**Limites de l'analyse :**
- Valeurs médianes uniquement — forte variabilité géographique et technologique
- Analyse centrée CO₂eq — ne couvre pas l'eau, la biodiversité, les particules fines
- Méthane des réservoirs tropicaux (hydraulique) potentiellement sous-estimé

**Pour aller plus loin :**
- Intégrer la géothermie, la bioénergie, le marémoteur
- Utiliser la bibliothèque `brightway2` pour une ACV multicritère complète
- Connecter les données ecoinvent ou OpenLCA pour des valeurs plus précises

---

## Auteure

**Lauraine Miema** — Étudiante en Génie Chimique  
*Projet réalisé dans le cadre d'un portfolio data science appliqué à l'environnement.*

---

*Données : GIEC AR6 (2022), Tableau A.III.2 — Life Cycle Assessment of electricity generation options*
