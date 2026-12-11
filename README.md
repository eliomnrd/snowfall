# ❄ Snowfall – Portail Web Série TV

Site web statique dédié à la présentation de la série télévisée **Snowfall** (FX, 2017–2023), réalisé dans le cadre de l'évaluation front-end & DevOps en **BTS CIEL**.

## Fonctionnalités

- **Architecture multi-pages** avec en-tête (`<header>`), barre de navigation uniforme et pied de page (`<footer>`) :
  - `index.html` : Page d'accueil avec carrousel Bootstrap, synopsis et fiche technique de la série.
  - `personnages.html` : Présentation des 6 personnages principaux sous forme de cartes Bootstrap (`Card`) en grille responsive avec badges et citations.
  - `saisons.html` : Chiffres clés, chronologie de diffusion et tableau récapitulatif complet des 6 saisons.
- **Mode Sombre / Mode Clair (Dark/Light Mode)** :
  - Bascule via l'attribut `data-theme` sur la balise `<html>` et synchronisation avec Bootstrap (`data-bs-theme`).
  - Variables CSS personnalisées (`--bg-color`, `--text-color`, `--nav-bg`, etc.).
  - Détection automatique de la préférence système (`prefers-color-scheme`) et mémorisation du choix utilisateur via `localStorage`.

## Arborescence du projet

```text
├── index.html
├── personnages.html
├── saisons.html
├── css/
│   ├── dark-mode.css
│   └── style.css
├── js/
│   └── dark-mode.js
├── img/
│   └── ...
└── README.md