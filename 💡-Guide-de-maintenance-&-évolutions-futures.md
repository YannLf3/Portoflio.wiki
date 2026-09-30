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