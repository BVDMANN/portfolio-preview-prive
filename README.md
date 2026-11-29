# Portfolio — Aperçu privé (PRÉVISUALISATION)

Ce dépôt est **uniquement une prévisualisation privée** du portfolio BTS SIO SISR de Randy Boulingui. Il ne remplace pas le site officiel et ne doit pas être diffusé.

- **Site officiel (en ligne) :** https://BVDMANN.github.io/PORTFOLIO-BOULINGUI-RANDY/
- **Dépôt officiel :** https://github.com/BVDMANN/PORTFOLIO-BOULINGUI-RANDY
- **Source de cette prévisualisation :** branche `preview/portfolio-jury-clean` du dépôt officiel (branche main intacte, aucune PR fusionnée).
- **Aperçu en ligne :** https://BVDMANN.github.io/portfolio-preview-prive/ (page chiffrée, mot de passe requis).
- **Mode présentation :** https://BVDMANN.github.io/portfolio-preview-prive/mode-jury.html (navigation guidée en 7 étapes, chiffrée avec le même mot de passe, bouton « Mode présentation » sur l'accueil du portfolio).

## Modifications par rapport à la branche (29/11, recommandations ChatGPT appliquées, partie laboratoire retirée)

1. **Laboratoire retiré :** les situations E5 GLPI (01) et OpenLDAP (02) ne figurent plus ni dans la section E5, ni dans le résumé d'accueil, ni dans les liens « Situation E5 liée » des missions de stage (missions 01 et 02, documentées dans le rapport de stage). Restent les situations 03 (Numérisation), 04 (VLAN / Proxmox) et 05 (Cybersécurité et journalisation), avec leur numérotation d'origine. Seules mentions restantes du mot « laboratoire » : le réseau du laboratoire de l'école dans les TP en classe (situations 04 et 05).
2. **Bouton « Mode présentation »** sur l'accueil : ouvre la navigation guidée (7 étapes, boutons Précédent / Suivant, barre de progression, raccourcis clavier).
3. **Phrase d'annonce** dans le hero : le déroulement de la présentation en 7 étapes.
4. **Parcours :** phrase expliquant la réorientation vers les systèmes et les réseaux (bachelor informatique, puis licence de lettres modernes, puis BTS SIO SISR).
5. **Zones « Ma démonstration »** ajoutées aux 3 fiches E5 (8e partie de chaque fiche) : ce qu'il faut montrer au jury et comment le résultat est vérifié, à partir du contenu réel des fiches. Les captures d'écran des preuves restent à fournir par Randy.
6. **Compétences rapprochées des réalisations :** chaque axe de compétences renvoie aux situations E5 correspondantes, et chaque fiche E5 affiche son bloc de compétences dans son en-tête (Bloc 1 / B1.5, Bloc 2 / U6, Bloc 3 / U7).
7. **Mode jury :** `mode-jury.html` adapté au contenu clean (3 situations E5, aucune mention du laboratoire personnel).

## Protection mise en place

- Les pages `index.html` et `mode-jury.html` sont **chiffrées en AES-256** (outil StatiCrypt) : sans le mot de passe, le contenu est illisible, même en lisant le code source du dépôt.
- Balise `noindex, nofollow, noarchive` sur les pages d'accès + `robots.txt` interdisant toute indexation.
- Le mot de passe n'est écrit **nulle part** dans ce dépôt. Il est communiqué directement par Randy aux personnes autorisées.
- Le fichier `rapport-de-stage.pdf` est le même que celui déjà publié sur le site officiel (déjà public) ; il est inclus tel quel pour que le bouton de téléchargement fonctionne.
- « Rester connecté » (30 jours) est proposé sur la page d'accès pour ne pas retaper le mot de passe à chaque visite sur le même appareil.

## Points encore ouverts (à trancher avec Randy)

- Numérotation des situations E5 : 03, 04, 05 (numéros d'origine) ou renumérotation en 01, 02, 03 ?
- Captures de preuves à fournir par Randy (dossiers partagés, interface Proxmox, extraits de journaux, grille de risques).
- Formulations vagues de la situation 03 (« sauvegarde régulière », « dossiers partagés ») : préciser fréquence, support et accès, ou retirer ces formulations avant l'oral.
- Le pitch oral viendra après, en version courte et mémorisable.

## Pour désactiver ou supprimer cet aperçu

- **Désactiver :** Settings → Pages → Source → « None » (le site disparaît, les fichiers restent).
- **Supprimer :** Settings → Danger Zone → « Delete this repository » (tout disparaît).
- Les fichiers sources restent dans la branche `preview/portfolio-jury-clean` du dépôt officiel : l'aperçu peut être recréé à tout moment.
