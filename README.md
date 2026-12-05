# Médiathèque hors-ligne — Le site de Pascal Delfosse

<!-- bloc-github:debut -->
> 📦 **Dépôt GitHub de la collection « 5481_Textures_10_Cat_HD »** — fichiers texte uniquement ; les médias restent sur le site.

- 🌐 **Site en ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/5481_Textures_10_Cat_HD/index.html>
- 💾 **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur `index.html`.

## 📁 Contenu du dossier

| Dossier | Contenu (premier niveau) |
|---|---|
| racine | HTML : 1 · code : 1 · sous-dossiers (non versionnés) : 2 |
| `image/` | sous-dossiers (non versionnés) : 11 |
| `musique/` | HTML : 1 · audio : 7 |

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

- Seuls les **fichiers texte** (HTML, CSS, JS, JSON, Markdown, TXT, scripts) de la racine et des sous-dossiers directs sont versionnés, 10 Mo maximum par fichier.
- **Ne sont pas versionnés** : images, audio, vidéos, polices, curseurs, PDF et ebooks, archives, exécutables, ainsi que tous les sous-dossiers de 2e niveau et plus.
- Un clone du dépôt ne contient donc pas les médias : la consultation complète se fait en ligne ou avec une copie locale du dossier.
<!-- bloc-github:fin -->


Site web **statique**, **hors-ligne** (`file://`), en **HTML/CSS/JS pur** (aucun framework).
Thème **cassette audio** : noir / gris / orange / bleu, bandes magnétiques, boîtiers transparents, étiquettes manuscrites.
Langue : français (`<html lang="fr">`), encodage **UTF-8**.

---

## 1. Ouverture locale

Double-cliquez sur **`index.html`** à la racine. Le site s'ouvre dans votre navigateur
(Chrome, Firefox ou Edge récents) et fonctionne **sans connexion Internet**.

Tout le CSS et le JavaScript nécessaires sont **inclus dans chaque page** : aucune
ressource externe n'est requise pour que l'interface fonctionne.

---

## 2. Structure du site

```
/
├─ index.html                         ← Accueil (grille de toutes les collections)
├─ README.md                          ← ce fichier
├─ _menu_targets.json                 ← table de mapping du menu (mémo, EXCLU du site, préfixe _)
│
├─ image/
│  ├─ 93_Textures_Verre/      index.html → page-2.html         (92 textures, 2 pages)
│  ├─ 105_Textures_Sci_Fy/    index.html → page-3.html         (105 textures, 3 pages)
│  ├─ 298_Textures_Snows_Ice/ index.html → page-6.html         (298 textures, 6 pages)
│  ├─ 314_Textures_Plastic/   index.html → page-7.html         (314 textures, 7 pages)
│  ├─ 457_Textures_Etage_B/   index.html → page-10.html        (456 textures, 10 pages)
│  ├─ 588_Textures_Sable_Sand/index.html → page-12.html        (588 textures, 12 pages)
│  ├─ 605_Textures_Grunge/    index.html → page-13.html        (605 textures, 13 pages)
│  ├─ 707_Textures_Brique/    index.html → page-15.html        (707 textures, 15 pages)
│  ├─ 751_Textures_Soil/      index.html → page-16.html        (751 textures, 16 pages)
│  ├─ 775_Textures_Marble_B/  index.html → page-16.html        (775 textures, 16 pages)
│  └─ 790_Textures_Marble_A/  index.html → page-16.html        (790 textures, 16 pages)
│
└─ musique/
   └─ index.html                                               (7 pistes audio)
```

**Pagination** : au-delà de 50 médias, un dossier est scindé en pages de 50 maximum.
Chaque galerie propose une navigation « Précédent · 1 2 3 … · Suivant » (la page
courante est mise en évidence et non cliquable).

---

## 3. Fonctionnalités

### Trois menus (tous centrés horizontalement, sur chaque page)
1. **Menu principal** (barre orange) — 11 liens vers le site complet de Pascal Delfosse
   (ouverture dans un nouvel onglet). Voir la table de mapping au § 5.
2. **Menu social** — Pinterest, Flickr, Tumblr, X, YouTube.
3. **Barre d'outils** — 4 boutons :
   - **♪ Musique** (dégradé multicolore animé) : ouvre le lecteur audio dans une
     **fenêtre séparée** (480×380). La lecture continue pendant que vous naviguez.
   - **Police** : cycle de **5 polices** (Calligraphique → Courier → Georgia →
     Trebuchet → Verdana). Le bouton affiche la police courante. Mémorisé
     (`localStorage["font-idx"]`).
   - **🏠 Accueil** : retour à la page d'accueil (lien relatif).
   - **◐ Mode clair/sombre** : bascule le thème. Mémorisé (`localStorage["theme"]`).

### Galeries d'images
- Grille adaptative ; sous chaque vignette : **nom du fichier**, **dimensions** et **taille**.
- **Visionneuse plein écran** (lightbox) : clic sur une vignette pour agrandir,
  **flèches ← →** pour naviguer, **Échap** pour fermer.
- Formes de tuiles variées (cercle, hexagone, losange, trapèze, octogone…) et
  dégradés/motifs d'en-tête différents d'une page à l'autre.

### Musique
- Lecteurs audio HTML5 natifs avec `preload="none"` (économie de bande passante).
- La page `musique/index.html` sert aussi de **lecteur en fenêtre séparée**
  (bouton « Musique »), ce qui permet la **persistance de la lecture** entre les pages.

---

## 4. Notes sur les ressources externes (échec silencieux)

Chaque page référence, dans son `<head>`, quelques ressources hébergées sur
`filedn.eu` (favicon, `style.css`, `script.js`, `basedusite.css`, lien canonique).
Elles sont **purement décoratives / d'enrichissement** :

- Toutes les balises qui le supportent portent **`onerror="this.remove()"`** : si la
  ressource est injoignable (hors-ligne), la balise se retire **sans casser la page**.
- L'interface (menus, centrage, thème, polices, lightbox, lecteur) repose
  **exclusivement sur le CSS et le JS inline**. Test effectué : suppression des 6
  balises `filedn.eu` → le centrage et la bascule de thème continuent de fonctionner.
- Le script distant `menu.js` est **volontairement exclu** : il exécute
  `header.innerHTML = … + header.innerHTML`, ce qui polluerait la barre d'outils.
  Le menu est donc reproduit en HTML **inline**.
- `script.js` (enrichissement des liens sociaux) est conservé ; il est sans danger
  car toute l'interactivité interne passe par **délégation d'événements** sur
  `document` (aucun écouteur lié à un élément susceptible d'être recréé).

> **Sous `file://`** : certains navigateurs restreignent `localStorage`. Le code
> encapsule chaque accès dans un `try/catch` : en cas de blocage, le thème et la
> police reviennent simplement à leurs valeurs par défaut, sans erreur.

---

## 5. Menu principal — table de mapping (traçabilité § 4 bis)

Cibles vérifiées lors du pré-flight (résolution **HTTP 200 + page HTML valide**).
Source : catalogue `index_links.js` recoupé avec le menu de production `menu.js`.
Dernière vérification : **2026-06-02**.

| Label menu | URL retenue | Statut | Source |
|---|---|:--:|---|
| Accueil | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/index.html` | 200 | racine / menu.js |
| Menu Rapide | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/proget/index.html` | 200 | menu.js + catalogue |
| Aleatoire | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/aliatoires/index.html` | 200 | menu.js + catalogue |
| Mes Bannieres | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Les_Bannieres_De_Pascal/index.html` | 200 | menu.js + catalogue |
| Musique Pascal | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Musique_Finale_Pascal/index.html` | 200 | menu.js + catalogue |
| Menu Sociaux | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/menusociaux/index.html` | 200 | menu.js + catalogue |
| Mon Arts | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Mes-videos-Arts/index.html` | 200 | menu.js + catalogue |
| Video en ligne | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Video_En_Ligne/index.html` | 200 | menu.js + catalogue |
| Clips Video | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/clipenligne/index.html` | 200 | menu.js + catalogue |
| Folie De Pascal | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Index_De_Folie_De_Pascal/index.html` | 200 | menu.js + catalogue |
| Illution Optique | `https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Optical_Full_Life/index.htm` | 200 | menu.js + catalogue |

> **Note** : 5 cibles diffèrent de la table de référence indicative du cahier des
> charges (§ 8.1). Conformément à la consigne « valider, ne pas hardcoder », ce sont
> les URL **réellement utilisées par le menu de production** (`menu.js`) qui ont été
> retenues — toutes vérifiées 200. Aucun fallback nécessaire. Le fichier
> `_menu_targets.json` conserve ce mapping pour la comparaison au prochain build.

---

## 6. Curseurs

Aucun dossier de curseurs (`.cur` / `.ani`) n'est présent dans cette arborescence :
la section dédiée n'a donc pas été générée.

---

## 7. Récapitulatif chiffré

| Indicateur | Valeur |
|---|---:|
| Collections | **12** (11 galeries de textures + 1 musique) |
| Médias indexés | **5 488** (5 481 images + 7 pistes audio) |
| Pages HTML | **118** (1 accueil + 116 pages de galeries + 1 musique) |

---

*Site généré en HTML/CSS/JS pur, sans framework. Navigation entièrement hors-ligne.*
