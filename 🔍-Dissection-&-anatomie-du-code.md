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