# Portfolio — Aperçu privé (PRÉVISUALISATION)

Ce dépôt est **uniquement une prévisualisation privée** du portfolio BTS SIO SISR de Randy Boulingui. Il ne remplace pas le site officiel et ne doit pas être diffusé.

- **Site officiel (en ligne) :** https://BVDMANN.github.io/PORTFOLIO-BOULINGUI-RANDY/
- **Dépôt officiel :** https://github.com/BVDMANN/PORTFOLIO-BOULINGUI-RANDY
- **Source de cette prévisualisation :** branche `preview/portfolio-jury-clean` du dépôt officiel (fichiers `index.html` + `rapport-de-stage.pdf`, branche main intacte, aucune PR fusionnée).
- **Aperçu en ligne :** https://BVDMANN.github.io/portfolio-preview-prive/ (page chiffrée, mot de passe requis).

## Protection mise en place

- La page `index.html` est **chiffrée en AES-256** (outil StatiCrypt) : sans le mot de passe, le contenu est illisible, même en lisant le code source du dépôt.
- Balise `noindex, nofollow, noarchive` sur la page d'accès + `robots.txt` interdisant toute indexation.
- Le mot de passe n'est écrit **nulle part** dans ce dépôt. Il est communiqué directement par Randy aux personnes autorisées.
- Le fichier `rapport-de-stage.pdf` est le même que celui déjà publié sur le site officiel (déjà public) ; il est inclus tel quel pour que le bouton de téléchargement fonctionne.
- « Rester connecté » (30 jours) est proposé sur la page d'accès pour ne pas retaper le mot de passe à chaque visite sur le même appareil.

## Pour désactiver ou supprimer cet aperçu

- **Désactiver :** Settings → Pages → Source → « None » (le site disparaît, les fichiers restent).
- **Supprimer :** Settings → Danger Zone → « Delete this repository » (tout disparaît).
- Les fichiers sources restent dans la branche `preview/portfolio-jury-clean` du dépôt officiel : l'aperçu peut être recréé à tout moment.
