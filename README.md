# Maison Bois & Co : guide de configuration

## Contenu de l'archive
- public/ : le site (index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png)
- firestore.rules : les règles de sécurité de la base de données
- firebase.json, .firebaserc : utiles seulement pour héberger sur Firebase (facultatif)

## 1. Mettre le site en ligne (GitHub Pages)
1. Décompressez l'archive.
2. Dans votre dépôt GitHub : Add file > Upload files.
3. Envoyez les 5 fichiers **contenus dans public/** (pas le dossier lui-même), à l'endroit de l'index.html actuel.
4. Cliquez sur Commit changes, patientez quelques minutes puis rechargez le site.

## 2. Créer le projet Firebase (offre gratuite Spark)
1. Ouvrez https://console.firebase.google.com et créez un projet.
2. Ajoutez une application Web (icône </>). Copiez les valeurs apiKey, authDomain, projectId et appId.

## 3. Connecter le site
Dans index.html, cherchez « À MODIFIER » et remplacez les valeurs de la ligne const FB :

    const FB={apiKey:"...",authDomain:"...",projectId:"...",appId:"..."};

Enregistrez puis renvoyez index.html sur GitHub.

## 4. Activer la connexion
1. Authentication > Commencer > Méthode de connexion : activez E-mail / Mot de passe.
2. Authentication > Utilisateurs > Ajouter un utilisateur : créez le compte administrateur.
3. Authentication > Paramètres > Domaines autorisés : ajoutez issouf-sangare-cloud.github.io

## 5. Activer la base de données
1. Firestore Database > Créer une base de données (mode production).
2. Onglet Règles : remplacez tout par le contenu de firestore.rules.
3. Remplacez admin@votre-domaine.com par l'e-mail exact du compte administrateur.
4. Cliquez sur Publier.

## 6. Première connexion
1. Sur le site, touchez Connexion et entrez l'e-mail et le mot de passe administrateur. Le profil administrateur se crée automatiquement.
2. Onglet Réglages : nom de la boutique, numéro WhatsApp, ville, paiement et frais de livraison (une ligne par quartier, ex. : Sarfalao = 2000).

## 7. Créer les gérants
Onglet Équipe > Ajouter un membre : nom, e-mail, téléphone et droits. Envoyez-lui son mot de passe provisoire par WhatsApp. Il le change dans Mon compte.

## 8. Ajouter des meubles
Onglet Produits > Ajouter un meuble : nom, catégorie, prix, stock, dimensions, description et jusqu'à 4 photos.

## Vérifications
- Un meuble ajouté par un gérant apparaît sur un autre téléphone.
- Une commande test apparaît dans l'onglet Commandes et arrive sur le bon numéro WhatsApp.

## En cas de problème
- « La connexion sécurisée n'est pas encore activée » : la ligne const FB n'est pas remplie, ou l'ancien index.html est encore en ligne.
- « Accès non autorisé » ou « Enregistrement refusé » : vérifiez les règles publiées et l'e-mail administrateur.
- Ne partagez jamais vos mots de passe.
