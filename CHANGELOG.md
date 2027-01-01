# Changelog

## 1.7.0
- **Plus de session ingress** (relecture HACS, [hacs/default#16762](https://github.com/hacs/default/pull/16762)) : suppression de la création de session `supervisor/api /ingress/session`, du cookie `ingress_session`, du maintien toutes les 60 s et de la connexion WebSocket par l'ingress de l'add-on. La carte passe par l'intégration Music Assistant ; la connexion directe (`ma_url` + `ma_token`) et `ma_image_url` restent disponibles. Textes de l'éditeur et README mis à jour.
- **Sécurité** : icône et état des enceintes, année des albums échappés.
- **Correctif** : le terme recherché n'est plus échappé deux fois dans « Aucun résultat » (« rock &amp; roll »).

## 1.6.1
- **Couleur d'accent lisible** ([#9](https://github.com/kaaribou/holm-music-card/issues/9)) : une pochette sans vraie couleur (noire, blanche, grise) garde la couleur d'accent de la carte au lieu d'un gris foncé ; une couleur tirée de la pochette est ramenée à une luminosité lisible sur le fond sombre (55 à 80 %).
- **Icône adaptée au bouton** : nouvelle variable `--on-acc` (sombre `#0b1016` ou blanc, selon le meilleur contraste WCAG) pour le bouton lecture, les pastilles actives, le badge, les boutons de la mini vue et des paroles.

## 1.6.0
- **Naviguer dans les rangées** ([#8](https://github.com/kaaribou/holm-music-card/issues/8)) de l'Accueil, de Découvrir et des résultats : flèches ‹ › (une page, grisées en début / fin, masquées si la rangée tient), glisser à la souris (un clic ouvre toujours l'élément), **« Tout voir »** qui ouvre la rangée complète en grille verticale.
- Option `shelf_layout` (« Rangées de l'accueil et de Découvrir ») : `row` (par défaut) ou `grid` (2 lignes de pochettes par rangée, puis « Tout voir »).
- Traductions dans les 8 langues.

## 1.5.0
- **Découvrir** ([#7](https://github.com/kaaribou/holm-music-card/issues/7)) : nouvelle rubrique `discover` de la bibliothèque (ajoutée par défaut après l'accueil), qui reprend les lignes de la page Découvrir de Music Assistant (`music/recommendations`, puis `music/recommendations/items` pour chaque ligne) par la connexion directe (add-on : automatique ; sinon `ma_url` / `ma_token`). Titres des lignes de la bibliothèque traduits, sous-titres, pochettes, ouverture et lecture comme le reste de la bibliothèque ; suggestions gardées 5 minutes.
- Option `discover_rows` (« Lignes de Découvrir » dans l'éditeur) : lignes affichées et leur ordre ; vide = celles affichées par défaut dans Music Assistant.
- Fiches : un podcast, un album, une playlist ou un artiste d'un service hors bibliothèque s'ouvre par Music Assistant quand Home Assistant ne sait pas le parcourir (épisodes, titres ; 100 au plus).
- Traductions dans les 8 langues.

## 1.4.0
- **Lancement de la recherche** ([#6](https://github.com/kaaribou/holm-music-card/issues/6)) : nouvelle option `search_mode` (« Lancement de la recherche » dans l'éditeur). `manual` : aucune requête pendant la saisie, recherche sur Entrée (touche *Rechercher* du clavier mobile) ou sur le nouveau bouton flèche du champ. `auto` (par défaut) : délai porté de 450 à 700 ms et 2 caractères minimum avant d'interroger Music Assistant ; Entrée lance tout de suite.
- Une même recherche n'est plus relancée deux fois de suite ; vider le champ revient immédiatement à la bibliothèque.
- Traductions dans les 8 langues.

## 1.3.1
- **Recherche de la bibliothèque** : taper dans le champ ne lançait aucune recherche (#5). Le texte était lu après le délai de frappe, quand `e.target` ne désigne plus le champ mais la carte (shadow DOM), d'où une erreur silencieuse. Il est maintenant lu immédiatement.
- Résultats de recherche sans doublons quand plusieurs fournisseurs renvoient le même élément.

## 1.3.0
- **8 langues** : français, anglais, allemand, espagnol, italien, néerlandais, portugais et polonais, pour la carte et son éditeur visuel. Elle suit la langue du profil Home Assistant (anglais si la langue n'est pas traduite) ; nouvelle option `language`, aussi réglable dans l'éditeur.
- README en anglais (`README.en.md`).

## 1.2.0
- **Paroles** dans le lecteur agrandi (bouton micro en haut à droite) : synchronisées avec la musique quand Music Assistant les fournit, la ligne en cours s'illumine et un toucher sur une ligne y saute ; sinon paroles simples. (#4)
- **Ajouter à une playlist** : bouton ➕ à côté du cœur pour ajouter le titre en cours à l'une de vos playlists modifiables, et entrée « Ajouter à une playlist » sur chaque titre de la file d'attente. (#1)
- **Vue mini** plus haute et plus complète : boutons Précédent, Lecture / pause, Suivant et **Volume** (le curseur remplace le titre quelques secondes). Options `mini_prev` et `mini_volume`. (#3)
- **Vue mini** : la carte ne déborde plus sur la carte du dessous (hauteur automatique dans les tableaux de bord en sections). (#2)
- Connexion à Music Assistant plus robuste : une connexion coupée est rouverte automatiquement.

## 1.1.0
- **File d'attente complète automatique** avec l'add-on Music Assistant : la carte se connecte à Music Assistant via Home Assistant (ingress), sans adresse ni jeton, en HTTPS et depuis l'extérieur.
- Compatibilité avec les pochettes de Music Assistant 2.10 (`proxy_id`).
- **Pochettes partout** (file d'attente, « À suivre », bibliothèque, fiches) : les images de Music Assistant passent désormais automatiquement par Home Assistant (ingress de l'add-on), même en HTTPS ou depuis l'extérieur.
- Tailles d'images adaptées à ce qu'accepte Music Assistant (80, 160, 256, 512, 1024).
- Nouvelle option `ma_image_url` pour les serveurs Music Assistant hors add-on.
- Icône de remplacement quand un titre n'a pas de pochette (plus d'image cassée).
- Fenêtre du lecteur : le bouton de fermeture ne recouvre plus les commandes.

## 1.0.0
- Première version publique.
- Lecture en cours (pochette ou vinyle, couleurs tirées de la pochette, gestes), file d'attente, bibliothèque avec recherche globale, enceintes et multiroom, vue mini.
- Connexion directe optionnelle à Music Assistant pour la file d'attente complète.
- Éditeur visuel complet.
