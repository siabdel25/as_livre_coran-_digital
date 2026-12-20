# 📘 Cahier de Charges — Landing Page "Coran Numérique"

## 1. Contexte & Objectif

Créer une **landing page responsive mono-page (one-page scrolling)** présentant le "Coran Numérique" — un livre interactif du Saint Coran. La page sert à la fois de **vitrine** et de **démonstration fonctionnelle** : chaque section expose une fonctionnalité clé (lecture, recherche, index, favoris, marque-page) de manière interactive.

Le texte coranique est chargé depuis un fichier **JSON**. L'ensemble est **responsive, friendly, esthétique et moderne**.

---

## 2. Stack technique imposée

| Couche        | Technologie                                                 |
| ------------- | ----------------------------------------------------------- |
| Structure     | HTML5 sémantique (sections `<section>`, ancres `#id`)       |
| Style         | **Bootstrap 5** (CDN) + CSS personnalisé                    |
| Interactivité | **Vue.js 3** (CDN, `createApp` via `vue.global.prod.js`)    |
| Données       | **JSON local** (`quran.json` + `index.json`)                |
| Animations    | CSS transitions + `IntersectionObserver` (reveal on scroll) |
| Polices       | Google Fonts : *Amiri Quran* (arabe), *Lato* (latin)        |

**Contrainte** : aucun build tool. Fonctionne en ouvrant `index.html` (ou via `python -m http.server`).

---

## 3. Structure des données JSON

### 3.1 `quran.json` (identique)
```json
{
  "metadata": { "edition": "Hafs", "totalSurahs": 114, "totalAyahs": 6236 },
  "surahs": [{
    "id": 1,
    "name_ar": "الفاتحة",
    "name_fr": "L'Ouverture",
    "name_en": "The Opening",
    "revelation": "Meccan",
    "ayahs": [{
      "id": 1,
      "text_ar": "بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ",
      "text_fr": "Au nom d'Allah, le Tout Miséricordieux, le Très Miséricordieux.",
      "text_en": "In the name of Allah, the Entirely Merciful, the Especially Merciful.",
      "juz": 1, "page": 1
    }]
  }]
}
```

### 3.2 `index.json` — index de mots-clés pour la recherche.
### 3.3 `favorites` / `bookmarks` — stockés en **localStorage** (démo intégrée dans la landing).

---

## 4. Structure de la Landing Page (sections)

La page est un **single-page scroll** avec navbar fixe et ancres :

| #    | Section                                   | Contenu                                                      |
| ---- | ----------------------------------------- | ------------------------------------------------------------ |
| 1    | **Navbar sticky**                         | Logo, liens d'ancrage (Accueil, Fonctionnalités, Démo, Recherche, Index, Favoris, Contact), toggle **mode sombre** |
| 2    | **Hero** (`#hero`)                        | Titre accrocheur, sous-titre, **aperçu animé d'une page de livre** (flip auto toutes les 3 s), CTA "Découvrir" + "Essayer la recherche" |
| 3    | **Fonctionnalités** (`#features`)         | Grille Bootstrap de 6 cartes (icônes) : Lecture livre, Ponctuation colorée, Trilingue, Marque-page, Favoris, Recherche |
| 4    | **Aperçu du livre** (`#book`)             | **Composant BookView interactif** : double page desktop / page unique mobile, flip 3D, navigation (boutons, flèches, swipe) |
| 5    | **Démo recherche** (`#search`)            | Barre de recherche live (FR/AR/EN) avec détection auto de langue + résultats surlignés |
| 6    | **Index & Juz** (`#index`)                | Onglets Bootstrap : Sourates (114) / Juz (1–30), clic → scroll vers le livre et navigation |
| 7    | **Favoris & Marque-page** (`#favorites`)  | Compteur dynamique + liste des favoris + marque-pages sauvegardés (localStorage), boutons Export/Import |
| 8    | **Témoignages / Statistiques** (`#stats`) | Chiffres animés (114 sourates, 6236 ayahs, 30 juz, 3 langues) |
| 9    | **CTA final** (`#cta`)                    | "Commencez votre lecture" → scroll vers #book                |
| 10   | **Footer**                                | Liens, crédits, mention edition Hafs, copyright              |

---

## 5. Fonctionnalités détaillées intégrées dans la landing

### 5.1 🎬 Hero animé
- Aperçu d'un mini-livre en CSS 3D qui se flippe automatiquement (cycle de 3 pages).
- Parallax léger au scroll.

### 5.2 📖 BookView (section #book)
- Vue **double page** desktop / **page unique** mobile.
- **Animation flip 3D** (`rotateY` + `perspective`).
- Navigation : boutons, flèches clavier, swipe tactile.
- Contrôles : **slider taille de texte** (18–36 px), toggle **traduction** (FR/EN/off), toggle **mode sombre**.
- Ponctuation coranique colorée via regex (voir 5.3).

### 5.3 🎨 Lisibilité & ponctuation colorée
- Police **Amiri Quran**.
- Colorisation : `۝` (fin d'ayah → or), `ۖ ۗ ۘ ۙ ۚ ۛ` (waqf → bleu), madda → rouge.
- Numéro d'ayah en exposant stylisé.
- Thème clair (crème `#f5efe0`) / sombre (`#1a1a1a`), persisté.

### 5.4 🔍 Recherche trilingue (section #search)
- Détection auto de langue : arabe `\u0600-\u06FF`, sinon FR/EN.
- Normalisation (diacritiques arabes, accents latins).
- Debounce 300 ms, surlignage `<mark>` des termes trouvés.
- Résultats cliquables → scroll vers #book + navigation vers l'ayah.

### 5.5 📑 Index & Juz (section #index)
- Onglets : liste des 114 sourates (FR + AR + EN) / Juz 1–30.
- Clic → animation scroll vers #book + saut direct.

### 5.6 ⭐ Favoris & 🔖 Marque-page (section #favorites)
- Étoile toggle sur chaque ayah + bouton "Marquer cette page".
- Liste live (Vue réactive) avec compteur.
- Boutons **Export JSON** / **Import JSON**.
- Persistance `localStorage`, reprise à la dernière position.

### 5.7 ✨ Animations au scroll
- `IntersectionObserver` pour reveal en fade-up des sections.
- Compteurs animés sur la section stats.

---

## 6. Exigences UX / UI

- **Responsive** : Bootstrap breakpoints (mobile → desktop). Grilles adaptatives, navbar collapse, cartes empilées.
- **Navbar sticky** avec scroll-spy actif (highlight de la section courante).
- **Design** : sobre, dorures `#c9a961`, tons crème — ambiance mushaf.
- **Accessibilité** : `aria-label`, `role` sémantiques, focus visible, navigation clavier complète, contrastes WCAG AA.
- **Performance** : chargement < 2 s, lazy-load des sections hors viewport, animations 60 fps.
- **Compatibilité** : Chrome, Firefox, Safari, Edge (2 dernières versions).

---

## 7. Arborescence du projet

```
quran-landing/
├── index.html
├── assets/
│   ├── css/
│   │   ├── style.css
│   │   ├── book-flip.css
│   │   └── landing.css
│   ├── js/
│   │   ├── app.js             (Vue root)
│   │   ├── components/
│   │   │   ├── HeroBook.js
│   │   │   ├── BookView.js
│   │   │   ├── SearchBar.js
│   │   │   ├── IndexPanel.js
│   │   │   ├── Favorites.js
│   │   │   └── BookmarkPanel.js
│   │   └── utils/
│   │       ├── search.js
│   │       ├── storage.js
│   │       ├── textFormatter.js
│   │       └── reveal.js
│   └── fonts/
├── data/
│   ├── quran.json
│   └── index.json
└── README.md
```

---

## 8. Livrables

1. `index.html` complet (toutes sections).
2. CSS (style, flip, landing) + JS Vue découpé.
3. `quran.json` (Al-Fatiha + Al-Ikhlas + Al-Falaq + An-Nas minimum).
4. `README.md` (lancement + description).
5. Démo responsive testée (Chrome DevTools mobile/tablette/desktop).

---

## 9. Critères d'acceptation

- ✅ Ouverture directe dans le navigateur (aucun build).
- ✅ Navbar sticky + ancres fonctionnelles + scroll-spy.
- ✅ Section #book : flip 3D fluide et navigation complète.
- ✅ Recherche FR/AR/EN live avec surlignage.
- ✅ Favoris + marque-page persistants (localStorage).
- ✅ 100 % responsive (mobile / tablette / desktop).
- ✅ Aucune erreur console.

---

# 🎯 Prompt pour Claude Code

```markdown
# Mission : Créer une landing page responsive "Coran Numérique" (one-page scroll)

Développe une **landing page mono-page (single-page scroll)** nommée "Quran Book — Coran Numérique", servant à la fois de **vitrine** et de **démo interactive** d'un livre coranique numérique (flip 3D, recherche trilingue, index, favoris, marque-page).

## Stack imposée (ne rien changer)
- HTML5 sémantique avec sections `<section id="...">`
- **Bootstrap 5** via CDN (CSS + bundle JS pour collapse, tabs, offcanvas)
- **Vue.js 3** via CDN (`vue.global.prod.js`, `createApp`, Options API)
- **JSON** local pour les données coraniques
- CSS3 (`transform`, `perspective`, `rotateY`) + `IntersectionObserver` pour reveal on scroll
- **Aucun build tool** : ouverture directe de `index.html` ou `python -m http.server 8000`

## Structure du projet à générer
```
quran-landing/
├── index.html
├── assets/
│   ├── css/style.css
│   ├── css/book-flip.css
│   ├── css/landing.css
│   └── js/app.js
├── data/quran.json
├── data/index.json
└── README.md
```

## Structure de la landing page (dans cet ordre)
1. **Navbar sticky** : logo "Quran Book", ancres (Accueil #hero, Fonctionnalités #features, Livre #book, Recherche #search, Index #index, Favoris #favorites), bouton toggle **mode sombre**. Scroll-spy actif.
2. **Hero #hero** : titre, sous-titre, deux CTA ("Lire le livre" → #book, "Rechercher" → #search), à droite un **mini-livre animé** en CSS 3D qui se flippe automatiquement toutes les 3 s.
3. **#features** : grille Bootstrap (row-cols-1 row-cols-md-2 row-cols-lg-3) de 6 cartes avec icônes Bootstrap Icons : Lecture livre, Ponctuation colorée, Trilingue FR/AR/EN, Marque-page, Favoris, Recherche intelligente.
4. **#book** : composant **BookView** interactif — double page desktop / page unique mobile, animation flip 3D au changement, boutons Précédent/Suivant + flèches clavier + swipe tactile, slider taille texte (18–36 px), toggle traduction FR/EN/off.
5. **#search** : barre de recherche live (Vue) avec **détection auto de langue** (regex arabe `[\u0600-\u06FF]`), debounce 300 ms, normalisation (retirer diacritiques arabes `[\u064B-\u065F]`, accents latins), résultats avec `<mark>` de surlignage, clic → scroll vers #book + navigation.
6. **#index** : onglets Bootstrap (`nav-tabs`) — Sourates (114, liste scrollable) / Juz (1–30). Clic → scroll animé vers #book + saut.
7. **#favorites** : compteur réactif de favoris et marque-pages, listes live (Vue), étoile toggle sur chaque ayah dans #book, bouton "Marquer la page", **Export/Import JSON**, persistance `localStorage`.
8. **#stats** : chiffres animés au scroll (114 sourates, 6236 ayahs, 30 juz, 3 langues) via `IntersectionObserver`.
9. **#cta** : bandeau "Commencez votre lecture" → scroll vers #book.
10. **Footer** : liens, mention edition Hafs, crédits, année.

## Spécifications fonctionnelles détaillées

### Données JSON
`data/quran.json` avec métadonnées + au minimum **Al-Fatiha, Al-Ikhlas, Al-Falaq, An-Nas** complètes, chaque ayah ayant `id, text_ar, text_fr, text_en, juz, page`. `data/index.json` : index de mots pour la recherche.

### BookView
- Flip 3D CSS (`perspective` sur parent, `rotateY` sur page).
- Pagination logique basée sur la longueur du contenu par page.
- Contrôles persistés (taille, traduction, thème) via `localStorage`.

### Rendu du texte coranique
- Police **Amiri Quran** pour l'arabe, **Lato** pour le latin.
- **Ponctuation colorée** : regex pour entourer `۝ ۖ ۗ ۘ ۙ ۚ ۛ ۜ` de `<span class="waqf ...">` (or / bleu / rouge selon type).
- Numéro d'ayah en exposant stylisé (`.ayah-number`).
- Traduction affichée sous chaque ayah (toggle).

### Recherche
- Détection langue → filtre sur `text_ar` OU `text_fr`/`text_en`.
- Résultats cliquables → `window.scrollTo` smooth vers `#book` + emit navigation.
- État vide géré ("Aucun résultat").

### Favoris / Marque-page
- Étoile sur chaque ayah (toggle, icône pleine/vide).
- Structure `{surahId, ayahId, page, timestamp}`.
- Lists dans #favorites réactives.
- Bouton Export (télécharger JSON via Blob) + Import (`<input type=file>`).

### Reveal & animations
- `IntersectionObserver` pour `.reveal` → ajout classe `.visible` (fade + translateY).
- Compteurs animés (`requestAnimationFrame`) sur #stats quand visible.
- Scroll-spy navbar via `IntersectionObserver` sur les sections.

## Exigences UX
- Palette : crème `#f5efe0`, or `#c9a961`, encre `#2b2b2b`, sombre `#1a1a1a`.
- **100 % responsive** (mobile / tablette / desktop), navbar collapse Bootstrap.
- Accessibilité : `aria-label`, focus visible, navigation clavier (Tab, ←/→ pour le livre), contrastes WCAG AA.
- Aucune erreur console, chargement < 2 s.
- CSS custom cohérent, variables `--color-primary` etc.

## Livrables attendus
1. Tous les fichiers **complets et fonctionnels**.
2. `README.md` avec `python -m http.server 8000` + description des sections.
3. Commentaires dans le code pour : flip 3D, recherche/normalisation, IntersectionObserver, storage.

## Ordre d'implémentation
1. `data/quran.json` + `data/index.json`
2. `index.html` (structure sémantique + Bootstrap CDN + Google Fonts + mount point Vue)
3. `style.css` (variables, base), `landing.css` (sections), `book-flip.css` (3D)
4. `app.js` : composants Vue logiques (HeroBook, BookView, SearchBar, IndexPanel, Favorites, BookmarkPanel)
5. Tests : responsive, flip, recherche, favoris, scroll-spy

**Contrainte finale** : le rendu doit être **visuellement wow** (hero accrocheur, flip 3D crédible, typographie soignée) tout en restant simple à lancer. Commence par présenter l'arborescence et `quran.json`, puis génère les fichiers un par un.
```

---

 