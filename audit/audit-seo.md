# Audit SEO — Fleurs Roussel (`fleurs-roussel.fr`)

## 1. Requêtes visées

Requêtes choisies d'après le message de Madame Roussel (public local à Blois et communes alentour, occasions, livraison et ateliers du samedi) :

| # | Requête visée | Intention / Public | Page cible |
|:-:|:--|:--|:--|
| 1 | `fleuriste Blois` | Recherche locale principale (trouver la boutique à Blois) | `/` (`index.html`) |
| 2 | `livraison de fleurs à Blois` | Clients souhaitant faire livrer à Blois et alentour | `/livraison` (`livraison.html`) |
| 3 | `atelier composition florale Blois` | Remplir davantage les ateliers du samedi | `/ateliers` (`ateliers.html`) |
| 4 | `bouquet fleurs Blois` *(anniversaire, naissance, mariage, fête des mères, obsèques)* | Découvrir le catalogue selon l'occasion | `/bouquets` (`bouquets.html`) |
| 5 | `Fleurs Roussel Blois` | Recherche de marque (retrouver directement la boutique, horaires, téléphone) | `/` et `/contact` |

---

## 2. Scores Lighthouse — Avant / Après

> À compléter à l'étape 3 (avant) puis à l'étape 7 (après).

| Page | SEO (Avant) | Accessibilité (Avant) | Performances (Avant) | SEO (Après) | Accessibilité (Après) | Performances (Après) |
|:--|:--:|:--:|:--:|:--:|:--:|:--:|
| `/` (`index.html`) | 61 | 91 | 74 | — | — | — |
| `/bouquets` (`bouquets.html`) | 66 | 98 | 78 | — | — | — |
| `/livraison` (`livraison.html`) | 66 | 98 | 100 | — | — | — |
| `/ateliers` (`ateliers.html`) | 66 | 100 | 100 | — | — | — |
| `/contact` (`contact.html`) | 66 | 100 | 100 | — | — | — |
| `/mentions-legales` (`mentions-legales.html`) | 66 | 100 | 100 | — | — | — |

---

## 3. Constats, preuves et priorités

### Priorité 1 — Blocages d'exploration et d'indexation

| # | Constat | Pages concernées | Preuve |
|:-:|:--|:--|:--|
| P1-1 | **`robots.txt` interdit toute exploration du site** | Tout le site | [robots.txt](file:///c:/Users/yanis.dahmane/Documents/dev/code/site-roussel/robots.txt#L1-L3) : `User-agent: *` / `Disallow: /` (`# Préproduction : ne pas indexer`). Rapports Lighthouse : `is-crawlable = 0` sur les 6 pages. |
| P1-2 | **Balise `meta robots` bloque l'indexation** | `index.html` | [index.html](file:///c:/Users/yanis.dahmane/Documents/dev/code/site-roussel/index.html#L8) : `<meta name="robots" content="noindex, nofollow">`. |
| P1-3 | **Balise `canonical` pointe vers le domaine de préproduction** (et absente des autres pages) | `index.html` (+ 5 autres pages) | [index.html](file:///c:/Users/yanis.dahmane/Documents/dev/code/site-roussel/index.html#L9) : `<link rel="canonical" href="https://preprod.fleurs-roussel.fr/">` au lieu de `https://fleurs-roussel.fr/`. Absente sur les 5 autres pages. |
| P1-4 | **Catalogue absent du HTML sans JavaScript** | `bouquets.html` | [bouquets.html](file:///c:/Users/yanis.dahmane/Documents/dev/code/site-roussel/bouquets.html#L46-L48) : `<div id="filtres">` et `<ul id="liste-bouquets">` sont vides dans le HTML initial ; tout est injecté via `fetch('data/bouquets.json')` dans [js/catalogue.js](file:///c:/Users/yanis.dahmane/Documents/dev/code/site-roussel/js/catalogue.js#L52-L58). |
| P1-5 | **Absence de `sitemap.xml` à la racine** | Tout le site | Fichier `sitemap.xml` inexistant dans le dépôt (retourne 404). |

### Priorité 2 — Structure HTML, `<head>`, cohérence et contenus

| # | Constat | Pages concernées | Preuve |
|:-:|:--|:--|:--|
| P2-1 | **`<title>` vagues ou dupliqués entre pages** | Les 6 pages | `bouquets.html:6`, `livraison.html:6`, `ateliers.html:6` ont tous `<title>Fleurs Roussel</title>` ; `index.html:6` a `<title>Accueil</title>` ; `contact.html:6` a `<title>Contact</title>` ; `mentions-legales.html:6` a `<title>Mentions légales</title>`. |
| P2-2 | **`<meta name="description">` identique et générique partout** | Les 6 pages | Ligne 7 de chaque page HTML : `<meta name="description" content="Bienvenue sur le site de Fleurs Roussel.">`. |
| P2-3 | **Plusieurs `<h1>` par page et sauts de niveaux (`heading-order`)** | Les 6 pages | Le logo dans `<header>` est en `<h1>` sur toutes les pages (`index.html:22`, `bouquets.html:20`, etc.). `index.html` contient 3 `<h1>` (lignes 22, 44, 61) et saute à `<h3>` (ligne 69). `bouquets.html` saute de `<h1>` (ligne 40) à `<h3>` (`js/catalogue.js:18`). `livraison.html` saute de `<h1>` (ligne 40) à `<h4>` (lignes 45, 56, 59). Lighthouse `heading-order = 0` sur `index`, `bouquets` et `livraison`. |
| P2-4 | **Numéro de téléphone incohérent sur la page Contact** | `contact.html` | [contact.html](file:///c:/Users/yanis.dahmane/Documents/dev/code/site-roussel/contact.html#L52) affiche `02 54 78 12 30` (`tel:+33254781230`), alors que le footer des 6 pages (`index.html:165`, `contact.html:70`, etc.) et `ateliers.html:54` affichent `02 54 00 00 00`. |
| P2-5 | **Descriptions et textes `alt` des bouquets vides (+ pièges dans les notes)** | `data/bouquets.json` | [data/bouquets.json](file:///c:/Users/yanis.dahmane/Documents/dev/code/site-roussel/data/bouquets.json) : `"description": ""` et `"alt": ""` sur les 12 bouquets. Les `notes` contiennent une donnée privée à ne pas publier (`roses-anciennes`, ligne 59 : *Mme Pottier, résidence des Tilleuls*) et une promo expirée (`douceur-de-maman`, ligne 84 : *opération de mai 2026*). |
| P2-6 | **Liens non explicites** | `index.html`, `livraison.html` | [index.html](file:///c:/Users/yanis.dahmane/Documents/dev/code/site-roussel/index.html#L125) (*« en savoir plus »*), [index.html](file:///c:/Users/yanis.dahmane/Documents/dev/code/site-roussel/index.html#L148) (*« cliquez ici »*), [livraison.html](file:///c:/Users/yanis.dahmane/Documents/dev/code/site-roussel/livraison.html#L60) (*« cliquez ici »*). |

### Priorité 3 — Images, performance, partage social et données structurées

| # | Constat | Pages concernées | Preuve |
|:-:|:--|:--|:--|
| P3-1 | **Image d'accueil sans `alt`, sans dimensions et trop lourde (~3,86 Mo)** | `index.html` | [index.html](file:///c:/Users/yanis.dahmane/Documents/dev/code/site-roussel/index.html#L55) : `<img src="images/accueil.jpg" class="w-full rounded-3xl">` (3861 Ko). Lighthouse `avant-index` : `image-alt = 0`, `unsized-images = 0,5`, `largest-contentful-paint = 0`, `total-byte-weight = 0,5`, Performance = 74, Accessibilité = 91. |
| P3-2 | **Absence de balises Open Graph (`og:...`)** | Les 6 pages | Aucune balise `<meta property="og:...">` dans le `<head>` des pages (explique l'absence d'aperçu sur Facebook). |
| P3-3 | **Absence de données structurées JSON-LD (`Florist`)** | Site / Accueil / Contact | Aucun `<script type="application/ld+json">` présent dans les pages HTML. |

---

## 4. Corrections apportées

> À compléter au fil des commits (étape 5–6).
