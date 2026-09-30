# 📚 Wiki technique — Portfolio Yann Le Flohic (`YannLf3/Portoflio`)

> Documentation d'architecture et cours technique du dépôt, basée sur l'analyse du code des branches **`main`** et **`backend+BDD`** (état au 30/09/2026).
> Chaque affirmation de ce wiki renvoie à un fichier réel du dépôt. Les passages marqués **⚠️** signalent un bug ou un risque constaté dans le code ; les passages **💡** donnent une correction ou une bonne pratique.

## Sommaire

1. [📌 Vue d'ensemble & comparaison des branches](#1--vue-densemble--comparaison-des-branches)
2. [📁 Arborescence & rôle de chaque fichier](#2--arborescence--rôle-exhaustif-de-chaque-fichier)
3. [🛠️ Architecture technique & fonctionnement interne](#3-️-architecture-technique--fonctionnement-interne)
4. [🔍 Dissection & anatomie du code](#4--dissection--anatomie-du-code)
5. [⚙️ Configuration, installation & déploiement](#5-️-guide-de-configuration-installation--déploiement)
6. [💡 Maintenance & évolutions futures](#6--guide-de-maintenance--évolutions-futures)

---

## 1. 📌 Vue d'ensemble & comparaison des branches

### 1.1 Présentation du projet

Le projet est le **portfolio personnel** de Yann Le Flohic, avec une particularité d'identité : un **double univers « Développeur / Photographe »**. Un interrupteur dans le header bascule toute l'interface (couleurs, textes, curseur, badge du footer) entre :

| Mode | Attribut HTML | Accent | Ambiance |
|---|---|---|---|
| Développeur (défaut) | `<html data-mode="dev">` | Émeraude / cyan néon | Terminal, code, grille |
| Photographe | `<html data-mode="photo">` | Ambre / terre cuite | Cinéma, EXIF, collimateur autofocus |

**Stack technique**

| Couche | Technologie | Où |
|---|---|---|
| Serveur | PHP 8.x (MVC maison, sans framework) | `app/`, `public/index.php` |
| Base de données | MySQL 8 via PDO | `app/config/database.php`, `database/schema.sql` |
| Style | Tailwind CSS **v4** (config « CSS-first ») | `src/css/input.css` → `public/css/style.css` |
| Interactions | JavaScript Vanilla (ES6+), sans bundler | `public/js/*.js` + scripts inline dans certaines vues |
| Environnement | Docker Compose (MySQL, phpMyAdmin, et Apache/PHP sur `backend+BDD`) | `docker-compose.yml`, `Dockerfile` |
| Hébergement cible | Hostinger (Apache/LiteSpeed) | `.htaccess` racine |

**Objectifs du projet** (d'après `README.md`) : vitrine professionnelle (stage/freelance), démonstrateur technique, et **gestionnaire de contenu autonome** — c'est-à-dire pouvoir modifier les textes, projets et photos sans toucher au code.

### 1.2 Les deux branches en une phrase

| Branche | Rôle réel | État |
|---|---|---|
| **`main`** | **Site vitrine statique** servi par un squelette MVC. Tout le contenu est écrit en dur dans les vues. L'admin existe (login fonctionnel) mais le dashboard est **vide**. | Stable, déployable tel quel. |
| **`backend+BDD`** | **Transformation en mini-CMS** : le contenu migre en base (table clé/valeur `settings`), le dashboard devient un formulaire à 7 onglets, avec upload d'images et listes répétables. | Fonctionnelle en local après réglages, mais contient des **régressions et failles** à corriger avant fusion (voir §1.4). |

En clair : `main` = **production actuelle**, `backend+BDD` = **branche de développement d'une refonte d'architecture des données** (statique → piloté par la BDD).

### 1.3 Différences détaillées fichier par fichier

`git diff --stat origin/main origin/backend+BDD` → **22 fichiers modifiés, +2062 / −862 lignes**.

| Fichier | `main` | `backend+BDD` | Nature du changement |
|---|---|---|---|
| `Dockerfile` | ❌ absent | ✅ `php:8.3-apache` + `pdo_mysql` + `mod_rewrite` | **Nouveau** : PHP tourne dans Docker |
| `docker-compose.yml` | services `db` + `phpmyadmin` | + service **`web`** (port 8000), `platform: linux/amd64` pour phpMyAdmin (Mac Apple Silicon) | Stack complète conteneurisée |
| `database/schema.sql` | `users` + `projects`, admin avec **mot de passe haché bcrypt** | + table **`settings`** ; admin avec mot de passe **`'admin'` en clair** | ⚠️ Régression (voir §1.4) |
| `app/models/settings.php` | ❌ absent | ✅ classe `Setting` (`getAll`, `updateAll`) | **Cœur de la refonte** |
| `app/models/Project.php` | Utilisé par `AdminController` | Présent mais **plus utilisé** | Code mort |
| `app/controllers/HomeController.php` | Inclut header/footer, pas de données | Charge `Setting::getAll()` et passe `$content` aux vues | Vues alimentées par la BDD |
| `app/controllers/AdminController.php` | `index()` lit `Project::getAll()` | `index()` lit `Setting::getAll()` + nouvelle méthode **`save()`** (uploads + sauvegarde) | Back-office opérationnel |
| `app/controllers/AuthController.php` | `password_verify` sur tableau | Accepte tableau **ou** objet (`is_array($user) ? … : …`) | Défensif (pas nécessaire avec `FETCH_ASSOC`) |
| `public/index.php` | 6 routes | + route **`POST /admin/save`** | Nouvelle route |
| `app/views/admin/dashboard.php` | Quasi vide (`<?php`) | **782 lignes** : formulaire multipart à 7 onglets | Nouveau back-office |
| `public/js/admin.js` | ❌ absent | ✅ 359 lignes : onglets, ajout/suppression dynamique d'éléments | Nouveau |
| Vues `front/*` et `partials/*` | Texte en dur | `<?= htmlspecialchars($content['clé'] ?? 'valeur par défaut') ?>` | Contenu dynamique avec **fallback** |
| `app/views/front/lab.php` | Modale article en `textContent` (sûr) | Modale article en **`innerHTML`** si le contenu contient `<` | ⚠️ Régression sécurité (XSS) |
| `public/css/style.css` | Build Tailwind | Rebuild (nouvelles classes utilisées) | Artefact compilé |

### 1.4 Évolution du code : ce qui a progressé, ce qui a régressé

**✅ Progrès de `backend+BDD`**

1. **Séparation contenu / présentation** : le contenu n'est plus dans le HTML mais en base. C'est le vrai intérêt d'un MVC.
2. **Pattern « valeur par défaut »** dans les vues (`$content['x'] ?? 'défaut'`) : le site s'affiche même avec une table `settings` vide. Excellent pour une migration progressive.
3. **Environnement reproductible** : un `docker compose up` lance PHP + Apache + MySQL + phpMyAdmin.
4. **Back-office utilisable** : édition de toutes les sections, ajout/suppression d'éléments, upload.

**⚠️ Régressions et points bloquants à corriger avant de fusionner dans `main`**

| # | Problème | Fichier | Gravité |
|---|---|---|---|
| 1 | Mot de passe admin inséré **en clair** (`'admin'`) → `password_verify()` échoue toujours → **connexion impossible** sur une base neuve | `database/schema.sql` | 🔴 Bloquant |
| 2 | Upload sans vérification du type → on peut téléverser un `.php` dans `public/assets/uploads/` et l'**exécuter** | `AdminController::save()` | 🔴 Critique |
| 3 | Constantes BDD vides (`DB_HOST = ''`…) → l'appli ne se connecte pas tant qu'on ne les remplit pas (et si on les remplit, les secrets sont commités) | `app/config/database.php` | 🟠 Bloquant en local |
| 4 | Modale article en `innerHTML` → XSS stocké possible | `lab.php` | 🟠 |
| 5 | Pas de jeton CSRF sur `/login` et `/admin/save` | vues admin | 🟠 |
| 6 | Ajout dynamique : l'index vient de `children.length` → **écrasement de données** après une suppression | `admin.js` | 🟠 Bug |
| 7 | Vider complètement une liste (ex. supprimer tous les projets) **n'a aucun effet** en BDD | `admin.js` + `Setting::updateAll()` | 🟡 Bug |
| 8 | Code mort : WYSIWYG (`#editor` inexistant), `Project.php`, table `projects` | divers | 🟡 |

Chaque point est expliqué et corrigé dans les sections 4 et 6.

**Historique Git** (commits récents, toutes branches) : `Initial commit` → `config TailwindCSS V4` → `header mobile` → `front intégration -img` → `V1 Statique ok` → `static V2` → `correctif loader safari navigator` → `partie lab contenu fictif IA` → `back ajouté soucis partie /lab` → `v fonctionnelle` → `Clear database configuration constants` (×2). Les deux derniers commits ont vidé les identifiants BDD pour ne pas les publier — bon réflexe, mais la bonne solution est un fichier `.env` ignoré par Git (voir §5.2).

---

## 2. 📁 Arborescence & rôle exhaustif de chaque fichier

### 2.1 Arborescence complète (`backend+BDD`, la plus complète)

```text
Portoflio/
├── .gitignore                  # Fichiers exclus de Git
├── .htaccess                   # Redirige tout vers public/ (hébergement mutualisé)
├── Dockerfile                  # [backend+BDD] Image PHP 8.3 + Apache
├── docker-compose.yml          # Orchestration web / db / phpmyadmin
├── package.json                # Scripts npm Tailwind
├── package-lock.json           # Versions exactes des dépendances npm
├── tailwind.config.js          # Config Tailwind v3 (vestige, ignorée par v4)
├── README.md                   # Présentation publique du projet
├── README_DEV.md               # Mémo perso de démarrage de l'environnement
│
├── app/                        # Code applicatif — JAMAIS exposé au web
│   ├── config/
│   │   └── database.php        # Constantes BDD + connexion PDO partagée
│   ├── controllers/
│   │   ├── HomeController.php  # Pages publiques : /, /lab, /mentions-legales
│   │   ├── AuthController.php  # /login (GET/POST), /logout
│   │   └── AdminController.php # /admin, /admin/save (protégés)
│   ├── models/
│   │   ├── User.php            # Lecture de la table users
│   │   ├── Project.php         # Lecture de la table projects (inutilisé sur backend+BDD)
│   │   └── settings.php        # [backend+BDD] Store clé/valeur (classe Setting)
│   └── views/
│       ├── layouts/
│       │   ├── header.php      # <head>, loader, header sticky, switch Dev/Photo
│       │   └── footer.php      # Footer, badge statut/EXIF, curseur custom, main.js
│       ├── front/
│       │   ├── home.php        # Page d'accueil : hero + inclusion des partials
│       │   ├── lab.php         # Page Lab : snippets, articles, 2 modales
│       │   ├── legal.php       # Mentions légales
│       │   └── partials/
│       │       ├── about.php   # 01 — Parcours (timeline)
│       │       ├── skills.php  # 02 — Compétences, outils, langues
│       │       ├── projects.php# 03 — Grille de projets + filtre JS
│       │       ├── gallery.php # Galerie photo (portrait/paysage, Unsplash)
│       │       └── contact.php # 05 — Contact + centres d'intérêt
│       └── admin/
│           ├── login.php       # Formulaire de connexion (page autonome)
│           └── dashboard.php   # Back-office à onglets
│
├── database/
│   └── schema.sql              # Création BDD + tables + admin initial
│
├── public/                     # SEUL dossier exposé au web (DocumentRoot)
│   ├── .htaccess               # Front controller : tout vers index.php
│   ├── index.php               # Point d'entrée unique + routeur
│   ├── css/style.css           # CSS compilé et minifié par Tailwind (ne pas éditer)
│   ├── js/
│   │   ├── theme-toggle.js     # Bascule Dev/Photo + animation d'onde
│   │   ├── main.js             # Loader terminal + curseur personnalisé
│   │   └── admin.js            # [backend+BDD] Interactions du dashboard
│   └── assets/
│       ├── videos/animoji.mov  # Avatar animé (Safari, HEVC avec transparence)
│       ├── videos/animoji.webm # Avatar animé (Chrome/Firefox, VP9 avec transparence)
│       ├── images/…            # Images projets/galerie (binaires, non listés)
│       └── uploads/            # [créé à l'exécution] fichiers envoyés via l'admin
│
└── src/
    └── css/input.css           # SOURCE du CSS : tokens, thèmes, animations
```

> 💡 **Le principe clé de cette arborescence** : `app/` contient la logique et n'est **pas accessible par URL** ; `public/` ne contient que ce que le navigateur a le droit de télécharger. Même si quelqu'un tape `/app/config/database.php`, le serveur ne le servira pas (car la racine web est `public/`).

### 2.2 Fichiers racine & configuration

#### `.gitignore`
Exclut `node_modules`, `dist`, logs, fichiers d'éditeur (`.idea`, `.vscode`), `.DS_Store`. C'est le `.gitignore` par défaut d'un projet Vite (`dist-ssr`, `*.local`), réutilisé.
⚠️ Il **n'exclut pas** `public/assets/uploads/` (les images envoyées en local finiraient dans Git) ni un futur `.env`. Voir §6.

#### `.htaccess` (racine)
```apache
RewriteEngine On
RewriteRule ^$ public/ [L]        # "/" → public/
RewriteRule (.*) public/$1 [L]    # "/n'importe-quoi" → public/n'importe-quoi
```
**Pourquoi il existe** : sur un hébergement mutualisé (Hostinger), on ne peut pas toujours choisir le `DocumentRoot`. Ce fichier fait comme si `public/` était la racine. En local avec `php -S … -t public` ou avec le `Dockerfile`, il ne sert à rien (on pointe déjà sur `public/`).

#### `Dockerfile` *(backend+BDD)*
Construit l'image du service `web` :
1. Part de `php:8.3-apache` (PHP + Apache préinstallés).
2. `docker-php-ext-install pdo pdo_mysql` : ajoute le driver MySQL pour PDO (absent de l'image de base).
3. `a2enmod rewrite` : active `mod_rewrite`, sans lequel `public/.htaccess` ne fonctionne pas.
4. Remplace `/var/www/html` par `/var/www/html/public` dans la config Apache → le `DocumentRoot` devient `public/`.

#### `docker-compose.yml`
Décrit 3 services (sur `main`, seulement `db` et `phpmyadmin`) :

| Service | Image | Port hôte → conteneur | Rôle |
|---|---|---|---|
| `web` | construite via `Dockerfile` | `8000 → 80` | Apache + PHP. Le volume `.:/var/www/html` monte le code : une modification est visible sans rebuild. |
| `db` | `mysql:8.0` | `3306 → 3306` | Base `portfolio_db`, mot de passe root `root`. Le volume `./database/schema.sql:/docker-entrypoint-initdb.d/schema.sql` exécute le schéma **au premier démarrage uniquement**. `db_data` rend les données persistantes. |
| `phpmyadmin` | `phpmyadmin/phpmyadmin` | `8080 → 80` | Interface web de la BDD. `PMA_HOST: db` = nom du service MySQL sur le réseau Docker. |

⚠️ `schema.sql` n'est rejoué que si le volume `db_data` est vide. Si vous modifiez le schéma, il faut `docker compose down -v` (supprime les données !) ou exécuter le SQL à la main.

#### `package.json` / `package-lock.json`
```json
"scripts": {
  "dev":   "tailwindcss -i ./src/css/input.css -o ./public/css/style.css --watch",
  "build": "tailwindcss -i ./src/css/input.css -o ./public/css/style.css --minify"
}
```
- `dev` : recompile à chaque modification d'une vue ou du CSS source.
- `build` : version minifiée pour la production.
- Le binaire `tailwindcss` est fourni par `@tailwindcss/cli` (v4). 💡 `@tailwindcss/cli` est dans `dependencies` alors que c'est un outil de build → il devrait être en `devDependencies`.
- `package-lock.json` fige les versions exactes → à commiter (déjà fait), pour que `npm ci` installe la même chose partout.

#### `tailwind.config.js`
Fichier de configuration au format **Tailwind v3** (liste `content`). ⚠️ **En v4, il est ignoré** sauf si `input.css` contient `@config "../../tailwind.config.js";` — ce qui n'est pas le cas. Tailwind v4 **détecte automatiquement** les fichiers source et se configure dans le CSS (`@theme`). Ce fichier peut être supprimé sans effet.

#### `README.md` / `README_DEV.md`
- `README.md` : présentation publique (stack, fonctionnalités, installation, déploiement Hostinger). ⚠️ Il annonce des fonctionnalités **non implémentées** : limitation des tentatives de connexion, redimensionnement/optimisation des images, table de messages de contact. À aligner avec le code.
- `README_DEV.md` : mémo personnel « 3 terminaux » (Docker, Tailwind, `php -S`). ⚠️ Sur `backend+BDD`, le service Docker `web` occupe déjà le port 8000 : lancer aussi `php -S localhost:8000` provoque un conflit de port. Il faut choisir **l'un ou l'autre** (voir §5).

### 2.3 `app/config/database.php`

Deux responsabilités :
1. **Définir les constantes** `DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASS` (vides dans le dépôt).
2. **Fournir `getPDOConnection()`**, qui crée la connexion PDO **une seule fois** par requête (variable `static`) et la renvoie à chaque appel.

Utilisé par : tous les modèles (`User`, `Project`, `Setting`) via `require_once`.

### 2.4 Contrôleurs (`app/controllers/`)

| Fichier | Méthodes | Route(s) | Modèle(s) | Vue(s) |
|---|---|---|---|---|
| `HomeController.php` | `index()` | `/`, `/index.php` | `Setting` | `front/home.php` |
| | `lab()` | `/lab` | `Setting` | `front/lab.php` |
| | `legal()` | `/mentions-legales` | — | `front/legal.php` |
| `AuthController.php` | `showLogin()` | `GET /login` | — | `admin/login.php` |
| | `login()` | `POST /login` | `User` | redirection `/admin` ou `admin/login.php` + `$error` |
| | `logout()` | `/logout` | — | redirection `/login` |
| `AdminController.php` | `__construct()` | (toutes) | — | **garde d'authentification** |
| | `index()` | `/admin` | `Setting` | `admin/dashboard.php` |
| | `save()` | `POST /admin/save` | `Setting` | redirection `/admin` |

Un contrôleur **ne produit pas de HTML lui-même** : il récupère les données (modèle), prépare des variables (`$title`, `$content`…) puis fait `require` de la vue, qui « voit » ces variables car elles sont dans la même portée.

### 2.5 Modèles (`app/models/`)

| Fichier | Classe | Méthodes | Table | Utilisé par |
|---|---|---|---|---|
| `User.php` | `User` | `findByEmail(string $email)` → tableau ou `false` | `users` | `AuthController::login()` |
| `Project.php` | `Project` | `getAll()` trié par `created_at DESC` | `projects` | `main` : `AdminController` ; `backend+BDD` : **personne** |
| `settings.php` | `Setting` | `getAll(): array`, `updateAll(array $data): void` | `settings` | `HomeController`, `AdminController` |

💡 Convention PSR : un fichier par classe **au même nom** → `settings.php` devrait s'appeler `Setting.php`. Sur macOS (système de fichiers insensible à la casse) ça marche ; sur un serveur Linux, un `require 'Setting.php'` échouerait. C'est une source classique de « ça marche chez moi, pas en prod ».

### 2.6 Vues (`app/views/`)

#### Layouts
- **`layouts/header.php`** : ouvre le document (`<!DOCTYPE>`, `<html data-mode="dev">`, `<head>` avec `<title>` dynamique échappé), puis :
  - `#app-loader` : écran « terminal macOS » plein écran, rempli par `main.js` ;
  - calque décoratif `.bg-grid-pattern` ;
  - `#theme-transition-overlay` : cercle de couleur qui s'étend lors du changement de mode ;
  - `<header>` sticky : logo `YannLf3.dev`, nav d'ancres (`/#about`, `/#skills`, `/#projects`, `/#contact`), lien `/lab`, et le switch `#toggle-dev` / `#toggle-photo` ;
  - charge `theme-toggle.js` **à la fin du header** (les boutons existent donc déjà dans le DOM au moment de l'exécution).
- **`layouts/footer.php`** : footer (copyright, liens Mentions légales et **ADMIN**), badge fixe « status: 200 OK | branch: main » (mode Dev) ou « 1/1000s • f/1.8 • ISO 100 » (mode Photo), `#custom-cursor` (deux variantes), puis charge `main.js`. Il **ne ferme pas** `</body></html>` (le navigateur le tolère, mais c'est à corriger).

#### Front
- **`front/home.php`** : inclut le header, affiche le **hero** (badge de disponibilité, nom découpé prénom/nom, intro Dev et intro Photo, localisation/statut, avatar image **ou** vidéo animoji), puis inclut dans l'ordre `about`, `skills`, `projects`, `gallery`, `contact`, et le footer.
- **`front/partials/about.php`** : section `#about`, titre différent selon le mode, texte `parcours_intro`, **timeline** bouclée sur `$content['parcours']` (période, type, titre, détail).
- **`front/partials/skills.php`** : section `#skills`. `skills_tech` et `skills_tools` sont des chaînes « a, b, c » découpées par `explode(',')` ; la liste technique est affichée **deux fois** dans un bandeau `.animate-marquee` (défilement infini) ; `langues` alimente des barres de progression (`style="width: X%"`, avec `intval()`).
- **`front/partials/projects.php`** : section `#projects`. Boutons de filtre générés depuis `project_cat_1..3`, grille de cartes depuis `$content['projects']` (numéro `01`, `02`…, image lazy, badge meta, pastille catégorie, tags), et un **script inline** de filtrage.
- **`front/partials/gallery.php`** : galerie depuis `$content['photos']`. Priorité de la source : `url` → sinon image Unsplash construite depuis `unsplash_id` → sinon image locale par défaut. `format` (`portrait`/`landscape`) change la taille de la tuile.
- **`front/partials/contact.php`** : section `#contact` : titre/sous-titre, liste de liens depuis `$content['contacts']` (`target="_blank"` si l'URL commence par `http`), et tags `interests`.
- **`front/lab.php`** : page autonome (inclut header/footer) : grille de **snippets**, grille d'**articles**, modale **console** (onglets HTML/CSS/JS) et modale **lecture d'article**, avec leur script inline.
- **`front/legal.php`** : mentions légales (contenu statique).

#### Admin
- **`admin/login.php`** : page HTML **autonome** (n'utilise pas le layout), formulaire `POST /login`, affiche `$error` si défini, re-remplit l'email saisi (échappé).
- **`admin/dashboard.php`** *(backend+BDD)* : page autonome qui charge `admin.js` (`defer`), lien `/logout`, **7 onglets** (`data-target` = `dispo`, `parcours`, `skills`, `projects`, `galerie`, `contact`, `lab`) et **un seul** `<form id="admin-form" action="/admin/save" method="POST" enctype="multipart/form-data">` qui englobe tous les onglets. Un seul bouton « enregistrer » sauvegarde donc **tout** le site.

### 2.7 `database/schema.sql`

Crée `portfolio_db` (utf8mb4) puis :

| Table | Colonnes | Rôle |
|---|---|---|
| `users` | `id` PK auto, `email` UNIQUE, `password` (hash), `created_at` | Comptes admin |
| `projects` | `id`, `title`, `slug` UNIQUE, `description`, `image`, `link`, `created_at`, `type`, `category`, `tag` | Modèle relationnel initial — **inutilisé** sur `backend+BDD` |
| `settings` *(backend+BDD)* | `setting_key` VARCHAR(100) **PK**, `setting_value` LONGTEXT | Tout le contenu éditable |

Insère l'admin `admin@portfolio.fr`. ⚠️ Sur `backend+BDD`, la valeur est `'admin'` en clair alors que le commentaire au-dessus affirme qu'elle est hachée en bcrypt.

### 2.8 `public/`

| Fichier | Rôle | Se connecte à |
|---|---|---|
| `.htaccess` | Si le fichier/dossier demandé n'existe pas physiquement → réécrit vers `index.php` (en conservant la query string, `QSA`) | Apache `mod_rewrite` → `index.php` |
| `index.php` | **Front controller** : démarre la session, charge les 3 contrôleurs, lit le chemin de l'URL et la méthode HTTP, `switch` vers la bonne méthode | Tous les contrôleurs |
| `css/style.css` | Sortie de Tailwind, **une seule ligne minifiée**. Ne jamais l'éditer à la main : il est écrasé à chaque build | Chargé par `header.php`, `login.php`, `dashboard.php` |
| `js/theme-toggle.js` | Écoute les 2 boutons du switch, change `data-mode`, gère les classes actives et l'animation | `header.php` |
| `js/main.js` | Loader (une fois par session) + curseur personnalisé | `footer.php` |
| `js/admin.js` | Onglets, suppression d'éléments, ajout d'éléments via templates HTML | `dashboard.php` |
| `assets/videos/animoji.*` | Avatar vidéo en 2 formats : `.mov` HEVC (Safari) et `.webm` VP9 (autres) — le navigateur prend la première `<source>` qu'il sait lire | `home.php` |
| `assets/uploads/` | Créé par `AdminController::save()` si absent | Référencé ensuite dans `settings` |

### 2.9 `src/css/input.css`

**Seule source de style** du projet. Contient, dans l'ordre :
1. Import des Google Fonts (Fraunces, Inter, JetBrains Mono).
2. `@import "tailwindcss";`
3. `@theme inline { … }` : déclare les **tokens Tailwind** (couleurs, polices, tailles, graisses) qui génèrent les utilitaires `bg-accent`, `text-foreground`, `font-display`, etc.
4. `@layer base { :root {…} .dark {…} .light {…} [data-mode='dev'] {…} [data-mode='photo'] {…} }` : les **valeurs** de ces tokens selon le thème.
5. CSS « à la main » : overlay de transition, grille de fond, affichage conditionnel `.mode-dev-content`/`.mode-photo-content`, animation `marquee`, `.section-divider`, gestion du curseur custom, curseur clignotant du loader.

Détail complet en §4.6.

### 2.10 Fichier absent : `.env.example`

Il **n'existe pas** dans le dépôt : la configuration est codée en dur dans `database.php`. C'est justement ce qui a conduit à vider les constantes avant de pousser. La §5.2 propose un `.env.example` et le code pour le lire.

---

## 3. 🛠️ Architecture technique & fonctionnement interne

### 3.1 Vue globale

Le projet suit une architecture **MVC « maison »** avec un **Front Controller** : toutes les requêtes passent par un seul fichier (`public/index.php`) qui décide quel contrôleur appeler.

```mermaid
flowchart LR
    subgraph Client["Navigateur"]
        B["HTML + style.css"]
        JS["theme-toggle.js / main.js / admin.js"]
    end

    subgraph Serveur["Apache + PHP 8.3"]
        HT["public/.htaccess<br/>mod_rewrite"]
        IDX["public/index.php<br/>Front Controller + routeur"]
        subgraph C["Contrôleurs"]
            HC["HomeController"]
            AC["AuthController"]
            ADC["AdminController"]
        end
        subgraph M["Modèles"]
            ST["Setting"]
            US["User"]
            PR["Project (inutilisé)"]
        end
        subgraph V["Vues"]
            LAY["layouts/header + footer"]
            FR["front/* + partials/*"]
            ADM["admin/login + dashboard"]
        end
        CFG["config/database.php<br/>getPDOConnection()"]
        UP[("public/assets/uploads/")]
    end

    DB[("MySQL 8<br/>portfolio_db<br/>users / settings / projects")]

    B -- "requête HTTP" --> HT --> IDX
    IDX --> HC & AC & ADC
    HC --> ST
    ADC --> ST
    AC --> US
    ST & US & PR --> CFG --> DB
    ADC -- "move_uploaded_file" --> UP
    HC --> FR
    FR --> LAY
    AC --> ADM
    ADC --> ADM
    V -- "HTML généré" --> B
    JS -. "manipule le DOM" .-> B
```

**Point essentiel pour comprendre le projet** : il n'y a **aucun appel API / `fetch()`**. Tout le HTML est produit côté serveur (rendu serveur classique), et le JavaScript ne fait que de la manipulation locale du DOM (thème, filtres, modales, formulaires dynamiques). Chaque sauvegarde admin est un **POST de formulaire classique** suivi d'une redirection.

### 3.2 Cycle de vie d'une requête publique : `GET /`

```mermaid
sequenceDiagram
    autonumber
    participant N as Navigateur
    participant A as Apache (.htaccess)
    participant I as public/index.php
    participant H as HomeController
    participant S as Setting (modèle)
    participant P as PDO / MySQL
    participant V as Vues PHP

    N->>A: GET /
    A->>A: "/" n'est pas un fichier → réécrit vers index.php
    A->>I: exécute index.php
    I->>I: session_start()<br/>require des 3 contrôleurs
    I->>I: parse_url(REQUEST_URI) = "/"
    I->>H: (new HomeController())->index()
    H->>S: Setting::getAll()
    S->>P: getPDOConnection() (connexion créée 1 fois)
    S->>P: SELECT setting_key, setting_value FROM settings
    P-->>S: lignes clé/valeur
    S->>S: json_decode des valeurs commençant par [ ou {
    S-->>H: $content (tableau associatif)
    H->>H: $title = "Yann Le Flohic | …"
    H->>V: require home.php
    V->>V: require header.php → hero → 5 partials → footer.php<br/>chaque valeur : $content['clé'] ?? 'défaut'
    V-->>N: HTML complet (200)
    N->>N: charge style.css, theme-toggle.js, main.js
    N->>N: DOMContentLoaded → loader, curseur, filtres
```

Étapes clés expliquées :

1. **Réécriture d'URL** : `/` n'existe pas en tant que fichier dans `public/`, donc `.htaccess` sert `index.php`. Une requête vers `/css/style.css` existe physiquement → servie directement **sans passer par PHP** (rapide).
2. **Routage** : `parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH)` extrait uniquement le chemin (sans `?query`). Donc `/lab?x=1` → `/lab`.
3. **Données** : un seul `SELECT` récupère tout le contenu du site. Avec quelques dizaines de clés, c'est très rapide.
4. **Rendu** : les vues sont du PHP qui écrit du HTML. Les variables `$content` et `$title` définies dans le contrôleur sont visibles dans les fichiers `require`s.

### 3.3 Cycle de vie de l'authentification

```mermaid
sequenceDiagram
    autonumber
    participant N as Navigateur
    participant I as index.php
    participant AU as AuthController
    participant U as User
    participant DB as MySQL
    participant AD as AdminController

    N->>I: GET /login
    I->>AU: showLogin()
    AU-->>N: login.php (formulaire)
    N->>I: POST /login (email, password)
    I->>AU: login()
    AU->>U: findByEmail(email)
    U->>DB: SELECT * FROM users WHERE email = :email (requête préparée)
    DB-->>U: ligne ou false
    AU->>AU: password_verify(password, hash)
    alt identifiants valides
        AU->>AU: $_SESSION['admin_logged_in'] = true (+ id, email)
        AU-->>N: 302 Location: /admin
        N->>I: GET /admin (cookie PHPSESSID)
        I->>AD: new AdminController() → __construct vérifie la session
        AD-->>N: dashboard.php
    else invalides
        AU-->>N: login.php + "Identifiants incorrects."
    end
```

**Comment la session fonctionne** : `session_start()` (en tête d'`index.php`) envoie au navigateur un cookie `PHPSESSID`. Le serveur stocke `$_SESSION` dans un fichier associé à cet identifiant. Aux requêtes suivantes, le cookie est renvoyé et PHP recharge `$_SESSION`. Tant que `$_SESSION['admin_logged_in'] === true`, le constructeur d'`AdminController` laisse passer.

**Protection des routes admin** : elle est placée dans le **constructeur** d'`AdminController`. Comme chaque route admin fait `new AdminController()`, **aucune méthode admin ne peut s'exécuter sans être connecté** — c'est un bon pattern, car on ne peut pas « oublier » la vérification en ajoutant une méthode.

### 3.4 Cycle de vie d'une sauvegarde admin : `POST /admin/save`

```mermaid
sequenceDiagram
    autonumber
    participant N as Navigateur (dashboard)
    participant J as admin.js
    participant I as index.php
    participant AD as AdminController
    participant FS as public/assets/uploads
    participant S as Setting
    participant DB as MySQL

    N->>J: clic "Ajouter un projet"
    J->>N: insère un bloc HTML projects[N][…]
    N->>J: clic "SUPPRIMER" + confirm()
    J->>N: retire le bloc du DOM
    N->>I: submit → POST multipart/form-data
    I->>AD: __construct (garde) puis save()
    AD->>FS: mkdir si absent
    AD->>FS: move_uploaded_file (avatar, images projets, photos)
    AD->>AD: réécrit $_POST[…] avec le chemin /assets/uploads/…
    AD->>S: Setting::updateAll($_POST)
    loop pour chaque clé de $_POST
        S->>S: si tableau → json_encode(array_values(...))
        S->>DB: INSERT … ON DUPLICATE KEY UPDATE
    end
    AD-->>N: 302 Location: /admin
    N->>I: GET /admin → formulaire re-rempli avec les nouvelles valeurs
```

Ce pattern **POST → Redirect → GET** (PRG) est une bonne pratique : si l'utilisateur rafraîchit la page après avoir sauvegardé, le navigateur ne renvoie pas le formulaire une deuxième fois.

### 3.5 Modèle de données : store clé/valeur + JSON

La branche `backend+BDD` a abandonné le modèle relationnel (`projects`) au profit d'**une seule table clé/valeur**.

```mermaid
erDiagram
    users {
        INT id PK
        VARCHAR email UK
        VARCHAR password "hash bcrypt attendu"
        DATETIME created_at
    }
    settings {
        VARCHAR setting_key PK
        LONGTEXT setting_value "texte simple OU JSON"
    }
    projects {
        INT id PK
        VARCHAR title
        VARCHAR slug UK
        TEXT description
        VARCHAR image
        VARCHAR link
        VARCHAR category
    }
```

Exemple de contenu de `settings` après une sauvegarde :

| `setting_key` | `setting_value` |
|---|---|
| `hero_name` | `Yann Le Flohic` |
| `dispo_text` | `Disponible pour un stage · 8-12 semaines` |
| `skills_tech` | `HTML / CSS, JavaScript, React, PHP, SQL` |
| `projects` | `[{"title":"Barcelona Feel Good Tours","meta":"Client · Full-Stack","category":"Professionnel","description":"…","image":"/assets/uploads/1727…_proj_barcelona.webp","link":"https://…","tags":"PHP / MYSQL, HTML / CSS / JS","id":""}]` |
| `parcours` | `[{"period":"2025 — ACTUEL","type":"FORMATION","title":"BUT MMI","detail":"…"}]` |

**Liste complète des clés** utilisées (formulaire du dashboard) :

| Onglet | Clés simples | Clés « liste » (JSON) |
|---|---|---|
| Dispo / Hero | `dispo_text`, `hero_name`, `hero_avatar`, `hero_dev`, `hero_photo`, `location`, `status` | — |
| Parcours | `parcours_intro` | `parcours[] {period, type, title, detail}` |
| Compétences | `skills_tech`, `skills_tools` | `langues[] {name, level, percent}` |
| Projets | `project_cat_1`, `project_cat_2`, `project_cat_3` | `projects[] {id, title, meta, description, image, link, category, tags}` |
| Galerie | — | `photos[] {url, unsplash_id, legend, alt, format}` |
| Contact | `contact_title`, `contact_subtitle`, `interests` | `contacts[] {label, value, href}` |
| Lab | — | `snippets[] {title, category, badge, html, css, js}`, `articles[] {title, meta, content}` |

**Pourquoi ce choix ?** (avantages / limites, à connaître pour le justifier à l'oral)

| ✅ Avantages | ❌ Limites |
|---|---|
| Une seule table, un seul modèle, un seul formulaire | Impossible de requêter en SQL (« les projets de catégorie X ») |
| Ajouter un champ = ajouter un `<input name="…">`, **aucune migration** | Pas de contraintes (types, NOT NULL, unicité) sur le contenu des listes |
| Parfait pour un site mono-auteur avec peu de contenu | Sauvegarder = réécrire **tout** le contenu à chaque fois |
| | Aucune validation côté serveur : n'importe quelle clé POST est enregistrée |

C'est une variante simplifiée du pattern **EAV / options** qu'utilise WordPress (`wp_options`). Pour un portfolio, c'est un compromis raisonnable.

### 3.6 Mécanismes côté client

#### Gestion de l'état de thème (Dev / Photo)

L'état tient dans **un seul attribut** : `<html data-mode="dev|photo">`. Tout le reste en découle en CSS, sans JavaScript supplémentaire.

```mermaid
flowchart TD
    A["Clic #toggle-photo"] --> B["overlay.classList.add('active')<br/>→ clip-path: circle 0% → 150%"]
    A --> C["documentElement.setAttribute('data-mode','photo')"]
    A --> D["Échange des classes actives<br/>entre les 2 boutons"]
    C --> E["CSS [data-mode='photo'] redéfinit<br/>--accent, --background…"]
    E --> F["Tous les bg-accent, text-accent<br/>changent de couleur instantanément"]
    C --> G["Variantes [html[data-mode='photo']_&]:hidden/inline<br/>affichent/masquent textes et curseur"]
    B --> H["setTimeout 500 ms → opacity 0"]
    H --> I["setTimeout 300 ms → retire .active<br/>(overlay revient à 0% invisible)"]
```

⚠️ L'état **n'est pas persisté** : un rechargement de page ou un clic vers `/lab` revient en mode Dev (le `data-mode="dev"` est codé en dur dans `header.php`). Correction en §6.

#### Stockage côté client
- `sessionStorage['portfolio_loaded']` : mémorise que le loader a déjà été joué **pendant l'onglet courant** (il réapparaît dans un nouvel onglet). C'est le seul stockage navigateur du projet.
- Aucune donnée n'est gardée en `localStorage` ni en cookie applicatif (hors cookie de session PHP).

#### Logique événementielle globale

```mermaid
flowchart LR
    subgraph Front["Pages publiques"]
        DCL1["DOMContentLoaded"] --> L["main.js : loader<br/>(si pas en sessionStorage)"]
        DCL1 --> CU["main.js : curseur<br/>mousemove / mouseleave<br/>mouseenter sur a, button…"]
        DCL1 --> FI["projects.php : filtre<br/>click .filter-btn"]
        DCL1 --> MO["lab.php : modales<br/>click .open-*-modal / .close-modal<br/>keydown Escape"]
        TT["theme-toggle.js<br/>(exécuté immédiatement)"] --> CLK["click #toggle-dev / #toggle-photo"]
    end
    subgraph Admin["Dashboard"]
        DCL2["DOMContentLoaded"] --> TAB["click .tab-btn → affiche #data-target"]
        DCL2 --> ADD["click #add-*-btn → insertAdjacentHTML"]
        DCL2 --> DEL["click délégué sur document<br/>.remove-item-btn → closest(.xxx-item).remove()"]
        DCL2 --> SUB["submit #admin-form<br/>(copie WYSIWYG — code mort)"]
    end
```

### 3.7 Sécurité : ce qui est en place et ce qui manque

| Mesure | Présente ? | Où |
|---|---|---|
| Requêtes préparées PDO (anti-injection SQL) | ✅ | `User::findByEmail`, `Setting::updateAll` (les autres requêtes n'ont aucun paramètre) |
| Hachage des mots de passe (`password_verify`) | ✅ côté code / ⚠️ côté données (`'admin'` en clair) | `AuthController`, `schema.sql` |
| Échappement HTML en sortie (anti-XSS) | ✅ presque partout via `htmlspecialchars()` | vues |
| Garde d'accès admin | ✅ | `AdminController::__construct` |
| Code applicatif hors du web root | ✅ | structure `app/` vs `public/` |
| Pattern PRG | ✅ | `save()` |
| Jeton CSRF | ❌ | — |
| Régénération d'ID de session au login | ❌ | — |
| Limitation des tentatives de connexion | ❌ (annoncée dans le README) | — |
| Validation des uploads (type, taille, extension) | ❌ | `AdminController::save` |
| Liste blanche des clés sauvegardées | ❌ | `Setting::updateAll` |
| Secrets hors du code (`.env`) | ❌ | `database.php` |
| Masquage des erreurs en production | ❌ (`die($e->getMessage())`) | `database.php` |

---

## 4. 🔍 Dissection & anatomie du code

### 4.1 Le routeur — `public/index.php`

```php
<?php
session_start();                    // (1) Toujours AVANT tout echo : envoie un en-tête Set-Cookie

require_once __DIR__ . '/../app/controllers/HomeController.php';   // (2) Chargement manuel
require_once __DIR__ . '/../app/controllers/AuthController.php';   //     (pas d'autoloader)
require_once __DIR__ . '/../app/controllers/AdminController.php';

$url    = parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH);        // (3) "/lab?x=1" → "/lab"
$method = $_SERVER['REQUEST_METHOD'];                              //     "GET" ou "POST"

switch ($url) {                                                    // (4) Table de routage
    case '/':
    case '/index.php':                                             //     2 URL → même action (fall-through)
        (new HomeController())->index();                           // (5) instanciation + appel en 1 ligne
        break;
    // …
    case '/login':
        if ($method === 'POST') {                                  // (6) Même URL, 2 comportements
            (new AuthController())->login();                       //     selon la méthode HTTP
        } else {
            (new AuthController())->showLogin();
        }
        break;
    case '/admin/save':
        if ($method === 'POST') {
            (new AdminController())->save();
        } else {
            header('Location: /admin');                            // (7) GET interdit → redirection
            exit;
        }
        break;
    default:
        http_response_code(404);                                   // (8) Vrai code HTTP 404
        echo "404 - Page non trouvée";
        break;
}
```

**À retenir**
- `__DIR__` = dossier du fichier courant → chemins robustes, quel que soit le dossier depuis lequel PHP est lancé.
- `(new X())->méthode()` : syntaxe PHP ≥ 5.4 pour appeler une méthode sur un objet tout juste créé.
- `header('Location: …')` doit être suivi d'`exit;` sinon le script **continue à s'exécuter** après la redirection.
- 💡 Limite : pas de routes à paramètres (`/projet/{slug}`). Pour cela il faudrait remplacer le `switch` par un tableau de routes + `preg_match` (voir §6.1).

### 4.2 La connexion BDD — `app/config/database.php`

```php
function getPDOConnection()
{
    static $pdo = null;              // (1) "static" dans une fonction : la variable SURVIT
                                     //     entre les appels (mais pas entre deux requêtes HTTP)
    if ($pdo === null) {             // (2) Premier appel seulement → on se connecte
        try {
            $dsn = "mysql:host=" . DB_HOST . ";dbname=" . DB_NAME . ";charset=utf8mb4";
            //       ^ DSN = "Data Source Name" : type de BDD + hôte + base + encodage
            //         utf8mb4 = vrai UTF-8 (emojis compris), à préférer à "utf8"
            $pdo = new PDO($dsn, DB_USER, DB_PASS, [
                PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,   // (3) Erreur SQL = exception
                PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC // (4) Lignes = tableaux ['col' => val]
            ]);
        } catch (PDOException $e) {
            die("Erreur de connexion à la base de données : " . $e->getMessage()); // (5) ⚠️
        }
    }
    return $pdo;                     // (6) Appels suivants : même objet PDO réutilisé
}
```

- Pattern : **singleton fonctionnel** (lazy + cache). `User`, `Setting`… partagent la même connexion au lieu d'en ouvrir une par requête SQL.
- (4) explique pourquoi le code `is_array($user) ? $user['x'] : $user->x` d'`AuthController` est superflu : avec `FETCH_ASSOC`, `fetch()` renvoie **toujours** un tableau (ou `false`).
- ⚠️ (5) affiche le message d'erreur brut au visiteur : il peut révéler l'hôte ou l'utilisateur MySQL. En production, il faut logguer (`error_log`) et afficher un message générique.

### 4.3 Le modèle `Setting` — `app/models/settings.php`

#### `getAll()` : lecture + décodage automatique du JSON

```php
public static function getAll(): array
{
    $db = getPDOConnection();
    $stmt = $db->query("SELECT setting_key, setting_value FROM settings"); // query() suffit : aucun paramètre
    $results = $stmt->fetchAll();

    $settings = [];
    foreach ($results as $row) {
        $key = $row['setting_key'];
        $val = $row['setting_value'];

        // Heuristique : une valeur qui commence par [ ou { est probablement du JSON
        if (is_string($val) && (str_starts_with(trim($val), '[') || str_starts_with(trim($val), '{'))) {
            $decoded = json_decode($val, true);            // true → tableaux associatifs (pas d'objets)
            $settings[$key] = (json_last_error() === JSON_ERROR_NONE && is_array($decoded))
                ? $decoded                                  // JSON valide → tableau PHP
                : $val;                                     // sinon on garde la chaîne brute
        } else {
            $settings[$key] = $val;
        }
    }
    return $settings;   // ['hero_name' => 'Yann…', 'projects' => [[...], [...]], …]
}
```

- `static` : on appelle `Setting::getAll()` sans créer d'objet. Le modèle agit comme une **passerelle vers la table** (*Table Data Gateway*).
- `str_starts_with()` n'existe qu'à partir de **PHP 8.0** → c'est ce qui impose PHP 8.
- Conséquence : `HomeController::lab()` et `lab.php` refont un `json_decode` « au cas où » (`if (is_string($snippets))`) — c'est de la **défense en double**, inutile mais sans danger.
- Cas limite : un texte simple qui commencerait par `[` (ex. `[Nouveau] Disponible…`) et qui ne serait pas du JSON valide reste bien une chaîne grâce au test `json_last_error()`. Bien pensé.

#### `updateAll()` : upsert en boucle

```php
public static function updateAll(array $data): void
{
    $db = getPDOConnection();

    // (1) Requête préparée UNE fois, exécutée N fois (plus rapide et sûr)
    $stmt = $db->prepare("
        INSERT INTO settings (setting_key, setting_value)
        VALUES (:key, :value)
        ON DUPLICATE KEY UPDATE setting_value = :value
    ");
    // (2) "Upsert" MySQL : si setting_key (PK) existe déjà → UPDATE, sinon → INSERT

    foreach ($data as $key => $value) {
        if (is_array($value)) {
            // (3) array_values() ré-indexe : [0=>…, 3=>…, 7=>…] devient [0=>…, 1=>…, 2=>…]
            //     → json_encode produit un TABLEAU JSON [...] et non un objet {"0":…,"3":…}
            $value = json_encode(array_values($value), JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES);
            //     UNESCAPED_UNICODE : "é" reste "é" (et pas "é") → lisible dans phpMyAdmin
            //     UNESCAPED_SLASHES : "/assets/…" reste tel quel (et pas "\/assets\/…")
        }
        $stmt->execute(['key' => $key, 'value' => (string)$value]);
    }
}
```

⚠️ **Trois limites importantes**
1. **Pas de transaction** : si l'enregistrement plante à la 10ᵉ clé, les 9 premières sont déjà écrites → état incohérent. 💡 Entourer la boucle de `$db->beginTransaction()` / `$db->commit()` (et `rollBack()` dans un `catch`).
2. **Aucune liste blanche** : toute clé envoyée en POST est enregistrée (y compris une clé inventée via les DevTools). Risque limité puisque réservé à l'admin, mais c'est une faille de type *mass assignment*.
3. **Placeholder `:value` utilisé deux fois** : cela fonctionne ici car PDO MySQL émule les requêtes préparées par défaut ; avec `PDO::ATTR_EMULATE_PREPARES => false`, cela lèverait une erreur. 💡 Plus robuste : `ON DUPLICATE KEY UPDATE setting_value = VALUES(setting_value)`.

### 4.4 Les contrôleurs

#### `AuthController::login()`

```php
public function login(): void
{
    $email    = trim($_POST['email'] ?? '');     // ?? '' : évite un warning si le champ manque
    $password = trim($_POST['password'] ?? '');  // ⚠️ trim() sur un mot de passe : " abc" devient "abc".
                                                  //    À éviter (un espace peut faire partie du mot de passe).

    $user = User::findByEmail($email);           // tableau ou false
    $dbPassword = is_array($user) ? $user['password'] : ($user->password ?? null);

    if ($user && $dbPassword && password_verify($password, $dbPassword)) {
        // password_verify() re-hache le mot de passe saisi avec le sel contenu dans le hash
        // et compare en temps constant. Ne JAMAIS comparer avec == ou md5().
        $_SESSION['admin_logged_in'] = true;
        $_SESSION['admin_id']    = …;
        $_SESSION['admin_email'] = …;
        header('Location: /admin');
        exit;
    } else {
        $error = "Identifiants incorrects.";    // Message volontairement vague : ne dit pas si
        require_once __DIR__ . '/../views/admin/login.php'; // c'est l'email OU le mot de passe (bonne pratique)
    }
}
```

💡 Ajout recommandé juste avant `$_SESSION['admin_logged_in'] = true;` :
```php
session_regenerate_id(true); // nouvel identifiant de session → bloque la "fixation de session"
```

`logout()` fait `unset` + `session_destroy()`. 💡 Pour être complet, supprimer aussi le cookie : `setcookie(session_name(), '', time() - 3600, '/');`.

#### `AdminController::save()` — la gestion des uploads

Pour comprendre ce code, il faut connaître la **forme particulière de `$_FILES`** pour un champ tableau `name="projects_image_file[2]"` :

```php
$_FILES['projects_image_file'] = [
    'name'     => [2 => 'barcelona.webp'],   // nom d'origine (fourni par le client → non fiable)
    'type'     => [2 => 'image/webp'],       // type MIME déclaré par le client → non fiable
    'tmp_name' => [2 => '/tmp/phpA1b2C3'],   // fichier temporaire sur le serveur
    'error'    => [2 => 0],                  // UPLOAD_ERR_OK = 0
    'size'     => [2 => 184320],
];
```
PHP regroupe par **propriété**, puis par **index**. D'où le code :

```php
foreach ($_FILES['projects_image_file']['tmp_name'] as $idx => $tmpName) {
    if (!empty($tmpName)) {                                   // un fichier a bien été choisi
        $filename = time() . '_proj_' . basename($_FILES['projects_image_file']['name'][$idx]);
        //          ^ préfixe timestamp pour limiter les collisions de noms
        //                         ^ basename() retire un éventuel chemin "../../"
        move_uploaded_file($tmpName, $uploadDir . $filename); // déplace depuis /tmp
        $_POST['projects'][$idx]['image'] = '/assets/uploads/' . $filename;
        //  ^ astuce : on injecte le chemin dans $_POST au même index $idx,
        //    ce qui écrase l'URL texte du même projet → l'upload est prioritaire
    }
}
```

Le lien entre l'image et son projet repose donc sur le **même index** dans `projects[idx]` et `projects_image_file[idx]` — d'où l'importance du bug d'index décrit en §4.8.

⚠️ **Faille critique** : ni l'extension, ni le contenu, ni la taille ne sont vérifiés. Un fichier `shell.php` serait déplacé dans `public/assets/uploads/` puis exécuté en visitant `/assets/uploads/1727…_proj_shell.php`. Même si seul l'admin peut uploader, un vol de session ou un mot de passe faible suffirait à compromettre tout le serveur. Correctif complet en §6.3.

Autres remarques : `mkdir(…, 0777, …)` donne tous les droits à tous les utilisateurs du système (💡 `0755`) ; `move_uploaded_file()` n'est pas vérifié (retourne `false` en cas d'échec) ; le `if ($_SERVER['REQUEST_METHOD'] === 'POST')` est redondant avec le routeur.

### 4.5 Les vues : le pattern « valeur BDD ou défaut »

Toutes les vues front suivent le même schéma :

```php
<!-- Valeur simple -->
<span><?= htmlspecialchars($content['dispo_text'] ?? 'Disponible pour un stage · 8-12 semaines') ?></span>
<!--      │                  │                    │
          │                  │                    └─ ?? : "null coalescing" → valeur par défaut si la clé
          │                  │                       n'existe pas (base vide, première installation)
          │                  └─ donnée venant de Setting::getAll()
          └─ transforme < > & " ' en entités HTML → un "<script>" saisi dans l'admin s'affiche
             comme du texte au lieu de s'exécuter  -->

<!-- Texte multiligne : l'ORDRE compte -->
<p><?= nl2br(htmlspecialchars($content['hero_dev'] ?? '…')) ?></p>
<!-- On échappe D'ABORD, puis nl2br() ajoute des <br> : les <br> ajoutés ne sont pas échappés,
     mais le contenu utilisateur l'est. L'inverse casserait les <br>. -->

<!-- Liste JSON -->
<?php
$parcoursList = $content['parcours'] ?? [ /* 3 étapes par défaut en dur */ ];
foreach ($parcoursList as $item): ?>
    <h3><?= htmlspecialchars($item['title'] ?? '') ?></h3>
<?php endforeach; ?>
<!-- Syntaxe alternative "foreach (): … endforeach;" : plus lisible au milieu du HTML que des { } -->
```

**Traitements de chaînes à connaître**

```php
// home.php — séparer prénom et nom pour les styler différemment
$nameParts = explode(' ', 'Yann Le Flohic', 2); // limite 2 → ['Yann', 'Le Flohic'] (pas 3 morceaux)

// skills.php / contact.php / projects.php — chaîne "a, b, c" → tableau propre
$tags = array_map('trim', explode(',', $project['tags'])); // ['PHP / MYSQL', 'HTML / CSS / JS']

// projects.php — numérotation sur 2 chiffres
$num = sprintf('%02d', $index + 1); // 0 → "01", 9 → "10"

// projects.php / contact.php — lien externe → nouvel onglet sécurisé
$isExternal = str_starts_with($linkUrl, 'http');
// rel="noopener noreferrer" empêche la page ouverte d'accéder à window.opener (tabnabbing)

// home.php — image OU vidéo selon l'extension
if (!empty($avatar) && preg_match('/\.(png|jpg|jpeg|webp)$/i', $avatar)) { /* <img> */ }
else { /* <video autoplay loop muted playsinline> avec 2 <source> */ }
// muted + playsinline sont OBLIGATOIRES pour l'autoplay sur iOS Safari
```

**Limite de `htmlspecialchars` sur les liens** : il empêche de sortir de l'attribut, mais pas une URL `javascript:alert(1)` saisie dans le champ `href` d'un contact ou `link` d'un projet. 💡 Valider le schéma :
```php
function safeUrl(string $url): string {
    $scheme = strtolower(parse_url($url, PHP_URL_SCHEME) ?? '');
    return in_array($scheme, ['http', 'https', 'mailto', 'tel', ''], true) ? $url : '#';
}
```

### 4.6 Le système de design — `src/css/input.css`

#### Architecture en 3 niveaux de tokens

```text
Niveau 1 — PRIMITIVES        Niveau 2 — SÉMANTIQUES        Niveau 3 — UTILITAIRES TAILWIND
(valeurs brutes)             (rôle dans l'interface)       (classes utilisées dans le HTML)

--clr-dev-accent      ─┐
--clr-photo-accent    ─┼──►  --accent  ───────────────►   --color-accent ──► bg-accent, text-accent,
                       │     (change selon data-mode)                        border-accent, shadow-accent/20…
--clr-dark-ground     ─┼──►  --background ─────────────►  --color-background ──► bg-background
--clr-photo-ground    ─┘
```

1. **Primitives** (`:root`) : la palette en **OKLCH** — `oklch(L C H)` = luminosité (0→1), chroma/saturation (0→~0.4), teinte en degrés. Avantage : à L égal, deux couleurs ont vraiment la **même luminosité perçue**, ce qui rend les variantes et le contraste prévisibles (contrairement au HSL).
2. **Sémantiques** (`--background`, `--accent`, `--foreground`…) : décrivent un **rôle**. Les sélecteurs `.light`, `.dark`, `[data-mode='dev']`, `[data-mode='photo']` réassignent ces variables.
3. **`@theme inline`** : spécifique à Tailwind v4. Chaque variable `--color-xxx` génère les utilitaires `bg-xxx`, `text-xxx`, `border-xxx`… Le mot-clé **`inline`** fait que Tailwind écrit `var(--accent)` directement dans la classe, au lieu de figer la valeur → quand `data-mode` change, **toutes les classes suivent** sans recompiler.

C'est l'équivalent Tailwind du pattern **design tokens** utilisé dans Figma (variables primitives → sémantiques).

#### Le variant arbitraire `[html[data-mode='photo']_&]:…`

Très utilisé dans les vues, il mérite une explication :

```html
<span class="text-accent [html[data-mode='photo']_&]:text-amber-400">
```
Tailwind remplace `&` par la classe générée et `_` par un espace, ce qui produit :
```css
html[data-mode='photo'] .\[html\[data-mode\=\'photo\'\]_\&\]\:text-amber-400 { color: var(--color-amber-400); }
```
→ « applique `text-amber-400` quand un ancêtre `<html>` a `data-mode="photo"` ». Paire typique pour afficher un contenu selon le mode :
```html
<span class="[html[data-mode='photo']_&]:hidden">Texte Dev</span>
<span class="hidden [html[data-mode='photo']_&]:inline">Texte Photo</span>
```
💡 On pourrait simplifier toutes ces classes en déclarant un variant personnalisé dans `input.css` :
```css
@custom-variant photo (&:where([data-mode="photo"], [data-mode="photo"] *));
```
puis écrire `photo:text-amber-400`, `photo:hidden`. Même résultat, beaucoup plus lisible.

⚠️ Incohérence : certaines vues forcent `text-amber-400` en mode photo **en plus** du token `--accent` qui passe déjà à l'ambre (`--clr-photo-accent`). Le token suffit ; les variantes en dur font doublon.

#### Les blocs CSS « à la main »

```css
/* Onde de transition : un cercle part du bouton (≈ coin haut-droit) */
#theme-transition-overlay {
    clip-path: circle(0% at calc(100% - 120px) 35px);   /* cercle de rayon 0 = invisible */
    background-color: var(--accent);                    /* couleur du NOUVEAU mode (déjà appliqué) */
    opacity: 0;
    transition: clip-path 0.7s ease-in-out, opacity 0.4s ease-in-out;
}
#theme-transition-overlay.active {
    opacity: 1;
    clip-path: circle(150% at calc(100% - 120px) 35px); /* 150% couvre tout l'écran */
}
/* clip-path est animable → effet "révélation circulaire" sans JS d'animation */

/* Bandeau défilant infini */
@keyframes marquee { 0% { transform: translateX(0%); } 100% { transform: translateX(-50%); } }
.animate-marquee { display: flex; width: max-content; animation: marquee 25s linear infinite; }
/* Astuce : la liste est rendue 2 FOIS dans skills.php. À -50%, la 2ᵉ copie est exactement
   à la place de la 1ʳᵉ → la boucle est invisible. transform = animation sur le GPU (fluide). */

/* Curseur natif masqué seulement sur desktop (media query + classe posée par JS) */
@media (min-width: 768px) {
    body.custom-cursor-active { cursor: none; }
    #code-modal *, #article-modal * { cursor: auto !important; } /* curseur normal dans les modales */
}
```

`.section-divider::before` dessine une ligne dégradée au-dessus d'une section avec un pseudo-élément (aucun élément HTML supplémentaire). Le curseur clignotant du loader utilise `#terminal-logs > div:last-child::after` → il suit automatiquement la **dernière** ligne ajoutée par JS.

**Méthodologie CSS** : ce projet n'utilise **pas BEM** mais l'approche **utility-first** (Tailwind) + tokens. Le CSS personnalisé est réservé à ce que les utilitaires ne savent pas faire (animations, `clip-path`, pseudo-éléments, sélecteurs d'état globaux).

### 4.7 JavaScript front

#### `theme-toggle.js`

```js
let btn_toggle_dev = document.getElementById("toggle-dev");
// … (script chargé en fin de <header> : les boutons existent déjà, pas besoin de DOMContentLoaded)

btn_toggle_dev.addEventListener("click", () => {
    theme_transition_overlay.classList.add("active");                 // 1. lance l'onde CSS
    document.documentElement.setAttribute("data-mode", "dev");        // 2. change l'état global
                                                                       //    (documentElement = <html>)
    btn_toggle_dev.classList.remove("text-muted-foreground");          // 3. bouton actif
    btn_toggle_dev.classList.add("text-accent-contrast", "bg-accent", …);
    btn_toggle_photo.classList.remove("text-accent-contrast", "bg-accent", …); // bouton inactif
    btn_toggle_photo.classList.add("text-muted-foreground");

    setTimeout(() => {                                                 // 4. après 500 ms
        theme_transition_overlay.style.opacity = "0";                  //    fondu de l'onde
        setTimeout(() => {                                             // 5. après 300 ms de plus
            theme_transition_overlay.classList.remove("active");       //    reset (invisible car opacity 0)
            theme_transition_overlay.style.opacity = "";               //    rend la main au CSS
        }, 300);
    }, 500);
});
// Le handler photo est une copie avec "dev" ↔ "photo".
```
💡 Refactorisation : une seule fonction `setMode(mode)` appelée par les deux boutons (principe **DRY**), avec persistance `localStorage`, `aria-pressed` pour l'accessibilité, et `let` → `const` (les variables ne sont jamais réassignées). Code complet en §6.4.

#### `main.js` — loader

```js
if (sessionStorage.getItem('portfolio_loaded')) {
    loader.style.display = 'none';            // déjà vu dans cet onglet → on saute
} else {
    const logs = [{ text: '> INITIALIZING…', delay: 200 }, /* … */ { text: '> SYSTEM READY…', delay: 2500 }];

    logs.forEach((item, index) => {
        setTimeout(() => {                    // chaque ligne a son propre délai ABSOLU (pas cumulé)
            const line = document.createElement('div');
            line.innerHTML = `<span …>$</span> <span>${item.text}</span>`; // OK : texte en dur, pas de donnée utilisateur
            logsContainer.appendChild(line);
            progressEl.textContent = `${Math.round(((index + 1) / logs.length) * 100)}%`;

            if (index === logs.length - 1) {  // dernière ligne → sortie du loader
                setTimeout(() => {
                    loader.style.transform = 'translateY(-100%)';  // glisse vers le haut (transition CSS 700 ms)
                    loader.style.opacity = '0';
                    setTimeout(() => {
                        loader.style.display = 'none';            // retiré après l'animation
                        sessionStorage.setItem('portfolio_loaded', 'true');
                    }, 700);
                }, 800);
            }
        }, item.delay);
    });
}
```
Le loader est affiché **par défaut en HTML** puis masqué par JS. ⚠️ Conséquences : (1) chaque visiteur attend ~4 s sans rien voir du site (impact SEO/LCP et UX) ; (2) si JS échoue, le loader reste **indéfiniment** par-dessus le site. 💡 Masquer le loader par défaut et ne l'afficher qu'en JS, respecter `prefers-reduced-motion`, et limiter la durée à ~1,5 s.

#### `main.js` — curseur personnalisé

```js
const isDesktop = window.innerWidth >= 768 && !('ontouchstart' in window);
if (isDesktop) document.body.classList.add('custom-cursor-active'); // → CSS cache le curseur natif

window.addEventListener('mousemove', (e) => {
    cursor.style.left = `${e.clientX}px`;   // position relative à la fenêtre (le curseur est "fixed")
    cursor.style.top  = `${e.clientY}px`;   // -translate-x/y-1/2 en Tailwind centre l'élément sur la souris
    cursor.style.opacity = '1';
});

document.querySelectorAll('a, button, input, [role="button"]').forEach((el) => {
    el.addEventListener('mouseenter', () => cursor.classList.add('scale-125'));
    el.addEventListener('mouseleave', () => cursor.classList.remove('scale-125'));
});
```
💡 Performance : modifier `left/top` déclenche un recalcul de mise en page (*layout*) à chaque mouvement. `cursor.style.transform = \`translate(${x}px, ${y}px)\`` est traité par le GPU, bien plus fluide. Remarque : le CSS prévoit une classe `body.cursor-hover` que le JS **n'ajoute jamais** → ces règles sont inactives.

#### Filtre de projets (script inline de `projects.php`)

```js
const filterValue  = btn.getAttribute('data-filter');   // ex. "scolaires" (depuis project_cat_1, en minuscules)
const cardCategory = card.getAttribute('data-category'); // ex. "scolaire"  (catégorie saisie sur le projet)

if (filterValue === 'all' || cardCategory.includes(filterValue) || filterValue.includes(cardCategory)) {
    card.style.display = 'flex';
} else {
    card.style.display = 'none';
}
```
Pourquoi un `includes` **dans les deux sens** ? Parce que les filtres sont au pluriel (« Scolaires ») et les catégories des projets au singulier (« Scolaire ») : `"scolaires".includes("scolaire")` → `true`. C'est une astuce qui contourne une **incohérence de données**.
⚠️ Effet de bord : un projet **sans catégorie** a `data-category=""`, et `"n'importe quoi".includes("")` vaut toujours `true` → il apparaît dans **tous** les filtres. 💡 Solution propre : dans l'admin, remplacer le champ texte « Catégorie » du projet par un `<select>` alimenté par `project_cat_1..3`, puis comparer avec `===`.

#### Modales du Lab (script inline de `lab.php`)

```html
<!-- Le code du snippet est stocké dans des attributs data-*, échappés avec ENT_QUOTES -->
<button class="open-code-modal"
        data-html="<?= htmlspecialchars($snip['html'] ?? '', ENT_QUOTES) ?>" …>
```
```js
currentSnippet = { html: btn.dataset.html, css: btn.dataset.css, js: btn.dataset.js };
// dataset.html lit data-html ; le navigateur a déjà "dé-échappé" les entités → on récupère le code brut

function switchTab(lang) {
    codeContent.textContent = currentSnippet[lang]; // ✅ textContent : le code s'affiche, ne s'exécute pas
}
```
Fermeture : bouton `.close-modal`, clic sur le fond (`e.target === modal`, c.-à-d. le clic n'a pas eu lieu dans la boîte intérieure) ou touche `Escape`.

⚠️ **Deux problèmes**
1. La modale **article** fait `articleBody.innerHTML = btn.dataset.content` dès que le contenu contient `<`. Un article contenant `<img src=x onerror=…>` exécuterait du JavaScript chez **chaque visiteur** (XSS stocké). Sur `main`, c'était `textContent` (sûr). 💡 Revenir à `textContent` (le CSS `whitespace-pre-line` conserve déjà les retours à la ligne) ou convertir le Markdown côté serveur avec une bibliothèque qui assainit le HTML.
2. L'aperçu de chaque snippet est un **bouton « Survole-moi ! » codé en dur**, identique pour tous les snippets : le HTML/CSS/JS saisi dans l'admin n'est jamais exécuté. 💡 Pour un vrai aperçu isolé : une `<iframe sandbox="allow-scripts" srcdoc="…">` construite à partir des 3 champs → le code tourne dans un contexte séparé qui ne peut pas toucher à la page.

### 4.8 JavaScript admin — `public/js/admin.js`

#### Onglets
```js
tabBtns.forEach(btn => {
    btn.addEventListener('click', () => {
        // 1. Remet TOUS les boutons à l'état inactif
        tabBtns.forEach(b => {
            b.classList.remove('active', 'border-accent', 'bg-accent/10', 'text-accent');
            b.classList.add('border-border-strong', 'text-muted-foreground');
        });
        // 2. Cache TOUS les panneaux
        tabContents.forEach(content => {
            content.classList.add('hidden');
            content.classList.remove('flex');
        });
        // 3. Active le bouton cliqué
        btn.classList.add('active', 'border-accent', 'bg-accent/10', 'text-accent');
        btn.classList.remove('border-border-strong', 'text-muted-foreground');
        // 4. Affiche le panneau dont l'id = data-target du bouton (ex. data-target="projects" → #projects)
        const targetContent = document.getElementById(btn.getAttribute('data-target'));
        if (targetContent) {
            targetContent.classList.remove('hidden');
            targetContent.classList.add('flex');
        }
    });
});
```
Pattern « tout réinitialiser puis activer un seul élément » : simple et sans état à mémoriser.
Les onglets masquent visuellement des parties du **même formulaire** : les champs cachés sont **quand même envoyés** au submit (un `display:none` n'exclut pas un champ ; seul l'attribut `disabled` le fait).

#### Suppression — délégation d'événements
```js
document.addEventListener('click', (e) => {                       // UN seul écouteur sur tout le document
    if (e.target.classList.contains('remove-item-btn')) {          // le clic vient-il d'un bouton supprimer ?
        if (confirm('Voulez-vous vraiment supprimer cet élément ?')) {
            e.target.closest('.snippet-item, .article-item, .project-item, .photo-item, .parcours-item, .langue-item, .contact-item')
                ?.remove();                                        // remonte au bloc parent et le retire du DOM
        }
    }
});
```
**Pourquoi la délégation ?** Les blocs ajoutés dynamiquement n'existaient pas au chargement : un `querySelectorAll('.remove-item-btn').forEach(addEventListener…)` ne les couvrirait pas. En écoutant sur `document`, l'événement **remonte** (*bubbling*) depuis n'importe quel bouton, même créé plus tard.

#### Ajout — templates HTML
```js
addProjectBtn.addEventListener('click', () => {
    const index = projectsContainer.children.length;            // ⚠️ voir le bug ci-dessous
    const html = `<div class="project-item …">
        <input type="text" name="projects[${index}][title]" …>   // la notation [index][champ] fait que
        …                                                        // PHP reconstruit $_POST['projects'][index]['title']
        <input type="file" name="projects_image_file[${index}]" …>
    </div>`;
    projectsContainer.insertAdjacentHTML('beforeend', html);    // insère à la fin sans recréer le reste
});
```

⚠️ **Bug d'index (perte de données)** — scénario :
1. 3 projets affichés : index 0, 1, 2.
2. On supprime le projet **0** → il reste 1 et 2 (`children.length = 2`).
3. On ajoute un projet → `index = 2` → son champ s'appelle `projects[2][title]`, **comme le projet existant n° 2**.
4. Au submit, PHP fusionne les deux dans `$_POST['projects'][2]` : **un des deux projets disparaît** (et une image uploadée peut atterrir sur le mauvais projet).

💡 Correctif : un index **toujours unique**, par exemple :
```js
const index = Date.now(); // ou un compteur global initialisé au plus grand index existant + 1
```
L'index n'a pas besoin d'être consécutif : `array_values()` dans `updateAll()` renumérote de toute façon.

⚠️ **Bug « liste impossible à vider »** : si on supprime **tous** les projets, aucun champ `projects[…]` n'est envoyé → la clé `projects` est absente de `$_POST` → `updateAll()` ne la touche pas → l'ancienne liste reste en base. Correctif en §6.3.

#### Code mort : le WYSIWYG
`admin.js` gère des `.wysiwyg-btn`, un `#editor` (`contenteditable`) et un `#article_content_hidden`, mais **aucun de ces éléments n'existe** dans `dashboard.php` : les articles sont saisis dans un simple `<textarea>`. De plus, `document.execCommand()` est **déprécié** par les navigateurs. Soit on supprime ce bloc, soit on le remplace par une vraie bibliothèque (Tiptap, Quill) ou par du Markdown.

### 4.9 Patterns et bonnes pratiques présents dans le projet

| Pattern | Où | Commentaire |
|---|---|---|
| **MVC** | `app/models`, `app/views`, `app/controllers` | Séparation claire ; les vues contiennent encore un peu de logique (valeurs par défaut, `explode`) |
| **Front Controller** | `public/index.php` + `.htaccess` | Un point d'entrée unique = un endroit unique pour sessions, sécurité, 404 |
| **Garde dans le constructeur** | `AdminController::__construct` | Impossible d'oublier la protection sur une nouvelle méthode |
| **Table Data Gateway (méthodes statiques)** | `User`, `Project`, `Setting` | Simple ; moins testable qu'une injection de dépendances |
| **Connexion paresseuse partagée** | `getPDOConnection()` | Une seule connexion par requête |
| **Upsert** | `ON DUPLICATE KEY UPDATE` | Évite un SELECT préalable |
| **Post/Redirect/Get** | `save()` | Pas de double soumission au F5 |
| **Valeurs par défaut en vue** | `?? 'défaut'` | Site fonctionnel même base vide |
| **Échappement en sortie** | `htmlspecialchars` | Réflexe anti-XSS appliqué presque partout |
| **Design tokens (primitive → sémantique)** | `input.css` | Thèmes par simple changement d'attribut |
| **Utility-first CSS** | Tailwind v4 | Pas de BEM ; CSS custom limité aux cas avancés |
| **Délégation d'événements** | `admin.js` suppression | Gère les éléments créés dynamiquement |
| **Sources vidéo multiples** | `home.php` | Compatibilité Safari (HEVC) / autres (WebM) |

---

## 5. ⚙️ Guide de configuration, installation & déploiement

### 5.1 Prérequis

| Outil | Version | Pour quoi | Vérifier |
|---|---|---|---|
| Git | récent | cloner, changer de branche | `git --version` |
| Node.js + npm | 20+ recommandé | compiler Tailwind v4 | `node -v` |
| Docker Desktop | récent | MySQL, phpMyAdmin (+ PHP/Apache sur `backend+BDD`) | `docker compose version` |
| PHP | 8.1+ | seulement si vous lancez `php -S` hors Docker | `php -v` |

> Sur Mac Apple Silicon, la ligne `platform: linux/amd64` de phpMyAdmin (branche `backend+BDD`) force l'émulation x86 : c'est normal si ce conteneur démarre plus lentement.

### 5.2 Variables de configuration

Aujourd'hui, la configuration est codée en dur dans `app/config/database.php` :

| Constante | Valeur si PHP tourne **dans Docker** (service `web`) | Valeur si PHP tourne **sur votre machine** (`php -S`) |
|---|---|---|
| `DB_HOST` | `db` (nom du service Docker) | `127.0.0.1` (port 3306 exposé par Docker) |
| `DB_NAME` | `portfolio_db` | `portfolio_db` |
| `DB_USER` | `root` | `root` |
| `DB_PASS` | `root` | `root` |

**Pourquoi deux valeurs de `DB_HOST` ?** À l'intérieur du réseau Docker, chaque service est joignable par son **nom** (`db`). Depuis votre Mac, le conteneur MySQL est joignable via le port publié sur `127.0.0.1:3306`. ⚠️ Utilisez `127.0.0.1` et non `localhost` : avec `localhost`, PHP essaie un *socket Unix* local au lieu du réseau TCP et échoue (`SQLSTATE[HY000] [2002]`).

#### 💡 Recommandé : passer à un fichier `.env`

**1. Créer `.env.example`** (commité, sert de modèle) :
```dotenv
# Copier ce fichier en .env puis adapter les valeurs
APP_ENV=local            # local | production
DB_HOST=db               # "db" si PHP tourne dans Docker, "127.0.0.1" si php -S
DB_NAME=portfolio_db
DB_USER=root
DB_PASS=root
```

**2. Ajouter au `.gitignore`** :
```gitignore
.env
public/assets/uploads/*
!public/assets/uploads/.gitkeep
```

**3. Remplacer le haut de `app/config/database.php`** :
```php
<?php
// Chargement minimal d'un fichier .env (sans Composer)
$envFile = __DIR__ . '/../../.env';
if (is_file($envFile)) {
    foreach (file($envFile, FILE_IGNORE_NEW_LINES | FILE_SKIP_EMPTY_LINES) as $line) {
        $line = trim($line);
        if ($line === '' || str_starts_with($line, '#') || !str_contains($line, '=')) {
            continue;                                   // ignore commentaires et lignes invalides
        }
        [$key, $value] = array_map('trim', explode('=', $line, 2));
        $value = trim(explode(' #', $value, 2)[0]);     // retire un commentaire en fin de ligne
        $_ENV[$key] = $value;
    }
}

// Priorité : .env → variable d'environnement système → valeur par défaut
function env(string $key, string $default = ''): string {
    return $_ENV[$key] ?? (getenv($key) !== false ? getenv($key) : $default);
}

define('APP_ENV', env('APP_ENV', 'production'));
define('DB_HOST', env('DB_HOST', '127.0.0.1'));
define('DB_NAME', env('DB_NAME', 'portfolio_db'));
define('DB_USER', env('DB_USER', 'root'));
define('DB_PASS', env('DB_PASS'));
```
Et dans le `catch` de `getPDOConnection()` :
```php
} catch (PDOException $e) {
    error_log('[DB] ' . $e->getMessage());                     // détail dans les logs serveur
    http_response_code(500);
    exit(APP_ENV === 'local'
        ? 'Erreur BDD : ' . $e->getMessage()                   // détail seulement en local
        : 'Service momentanément indisponible.');              // message neutre en production
}
```

**4. (Optionnel) Donner le `.env` au conteneur** dans `docker-compose.yml`, service `web` :
```yaml
    env_file: .env
```

Avec ce système, **plus besoin de vider les constantes avant chaque push** : les secrets restent dans `.env`, jamais commité.

### 5.3 Lancer la branche `main` (site vitrine)

```bash
# 1. Récupérer le code
git clone https://github.com/YannLf3/Portoflio.git
cd Portoflio
git checkout main

# 2. Dépendances front + CSS
npm install
npm run dev            # laisse tourner (watch) — ou "npm run build" une seule fois

# 3. Serveur PHP (dans un 2ᵉ terminal)
php -S localhost:8000 -t public
```
→ Ouvrir http://localhost:8000. Sur `main`, **les pages publiques n'utilisent pas la BDD** : le site s'affiche sans Docker.

**Pour tester le login** (optionnel) :
```bash
docker compose up -d   # lance db (3306) + phpmyadmin (8080)
```
Renseigner `DB_HOST = '127.0.0.1'`, `DB_NAME = 'portfolio_db'`, `DB_USER = 'root'`, `DB_PASS = 'root'`, puis aller sur `/login` avec `admin@portfolio.fr`. Le commentaire du schéma indique `admin123` pour le hash fourni — non vérifié ; en cas d'échec, régénérez le hash (étape 4 ci-dessous). Le dashboard de `main` est vide : c'est attendu.

> `php -S` ignore les `.htaccess`, mais son comportement par défaut (servir `index.php` quand le fichier demandé n'existe pas) reproduit le front controller. C'est pour cela que le routage fonctionne sans Apache.

### 5.4 Lancer la branche `backend+BDD` (mini-CMS, tout dans Docker)

```bash
# 1. Changer de branche
git checkout backend+BDD

# 2. Configurer la BDD : soit .env (§5.2), soit directement dans app/config/database.php :
#    DB_HOST='db'  DB_NAME='portfolio_db'  DB_USER='root'  DB_PASS='root'

# 3. Construire et lancer les 3 conteneurs
docker compose up -d --build
docker compose ps      # web, db et phpmyadmin doivent être "running"

# 4. Réparer le compte admin (le schéma insère 'admin' en clair)
docker compose exec web php -r "echo password_hash('ChoisisUnVraiMotDePasse', PASSWORD_DEFAULT), PHP_EOL;"
#    → copie le hash affiché ($2y$10$…)

# 5. CSS (sur ta machine, dans un autre terminal)
npm install
npm run dev
```

**Étape 4 bis — enregistrer le hash** : dans phpMyAdmin (http://localhost:8080, `root` / `root`) → base `portfolio_db` → onglet SQL :
```sql
UPDATE users SET password = 'COLLER_LE_HASH_ICI' WHERE email = 'admin@portfolio.fr';
```
> Passez par phpMyAdmin plutôt que par la ligne de commande : le hash contient des `$` que le shell interpréterait comme des variables.

**Accès**

| Service | URL | Identifiants |
|---|---|---|
| Site public | http://localhost:8000 | — |
| Connexion admin | http://localhost:8000/login | `admin@portfolio.fr` / votre mot de passe |
| Back-office | http://localhost:8000/admin | (après connexion) |
| phpMyAdmin | http://localhost:8080 | `root` / `root` |

⚠️ **Ne lancez pas `php -S localhost:8000`** sur cette branche : le conteneur `web` occupe déjà le port 8000 (`README_DEV.md` décrit l'ancien fonctionnement de `main`). Si vous préférez PHP hors Docker, commentez le service `web`, mettez `DB_HOST='127.0.0.1'` et gardez `php -S`.

**Première sauvegarde** : la table `settings` est vide au départ ; le site affiche les **valeurs par défaut** codées dans les vues. Dès le premier « Enregistrer » dans l'admin, toutes les clés sont créées en base.

### 5.5 Dépannage

| Symptôme | Cause probable | Solution |
|---|---|---|
| `SQLSTATE[HY000] [2002] No such file or directory` | `DB_HOST` vide ou `localhost` | `db` (Docker) ou `127.0.0.1` (`php -S`) |
| `SQLSTATE[HY000] [2002] Connection refused` juste après `up` | MySQL démarre encore (≈ 10-20 s au 1er lancement) | Attendre, puis recharger. `docker compose logs db` |
| « Identifiants incorrects » avec le bon mot de passe | Mot de passe stocké en clair | Étape 4 du §5.4 |
| Table `settings` absente | Le volume `db_data` existait avant l'ajout de la table : `schema.sql` n'a pas été rejoué | Exécuter le `CREATE TABLE settings` dans phpMyAdmin, ou `docker compose down -v` (**efface les données**) puis `up -d` |
| `Bind for 0.0.0.0:8000 failed: port is already allocated` | `php -S` ou autre appli sur 8000 | Arrêter l'autre processus ou changer `"8000:80"` en `"8001:80"` |
| Port 3306 déjà utilisé | MySQL/MAMP installé en local | Arrêter MAMP ou mapper `"3307:3306"` (et `127.0.0.1:3307` en `php -S`) |
| Nouvelles classes Tailwind sans effet | Watcher arrêté | `npm run dev` |
| `/lab` en 404 sous Apache | `mod_rewrite` inactif ou `AllowOverride None` | `a2enmod rewrite` (déjà dans le Dockerfile) / autoriser `.htaccess` |
| Upload sans effet | Dossier non inscriptible ou fichier > `upload_max_filesize` (2 Mo par défaut) | Droits sur `public/assets/uploads/`, augmenter la limite dans `php.ini` |

### 5.6 Build de production

```bash
npm ci               # installe exactement les versions du package-lock.json
npm run build        # génère public/css/style.css minifié
```
`style.css` est **commité** dans le dépôt : le serveur de production n'a donc besoin ni de Node ni de npm. Pensez à relancer `npm run build` et à commiter le résultat avant chaque déploiement si vous avez modifié des classes.

### 5.7 Déploiement sur Hostinger (cible du projet)

1. **PHP** : dans le hPanel, choisir PHP **8.1 ou plus** (nécessaire pour `str_starts_with`).
2. **Base de données** : créer une base + un utilisateur dans le hPanel (les noms sont préfixés, ex. `u123456_portfolio`). Dans phpMyAdmin, importer `schema.sql` **après avoir retiré** les lignes `CREATE DATABASE …` et `USE …` (la base est imposée par l'hébergeur). Remplacer le mot de passe admin par un hash (§5.4).
3. **Fichiers** : déploiement Git du hPanel ou SFTP. Inutile d'envoyer `node_modules/`, `src/`, `Dockerfile`, `docker-compose.yml`.
4. **Racine web** : les fichiers vont dans `public_html/`. Le `.htaccess` racine redirige tout vers `public/` : le code de `app/` n'est pas servi par le routeur.
5. **Configuration** : créer le `.env` de production sur le serveur (jamais via Git) avec les identifiants du hPanel et `APP_ENV=production`. Ajouter au `.htaccess` racine une protection explicite :
   ```apache
   <FilesMatch "^\.env">
       Require all denied
   </FilesMatch>
   ```
6. **Uploads** : créer `public/assets/uploads/` avec les droits `755`, et y placer le `.htaccess` anti-exécution du §6.3.
7. **HTTPS** : activer le SSL gratuit du hPanel et forcer HTTPS ; dans `index.php`, avant `session_start()` :
   ```php
   session_set_cookie_params(['secure' => true, 'httponly' => true, 'samesite' => 'Lax']);
   ```
8. **Vérifier** : pages publiques, `/lab`, `/login`, sauvegarde admin, upload d'une image, 404 sur une URL inventée.

**Et Render / Vercel / Netlify ?**
- **Vercel / Netlify** : conçus pour des sites statiques et des fonctions JavaScript serverless ; pas d'hébergement PHP + MySQL classique ni de disque persistant pour les uploads → **inadaptés** à ce projet.
- **Render** : peut exécuter le `Dockerfile` existant comme *Web Service*, mais il faut une base MySQL externe et un *disque persistant* pour `uploads/` (le système de fichiers est effacé à chaque déploiement). Plus complexe que Hostinger pour ce besoin.

---

## 6. 💡 Guide de maintenance & évolutions futures

### 6.1 Ajouter une nouvelle page (exemple : `/services`)

**Étape 1 — la route** (`public/index.php`, avant `default:`) :
```php
    case '/services':
        (new HomeController())->services();
        break;
```

**Étape 2 — l'action du contrôleur** (`app/controllers/HomeController.php`) :
```php
public function services(): void
{
    $content = Setting::getAll();                 // si la page affiche du contenu éditable
    $title   = "Services — Yann Le Flohic";       // utilisé par header.php dans <title>
    require_once __DIR__ . '/../views/front/services.php';
}
```

**Étape 3 — la vue** (`app/views/front/services.php`) :
```php
<?php require_once __DIR__ . '/../layouts/header.php'; ?>

<main class="mt-12 w-full flex flex-col gap-12">
    <span class="text-xs font-mono tracking-widest text-accent uppercase">06 — Services</span>
    <h1 class="text-3xl sm:text-5xl font-serif text-foreground">
        <?= htmlspecialchars($content['services_title'] ?? 'Ce que je propose') ?>
    </h1>
</main>

<?php require_once __DIR__ . '/../layouts/footer.php'; ?>
```

**Étape 4 — le lien** dans la `<nav>` de `layouts/header.php` (en reprenant les classes des liens existants).

**Étape 5** — `npm run dev` doit tourner pour que les nouvelles classes Tailwind soient générées.

💡 **Quand le `switch` devient trop long** (ou pour des URL à paramètres comme `/projet/barcelona`), passez à une table de routes :
```php
$routes = [
    'GET /'                => [HomeController::class, 'index'],
    'GET /lab'             => [HomeController::class, 'lab'],
    'GET /projet/([a-z0-9-]+)' => [HomeController::class, 'project'],   // groupe capturant = paramètre
    'POST /admin/save'     => [AdminController::class, 'save'],
];
foreach ($routes as $pattern => [$class, $action]) {
    [$verb, $path] = explode(' ', $pattern, 2);
    if ($verb === $method && preg_match('#^' . $path . '$#', $url, $m)) {
        array_shift($m);                               // retire la correspondance complète
        (new $class())->$action(...$m);                // passe les paramètres capturés
        exit;
    }
}
http_response_code(404);
```

### 6.2 Ajouter un texte éditable depuis l'admin

Grâce au store clé/valeur, **aucune modification de la BDD** n'est nécessaire.

1. **Dashboard** (`app/views/admin/dashboard.php`, dans l'onglet voulu) :
```php
<label class="text-[10px] font-mono uppercase text-muted-foreground">Titre de la section services</label>
<input type="text" name="services_title"
       value="<?= htmlspecialchars($content['services_title'] ?? '') ?>"
       class="w-full bg-background-2/50 border border-border-strong rounded-lg px-4 py-3 text-sm focus:border-accent outline-none">
```
2. **Vue publique** : `<?= htmlspecialchars($content['services_title'] ?? 'Valeur par défaut') ?>`
3. Si vous appliquez la **liste blanche** du §6.3, ajoutez `'services_title'` à `ALLOWED_KEYS`.

Le nom (`name="services_title"`) **devient la clé** en base : il doit être identique dans le dashboard et dans la vue.

### 6.3 Ajouter une liste répétable… et corriger les bugs existants

Une liste répétable (ex. « témoignages ») demande 4 éléments cohérents :

| Élément | Fichier | Contenu |
|---|---|---|
| Blocs existants | `dashboard.php` | `foreach` qui génère `temoignages[idx][champ]` + bouton `.remove-item-btn` |
| Conteneur + bouton d'ajout | `dashboard.php` | `#temoignages-container`, `#add-temoignage-btn` |
| Template d'ajout | `admin.js` | même HTML que les blocs existants |
| Affichage public | nouvelle partial | `foreach ($content['temoignages'] ?? [] as $t)` |

Et ajouter `.temoignage-item` dans le sélecteur `closest(…)` de la suppression.

#### 💡 Réduire la duplication de `admin.js` avec `<template>`

Aujourd'hui, le HTML de chaque type de bloc est écrit **deux fois** (PHP dans le dashboard + chaîne JS dans `admin.js`) : toute modification doit être faite aux deux endroits. Solution : un `<template>` HTML dans le dashboard et **une seule** fonction JS générique.

```html
<!-- dashboard.php : le template n'est pas affiché ni envoyé tant qu'il n'est pas cloné -->
<template id="tpl-temoignage">
    <div class="repeatable-item border border-border-strong p-4 rounded-lg flex flex-col gap-3">
        <input type="text" name="temoignages[__INDEX__][author]" placeholder="Auteur" class="…">
        <textarea name="temoignages[__INDEX__][quote]" rows="3" class="…"></textarea>
        <button type="button" class="remove-item-btn …">SUPPRIMER</button>
    </div>
</template>
<div id="temoignages-container"><!-- blocs existants générés par PHP --></div>
<button type="button" class="add-item-btn" data-template="tpl-temoignage" data-container="temoignages-container">
    + Ajouter un témoignage
</button>
```
```js
// admin.js : un seul écouteur pour TOUS les boutons d'ajout, présents et futurs
document.addEventListener('click', (e) => {
    const addBtn = e.target.closest('.add-item-btn');
    if (!addBtn) return;
    const tpl = document.getElementById(addBtn.dataset.template);
    const container = document.getElementById(addBtn.dataset.container);
    const index = Date.now();                                     // ✅ index toujours unique (corrige le bug d'écrasement)
    container.insertAdjacentHTML('beforeend', tpl.innerHTML.replaceAll('__INDEX__', index));
});
```
Pour la suppression, il suffit alors de cibler `.repeatable-item` dans `closest()`.

#### 💡 Permettre de vider une liste

Dans `dashboard.php`, déclarer chaque liste présente dans le formulaire :
```html
<input type="hidden" name="_lists[]" value="projects">
<input type="hidden" name="_lists[]" value="photos">
<!-- … une ligne par liste : parcours, langues, contacts, snippets, articles -->
```
Dans `AdminController::save()`, avant `Setting::updateAll()` :
```php
$lists = $_POST['_lists'] ?? [];
unset($_POST['_lists']);                          // ne pas l'enregistrer comme contenu
foreach ($lists as $listKey) {
    if (!isset($_POST[$listKey])) {
        $_POST[$listKey] = [];                    // liste entièrement supprimée → on enregistre "[]"
    }
}
```

#### 💡 Sécuriser les uploads (priorité absolue)

Remplacer les trois blocs d'upload de `save()` par une méthode unique :
```php
private function storeImage(string $tmpName, int $error, int $size): ?string
{
    if ($error !== UPLOAD_ERR_OK || !is_uploaded_file($tmpName)) {
        return null;
    }
    if ($size > 5 * 1024 * 1024) {                        // 5 Mo max
        return null;
    }
    // Type RÉEL du fichier, lu dans son contenu (et non l'extension ou le type envoyé par le client)
    $mime = (new finfo(FILEINFO_MIME_TYPE))->file($tmpName);
    $allowed = ['image/jpeg' => 'jpg', 'image/png' => 'png', 'image/webp' => 'webp', 'image/avif' => 'avif'];
    if (!isset($allowed[$mime])) {
        return null;
    }
    // Nom 100 % généré par le serveur : aucune partie du nom d'origine
    $filename = bin2hex(random_bytes(16)) . '.' . $allowed[$mime];
    $dir = __DIR__ . '/../../public/assets/uploads/';
    if (!is_dir($dir)) {
        mkdir($dir, 0755, true);
    }
    return move_uploaded_file($tmpName, $dir . $filename) ? '/assets/uploads/' . $filename : null;
}

// Utilisation (images de projets) :
foreach ($_FILES['projects_image_file']['tmp_name'] ?? [] as $idx => $tmp) {
    $path = $this->storeImage($tmp,
        $_FILES['projects_image_file']['error'][$idx],
        $_FILES['projects_image_file']['size'][$idx]);
    if ($path !== null) {
        $_POST['projects'][$idx]['image'] = $path;
    }
}
```
Défense en profondeur : créer `public/assets/uploads/.htaccess` pour que, même si un script passait, Apache refuse de l'exécuter :
```apache
<FilesMatch "\.(php|phtml|phar|php\d)$">
    Require all denied
</FilesMatch>
Options -ExecCGI -Indexes
```

#### 💡 Liste blanche des clés

```php
// AdminController
private const ALLOWED_KEYS = [
    'dispo_text', 'hero_name', 'hero_avatar', 'hero_dev', 'hero_photo', 'location', 'status',
    'parcours_intro', 'parcours', 'skills_tech', 'skills_tools', 'langues',
    'project_cat_1', 'project_cat_2', 'project_cat_3', 'projects', 'photos',
    'contact_title', 'contact_subtitle', 'contacts', 'interests', 'snippets', 'articles',
];

// dans save(), juste avant updateAll :
$dataToSave = array_intersect_key($_POST, array_flip(self::ALLOWED_KEYS));
Setting::updateAll($dataToSave);
```

#### 💡 Protection CSRF (login et sauvegarde)

Un site malveillant pourrait faire soumettre au navigateur de l'admin connecté un formulaire vers `/admin/save`. Le jeton CSRF prouve que le formulaire vient bien de votre site.
```php
// app/config/csrf.php
function csrf_token(): string {
    return $_SESSION['csrf'] ??= bin2hex(random_bytes(32));   // créé une fois par session
}
function csrf_check(): void {
    if (!hash_equals($_SESSION['csrf'] ?? '', $_POST['_csrf'] ?? '')) {  // comparaison en temps constant
        http_response_code(403);
        exit('Requête invalide.');
    }
}
```
Dans chaque formulaire : `<input type="hidden" name="_csrf" value="<?= csrf_token() ?>">`.
Au début de `AuthController::login()` et `AdminController::save()` : `csrf_check();` (et `unset($_POST['_csrf'])` avant la sauvegarde, ou le gérer via la liste blanche).

### 6.4 Ajouter ou améliorer un composant front

**Règles à suivre pour rester cohérent avec le design system**
- Utiliser les **tokens** (`bg-background`, `text-foreground`, `border-border-strong`, `text-accent`…) plutôt que des couleurs Tailwind fixes (`zinc-900`, `amber-400`) : ainsi le composant suit automatiquement les modes Dev/Photo.
- Contenu différent selon le mode : la paire `[html[data-mode='photo']_&]:hidden` / `hidden [html[data-mode='photo']_&]:inline` (ou le variant `photo:` du §4.6).
- Script du composant : s'il est réutilisé sur plusieurs pages, le mettre dans `public/js/` plutôt qu'en `<script>` inline.
- Toujours `htmlspecialchars()` sur ce qui vient de `$content`.

**Exemple : persister le mode Dev/Photo** (remplace `theme-toggle.js`)
```js
const root = document.documentElement;
const buttons = {
    dev: document.getElementById('toggle-dev'),
    photo: document.getElementById('toggle-photo'),
};
const overlay = document.getElementById('theme-transition-overlay');
const ACTIVE = ['text-accent-contrast', 'bg-accent', 'shadow-lg', 'shadow-accent/20'];

function applyMode(mode, animate = true) {
    if (animate) {
        overlay.classList.add('active');
        setTimeout(() => {
            overlay.style.opacity = '0';
            setTimeout(() => { overlay.classList.remove('active'); overlay.style.opacity = ''; }, 300);
        }, 500);
    }
    root.dataset.mode = mode;                                   // équivaut à setAttribute('data-mode', mode)
    for (const [name, btn] of Object.entries(buttons)) {
        const isActive = name === mode;
        btn.classList.toggle('text-muted-foreground', !isActive); // toggle(classe, condition)
        ACTIVE.forEach(c => btn.classList.toggle(c, isActive));
        btn.setAttribute('aria-pressed', String(isActive));      // accessibilité : état lu par les lecteurs d'écran
    }
    try { localStorage.setItem('portfolio_mode', mode); } catch {} // try : localStorage peut être bloqué
}

buttons.dev.addEventListener('click', () => applyMode('dev'));
buttons.photo.addEventListener('click', () => applyMode('photo'));

let saved = null;
try { saved = localStorage.getItem('portfolio_mode'); } catch {}
if (saved === 'photo') applyMode('photo', false);              // restauration sans animation
```
Pour éviter un « flash » du mode Dev avant l'exécution du script, placer dans le `<head>` de `header.php`, avant la feuille de style :
```html
<script>try{if(localStorage.getItem('portfolio_mode')==='photo')document.documentElement.dataset.mode='photo'}catch(e){}</script>
```

### 6.5 Points de vigilance (checklist avant chaque mise en production)

- [ ] `npm run build` relancé et `style.css` commité
- [ ] Aucun secret dans le code commité (`git diff` avant `git push`)
- [ ] Mot de passe admin haché (`$2y$…` en base) et robuste
- [ ] Nouvelle clé de contenu → ajoutée à la liste blanche (si en place) et affichée avec `htmlspecialchars`
- [ ] Nouveau champ fichier → passe par `storeImage()`
- [ ] Nouvelle route admin → dans `AdminController` (garde automatique)
- [ ] Modification du schéma SQL → script SQL de migration écrit à part (le volume Docker ne rejoue pas `schema.sql`)
- [ ] Test sur Safari (vidéo `.mov`, loader) et sur mobile (curseur désactivé, nav masquée)
- [ ] `require` avec la **bonne casse** de nom de fichier (serveur Linux sensible à la casse)

### 6.6 Feuille de route priorisée

| Priorité | Action | Fichiers | Effort |
|---|---|---|---|
| 🔴 P0 | Hacher le mot de passe admin dans `schema.sql` | `database/schema.sql` | 5 min |
| 🔴 P0 | Sécuriser les uploads (`storeImage` + `.htaccess` uploads) | `AdminController.php` | 30 min |
| 🔴 P0 | Configuration via `.env` + erreurs masquées en prod | `database.php`, `.gitignore` | 30 min |
| 🟠 P1 | `textContent` dans la modale article | `lab.php` | 2 min |
| 🟠 P1 | CSRF + `session_regenerate_id(true)` + cookie `secure/httponly` | `AuthController`, vues admin, `index.php` | 45 min |
| 🟠 P1 | Index unique + possibilité de vider une liste | `admin.js`, `dashboard.php`, `save()` | 30 min |
| 🟠 P1 | Liste blanche des clés + transaction dans `updateAll()` | `AdminController`, `settings.php` | 20 min |
| 🟡 P2 | Supprimer le code mort : WYSIWYG, `Project.php`, table `projects`, `tailwind.config.js` | divers | 15 min |
| 🟡 P2 | Renommer `settings.php` → `Setting.php` | modèle + 2 `require` | 5 min |
| 🟡 P2 | Catégorie de projet en `<select>` + comparaison stricte du filtre | `dashboard.php`, `projects.php` | 30 min |
| 🟡 P2 | Persistance du mode Dev/Photo + `aria-pressed` | `theme-toggle.js`, `header.php` | 20 min |
| 🟡 P2 | Aligner `README.md` / `README_DEV.md` avec la réalité (port 8000, fonctionnalités) | READMEs | 20 min |
| 🟢 P3 | Loader : masqué par défaut, plus court, `prefers-reduced-motion` | `header.php`, `main.js`, `input.css` | 30 min |
| 🟢 P3 | Curseur en `transform` au lieu de `left/top` | `main.js` | 5 min |
| 🟢 P3 | Polices : remplacer les `@import` Google Fonts (bloquants) par `<link rel="preconnect">` + `<link>` dans `<head>`, ou les auto-héberger | `input.css`, `header.php` | 20 min |
| 🟢 P3 | Vrai aperçu des snippets en `<iframe sandbox srcdoc>` | `lab.php` | 45 min |
| 🟢 P3 | Fermer `</body></html>` dans le footer ; `<main>` sur la home ; page 404 stylée | vues | 15 min |
| 🟢 P3 | Limitation des tentatives de login (compteur en session ou table) | `AuthController` | 45 min |
| 🟢 P3 | Optimisation images : conversion WebP/AVIF et redimensionnement à l'upload (extension GD/Imagick) | `storeImage()` | 1 h |

### 6.7 Stratégie de branches recommandée

```mermaid
gitGraph
    commit id: "V1 Statique ok"
    commit id: "static V2"
    branch backend-BDD
    checkout backend-BDD
    commit id: "back ajouté"
    commit id: "v fonctionnelle"
    commit id: "fix P0 sécurité"
    commit id: "fix P1 bugs admin"
    checkout main
    merge backend-BDD id: "v3 CMS" tag: "v3.0.0"
    branch feature/services
    commit id: "page /services"
    checkout main
    merge feature/services
```

*(Dans le diagramme, `backend-BDD` représente la branche `backend+BDD` : le `+` n'est pas accepté dans un nom de branche Mermaid.)*

1. Corriger les points **P0 et P1** sur `backend+BDD`.
2. Tester en local sur une base **neuve** (`docker compose down -v && docker compose up -d --build`) pour valider que `schema.sql` suffit.
3. Ouvrir une **Pull Request** `backend+BDD → main` sur GitHub : la vue « Files changed » sert de relecture.
4. Fusionner, taguer (`git tag v3.0.0 && git push --tags`), déployer.
5. Ensuite, une branche courte par fonctionnalité (`feature/…`) fusionnée dans `main` : `main` reste toujours déployable.

---

