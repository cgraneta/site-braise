# BRAISE — site vitrine

Site public : https://atelier-braise.fr/

## Architecture
- `index.html` : page principale, métadonnées SEO et contenu.
- `assets/css/braise.css` : styles et responsive.
- `assets/js/braise.js` : interactions, galerie, simulateur et formulaire.
- Cloudflare : hébergement et services serveur ; configuration effective à vérifier dans le tableau de bord.
- Live Studio : périmètre distinct, ne pas supposer que son code est dans ce dépôt.

## Cycle de livraison
1. Créer une branche depuis `main`.
2. Effectuer des commits cohérents et ouvrir une pull request.
3. Vérifier les changements et les tests ; déployer en recette via la configuration Cloudflare vérifiée.
4. Tester sur mobile et ordinateur : navigation, galerie, gravure, formulaire, accessibilité et SEO.
5. Obtenir la validation avant fusion et mise en production.
6. Vérifier le site public après déploiement.

## Retour arrière
Avant publication, relever le SHA Git et l'identifiant du déploiement Cloudflare actif. En cas de régression, restaurer le déploiement précédent si disponible, puis réconcilier Git par un revert contrôlé. Ne pas réinitialiser l'historique partagé. Vérifier séparément les migrations et données serveur.

## Sécurité
Ce dépôt est public au moment de l'audit. Ne jamais y stocker de clés API, jetons ou secrets. Utiliser les secrets de l'environnement serveur ; vérifier également l'historique Git. Ne pas modifier les réglages de production sans validation.

## Stabilisation V2.18
Base Git observée : V2.17.8. Priorités : réduire les surcharges CSS sans régression, isoler les modules JavaScript, automatiser les contrôles, vérifier la sécurité et documenter les déploiements. La version réellement déployée et les tests navigateur restent à confirmer.
