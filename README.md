# Poulpo

Poulpo est une application web pour réviser le TP3 Cassandra (EcoTrack), le cours 4 sur le modèle document et le TP4 MongoDB, dans une interface façon Duolingo. Elle s'organise en cours : NoSQL aujourd'hui, Java et Machine Learning à venir. Un sélecteur en haut de l'accueil permet de changer de cours.

L'application est en ligne sur [poulpo.vercel.app](https://poulpo.vercel.app).

Tout tient dans un seul fichier : `index.html`. Pas de build, pas de dépendance, pas de framework, pas de serveur obligatoire.

## Contenu

- **26 leçons** : 13 pour le TP3 Cassandra (étapes du TP, théorie, commandes du cours) et 13 pour le cours Documents et le TP4 MongoDB.
- **203 exercices** : 111 QCM (dont 52 questions de cours), 41 commandes à taper, 51 commandes à reconstruire par blocs.
- **52 questions de cours ajoutées** : elles passent en tête de chaque leçon, avant les exercices techniques. Une pastille `Nouveau` signale les leçons déjà validées qui ont reçu ces questions.
- **Sélecteur de cours** : en haut de l'accueil, un bouton ouvre la liste des cours. Le cours actif est sélectionné, les cours sans contenu sont marqués « Bientôt ». L'accueil, l'examen et la révision se limitent au cours choisi.
- **Deux parcours dans le cours NoSQL** : Cassandra et Documents ; chaque parcours débloque ses leçons une à une, avec 5 cœurs par leçon.
- **Mode libre** : débloque toutes les leçons, même celles situées après une leçon non validée. Le réglage est conservé dans le navigateur.
- **Examen blanc** : 20 questions tirées au hasard dans le cours sélectionné, note sur 20 et record personnel.
- **Modes 100 % écrit / 100 % blocs** : un format qui s'applique aux questions des 26 modules, sans créer une session unique. Chaque module garde son nombre de questions ; les QCM deviennent des réponses à taper ou des mots à ordonner, les commandes changent de format. Réglable depuis l'accueil et les paramètres. L'examen blanc et la révision restent en format normal.
- **Sauter une question** : le bouton rouge SKIP, à droite du bouton principal, affiche la correction, donne 0 point, envoie la question dans la révision et ne retire pas de cœur.
- **Révision des erreurs** : les questions ratées du cours sélectionné reviennent dans une session dédiée.
- **Scripts CQL et MQL** : une fois un parcours terminé, l'application génère le script complet correspondant, prêt à copier.
- **Sauvegarde locale** : progression, XP, série et erreurs dans le navigateur.
- **Transfert entre appareils** : code `PLP1…` à copier-coller, sans compte ni serveur. Les anciens codes `ECO1…` restent acceptés.
- **Synchronisation cloud optionnelle** : si la page est hébergée dans un artifact claude.ai, la progression se synchronise via `window.claude`.
- **Confort** : thème sombre automatique, taille de texte réglable, animations (confettis, blocs, cœurs, progression) réduites si demandé, navigation clavier et glisser-déposer tactile.

## Lancer l'application

Le plus simple :

```sh
open index.html
```

Ou avec un petit serveur local, utile pour tester le presse-papiers et la persistance dans des conditions proches de la production :

```sh
python3 -m http.server 8000
# puis http://localhost:8000
```

L'application fonctionne aussi hors ligne une fois la page chargée. Les polices Google Fonts ont des fallbacks système si le réseau est absent.

## Vérifier le contenu

Un contrôle statique vérifie la syntaxe JavaScript, la structure des leçons, la cohérence des exercices, les clés de stockage et l'absence d'évaluation dynamique :

```sh
node scripts/verify.mjs
```

Le script échoue si un exercice n'a pas exactement un type de réponse, si un QCM pointe hors de ses options, si une réponse vide existe, si une question de cours n'est pas un QCM avec un `cv` valide, si le tableau des énoncés du TP ne correspond plus aux leçons, ou si la constante `VERSION` est absente ou invalide.

## Structure

```text
.
├── index.html              # application complète : HTML, CSS, JS et contenu
├── java/                   # supports du cours Java (PDF, fiche de révision, flashcards)
├── machine learning/       # supports du cours Machine Learning (PDF)
├── ressources/             # références visuelles (captures Duolingo, boutons)
├── scripts/
│   └── verify.mjs          # vérification statique du contenu
├── .agents/
│   └── skills/             # skills projet pour les agents de code
├── .github/
│   └── workflows/
│       └── verify.yml      # vérification automatique sur GitHub
├── AGENTS.md               # consignes complètes pour les agents IA
├── CONTRIBUTING.md         # règles pour contribuer
├── README.md
├── .editorconfig
├── .gitignore
└── .nojekyll
```

`java/` et `machine learning/` rassemblent les supports qui serviront à écrire les leçons des deux cours annoncés dans le sélecteur. `ressources/` contient les références visuelles de l'interface. Aucun de ces dossiers n'est chargé par l'application.

## Modèle de contenu

Les leçons vivent dans le tableau `L` de `index.html`. Chaque leçon a un nom, une icône, une liste d'exercices et un énoncé de TP optionnel. Le champ optionnel `c` la rattache à un parcours ; sans lui, elle appartient au parcours Cassandra. Les parcours sont déclarés dans `TR` avec leur cours parent (`co`), et les cours dans `COURSES`. Le cours NoSQL regroupe Cassandra et Documents ; Java et Machine Learning sont déclarés mais n'ont pas encore de leçons.

```js
{
  n: "Keyspace",
  ic: "database",
  ex: [
    {
      q: "Quelle stratégie de réplication pour un keyspace de TP sur un seul nœud ?",
      o: ["SimpleStrategy", "NetworkTopologyStrategy", "LocalStrategy", "RandomStrategy"],
      a: 0,
      e: "SimpleStrategy suffit pour un seul datacenter (ici replication_factor = 1)."
    }
  ]
}
```

Trois formes d'exercice, exclusives l'une de l'autre :

| Champ | Type | Réponse attendue |
| --- | --- | --- |
| `o` + `a` | QCM | index de la bonne option dans `o` |
| `t` | texte ou tableau de textes | réponse tapée, comparée sans casse ni espaces |
| `b` + `x` | blocs | suite ordonnée de `b`, avec `x` comme intrus |

Le champ `e` contient l'explication affichée après correction. Une question de cours porte en plus `co: 1` et `cv: <version>` : elle est affichée en tête de la leçon et déclenche la pastille `Nouveau` si la leçon était déjà validée. `AGENTS.md` détaille les invariants à respecter avant de modifier le contenu.

## Progression et sauvegarde

| Clé | Contenu |
| --- | --- |
| `cassduo` | progression complète : `done`, `xp`, `streak`, `last`, `best`, `wr`, `seen` |
| `cassduo_ui` | préférences : taille de texte, mode libre, format des leçons et cours sélectionné |
| `data/users/<id>/progress` | document cloud, uniquement si `window.claude` est disponible |

Les clés `cassduo` et `cassduo_ui` gardent leur nom historique : les renommer casserait les progressions existantes.

Le code de sauvegarde `PLP1.<base64url>.<somme>` contient les leçons validées, l'XP, la série, le record, les identifiants d'exercices à revoir et les versions de contenu déjà vues (`seen`). L'ancien préfixe `ECO1` reste accepté à l'import. La somme est un contrôle d'intégrité, pas une sécurité. À l'import, le code est validé puis fusionné sans jamais écraser une progression plus avancée.

## Déploiement

Le site est déployé sur Vercel : [poulpo.vercel.app](https://poulpo.vercel.app). Il est entièrement statique et peut aussi être servi depuis GitHub Pages, Netlify ou n'importe quel hébergeur de fichiers. Le fichier `.nojekyll` évite le traitement Jekyll sur GitHub Pages.

Aucune variable d'environnement, aucun secret et aucune étape de build ne sont nécessaires.

## Accessibilité

- Cibles tactiles d'au moins 44 px, focus visible, libellés ARIA sur les boutons icône.
- Navigation complète au clavier : `Entrée` valide, flèches gauche/droite réordonnent les blocs, `Retour arrière` retire un bloc, `Échap` annule un glisser.
- Animations désactivées avec `prefers-reduced-motion`.
- Les corrections sont annoncées aux lecteurs d'écran avec `role="status"` et `aria-live="polite"`.
- Thème sombre automatique avec `prefers-color-scheme`.
- Sélecteur de cours utilisable au clavier : `Échap` ferme le panneau et le focus reste piégé dans la boîte de dialogue.
- Taille de texte réglable de 90 % à 130 %.
- Zoom navigateur non bloqué.

## Limites connues

- Les anciens QCM du parcours Cassandra gardent leur réponse en position 0 (`a: 0`) ; les QCM ajoutés, côté Cassandra comme côté Documents, varient les positions. Les options sont mélangées à l'affichage.
- Le format 100 % écrit / 100 % blocs convertit les questions des leçons à la volée : un QCM devient une réponse à taper ou des mots à ordonner, une commande change de format. L'examen blanc et la révision restent en format normal.
- Le mode libre débloque les leçons, pas les boutons « Mon script CQL/MQL », qui restent liés à la validation complète du parcours.
- Le TP4 range les coordonnées GeoJSON en `[lat, lon]`, alors que le standard attend `[lon, lat]`. L'application suit l'ordre du TP et le rappelle dans les énoncés.
- Les trois `INSERT` complets (stations, mesures, events) se reconstruisent par blocs et non en saisie libre : la comparaison de chaîne exacte est trop punitive sur des collections imbriquées. La saisie reste utilisée sur les `UPDATE`, `DELETE` et `SELECT`.
- L'XP gagné pendant un examen blanc n'est pas ajouté au total permanent.
- Les cours sans leçons (Java et Machine Learning aujourd'hui) sont visibles dans le sélecteur mais désactivés : leurs supports sont dans le dépôt, mais les leçons ne sont pas encore écrites.
- Pas de service worker ni de manifeste : l'application n'est pas installable comme PWA.
- Les polices viennent de Google Fonts ; le rendu reste correct hors ligne grâce aux fallbacks.

## Contribuer

Lire `CONTRIBUTING.md` pour les règles humaines et `AGENTS.md` pour les conventions destinées aux agents de code. Avant toute proposition :

```sh
node scripts/verify.mjs
```

## Auteur

- GitHub : [abdu-63](https://github.com/abdu-63)
- Instagram : [@abdu.plt](https://www.instagram.com/abdu.plt/)
- LinkedIn : [Rahman Palta](https://www.linkedin.com/in/rahman-palta)
