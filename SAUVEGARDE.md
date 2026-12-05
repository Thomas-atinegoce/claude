# Sauvegarde du projet – Fiches produits ATI Négoce
Dernière mise à jour : 2026-12-05 10:50

## Résumé
Fiches produits en HTML (converties depuis les PDF, originaux intacts), accessibles par QR code, avec recommandations « Vous aimerez aussi » et compteur de visites.

## Adresses
- Site public : https://thomas-atinegoce.github.io/claude/ (une fiche = `#slug`)
- Compteur : web app Google Apps Script (URL dans `index.html`, constante CNT) ; feuille Google « Compteur fiches ATI », onglets Visites (Date, Fiche, Source qr/reco) et Totaux
- Artefact d'administration (QR codes, aperçu, Statistiques) : artefact Claude privé « QR codes fiches »

## Fiches (75 fichiers dans `fiches/`)
- 29 pierres naturelles (ardoises, schiste, grès, granit, pavés, travertin, parements, etc.)
- 27 dalles céramiques (Artwood, Aspen, Davos, Deepstone, Eiche, Elysian, Glocal, Glow, Keystone, Khroma, Landstone, Briccole, Lounge, Lumière, Materia, Nordicwood, Norgestone, Norr, Open, Reconcrete, Regea, Stone box ×4, Thermae…)
- 19 accessoires (basalte, bordure, boule-decoration, brasero, eclairage-exterieur, gabion, gazon, luminaire, pannaux-corten, plot-cerame, plot-pierre-naturelle, pot-corten, poteaux, produit-complementaire, produit-entretien, produit-mise-en-oeuvre, totem-lumineux, traverse-bois, ventouse)
- Recommandations : table RECO dans `index.html` (pierres naturelles uniquement ; pas encore pour les céramiques ni les accessoires)

## Décisions
- Noms affichés des céramiques sans suffixe (pierre/bois/metal/rustique)
- Fiches accessoires gabion et luminaire : contenu actuel = traverse bois / poteaux (PDF d'origine à corriger)
- Noms de QR codes accessoires (PDF) : luminaire = « Poteaux et luminaire corten » ; produit-complementaire = « Nidagravel et géotextile » ; produit-entretien = « Hydro minéral – protection de la pierre » ; produit-mise-en-oeuvre = « Colles – joints – disques » ; traverse-bois = « Traverses – gabions »
- QR codes accessoires retirés du PDF : plot-pierre-naturelle, ventouse, gabion, poteaux
- PDF showroom : une gamme = un QR code répété selon le nombre de références comptées

## Préférences de Thomas
Français, consignes directes, style sobre avec une touche de violet, ne pas prendre d'initiative sans accord.

## Tâches en attente
- Renommer le dépôt en « fiches » (et retirer « thomas » de l'adresse), puis régénérer tous les PDF de QR codes avec la nouvelle adresse
- Ajouter les accessoires à l'artefact et à l'onglet Statistiques (non fait)
- Aligner les noms affichés des accessoires sur le site avec ceux du PDF (à confirmer)
- Corriger les PDF gabion et luminaire
- Optionnel : recommandations pour céramiques et accessoires

## Historique
- 2026-12 : compteur, statistiques, miniatures, affichage mobile ; 27 céramiques ; PDF QR (pierres, sélection, céramiques, showroom 70 codes, accessoires 15 codes) ; 19 accessoires ajoutés au site
