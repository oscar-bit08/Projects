# 🌷 Jardin de fleurs LEGO 3D

Page web en un seul fichier (Three.js) qui transforme un inventaire de pièces LEGO (JSON) en jardin 3D animé.

## Utilisation

Ouvrir `generateur_fleurs_3d.html` dans un navigateur (connexion internet requise pour charger Three.js depuis un CDN).

## Fonctionnalités

- **Calcul des fleurs constructibles** à partir de l'inventaire : Tulipe, Marguerite, Pâquerette, Rose (pièce limitante, répartition du stock partagé).
- **Jardin 3D** : massifs ronds, enclos, chemin, fontaine centrale, lampadaires, mode nuit.
- **Boutique de fleurs** avec vendeur, tableau des prix et clients qui se promènent, admirent les fleurs et achètent.
- **Mode première personne** : se déplacer, sauter (espace), cueillir et offrir des fleurs aux passants.
- **Fontaine à vœux** : jeter une pièce, 1 chance sur 100 de déclencher un méga jet d'eau.
- **Croissance automatique** des fleurs et jardiniers PNJ qui replantent (limite de 30 fleurs par massif).
- Ajout de stock interactif et débit de clients réglable.

## Technique

HTML / JavaScript, Three.js r128, géométries LEGO générées par code (pétales, tiges, feuilles, tenons).
