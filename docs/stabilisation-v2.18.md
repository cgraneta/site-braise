# Suivi de stabilisation BRAISE V2.18

## Référence et garde-fous
- Base Git observée : V2.17.8, commit `34746e09b5a4f0153f23460247805cd15bfdc104`.
- Branche de travail : `stabilisation-v2.18`.
- Aucun changement sur main ni publication en production sans validation.
- Version Cloudflare réellement déployée et procédure de restauration effective : à confirmer.

## Macro-tâches
| Macro-tâche | Statut | Critère de clôture |
|---|---|---|
| 1. Sécuriser l’existant et le suivi | En cours | Référence Git, journal, état Cloudflare et restauration vérifiés |
| 2. Nettoyer le CSS | En cours | Redondances supprimées avec contrôles de non-régression |
| 3. Modulariser le JavaScript | À faire | Modules cohérents, parcours préservés |
| 4. Sécurité, tests et documentation | À faire | Contrôles exécutés et résultats documentés |
| 5. Recette et livraison | À faire | Validation mobile/desktop, accord avant production |

## Journal — 31 décembre 2026
- Branche dédiée créée depuis main.
- README enrichi : `a083e30267c0b884a9ecf2c9d2d07babd7a73478`.
- Audit CSS : 1116 lignes, 253 occurrences de !important.
- Nettoyage des commentaires CSS : `ab60e37bf802280ff1be961c69c284c817730466`. Comparaison textuelle hors commentaires et espaces effectuée ; aucun test navigateur effectué.
- Journal initialisé.

## Prochaine étape
Vérifier les références Git et les déploiements Cloudflare accessibles, identifier le mécanisme de retour arrière et documenter les éventuelles autorisations nécessaires. Ne pas modifier les paramètres de production.

## Règle de suivi
Pour chaque intervention : date, statut, changement, commit, contrôles réellement exécutés, résultat, blocages et prochaine action. Mettre à jour ce journal à chaque lot terminé.

## Intervention suivante — 31 décembre 2026
- Cloudflare : accès direct indisponible ; version déployée, restauration et isolation recette non vérifiées. Poursuite des lots Git indépendants.
- CSS : suppression d'une règle globale motion-off redondante, conservée plus bas avec les mêmes quatre déclarations. Commit `b0a77e3a2da52fda05a71a9609b3479e42cc1bbb`.
- Contrôle statique et relecture du fichier enregistré : 249 occurrences de !important contre 253. Tests navigateur encore nécessaires.
