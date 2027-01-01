# 🎵 HOLM Music Card

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://hacs.xyz/)
![Version](https://img.shields.io/github/v/release/kaaribou/holm-music-card)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2025.1%2B-03a9f4)
![Music Assistant](https://img.shields.io/badge/Music%20Assistant-2.x-8a2be2)

🇫🇷 Français · [🇬🇧 English](README.en.md)

**Un lecteur Music Assistant moderne pour Home Assistant : la pochette en grand, les couleurs qui suivent la musique, votre bibliothèque et toutes vos enceintes dans une seule carte.**

HOLM Music Card exploite **toutes les possibilités de [Music Assistant](https://music-assistant.io/)** : lecture en cours, file d'attente, bibliothèque complète avec recherche sur tous vos services, radios, podcasts, multiroom… Le fond et la couleur d'accent sont **tirés de la pochette**, les gestes sont naturels (glisser pour changer de titre, double-toucher pour ajouter aux favoris), et une **vue mini** permet de l'intégrer dans une barre ou un coin de tableau de bord.

> ✨ **Zéro YAML.** On ajoute la carte depuis le sélecteur de cartes, on choisit son lecteur, et **tous les réglages se font dans l'éditeur visuel**.

### En bref

- 🎨 **Lecture en cours** : pochette carrée ou **vinyle qui tourne**, fond flouté et couleur d'accent **extraits de la pochette**, titres longs qui défilent, barre de progression interactive, aléatoire, répétition, favori, volume.
- 🎤 **Paroles** dans le lecteur agrandi, **synchronisées** avec la musique quand Music Assistant les fournit (la ligne chantée s'illumine, un toucher sur une ligne y saute).
- ➕ **Ajouter à une playlist** le titre en cours (ou un titre de la file d'attente), en choisissant parmi vos playlists modifiables.
- 👆 **Gestes** : glisser sur la pochette = titre suivant / précédent, double-toucher = favori ♥.
- 📜 **File d'attente** : titre en cours et suivants, lecture d'un titre, déplacement, « lire ensuite », suppression, vider la file, **enregistrer comme playlist**.
- 📚 **Bibliothèque** : accueil (écoutés récemment, favoris, ajouts récents), **Découvrir** (les suggestions de Music Assistant), playlists, albums, artistes, titres, radios, podcasts, livres audio ; tris, filtre favoris, fiches album / artiste / playlist.
- 🔎 **Recherche globale**, dans votre bibliothèque **et** sur vos services de streaming.
- ▶️ **Lire maintenant, ensuite, ajouter à la file, remplacer**, ou lancer un **mode radio** (titres similaires).
- 🔊 **Enceintes** : changer de lecteur, **transférer la lecture** d'une pièce à l'autre, **regrouper** (multiroom), volume par enceinte.
- 🪟 **Vue mini** : une barre compacte avec précédent, lecture / pause, suivant et **volume** (le curseur apparaît d'un toucher) ; un toucher sur le titre ouvre le lecteur complet en fenêtre.
- 🧭 Utilisée par **[HOLM Navbar Card](https://github.com/kaaribou/holm-navbar-card)** pour le mini lecteur, la note de musique et les lecteurs en cours.

| Lecture en cours | File d'attente | Bibliothèque | Enceintes |
|---|---|---|---|
| ![Lecture](docs/images/lecture.png) | ![File d'attente](docs/images/file.png) | ![Bibliothèque](docs/images/bibliotheque.png) | ![Enceintes](docs/images/enceintes.png) |

**Vue mini**

![Vue mini](docs/images/mini.png)


### 🆕 Nouveautés de la 1.7.0

- 🔒 **Sécurité et conformité HACS** (relecture pour l'entrée dans HACS par défaut) :
  - la carte **ne crée plus de session « ingress »** pour se connecter d'elle-même à l'add-on Music Assistant. Tout passe par l'**intégration Music Assistant** de Home Assistant, plus la **connexion directe facultative** (`ma_url` + `ma_token`) pour la file complète et Découvrir, et `ma_image_url` pour les pochettes de la bibliothèque en HTTPS. Voir [File d'attente complète](#file-dattente-complète-connexion-directe) et [Pochettes](#pochettes) ;
  - l'icône et l'état des enceintes et l'année des albums sont échappés ;
  - une recherche comme « rock & roll » s'affiche correctement dans « Aucun résultat ».
- ⚠️ **Avec l'add-on, si vous utilisiez la file complète, Découvrir ou les pochettes automatiques** : renseignez la connexion directe dans l'éditeur (voir ci-dessous). La lecture en cours, sa pochette, la bibliothèque, la recherche, les enceintes et la file courte (titre en cours et suivant) marchent sans rien régler.

### Nouveautés de la 1.6.1

- 🎨 **Couleur d'accent toujours lisible** ([#9](https://github.com/kaaribou/holm-music-card/issues/9), merci à [@kurtenweb](https://github.com/kurtenweb)) : une pochette noire, blanche ou grise ne donne plus un bouton gris foncé illisible ; la carte garde alors votre **couleur d'accent**. Une pochette très sombre donne une couleur éclaircie, et l'icône posée sur le bouton (lecture, pastilles) passe en **sombre ou blanc** selon ce qui se lit le mieux. Voir [Couleurs](#couleurs).
- Mise à jour : rafraîchissez le navigateur (Ctrl+F5) ; dans l'application mobile, réinitialisez le cache du frontend.

### Nouveautés de la 1.6.0

- ↔️ **Naviguer dans les rangées** de l'Accueil et de Découvrir ([#8](https://github.com/kaaribou/holm-music-card/issues/8), idée de LoloHD) : petites **flèches ‹ ›**, **glisser à la souris** sur ordinateur (au doigt, rien ne change), et **« Tout voir »** pour ouvrir une rangée entière en grille verticale. Option **Rangées** (`shelf_layout: grid`) pour tout afficher en grille. Voir [Les rangées](#les-rangées).

### Nouveautés de la 1.5.0

- 🧭 **Découvrir** ([#7](https://github.com/kaaribou/holm-music-card/issues/7), merci à [@LoloHD](https://github.com/LoloHD)) : une nouvelle rubrique de la bibliothèque reprend les lignes de la page **Découvrir** de Music Assistant : écoutés récemment, albums ajoutés, playlists intelligentes, podcasts tendance… On les ouvre et on les lance comme le reste de la bibliothèque. Voir [Découvrir](#découvrir).
- Les podcasts, albums et playlists d'un service qui ne sont pas dans votre bibliothèque s'ouvrent aussi (épisodes, titres).
- Mise à jour de la carte seulement : rafraîchissez le navigateur (Ctrl+F5).

### Nouveautés de la 1.4.0

- 🔎 **Recherche au moment choisi** ([#6](https://github.com/kaaribou/holm-music-card/issues/6)) : nouvelle option **Lancement de la recherche** (`search_mode`). *Sur Entrée ou le bouton Rechercher* (`manual`) n'interroge Music Assistant qu'une fois la saisie terminée, idéal si Spotify ou un autre service vous impose un délai (« rate limit »). *Pendant la saisie* (par défaut) attend maintenant une vraie pause et au moins 2 lettres, et ne relance jamais deux fois la même recherche. Voir [La recherche](#la-recherche).
- Mise à jour de la carte seulement : rafraîchissez le navigateur (Ctrl+F5).

### Nouveautés de la 1.3.1

- 🔎 **La recherche de la bibliothèque fonctionne de nouveau** ([#5](https://github.com/kaaribou/holm-music-card/issues/5)) : le texte tapé dans le champ de recherche n'était pas transmis à Music Assistant, si bien que rien ne se passait. Il l'est maintenant, dans la bibliothèque comme avec le globe (recherche sur tous les services).
- 🧹 **Plus de doublons** dans les résultats de recherche quand plusieurs services renvoient le même élément.

### Nouveautés de la 1.3.0

- 🌍 **La carte parle 8 langues** : français, anglais, allemand, espagnol, italien, néerlandais, portugais et polonais, éditeur compris. Elle suit la langue de votre profil Home Assistant (anglais si votre langue n'est pas traduite) ; l'option `language` permet d'en imposer une.

---

## Sommaire

- [Prérequis](#prérequis)
- [Installation](#installation)
- [Configuration](#configuration)
- [Les rangées](#les-rangées)
- [La recherche](#la-recherche)
- [Découvrir](#découvrir)
- [File d'attente complète (connexion directe)](#file-dattente-complète-connexion-directe)
- [Pochettes](#pochettes)
- [Couleurs](#couleurs)
- [Utilisation avec HOLM Navbar Card](#utilisation-avec-holm-navbar-card)
- [Exemples YAML](#exemples-yaml)
- [FAQ / dépannage](#faq--dépannage)

---

## Prérequis

> [!IMPORTANT]
> Cette carte est un lecteur **pour Music Assistant uniquement**. Il faut :
> - un serveur **[Music Assistant](https://music-assistant.io/) 2.x** (module complémentaire ou conteneur) ;
> - l'intégration **Music Assistant** installée dans Home Assistant (Paramètres → Appareils et services) ;
> - **Home Assistant 2025.1** ou plus récent.
>
> Les lecteurs proposés sont les entités `media_player` créées par l'intégration Music Assistant.

---

## Installation

### Avec HACS (recommandé)

1. HACS → menu ⋮ → **Dépôts personnalisés**.
2. Ajoutez `https://github.com/kaaribou/holm-music-card`, catégorie **Tableau de bord** (*Dashboard / Plugin*).
3. Recherchez **HOLM Music Card** → **Télécharger**.
4. Rechargez la page (Ctrl + F5).

### Manuellement

1. Copiez `dist/holm-music-card.js` dans `config/www/community/holm-music-card/`.
2. **Paramètres → Tableaux de bord → ⋮ → Ressources → Ajouter** : `/local/community/holm-music-card/holm-music-card.js`, type **Module JavaScript**.
3. Rechargez la page.

---

## Configuration

Ajoutez la carte **HOLM Musique** depuis le sélecteur de cartes, choisissez votre lecteur : c'est prêt. Tout le reste se règle dans l'éditeur.

| Option | Description | Par défaut |
|---|---|---|
| `language` | Langue : `fr`, `en`, `de`, `es`, `it`, `nl`, `pt`, `pl` | celle du profil |
| `entity` | Lecteur Music Assistant (**obligatoire**) | — |
| `mode` | `full` (complet) ou `mini` (barre compacte) | `full` |
| `artwork` | `square` (pochette) ou `vinyl` (vinyle qui tourne) | `square` |
| `start_tab` | Onglet à l'ouverture : `now`, `queue`, `library`, `speakers` | `now` |
| `dynamic_color` | Couleurs tirées de la pochette | `true` |
| `accent` | Couleur d'accent (si couleurs dynamiques désactivées ou sans pochette) | `#26c6da` |
| `height` | Hauteur de la carte complète (px) | `640` |
| `mini_prev` | Vue mini : bouton Précédent | `true` |
| `mini_volume` | Vue mini : réglage du volume | `true` |
| `library_types` | Rubriques de la bibliothèque : `home`, `discover`, `playlist`, `album`, `artist`, `track`, `radio`, `podcast`, `audiobook` | `home, discover, playlist, album, artist, track, radio` |
| `discover_rows` | Lignes de **Découvrir**, dans l'ordre (voir [Découvrir](#découvrir)) | celles de Music Assistant |
| `show_players` | Onglet **Enceintes** | `true` |
| `players` | Lecteurs proposés (vide = tous ceux de Music Assistant) | tous |
| `ma_url` / `ma_token` | Connexion directe facultative à Music Assistant : file complète et Découvrir (voir [File d'attente complète](#file-dattente-complète-connexion-directe)) | — |
| `ma_image_url` | Adresse HTTPS des pochettes de Music Assistant, pour la bibliothèque quand Home Assistant est ouvert en HTTPS (voir [Pochettes](#pochettes)) | — |
| `shelf_layout` | Rangées de l'Accueil, de Découvrir et des résultats : `row` (horizontales) ou `grid` (grille de 2 lignes, puis « Tout voir »), voir [Les rangées](#les-rangées) | `row` |
| `search_mode` | Lancement de la recherche : `auto` (pendant la saisie) ou `manual` (sur Entrée ou le bouton Rechercher), voir [La recherche](#la-recherche) | `auto` |

---

## Les rangées

L'**Accueil**, **Découvrir** et les résultats de recherche sont présentés en rangées (« Écoutés récemment », « Playlists », « En vogue »…) qui défilent sur le côté ([#8](https://github.com/kaaribou/holm-music-card/issues/8)).

![Rangées : flèches et « Tout voir »](docs/images/rangees.png)

- **Au doigt** (téléphone, tablette) : faites glisser la rangée vers la gauche ou la droite.
- **À la souris** (ordinateur) :
  - les **flèches ‹ ›** à droite du titre avancent d'une page ; elles sont grisées en début ou en fin de rangée et n'apparaissent que si la rangée dépasse la largeur de la carte ;
  - vous pouvez aussi **attraper la rangée** et la faire glisser ; un simple clic sur une pochette l'ouvre toujours.
- **« Tout voir ›»** ouvre la rangée complète **en grille verticale**, comme la vue Playlists, avec le nombre d'éléments ; **Retour** revient à l'accueil.

![« Tout voir » (à gauche) et l'option Rangées en grille (à droite)](docs/images/tout-voir-grille.png)

*À gauche, une rangée ouverte avec « Tout voir » ; à droite, l'option **Rangées : En grille** : chaque rangée montre 2 lignes de pochettes, puis « Tout voir » pour la suite.*

Option **Rangées de l'accueil et de Découvrir** (`shelf_layout`) dans l'éditeur, section Bibliothèque : **Horizontales** (par défaut) ou **En grille**.

## La recherche

![La recherche manuelle, avec le bouton Rechercher](docs/images/recherche-manuelle.png)

Dans l'onglet **Bibliothèque**, le champ du haut cherche dans votre bibliothèque ; le **globe** 🌐 à droite étend la recherche à tous vos services de streaming (Spotify, Deezer, Qobuz, TuneIn…).

**Lancement de la recherche** (`search_mode`), dans l'éditeur (rubrique *Bibliothèque et enceintes*) :

- **Pendant la saisie** (`auto`, par défaut) : la recherche part toute seule quand vous marquez une pause d'environ 0,7 s, à partir de 2 lettres. **Entrée** la lance tout de suite.
- **Sur Entrée ou le bouton Rechercher** (`manual`) : rien n'est envoyé pendant que vous tapez ; la recherche part quand vous appuyez sur **Entrée** (ou la touche *Rechercher* du clavier mobile) ou sur le **bouton flèche** qui apparaît dans le champ. Une seule requête par recherche : à choisir si Spotify ou un autre service vous impose des délais d'attente (« rate limit »).

Dans les deux cas, la même recherche n'est jamais relancée deux fois de suite, et vider le champ revient tout de suite à la bibliothèque.

```yaml
type: custom:holm-music-card
entity: media_player.salon
search_mode: manual
```

---

## Découvrir

![La rubrique Découvrir](docs/images/decouvrir.png)

Dans l'onglet **Bibliothèque**, la rubrique **Découvrir** 🧭 (juste après *Accueil*) affiche les lignes de la page **Découvrir** de Music Assistant, avec leur titre traduit :

- **de votre bibliothèque** : en cours, écoutés récemment, titres et albums ajoutés récemment, artistes et albums au hasard, favoris récents, oubliés (« redécouvrez ce que vous n'avez pas écouté depuis longtemps »), les plus écoutés, jamais ou rarement écoutés… ;
- **de vos services** : playlists intelligentes, podcasts tendance, et les suggestions de Spotify, Tidal, Qobuz, YouTube Music… selon ce que vous avez installé.

Chaque ligne défile horizontalement. Un toucher ouvre l'album, la playlist, l'artiste ou le podcast (avec ses épisodes) ; le bouton ▶ sur une pochette lance la lecture tout de suite. Le champ de recherche et le globe 🌐 fonctionnent comme sur l'accueil. Les suggestions sont gardées 5 minutes : rouvrir la rubrique après ce délai les rafraîchit.

**Quelles lignes ?** Par défaut, celles que Music Assistant affiche d'origine sur sa page Découvrir. Pour choisir vous-même, utilisez **Lignes de Découvrir** dans l'éditeur (rubrique *Bibliothèque et enceintes*), ou `discover_rows` en YAML, dans l'ordre voulu :

```yaml
type: custom:holm-music-card
entity: media_player.salon
discover_rows: [recently_played, forgotten_albums, random_albums, smart_playlists, itunes-top-podcasts]
```

| Identifiant | Ligne |
|---|---|
| `in_progress` | En cours (podcasts, livres audio commencés) |
| `recently_played` | Écouté récemment |
| `recently_added_tracks` / `recently_added_albums` | Titres / albums ajoutés récemment |
| `random_artists` / `random_albums` | Artistes / albums au hasard |
| `recent_favorite_tracks` | Titres ajoutés aux favoris récemment |
| `favorite_playlists` / `favorite_radio` | Playlists / radios favorites |
| `recent_artists` / `recent_tracks` | Artistes / titres récents |
| `forgotten_tracks` / `forgotten_albums` / `forgotten_artists` | Titres / albums / artistes oubliés |
| `most_played_tracks` / `most_played_albums` | Les plus écoutés |
| `never_played_tracks` | Jamais ou rarement écoutés |
| `smart_playlists` | Playlists intelligentes |
| `itunes-top-podcasts` | Podcasts tendance |

Les lignes d'un service ont leur propre identifiant : tapez-le dans le champ de l'éditeur.

> ℹ️ Découvrir utilise la **connexion directe** à Music Assistant : renseignez **Connexion directe à Music Assistant** dans l'éditeur (voir ci-dessous). Sans connexion, la rubrique l'indique. Si vous l'aviez déjà réglée, ajoutez *Découvrir* dans **Rubriques de la bibliothèque** pour la voir apparaître.

---

## File d'attente complète (connexion directe)

Sans réglage, la carte passe par l'**intégration Music Assistant** de Home Assistant : la file montre le **titre en cours et le suivant**.

Pour la **file complète** (déplacer, lire ensuite, supprimer, vider, enregistrer comme playlist) et **Découvrir**, la carte peut se connecter directement à Music Assistant, add-on ou serveur séparé :

- dans l'éditeur, ouvrez **Connexion directe à Music Assistant (facultatif)** ;
- **Adresse** (`ma_url`) : celle de votre serveur Music Assistant, par exemple `http://192.168.1.10:8095` ;
- **Jeton** (`ma_token`) : créé dans Music Assistant → Paramètres → Profil → Jetons d'accès.

> 🔒 Le jeton est stocké dans la configuration du tableau de bord : ne le renseignez que sur un dashboard réservé à votre foyer.
>
> ⚠️ Si Home Assistant est ouvert en **HTTPS** (accès extérieur, Nabu Casa…), le navigateur refuse une adresse `http://` : il faut une adresse **HTTPS** de Music Assistant (proxy inverse, par exemple). Sinon, la carte garde la file courte.

---

## Pochettes

Music Assistant fournit les pochettes depuis son propre serveur (par exemple `http://192.168.1.10:8095/imageproxy/…`). Un navigateur ne peut pas les afficher quand Home Assistant est ouvert en **HTTPS** ou **depuis l'extérieur**.

- **Pochette du titre en cours** (lecture, vue mini, enceintes) : rien à faire, elle passe par Home Assistant.
- **Pochettes de la bibliothèque, de la recherche et de la file complète** : elles viennent du serveur Music Assistant. En HTTP sur le réseau local, elles s'affichent telles quelles. En **HTTPS**, renseignez dans **Pochettes (avancé)** l'adresse HTTPS de votre serveur Music Assistant joignable par le navigateur (`ma_image_url`). Les pochettes déjà en HTTPS chez le service (Spotify, fanart.tv…) s'affichent toujours.

## Couleurs

Avec **Couleurs tirées de la pochette** (`dynamic_color`, activé par défaut), la carte prend deux couleurs dans la pochette du titre en cours :

- la **teinte du fond** : le dégradé derrière le lecteur, la couleur moyenne de la pochette ;
- la **couleur d'accent** : le bouton lecture, la barre de progression, l'artiste, les pastilles actives (rubrique choisie, badge, bouton « Lire » des fiches, paroles) ; c'est la couleur la plus vive de la pochette.

Pour que l'accent reste lisible sur le fond sombre du lecteur :

- une pochette **sans vraie couleur** (noire, blanche, grise) garde la **couleur d'accent de la carte** (`accent`, `#26c6da` par défaut, réglable dans l'éditeur) ;
- une couleur **trop sombre ou trop claire** est ramenée à une luminosité moyenne (un rouge bordeaux devient un rouge franc) ;
- l'**icône sur l'accent** (▶ du bouton lecture, texte des pastilles) est **sombre ou blanche**, selon celle qui contraste le mieux.

Sans couleurs dynamiques, la carte utilise partout la couleur d'accent, avec la même règle pour l'icône.

![Couleurs d'accent selon la pochette](docs/images/contraste.png)

*De haut en bas : pochette noire (accent de la carte), orange (accent tiré de la pochette, icône sombre), rouge foncé (rouge éclairci, icône blanche), blanche (accent de la carte).*

---

## Utilisation avec HOLM Navbar Card

**[HOLM Navbar Card](https://github.com/kaaribou/holm-navbar-card)** utilise ce lecteur pour :

- le **mini lecteur** au-dessus de la barre de navigation ;
- la **note de musique** animée sur un onglet quand un lecteur joue ;
- le panneau **« En cours de lecture »** à l'appui long (un mini lecteur par enceinte).

👉 Si vous utilisez ces fonctions de la barre, **HOLM Music Card doit être installée**.

![Lecteurs en cours dans la barre](docs/images/navbar-lecteurs.png)

---

## Exemples YAML

```yaml
# Lecteur complet
type: custom:holm-music-card
entity: media_player.salon
artwork: vinyl
height: 680
```

```yaml
# Vue mini
type: custom:holm-music-card
entity: media_player.salon
mode: mini
```

```yaml
# Bibliothèque sur mesure, lecteurs limités
type: custom:holm-music-card
entity: media_player.salon
start_tab: library
library_types: [home, playlist, album, radio, podcast]
players: [media_player.salon, media_player.cuisine, media_player.bureau]
```

---

## FAQ / dépannage

| Problème | Solution |
|---|---|
| Aucun lecteur proposé dans l'éditeur | L'intégration **Music Assistant** doit être installée dans Home Assistant ; seuls ses lecteurs sont proposés. |
| La file ne montre que 2 titres | Renseignez la connexion directe (adresse et jeton Music Assistant) ; en HTTPS, l'adresse doit être en HTTPS. |
| Taper dans la recherche de la bibliothèque ne fait rien | Corrigé en 1.3.1 : mettez la carte à jour et rechargez la page (Ctrl + F5). Avec `search_mode: manual`, appuyez sur Entrée ou sur la flèche. |
| Spotify (ou un autre service) fait patienter, « rate limit » dans les journaux de Music Assistant | Passez **Lancement de la recherche** sur *Sur Entrée ou le bouton Rechercher* (`search_mode: manual`) : une seule requête par recherche. |
| La bibliothèque est vide | Vérifiez que Music Assistant a bien synchronisé vos services (dans l'interface de Music Assistant). |
| Le favori ne fonctionne pas | Le titre doit venir d'un service qui accepte les favoris ; avec la connexion directe, l'ajout passe par Music Assistant. |
| Pas de pochettes dans la bibliothèque (carrés vides) | Home Assistant est ouvert en HTTPS : renseignez `ma_image_url` (voir [Pochettes](#pochettes)). |
| La carte n'est pas dans ma langue | Réglez `language` dans la carte, ou ouvrez une issue pour proposer une traduction. |
| La nouvelle version ne s'affiche pas | Videz le cache (Ctrl + F5, ou « Recharger les ressources » dans l'application mobile). |

---

## Un petit merci ?

Le lecteur vous plaît ? Vous pouvez m'offrir une bière 🍺

[![Offrez-moi une bière](https://img.shields.io/badge/Offrez--moi_une_bi%C3%A8re-PayPal-0070ba?logo=paypal&logoColor=white)](https://paypal.me/kaaribou)

---

## Licence

Code sous licence **MIT** — © kaaribou. Voir le [CHANGELOG](CHANGELOG.md).
Music Assistant est un projet indépendant ([music-assistant.io](https://music-assistant.io/)).

Fait partie de **HOLM — Home Orchestration & Living Management** : la gestion et l'orchestration intelligente de la maison.

Les autres projets : [Volets HOLM](https://github.com/kaaribou/volets-holm) · [Climat HOLM](https://github.com/kaaribou/climat-holm) · [Carburant HOLM](https://github.com/kaaribou/carburant-holm) · [Commandes à la maison HOLM](https://github.com/kaaribou/commandes-holm) · [HOLM LaMetric](https://github.com/kaaribou/lametric-holm) · [HOLM My Menu](https://github.com/kaaribou/holm-mymenu) · [HOLM Lektrico](https://github.com/kaaribou/lektrico-holm) · [HOLM GitHub](https://github.com/kaaribou/github-holm) · [HOLM Cars](https://github.com/kaaribou/holm-cars) · [HOLM HP/HC](https://github.com/kaaribou/holm-tarif) · [HOLM Navbar Card](https://github.com/kaaribou/holm-navbar-card) · [HOLM Climate Card](https://github.com/kaaribou/climate-card-holm) · [HOLM Sentinel Card](https://github.com/kaaribou/holm-sentinel-card) · [HOLM Security Card](https://github.com/kaaribou/holm-security-card) · [HOLM Recordings Card](https://github.com/kaaribou/holm-recordings-card) · [HOLM Covers Card](https://github.com/kaaribou/holm-covers-card) · [HOLM Runtime Card](https://github.com/kaaribou/holm-runtime-card) · [HOLM Power Flow Card](https://github.com/kaaribou/holm-power-flow-card) · [HOLM Energy Cards](https://github.com/kaaribou/holm-energy-cards) · [HOLM Radiator Card](https://github.com/kaaribou/holm-radiator-card) · [HOLM Floor Card](https://github.com/kaaribou/holm-floor-card) · [HOLM Ecojoko Card](https://github.com/kaaribou/holm-ecojoko-card) · [HOLM Smoke Card](https://github.com/kaaribou/holm-smoke-card) · [HOLM Family Card](https://github.com/kaaribou/holm-family-card) · [HOLM Live Power Card](https://github.com/kaaribou/holm-live-power-card) · [HOLM Solar Optimizer Card](https://github.com/kaaribou/holm-solar-optimizer-card) · [HOLM Govee Light Card](https://github.com/kaaribou/holm-govee-light-card) · [HOLM Leapmotor Card](https://github.com/kaaribou/holm-leapmotor-card). · [HOLM Poubelles](https://github.com/kaaribou/holm-bins) · [HOLM FX](https://github.com/kaaribou/holm-fx-card) · [HOLM Theme Editor](https://github.com/kaaribou/holm-theme)
