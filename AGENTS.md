# AGENTS.md

Consignes pour les agents de code qui travaillent sur ce dépôt. Lire ce fichier en entier avant de modifier `index.html`.

## 1. Mission

`index.html` est Poulpo, une application d'entraînement au TP3 Cassandra (EcoTrack), au cours 4 sur le modèle document, au TP4 MongoDB, à la POO Java et au cours Machine Learning. L'interface reprend les codes de Duolingo : parcours de leçons, cœurs, XP, série, examen blanc, correction immédiate. Un sélecteur de cours en haut de l'accueil permet de passer d'un cours à l'autre ; un cours sans leçons reste visible mais marqué « Bientôt ».

Le public est francophone, principalement étudiant. Le ton est direct, encourageant, tutoyé. Le contenu technique doit rester exact : une requête CQL ou MQL fausse est un bug plus grave qu'un bouton mal aligné.

## 2. Règles d'or

1. **Un seul fichier applicatif.** Tout le HTML, le CSS, le JavaScript et le contenu vivent dans `index.html`. Seule exception : la coque PWA (`manifest.webmanifest`, `sw.js`, `icons/`), qui ne porte ni logique métier ni contenu. Ne pas introduire de bundler, de framework, de module ES, de dépendance npm ni de fichier CSS/JS applicatif séparé.
2. **Zéro build.** L'application doit continuer à fonctionner en ouvrant `index.html` directement et sur un hébergement statique. Le manifeste et le service worker ne s'activent qu'en `http(s)` ; en `file://`, l'application reste utilisable, sans installation ni cache hors ligne.
3. **Pas de réseau obligatoire.** Les seules ressources externes sont les polices Google Fonts et, optionnellement, l'API `window.claude` quand la page est hébergée dans un artifact claude.ai. La coque PWA est mise en cache par le service worker. Ne pas ajouter d'analytics, de CDN JavaScript ou de tracker.
4. **Français d'abord.** Toute l'interface, les questions, les explications et les messages sont en français. Les mots-clés CQL restent en majuscules (`SELECT`, `INSERT`, `PRIMARY KEY`) ; les opérateurs MQL gardent leur notation (`$set`, `$group`).
5. **ES5 par défaut.** Le script existant utilise `var`, des déclarations `function` et de la concaténation de chaînes. Garder ce style pour la cohérence et la compatibilité. Les API navigateur modernes (`closest`, `Math.hypot`, `Object.assign`, `Promise`, Pointer Events) sont autorisées.
6. **Ne pas casser la progression sauvegardée.** Les clés `localStorage`, le schéma de `P` et les identifiants d'exercices sont un contrat. Toute modification de structure exige une migration ou une remise à zéro explicite.
7. **Échapper le texte dynamique.** Tout contenu affiché via `innerHTML` qui ne vient pas d'une constante de confiance doit passer par `esc()`. Cela inclut les réponses tapées, les codes importés et les messages d'erreur.
8. **Vérifier avant de rendre.** Lancer `node scripts/verify.mjs`, puis dérouler la checklist manuelle de la section 11.
9. **Ne pas committer `.DS_Store`.** Le fichier est ignoré et a été retiré de l'index Git.
10. **Ne pas inventer de contenu CQL, MQL, Java ou Python/scikit-learn.** Si une commande, un type, une contrainte ou un paramètre n'est pas certain, le signaler au lieu de compléter au hasard.

## 3. Carte du dépôt

```text
index.html              application complète
manifest.webmanifest    manifeste PWA (nom, icônes, mode standalone)
sw.js                   service worker (cache hors ligne de la coque)
icons/                  icônes PWA, maskable et apple-touch-icon
ressources/             références visuelles (local, ignoré par Git)
scripts/verify.mjs      vérification statique (Node, zéro dépendance)
AGENTS.md               ce fichier
README.md               présentation humaine
CONTRIBUTING.md         règles de contribution
.editorconfig           style d'édition
.gitignore              fichiers ignorés
.nojekyll               désactive Jekyll sur GitHub Pages
.agents/skills/         skills projet, copiés depuis ~/.agents/skills
.github/workflows/      vérification automatique
```

### 3.1 Coque PWA

L'application s'installe sur l'écran d'accueil et se lance en mode `standalone`.

- `manifest.webmanifest` : `name`/`short_name` « Poulpo », `start_url` et `scope` à `./` (compatible avec un sous-répertoire GitHub Pages), icônes 192, 512 et maskable.
- `sw.js` : précache la coque (`index.html`, manifeste, icônes), sert les navigations en réseau d'abord puis `index.html` en cache, et met à jour les autres ressources en arrière-plan. Les polices Google sont mises en cache à la première visite.
- `icons/icon.svg` et `icons/icon-maskable.svg` sont les sources. Les PNG sont générés à partir d'elles : fond vert plein, cylindre blanc, sans transparence. `apple-touch-icon-180.png` fait exactement 180 × 180.
- Le `<head>` porte `rel="manifest"`, `rel="apple-touch-icon"` et les métadonnées iOS (`apple-mobile-web-app-capable`, titre, barre d'état `default`).
- Le service worker est enregistré à la fin du script inline, uniquement en `http(s)`.
- `VERSION` et le nom du cache `poulpo-v<N>` dans `sw.js` doivent rester alignés : `scripts/verify.mjs` le vérifie. Incrémenter les deux à chaque livraison visible, sinon une ancienne coque peut rester en cache.
- Installation iPhone : ouvrir le site dans Safari, bouton Partager, « Sur l'écran d'accueil ». iOS isole le stockage de l'app installée de celui de Safari : pour transférer la progression, générer un code `PLP1` dans Safari puis l'importer dans l'app installée (Paramètres › Sauvegarde et appareils). Installer depuis le domaine final.
- Installation Android : menu Chrome, « Installer l'application ».

## 4. Anatomie de `index.html`

Le fichier suit cet ordre. Les repères sont des extraits de code, pas des numéros de ligne, car le fichier bouge.

1. **`<head>`** : métadonnées, favicon SVG inline, manifeste, icône iOS et métadonnées PWA, préconnexion Google Fonts, feuille de style inline.
2. **CSS** : variables de design dans `:root`, thème sombre via `prefers-color-scheme`, composants (`.node`, `.chip`, `.opt`, `.foot`…), media query `prefers-reduced-motion`.
3. **Corps** : `<div id="app"></div>` et un `<noscript>`.
4. **Script inline**, dans cet ordre :
   - helpers CQL : `W`, `im`, `is`, `ie`, `U`, `SEL`, constantes `T1`–`T3`, `CM` ;
   - données : `var L=[…]` (leçons et exercices) ;
   - catalogue : `var COURSES=[…]` (cours du sélecteur) et `var TR=[…]` (parcours et cours parent) ;
   - état persistant `P`, `save()`, `cloud()`, fusion de `P.seen` ; session de leçon en cours `saveSess()`, `readSess()`, `resumeSess()`, `dropSess()` ;
   - utilitaires : `esc`, `shuf`, `nz`, `nzLoose`, `ans`, `allDone`, `lc`, `lcourse`, `findCourse`, `courseLessons`, `hasLessons`, `courseTracks`, `courseDone`, `trackDone`, `nWrCourse`, `mergeSeen`, `fmtEx`, `setFmt`, `setFmtHome` ;
   - icônes SVG : objet `D`, fonction `I(name, size, filled)` ;
   - vues : `home()`, `openCourses()`, `closeCourses()`, `chooseCourse()`, `show()`, `settings()`, `script(0|1)` ;
   - moteur d'exercice : `start`, `cur`, `exam`, `pick`, `check`, `skip`, `next`, `finish` ;
   - code de sauvegarde : `makeCode`, `parseCode`, `mergeCode` ;
   - énoncés de TP : `var SP=[…]` puis `L.forEach(…)` qui attache `l.sp` ;
   - glisser-déposer : `DR`, `drBegin`, `drMove`, `drDrop` ;
   - clavier global ;
   - amorçage : enregistrement du service worker (si `http(s)`), puis `applyUI(); home(); cloud();`.

Il n'y a pas de modules : les fonctions sont globales et appelées par des attributs `onclick="…"` dans le HTML généré. Renommer une fonction impose de mettre à jour ses appels inline.

## 5. Modèle de contenu

### 5.1 Leçon

```js
{
  n: "Nom affiché",        // requis, français
  ic: "database",          // requis, clé de l'objet D
  c: "mongo",              // optionnel : identifiant de parcours ; absent = cassandra
  ex: [ /* exercices */ ], // requis, au moins un
  sp: "<b>Énoncé…</b>",    // ajouté au runtime depuis SP, pas dans L
  nv: 2                    // calculé au runtime depuis `co`/`cv`, pas dans L
}
```

`nv` est la version de contenu de la leçon : `max(cv)` de ses questions de cours. Il sert à afficher la pastille `Nouveau` et ne se stocke pas dans `L`.

Le champ `c` est un identifiant de parcours déclaré dans `TR`. Le cours parent est porté par `TR[i].co` : `nosql` pour `cassandra` et `mongo`, `java` pour `java`, `ml` pour `ml`. Une leçon sans `c` appartient au parcours `cassandra`.

`sp` est un fragment HTML affiché dans un panneau repliable au-dessus de l'exercice. Il est défini dans le tableau `SP`, à la même position que la leçon. Chaque leçon qui contient un exercice de blocs ou de saisie doit avoir un énoncé : il porte les colonnes, les types et les valeurs que la question ne répète pas. Le panneau s'intitule « Énoncé du TP » pour NoSQL, « Rappel du cours » pour Java et « Carte mémo » pour Machine Learning (`spCard`).

### 5.2 Exercice

Champs communs :

| Champ | Requis | Rôle |
| --- | --- | --- |
| `q` | oui | énoncé de la question |
| `e` | oui | explication affichée après correction |
| `id` | calculé | `lessonIndex-exerciseIndex`, ajouté au runtime |
| `co` | non | `1` marque une question de cours, affichée avant les exercices techniques |
| `cv` | non | version de contenu d'une question de cours, utilisée par la pastille `Nouveau` |

Une seule forme de réponse par exercice :

| Forme | Champs | Vérification |
| --- | --- | --- |
| QCM | `o` (tableau de 2 à 4 chaînes), `a` (index 0-based) | `S.sel == ex.a` |
| Saisie | `t` (chaîne ou tableau de variantes acceptées) | comparaison normalisée |
| Blocs | `b` (tableau ordonné), `x` (intrus optionnels) | concaténation exacte |

Règles de contenu :

- **QCM** : varier la position de la bonne réponse. Les anciens QCM du parcours Cassandra gardent `a: 0` et les options sont mélangées au rendu ; les QCM ajoutés varient les positions. Ne pas ajouter un nouveau QCM avec la réponse toujours en premier.
- **Longueur des options** : équilibrer les longueurs. Une bonne réponse nettement plus longue que les autres se devine sans lire la question. Garder l'explication détaillée dans `e`, pas dans l'option correcte. `scripts/verify.mjs` signale un écart de 10 caractères ou plus.
- **Questions de cours** : ajouter `co: 1` et `cv: <version>`. `start()` les place en tête de la leçon, avant les exercices techniques. `cv` permet de re-signaler une leçon déjà vue sans décaler les identifiants.
- **Saisie** : `t` accepte plusieurs orthographes si nécessaire (par exemple `43.30` et `43.3`). La comparaison `nz()` ignore la casse, les espaces, les guillemets typographiques et les points-virgules finaux. Pour une clause `WHERE … AND …`, l'ordre des deux conditions peut être inversé. Les QCM convertis en saisie passent par `nzLoose()`, qui ignore aussi les accents et la ponctuation de phrase.
- **Blocs** : `b` doit produire une requête CQL, une commande MQL ou une instruction Java valide une fois les jetons joints par une espace. Les jetons incluent leur ponctuation (`"mesures",`, `");"`). `x` contient des jetons crédibles mais faux ; ils sont mélangés aux bons dans la banque.
- **Explication** : courte, factuelle, elle explique la règle CQL, la règle MQL, la règle Java ou la contrainte du TP. Pas de remplissage.

### 5.3 Identifiants et stabilité

Les identifiants sont attribués par position :

```js
L.forEach(function(l,i){l.ex.forEach(function(e,k){e.id=i+"-"+k})});
```

Conséquences :

- `P.done` est indexé par **index de leçon** (0-based).
- `P.seen` est indexé par **index de leçon** et stocke la version de contenu déjà vue (`2`, `3`…).
- `P.wr` est indexé par **identifiant d'exercice** (`"3-2"`).
- `spCard` retrouve l'énoncé avec `parseInt(ex.id)`, donc l'identifiant doit commencer par l'index de la leçon.
- **Ajouter une leçon à la fin** est sûr. **Ajouter un exercice à la fin d'une leçon** est sûr. **Insérer au milieu** décale tous les identifiants suivants et invalide la progression existante.
- Une question de cours ajoutée à la fin d'une leçon existante ne décale rien : elle est réordonnée au début par `start()`. Si la leçon était déjà vue, la pastille `Nouveau` revient grâce à `P.seen`.
- `L` est découpé en parcours : `cassandra` (défaut), `mongo` (`c: "mongo"`), `java` (`c: "java"`) et `ml` (`c: "ml"`), rattachés à leurs cours. Le déblocage est calculé par parcours, mais les identifiants restent globaux.
- Les numéros affichés dans le parcours (`1.`, `2.`…) sont relatifs au cours sélectionné ; ils ne doivent pas être confondus avec l'index global d'une leçon.
- Si une insertion au milieu est indispensable : incrémenter `VERSION`, prévoir une migration de `P.done` et `P.wr`, ou assumer une remise à zéro. Documenter le choix.

### 5.4 Énoncés du TP (`SP`)

`SP` est un tableau parallèle à `L`. Il contient du HTML (balises `<b>`, `<code>`, `<ul>`, `<li>`), affiché en « Énoncé du TP » ou « Rappel du cours » selon le cours. Il est attaché aux leçons par :

```js
L.forEach(function(l,i){l.sp=SP[i]});
```

Toute leçon ajoutée doit avoir une entrée `SP` au même index, même si elle vaut `null`. `scripts/verify.mjs` vérifie que les deux tableaux ont la même longueur.

### 5.5 Cours et parcours

`COURSES` décrit ce que le sélecteur affiche : identifiant stable, nom, description, icône de `D` et dégradé de la vignette.

```js
{k:"nosql",n:"NoSQL",d:"Cassandra, le modèle document et MongoDB, leçon par leçon.",ic:"database",bg:"linear-gradient(135deg,#1cb0f6,#0b86c9)"}
```

`TR` relie un parcours à son cours parent :

```js
{k:"cassandra",n:"Cassandra · TP3",co:"nosql"},
{k:"ml",n:"ML · ECE Lyon",co:"ml"},
{k:"java",n:"POO · Java",co:"java"}
```

Fonctions utiles :

| Fonction | Rôle |
| --- | --- |
| `lc(l)` | parcours d'une leçon (`cassandra` par défaut) |
| `lcourse(l)` | cours d'une leçon via `TR[i].co` |
| `courseLessons(k)` | indices des leçons d'un cours |
| `hasLessons(k)` | disponibilité : un cours vide reste désactivé dans le sélecteur |
| `courseTracks(k)` | parcours affichés pour un cours ; un parcours synthétique est créé si le cours a des leçons mais aucune entrée `TR` |
| `courseDone(k)` | toutes les leçons du cours sont validées |
| `nWrCourse()` | erreurs à revoir dans le cours sélectionné |

L'examen blanc et la révision utilisent `courseLessons(UI.course)`. Les scripts CQL et MQL restent réservés au cours NoSQL.

Le cours sélectionné est stocké dans `UI.course` (`cassduo_ui`). Au démarrage, un cours inconnu ou vide retombe sur `nosql`.

## 6. État runtime et persistance

### 6.1 État persistant `P`

```js
P = { done: [], xp: 0, streak: 0, last: "", best: 0, wr: {}, seen: {} }
```

| Champ | Sens |
| --- | --- |
| `done` | booléens par index de leçon |
| `xp` | XP cumulé des leçons |
| `streak` | série de jours consécutifs |
| `last` | `Date.toDateString()` du dernier jour actif |
| `best` | meilleure note d'examen sur 20 |
| `wr` | map `exerciseId → 1` des exercices à revoir |
| `seen` | map `lessonIndex → version de contenu vue` pour la pastille `Nouveau` |

`save()` normalise `P.done` sur la longueur de `L`, écrit `localStorage["cassduo"]`, puis pousse vers le cloud si `DB` existe.

### 6.2 État de session `S`

`S` décrit la session en cours : `li` (leçon), `exam`, `rev`, `fmt`, `ex`, `q`, `pos`, `hearts`, `xp`, `ok`, `total`, `sel`, `placed`, `bank`, `st`, `txt`, `hint`, `fresh`, `fbk`, `miss`, `spHide`, `fid`, `skipped`.

- `st` vaut `"ask"` ou `"done"`.
- `placed` contient les identifiants de blocs placés, dans l'ordre.
- `bank` est la liste mélangée `{t, id}` des blocs et intrus.
- `fid` sert à restaurer le focus après un réordonnancement clavier.
- `fmt` vaut `"t"` ou `"b"` quand une leçon est lancée en format converti ; l'examen et la révision restent en format normal.
- `skipped` indique que la question a été passée : 0 point, sans retirer de cœur.

Une leçon interrompue est conservée à part dès la première réponse, sélection ou brouillon : `saveSess()` écrit une copie compacte de `S` dans `cassduo_sess` après chaque rendu, à la fermeture de l'onglet et pendant la saisie. `readSess()` vérifie la version, la leçon, l'ordre des questions et les bornes avant toute restauration. `start(i)` reprend la session ; `start(i,1)` l'efface et recommence la leçon. `finish()` et `reset()` suppriment la session. Les examens et la révision ne sont pas repris.

### 6.3 Clés de stockage

| Clé | Portée | Contenu |
| --- | --- | --- |
| `cassduo` | locale | `P` sérialisé |
| `cassduo_ui` | locale | `{ size: 90 \| 100 \| 115 \| 130, free: booléen, fmt: "" \| "t" \| "b", course: "nosql" \| "java" \| "ml" }` |
| `cassduo_sess` | locale | session de leçon en cours : position, cœurs, XP, sélection, brouillon et blocs placés |
| `data/users/<id>/progress` | cloud | copie de `P` via `window.claude` |
| `__t` | locale | test de disponibilité de `localStorage`, supprimé aussitôt |

Ne pas renommer ces clés sans migration. Elles gardent leur nom historique `cassduo` malgré le renommage de l'application. `LS` mémorise si `localStorage` est utilisable ; l'application doit rester fonctionnelle sans stockage.

### 6.4 Code de sauvegarde

Format : `PLP1.<base64url(JSON)>.<djb2(base64)>`. L'ancien préfixe `ECO1` reste accepté à l'import.

```js
{ v: 1, d: "010…", x: 120, s: 3, l: "Mon Nov 08 2026", b: 16, w: [ "3-2" ], n: { "0": 2 } }
```

`parseCode` vérifie le préfixe, la longueur, les types, les bornes et les identifiants d'exercice. `n` est optionnel, mais s'il est présent il doit être un objet de moins de 64 clés. `mergeCode` fusionne sans régression : union des leçons validées, maximum pour l'XP et le record, maximum pour la série en cas de même date, union des erreurs, maximum pour `seen`.

Le checksum djb2 détecte une corruption de copier-coller. **Ce n'est pas une sécurité.** Ne jamais s'en servir comme authentification.

La session de leçon en cours (`cassduo_sess`) reste locale : elle ne figure pas dans le code `PLP1` et n'est pas synchronisée.

### 6.5 Synchronisation cloud

`cloud()` ne fait rien si `window.claude` ou `claude.use` est absent. Sinon :

1. ouvre les services `db` et `user` ;
2. lit `data/users/<user id>/progress` ;
3. fusionne avec l'état local sans écraser une progression plus avancée ;
4. conserve le handle `DB` pour les `save()` suivants.

Ne pas supposer que le cloud est disponible. Toute nouvelle fonctionnalité doit avoir un chemin local complet. La reprise d'une leçon interrompue reste locale à l'appareil.

## 7. Conventions de code

### JavaScript

- Style existant : `var`, fonctions nommées, concaténation de chaînes, objets littéraux compacts.
- Éviter de reformater tout le fichier : les diffs doivent rester lisibles.
- Les fonctions sont globales parce que le HTML généré les appelle en inline. Si une fonction est renommée, chercher toutes les occurrences `onclick="…"`.
- `innerHTML` est le mécanisme de rendu. Construire le HTML avec des chaînes, échapper les données avec `esc()`, puis réaffecter `A.innerHTML`.
- Ne pas utiliser `eval`, `new Function` ou `document.write` dans l'application.
- Les événements tactiles passent par Pointer Events (`pointerdown`, `pointermove`, `pointerup`), pas par des bibliothèques.
- Les animations doivent rester désactivables par `prefers-reduced-motion`.

### HTML et CSS

- Unités en `rem`, largeur maximale `40rem`, mise en page mobile d'abord.
- Couleurs et rayons via les variables `--bg`, `--fg`, `--mut`, `--bd`, `--g`, `--b`, `--r`, `--o`, `--card`, etc. Ne pas coder une couleur en dur si une variable existe.
- Le thème sombre est automatique. `data-theme="light"` sur `<html>` force le thème clair, mais aucun bouton ne l'expose aujourd'hui.
- Utiliser `.sr-only`-like si nécessaire, mais l'accessibilité actuelle repose surtout sur `aria-label`, `role` et le focus visible.
- Ne pas ajouter de `!important` sauf nécessité mesurée.

### Textes

- Français, tutoiement, phrases courtes.
- Pas d'emoji dans l'interface.
- Pas de vocabulaire marketing (“révolutionnaire”, “ultime”, “seamless”).
- Les explications techniques nomment la règle : clé de partition, clustering key, tombstone, upsert, TTL, `WRITETIME`.
- Les liens externes gardent `target="_blank"` et `rel="noopener noreferrer"`.

### Icônes

- Les tracés SVG sont dans `D`, au format `viewBox="0 0 24 24"`.
- Ajouter une icône : ajouter une clé dans `D`, puis appeler `I("nom", taille, rempli)`.
- Les icônes décoratives doivent rester `aria-hidden="true"` (déjà géré par `I`).

## 8. Recettes

### Ajouter un exercice

1. Choisir la leçon cible et ajouter l'exercice **à la fin** de `ex` pour ne pas décaler les identifiants.
2. Choisir une seule forme : `o/a`, `t` ou `b/x`.
3. Écrire un `q` autosuffisant et un `e` utile.
4. Si c'est une question de cours, ajouter `co: 1` et `cv: <version>` : elle sera affichée avant les exercices techniques.
5. Vérifier la réponse à la main, puis lancer `node scripts/verify.mjs`.
6. Tester l'exercice dans le navigateur, en mode clair et sombre.

### Ajouter une question de cours à une leçon existante

1. Ajouter l'exercice **à la fin** de `ex`, avec `co: 1` et `cv` supérieur au `cv` précédent de la leçon (par exemple `3` après une première vague en `2`).
2. `l.nv` est recalculé au chargement : la pastille `Nouveau` revient pour les personnes qui avaient déjà validé la leçon.
3. Lancer `node scripts/verify.mjs` puis vérifier que la question apparaît bien en tête de session.

### Ajouter un cours

1. Ajouter une entrée dans `COURSES` : identifiant stable, nom, description, icône de `D` et dégradé.
2. Ajouter le ou les parcours dans `TR` avec `co` égal à l'identifiant du cours. Sans entrée `TR`, un cours qui a des leçons reçoit un parcours synthétique à son nom.
3. Ajouter les leçons **à la fin** de `L` avec `c: "<parcours>"`, puis leurs entrées `SP`.
4. Le cours devient sélectionnable dès que `hasLessons("<cours>")` renvoie `true` ; sinon il reste marqué « Bientôt ».
5. Tester le titre, les compteurs, l'examen, la révision, le retour à l'accueil et le rechargement.
6. Lancer `node scripts/verify.mjs`.

### Ajouter une leçon

1. Ajouter la leçon **à la fin** de `L` (ou assumer la migration des identifiants).
2. Renseigner `c` avec l'identifiant du parcours visé, ou laisser vide pour Cassandra.
3. Ajouter une entrée au même index dans `SP`, même si c'est `null`.
4. Choisir une icône existante dans `D`, ou en ajouter une.
5. Vérifier que le déblocage séquentiel fonctionne (`home()` verrouille tant que la précédente n'est pas validée).
6. Mettre à jour les compteurs du README si le nombre de leçons ou d'exercices change.
7. Lancer `node scripts/verify.mjs`.

### Corriger une réponse

- **QCM** : modifier `a`, pas l'ordre des options, sauf si toutes les options doivent être réécrites. Si tu introduis un mélange des options à l'affichage, il faut remapper `a` après le mélange.
- **Saisie** : ajouter une variante dans le tableau `t` plutôt que de relâcher la comparaison globale.
- **Blocs** : corriger les jetons de `b` dans l'ordre exact de la requête ; garder `x` crédible.

### Ajouter un énoncé de TP

1. Écrire le fragment HTML dans `SP` à l'index de la leçon.
2. Utiliser `<b>`, `<code>`, `<ul>`, `<li>` et échapper les caractères spéciaux (`&lt;`, `&gt;`).
3. Ne pas dupliquer une explication déjà présente dans `e`.
4. Vérifier le rendu dans le panneau repliable sur mobile.

### Modifier le design

1. Passer par les variables CSS de `:root` en premier.
2. Vérifier les deux thèmes (clair et sombre).
3. Vérifier le contraste avec le skill `antislop-human` si un couple de couleurs change.
4. Vérifier à 320 px de large, puis sur desktop.
5. Ne pas casser les cibles tactiles de 44 px minimum.

### Changer une clé de stockage

1. Écrire une migration au démarrage : lire l'ancienne clé, transformer, écrire la nouvelle, supprimer l'ancienne.
2. Garder la lecture de l'ancienne clé au moins une version.
3. Tester avec une progression existante, pas seulement avec un stockage vide.

## 9. Accessibilité

L'application doit rester utilisable au clavier et sur mobile.

- Chaque bouton icône a un `aria-label` explicite.
- Les groupes de choix utilisent `role="radio"` / `aria-checked` quand c'est pertinent.
- Le focus visible est global (`:focus-visible`). Ne pas le supprimer.
- Le sélecteur de cours est un dialogue : `aria-expanded` sur le bouton, `Échap` ferme, le focus est piégé dans le panneau et revient au bouton à la fermeture.
- Les blocs placés se réordonnent avec les flèches gauche/droite, se retirent avec `Retour arrière` ou `Suppr`.
- `Entrée` déclenche le bouton principal, sauf dans un `textarea` sans `Ctrl`/`Cmd`.
- `Échap` annule un glisser en cours.
- Les animations sont coupées par `prefers-reduced-motion`.
- Les feedbacks de correction sont annoncés (`role="status"` et `aria-live="polite"`).
- La pastille `Nouveau` est `aria-hidden="true"` ; le libellé du bouton de leçon précise « nouvelles questions à revoir ».
- Le mode libre est un `role="switch"` avec `aria-checked`.
- Ne pas bloquer le zoom (`user-scalable=no` interdit).

## 10. Sécurité

Le modèle de menace est limité : application statique, pas de compte, pas de serveur applicatif.

- Ne jamais injecter de HTML non échappé depuis une saisie utilisateur, un code importé ou une réponse de l'API cloud.
- Le code `PLP1` (et l'ancien `ECO1`) est une donnée non fiable : il est parsé, borné et validé avant fusion. Ne pas retirer ces contrôles. Le champ `n` (`P.seen`) est borné à 64 clés et ses valeurs sont filtrées par `mergeSeen`.
- `cassduo_sess` est une donnée locale non fiable : `readSess()` vérifie la version, la leçon, l'ordre des questions, les bornes et les identifiants de blocs avant restauration.
- Ne pas ajouter de secret, de clé API ou de token dans le fichier.
- Ne pas ajouter de dépendance distante sans demande explicite.
- Les liens externes conservent `rel="noopener noreferrer"`.
- La CSP n'est pas définie à cause du script inline ; si elle est ajoutée un jour, prévoir `'unsafe-inline'` ou externaliser, ce qui contredit la règle du fichier unique. Documenter le compromis.

## 11. Vérification

### Automatique

```sh
node scripts/verify.mjs
```

Le script vérifie :

- la présence du doctype, de `lang="fr"`, du viewport et de `#app` ;
- la compilation du script inline ;
- la structure de `L` : tableau non vide, exercices non vides, un seul type de réponse par exercice ;
- les QCM : options non vides et index `a` dans les bornes ;
- les saisies : variantes non vides ;
- les blocs : `b` non vide, `x` valide, aucun jeton vide ;
- les questions de cours : `co: 1`, QCM obligatoire, `cv` entier supérieur ou égal à 2 ;
- la longueur de `SP` égale à celle de `L` ;
- l'unicité des identifiants ;
- les clés de stockage `cassduo`, `cassduo_ui` et `cassduo_sess` ;
- des avertissements si tous les QCM ont `a: 0`, si une bonne réponse dépasse de 10 caractères la plus longue des autres options, ou si un `TODO` reste dans le fichier ;
- des erreurs si `VERSION` est invalide ou si `eval` / `new Function` apparaît ;
- la coque PWA : manifeste JSON valide, icônes présentes aux bonnes dimensions, `apple-touch-icon` 180 × 180, métadonnées iOS, `sw.js` compilable, cache aligné sur `VERSION` et enregistrement du service worker dans `index.html`.

### Manuelle

À faire dans un navigateur, idéalement via `python3 -m http.server` :

1. La page d'accueil s'affiche sans erreur console.
2. Une leçon se lance, les 5 cœurs sont visibles, une mauvaise réponse retire un cœur.
3. Une bonne réponse affiche l'explication et ajoute l'XP attendu.
4. Un QCM, une saisie et un exercice de blocs fonctionnent.
5. Le glisser-déposer fonctionne à la souris et au doigt.
6. Les flèches réordonnent un bloc, `Retour arrière` le retire.
7. La progression survit à un rechargement. Une leçon quittée en cours (croix ou fermeture de l'onglet) est sauvegardée : l'accueil propose « Reprendre », avec la position, les cœurs, la sélection et le brouillon ; « Recommencer cette leçon » repart de zéro, et terminer la leçon efface la reprise.
8. Le code `PLP1` se génère, se copie et s'importe dans un autre profil de navigateur ; un ancien code `ECO1` s'importe encore.
9. L'examen blanc tire 20 questions et affiche une note sur 20.
10. La révision des erreurs ne contient que les exercices ratés.
11. Chaque script (CQL, MQL) est complet une fois son parcours validé.
12. Le thème sombre et le thème clair sont lisibles.
13. La taille de texte 130 % ne casse pas la mise en page.
14. À 320 px, aucun débordement horizontal.
15. La réinitialisation demande bien deux appuis.
16. Le bouton rouge SKIP, à droite du bouton principal, affiche la bonne réponse, n'ajoute pas d'XP et envoie la question dans la révision.
17. Le format « 100 % écrit » et « 100 % blocs » s'applique aux questions des leçons, module par module, avec le même nombre de questions que le module. Les QCM sont convertis. L'examen et la révision restent en format normal. Le réglage se change depuis les paramètres.
18. Le mode libre débloque toutes les leçons, survit au rechargement, et se désactive depuis les paramètres.
19. Une leçon déjà validée affiche la pastille « Nouveau » après l'ajout d'une question de cours, puis la perd une fois refaite.
20. Le sélecteur de cours s'ouvre en haut, le cours actif est entouré, les cours sans contenu sont marqués « Bientôt » et désactivés.
21. Changer de cours met à jour le titre, les parcours, les compteurs, l'examen blanc et la révision ; le choix survit au rechargement.
22. Le sélecteur se ferme au clic extérieur et avec `Échap`, le focus revient au bouton, et la page ne défile pas derrière.
23. Un cours enregistré mais devenu vide (ou inconnu) retombe sur NoSQL au chargement.
24. Le manifeste, les icônes et `sw.js` se chargent sans 404 ; `navigator.serviceWorker.ready` passe.
25. Après un premier chargement en `http(s)`, couper le réseau et recharger : l'application s'ouvre encore.
26. Sur iPhone, Partager › « Sur l'écran d'accueil » installe l'icône et le lancement est en plein écran. Le stockage de l'app installée étant isolé de Safari, la progression se transfère avec un code `PLP1`.
27. Le cours Java affiche 12 leçons dans le parcours POO · Java ; l'examen blanc et la révision ne tirent que ses questions, et les panneaux « Rappel du cours » s'ouvrent sur les exercices de saisie et de blocs.
28. Le cours Machine Learning affiche 10 leçons dans le parcours ML · ECE Lyon ; l'examen blanc et la révision ne tirent que ses questions.
29. Les panneaux « Carte mémo » s'ouvrent sur les exercices de saisie et de blocs du cours Machine Learning ; les QCM n'en affichent pas, et le script CQL/MQL n'apparaît pas dans ce cours.
30. La carte mémo du projet résume le cycle en cinq étapes ; le cours détaillé peut en mentionner huit, sans que les exercices ne se contredisent.

## 12. Skills du projet

Les skills sont dans `.agents/skills/`. OpenCode les découvre automatiquement ; ils sont aussi compatibles avec la convention `.claude/skills`. Les copies locales ont priorité sur les skills globaux de même identifiant.

| Skill | Charger quand… |
| --- | --- |
| `antislop` | toujours, comme filtre de base avant de produire du code ou du texte |
| `antislop-ui` | modification de l'interface, des couleurs, de la mise en page ou du motion |
| `antislop-layoutmobile` | mise en page responsive, grilles, débordements, cibles tactiles |
| `antislop-human` | contraste, clavier, focus, états, accessibilité |
| `antislop-code` | écriture ou nettoyage de commentaires |
| `antislop-copywriting` | textes visibles : titres, boutons, messages, explications |
| `frontend-design` | nouvelle direction visuelle ou refonte d'un écran |
| `frontend-a11y` | formulaires, modales, navigation clavier, ARIA |
| `emil-design-eng` | polish d'interaction, détails d'animation, sensation générale |
| `animate` | ajout d'une animation ou d'une transition |
| `review-animations` | critique d'une animation existante |
| `break-ui` | test avec des données extrêmes : noms longs, zéro élément, emoji |
| `code-review` | relecture d'une branche ou d'un diff |
| `security-review` | ajout d'une entrée utilisateur, d'un stockage ou d'un import |
| `ecotrack-app` | toute modification de `index.html` : modèle de contenu, état, rendu, vérification |

Charger un skill avec l'outil `skill` ou en le mentionnant `@skill-id`. Ne pas copier un skill global dans le projet sans raison : les skills globaux restent disponibles.

## 13. Pièges connus et dette

- **QCM anciens** : les anciens QCM du parcours Cassandra ont `a: 0`. Les QCM ajoutés, côté Cassandra, Documents, Java et Machine Learning, varient les positions ; toutes les options sont mélangées au rendu.
- **XP d'examen** : `check()` incrémente `S.xp`, mais `finish()` ne l'ajoute pas à `P.xp` pour un examen. Le total permanent ne bouge donc pas pendant un examen blanc.
- **`ans()` et les variantes** : pour une saisie, `ans()` renvoie la première variante acceptée. L'indice affiché prend les trois premiers mots de cette variante. Ordonner les variantes en conséquence.
- **`nz()` supprime tous les espaces** : `SELECT*FROM` passerait la comparaison. C'est tolérant et volontaire ; ne pas s'appuyer dessus pour valider une syntaxe CQL.
- **`spCard` dépend de `parseInt(ex.id)`** : changer le format d'identifiant casse les énoncés de TP.
- **Cache PWA** : `sw.js` précache la coque et sert les navigations en réseau d'abord. Incrémenter `VERSION` et `CACHE` ensemble ; `verify.mjs` refuse un cache désaligné.
- **iOS** : l'installation passe par Safari › Partager › « Sur l'écran d'accueil ». La barre d'état reste en style `default` pour rester lisible dans les deux thèmes. Le service worker exige `https` ou `localhost`.
- **Polices distantes** : Google Fonts peut être bloqué ; les fallbacks système prennent le relais. Une fois visitées, les polices sont mises en cache par le service worker.
- **`VERSION`** : constante en haut du script, affichée dans les paramètres et le pied de page. L'incrémenter pour toute livraison visible.
- **`.DS_Store`** : anciennement suivi par Git, désormais ignoré et retiré de l'index.
- **Pas de tests navigateur automatisés** : la vérification est statique plus une checklist manuelle.
- **Mode libre** : il débloque les leçons, pas les boutons « Mon script CQL/MQL », qui restent liés à la validation complète du parcours.
- **Skip** : en leçon, une question passée compte 0 et part dans la révision, mais ne retire pas de cœur. En examen, elle compte comme une erreur.
- **Modes convertis** : les questions des leçons en format 100 % écrit / 100 % blocs sont générées au runtime par `fmtEx` (QCM vers saisie ou mots, commandes vers l'autre format). L'examen et la révision ne sont pas convertis. Le contenu dérivé n'est pas contrôlé par `verify.mjs`, qui ne lit que `L`.
- **Cours sans leçons** : `hasLessons()` décide de la disponibilité. Ne pas rendre un cours vide sélectionnable ; le sélecteur affiche « Bientôt » et un état désactivé. Les trois cours actuels ont du contenu.
- **Carte mémo ML** : `CARTE_ML.pdf` résume le cycle en cinq étapes, tandis que la séance 1 en détaille huit. Les exercices suivent la carte mémo et les séances 1 à 7 ; les fiches plus détaillées (ROC, moyennes macro/weighted, forêts, boosting) restent hors du parcours principal ou en culture générale.
- **Numérotation** : `home()` calcule `pos` à partir des leçons du cours. Ne pas revenir à `k+1` avec l'index global, sinon Java commencerait au numéro 27.
- **Record d'examen** : `P.best` reste global à l'application, même si l'examen ne tire que des questions du cours sélectionné.
- **Reprise de leçon** : une seule session est conservée, pour une leçon à la fois. Les examens et la révision ne sont pas repris. `readSess()` rejette une session dont la version, la leçon ou l'ordre des questions ne correspond plus au contenu actuel.

## 14. Definition of done

Une modification est terminée quand :

- `node scripts/verify.mjs` passe sans erreur ;
- la checklist manuelle de la section 11 a été déroulée pour les zones touchées ;
- il n'y a pas d'erreur dans la console du navigateur ;
- les thèmes clair et sombre restent lisibles ;
- le parcours clavier et le tactile fonctionnent ;
- la progression existante n'est pas cassée ;
- le contenu CQL et MQL a été relu ;
- `README.md` et `AGENTS.md` sont à jour si le modèle de contenu, les commandes ou les fonctionnalités changent ;
- `VERSION` est incrémenté si le changement est visible pour l'utilisateur, et le cache `poulpo-v<N>` de `sw.js` suit ;
- la PWA s'installe et se relance hors ligne sur un serveur `http(s)`.
