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