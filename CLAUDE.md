# Carte fidélité client du Double B

Page publique que reçoit le client : **https://carte.doubleb-folschviller.fr/#<jeton>**
(le jeton secret vient après le #, la page le garde ensuite sur le téléphone du client).

- `index.html` : la carte client (ancien `carte.html` de l'appli `commande-double-b`, déplacé ici le 2026-11-13
  pour que le lien envoyé n'affiche plus « julienbordin57500.github.io »). **C'est ici qu'on la modifie désormais.**
- Les règles de la fidélité (tampons, niveaux, cadeaux) et l'écran de l'équipe (`fidelite.html`) restent
  dans `commande-double-b` : lire son `CLAUDE.md`.
- Hébergement : GitHub Pages, branche `main`, domaine dans `CNAME`.
- Le domaine : ligne `carte CNAME julienbordin57500.github.io.` dans la zone DNS de doubleb-folschviller.fr,
  chez o2switch (cPanel `geno7883`, serveur dent.o2switch.net). Ne pas la supprimer.
- L'ancienne adresse `…github.io/commande-double-b/carte.html#…` renvoie toute seule ici (anciennes cartes déjà envoyées).

## Retouche « Unslop » (3 déc. 2026, validée par Julien sur vidéo avant / après)
- Plus de reflet qui balaie la carte (ni sur le chargement, ni sur le ruban « bienvenue ») : Julien n'en veut nulle part.
- Prénom, messages, ticket et anniversaire en couleur unie (plus de texte en dégradé). Bouton « Montrer mon burger offert » sans « respiration » en boucle.
- Plus de MAJUSCULES espacées ; `font-weight` 800 → 700.
- Émojis → icônes au trait dorées dans `IC` (medal, cake, info, pin, drink, fries, cakeslice). `CAD[k][0]` et `PAL[..][1]` contiennent maintenant un SVG.
- Gardés : pièces qui tombent (slam, onde, étincelles), métaux par niveau, confettis, ticket avec l'heure.

- `donnees.html` (26/12/2026) : page « Tes données » (RGPD), liée en bas de la carte. À tenir à jour si un outil, une durée ou une donnée change (registre RGPD dans iCloud `01 - Administratif & Compta`).
