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