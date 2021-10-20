# Dolibarr 13.0.4

## Installation sur Laragon

Version Max de PHP 7.4.19

## Configuration Dolibarr

Renseigner les informations de l'entreprise
* Configuration > Divers
  * PRODUCT_USE_UNITS = 1

## Modules/Applications
Configuration minimale requise pour la connection avec Laravel :
* Tiers
  * Désactiver le type de tiers "Prospect + Client
  * Ajouter un champ caché "password" en chaine de caractères 255
* Propositions commerciales
* Commandes
  * Ajouter un modèle pour gérer des lignes sécifiques
* Expéditions (pas encore activé)
* Fournisseurs (pas encore activé)
* Factures et avoirs
* Produits
* Stock (pas encore activé)
* Libellés/Catégories
* Éditeur WYSIWYG
* Workflow
  * Tout cocher sauf : "Créer automatiquement une facture client à la cloture d'un commande"
* API/Web services (Serveur REST)
* Paypal (pas encore activé)
* Archives/Logs inaltérables (pas encore activé)