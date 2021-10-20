# Mémo

Cheminement voulu du code pour récupérer une information de `Dolibarr` via `l'API`

Simple fonction de test pour récupérer les informations d’un produit sur `Dolibarr` et l’afficher sur une page du template.

Utilisation de la fonction `ProductById()`

## Informations envoyées :

`id` : identifiant du produit avec `id = 1`

## Informations reçu :

l’ensemble des informations concernant le produit (données, photos, pdf ...)

## Cheminement de l’information :

On demande la page `/test/1` soit une page qui va afficher **le produit identifié sous le n°1** sur `Dolibarr`

```PHP
www/test
/routes/web.php
  route > get > /test/{id} > Contolleur : TestController > show

/app/Http/Controllers/TestController.php
  show (id)
    Modèle : DolibarrRepository > getProductById (id)

/app/Repositories/DolibarrRepository.php
  use DolibarrProducts
  use DolibarrApi

/app/traits/DolibarrProducts.php
  getProductById (id)
    DolibarrApi > collectDolibarr
      DolibarrApi > getDolibarr (requète à demander à Dolibarr)

/app/traits/DolibarrApi.php
  getDolibarr > requestDolibarr > GET > envoi de la requète :
    > On vérifie si Dolibarr est en ligne et répond
    > On initialise la connexion entre le site et Dolibarr
    > On envoi la requète (ici l’information qu’on veut le produit n°1)
    > On récupère les informations sous forme JSON
    > On retourne en amont les données transformées en tableau Array

  collectDolibar :
    > On tri les données du tableau et on supprime les informations vides
    > On fait un parcours récursif du tableau pour trier chaque niveau
    > On retourne les données triées

Retour sur DolibarrProducts.php
  > On récupère les données
  > On traite les erreurs s’il y en a (ex : le produit n’existe pas)
  > On retourne les données vérifiées

Retour sur DolibarrRepository.php puis sur TestController.php
  > On récupère les données dans $data
  > On retourne les données $data pour les afficher sur le navigateur
```