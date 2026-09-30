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