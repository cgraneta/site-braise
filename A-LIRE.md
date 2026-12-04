# BRAISE V75 — Audit et mise en ligne

Base : archive V74 fournie par le propriétaire. Prépublication, noindex conservé. Aucun déploiement.

## Suivi des 40 actions

|N°|Action|État et justification|
|---|---|---|
|1|Cadrages|Partiel : centrage CSS, pas de revue individuelle|
|2|Colorimétrie|Partiel : saturation légère CSS, originaux préservés|
|3|Derrière BRAISE|Intégré : monogramme et texte proposé|
|4|Espacements|Intégré : espacements adaptatifs|
|5|Cohérence desktop/mobile|Partiel : largeur testée, pas de revue artistique complète|
|6|Portrait|Préparé, en attente du fichier|
|7|Histoire|Proposition intégrée, validation du fondateur requise|
|8|Savoir-faire|Texte intégré|
|9|Vidéo|Template inerte, fichier requis|
|10|Étude de cas|Focus sur une création existante, pas de prestation client documentée|
|11|Témoignages|Template inerte, contenus requis|
|12|Logos clients|Template inerte, autorisations requises|
|13|Tarifs|Sur devis, conforme à la décision|
|14|Cadence|Texte conditionnel, chiffre non confirmé|
|15|Déplacement et installation|Informations V74 conservées, surface indicative|
|16|Réassurance|Texte et FAQ enrichis, aucune promesse de délai|
|17|CTA|CTA accueil et création mis à jour|
|18|Conflits scroll|Interception wheel supprimée ; survol suspendu pendant scroll|
|19|Fluidité|Partiel : trackpad physique non testé|
|20|Cylindre|Conservé, gestion inert des faces masquées, test complet restant|
|21|Curseur|SVG allumette CSS, contrôle physique restant|
|22|Portfolio|Ouverture, navigation, fermeture testées sur aperçu desktop/mobile|
|23|Gravure|Terminée sur aperçu desktop/mobile|
|24|Parcours devis|Partiel : préremplissage et envoi à tester|
|25|Ressources accueil|Priorité image et suppression preload concurrent|
|26|Chargement différé|Attributs lazy conservés ; vidéo future preload none|
|27|Nettoyage code|Partiel : mécanisme de scroll retiré, pas de purge globale|
|28|Lighthouse|Non exécuté|
|29|Accessibilité|Partiel : inert, focus, contenu sans placeholders|
|30|Navigateurs|Chromium aperçu seulement ; Safari/Firefox non testés|
|31|Formulaire et email|Modèle sans délai fictif ; intégration Worker à confirmer|
|32|Sitemap|Créé, XML analysable|
|33|Robots|Créé, noindex conservé dans HTML|
|34|Métadonnées locales|Description actualisée|
|35|Schema.org|JSON analysable, description alignée|
|36|Robots IA|Robots.txt permissif, réglages Cloudflare non vérifiés|
|37|Légal|Données à compléter, brouillons V74 conservés|
|38|Audit complet|Partiel, tests Chromium aperçu|
|39|Corrections audit|Corrections ciblées intégrées, pas de validation exhaustive|
|40|Notation|Pas de nouvelle note fiable sans audit visuel complet|

## Tests
- Syntaxe JavaScript : node --check réussi.
- Aperçu autonome Chromium, animations activées : 1366×650 et 390×844, aucune erreur JavaScript observée, largeur du document égale au viewport, galerie ouverte puis fermée avec Échap, gravure terminée. À 1024×768 : galerie ouverte et fermée, test interrompu avant résultat gravure.
- Navigation HTTP locale refusée par la politique du navigateur de test. Les fichiers externes de la version déployable ne sont donc pas validés en situation réelle.
- Aperçu : ressources intégrées, soumission neutralisée. Les pages secondaires nécessitent le ZIP déployé.
- Lighthouse, Safari, Firefox, Turnstile et envoi de mail réel non validés.

## Publication (après validation)
1. Valider le texte du fondateur et compléter les mentions légales et confidentialité (identité, adresse, immatriculation, hébergeur, données et transferts). Confirmer la surface indicative et les modalités de prestation.
2. Sauvegarder la production ; tester le ZIP sur un environnement de prévisualisation Cloudflare.
3. Vérifier le Worker et Turnstile, le domaine autorisé et le modèle Resend ; envoyer une demande de test autorisée.
4. Tester Safari et Firefox, trackpad, clavier et tactile ; réaliser Lighthouse et corriger selon mesures.
5. Retirer noindex des pages qui doivent être indexées, conserver noindex sur 404 ; vérifier robots.txt et Cloudflare pour Googlebot, Bingbot et OAI-SearchBot. Soumettre le sitemap à Google et Bing.
6. Déployer après accord ; contrôler les URL, la canonical, le formulaire, les performances et l’indexation.

## Notation
V74 : estimation historique 8,5/10. V75 : aucune nouvelle note validée ; amélioration éditoriale et technique constatée mais audit visuel et performances incomplets. Objectif 9/10 non démontré.


V1.99 : laser bois sans assombrissement (même rendu Canvas que métal) ; champ texte initialement vide, aucune gravure tant que le texte n’est pas saisi.

V2.00 : contour bleu de prévisualisation pulsant sur bois et métal, arrêté pendant la gravure ; mouvement réduit respecté.

V2.01 : suppression des points de navigation latéraux (rail). Navigation du haut conservée.

V2.02 : métal finition satinée/brossée avec reflets, chants et ombres renforcés ; contour laser bleu clignotant plus perceptible.

V2.03 : boutons Bois/Métal premium, statut visuellement masqué, bandeau informations pratiques compact et footer minimaliste. FAQ disponible sur demande.

V2.04 : suppression du bandeau Informations pratiques et de la FAQ de la page d’accueil ; footer conservé avec la zone Lyon / Auvergne-Rhône-Alpes.


V2.05 : harmonisation des espacements et titres ; supports bois/métal affinés ; ajustement automatique du texte ; contour bleu pulsant ; simulation du laser suivant les silhouettes des lettres ; révélation lumineuse ; bouton Rejouer et zoom sur le résultat. Aucun déploiement automatique.

V2.06 : retour au laser de la V2.04 (balayage lumineux), logo cliquable vers Accueil, formulaire devis desktop compact.

V2.07 : suppression des libellés de prévisualisation, du zoom et de l’invite Défiler.

V2.08 : harmonisation boutons, animation de ligne incandescente au survol, focus clavier, états désactivés et chargement formulaire, choix typographies et matières.

V2.09 : réduction de 80 % du padding supérieur des sections, sans modification du hero ni des espaces sous les titres.

V2.10 : retrait des sous-titres de la galerie atelier et renommage « Gravure sur orange » en « Gravure sur aliment ».


V2.11 : optimisation vidéo (chargement différé, pause hors écran, économie de données), arrêt du rendu laser hors écran, suppression du JS verre non utilisé, harmonisation du focus, des interactions tactiles et des champs mobiles. Simulateur et formulaire conservés.

V2.12 : suppression des ornements allumette au-dessus des titres ; simulateur mobile déplacé immédiatement après « Simuler ma gravure » ; recentrage du canvas sur le bois et le métal ; défilement vers le résultat après clic. Site de production inchangé.
