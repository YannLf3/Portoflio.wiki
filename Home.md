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

