# Fiche de révision complète – Programmation Orientée Objet en Java

*Basée sur le cours de L. Debize (ECE B2) et les TP1 à TP6. Objectif : QCM sur les notions (pas de code à écrire), mais il faut savoir LIRE du code.*

## 1. Les bases : objet, classe, instance

- **Objet** : quelque chose de concret de la vraie vie. Il possède des caractéristiques (les **attributs**) et réalise des actions (les **méthodes**). Exemples : un bouton (graphique), un rendez-vous (non graphique : date, heure, contenu, fréquence ; méthode : déplacer).
- **Classe** : le « plan de fabrication » des objets. Une classe définit des **attributs**, des **méthodes** et des **événements**.
- **Objet = instance d'une classe** : un objet est une variable dont le type est une classe, c'est la réalisation concrète d'une classe.
- **Attribut** : variable incluse dans une classe, qui mémorise une information propre à l'objet.
- **Méthode** : fonction ou procédure incluse dans une classe, qui réalise des traitements sur l'objet.
- **Événement** : module dont le créateur de l'objet écrit le contenu, exécuté quand un événement se déclenche sur l'objet.
- **Pourquoi des objets ?** Trois avantages : **lisibilité** (variables et fonctions regroupées par thème), **optimisation** (éviter les répétitions inutiles), **réutilisabilité** (dans le même programme mais aussi en dehors).
- **Histoire** : SmallTalk (1972) = ancêtre des langages objets ; C++ (1985) a fait de l'objet un standard ; Java (1996) a instauré la notion de « tout objet ».
- **Diagramme de classe UML** : rectangle en 3 parties = nom de la classe / attributs / méthodes.

## 2. Les 3 piliers de la POO

1. **Encapsulation** (1er pilier)
2. **Héritage** (2e pilier)
3. **Polymorphisme** (3e pilier)

## 3. Encapsulation

**But** : protéger les attributs et méthodes de la classe pour qu'ils ne soient pas accessibles aux autres développeurs.

### Les mots-clés de visibilité

| Visibilité | Qui peut y accéder (selon le cours) | Symbole UML |
| --- | --- | --- |
| `private` | Seulement le code de la classe elle-même | − |
| `protected` | La classe et ses classes dérivées (sous-classes) | # |
| `public` | Toutes les autres classes (extérieur compris) | + |

Tableau d'accessibilité du cours :

| Visibilité | Classe | Classes dérivées | Extérieur |
| --- | --- | --- | --- |
| public | oui | oui | oui |
| protected | oui | oui | non |
| private | oui | non | non |

*(Nuance hors cours : en vrai Java, `protected` donne aussi accès aux classes du même package. Pour le QCM, retenir la version du cours.)*

### Principe de l'encapsulation

- **Tous les attributs sont privés.**
- On crée des **méthodes publiques** pour lire ou écrire dedans :
  - **Accesseur (getter, `get`)** : récupère le contenu d'une propriété privée.
  - **Mutateur (setter, `set`)** : modifie le contenu d'une propriété privée (on dit « valoriser » une propriété = lui affecter une valeur).
- Une méthode interne (ex. `digerer()` de Chat) peut être `private` : elle n'est pas appelable depuis l'extérieur (`felix.digerer(0.5f)` ne fonctionne pas car private), mais elle peut être appelée par une autre méthode de la même classe (`manger()` appelle `digerer()`).
- Une méthode qui ne renvoie rien a pour type de retour `void`.

### Exemple du cours (classe Chat)

```java
public class Chat {
    private float poids;
    public float getPoids() { return this.poids; }          // accesseur
    public void setPoids(float poids) { this.poids = poids; } // mutateur
}
```

### Règle de conception retenue dans le TP1

Certaines caractéristiques sont fixées à l'instanciation et ne doivent plus changer (id, brand, model) : on crée un **getter mais PAS de setter**. Celles qui peuvent évoluer (ram, cpuFrequency) ont getter ET setter.

## 4. Constructeur, destructeur, instanciation

### Constructeur

- Permet de **créer une instance** d'un objet ; on peut le redéfinir pour passer les valeurs des attributs en paramètres.
- **Toujours nommé du nom de la classe.**
- **On ne précise pas de type de sortie** (pas de `void`, pas de type de retour).
- Exemple : `public Chat(String couleur, float poids, int pattes) { this.couleur = couleur; ... }`

### Destructeur

- Dans certains langages (C++, PHP, C#...), méthode appelée automatiquement à la destruction d'un objet pour faire les derniers nettoyages ; en général le nom de la classe précédé de `~`.
- **Ce concept n'existe pas en Java** : c'est le **Garbage Collector** (ramasse-miettes), programme qui tourne en arrière-plan, qui « fait le ménage » et libère la mémoire quand des instances ne sont plus utilisées.

### Instanciation

```java
Chat felix = new Chat("marron", 4.2f, 4);   // new + appel du constructeur
felix.miauler();
felix.manger(0.5f);
```

- Le mot-clé `new` crée l'objet. Le point `.` permet d'accéder aux méthodes/attributs accessibles.
- Le programme principal est la méthode `public static void main(String[] args)`.

## 5. Héritage (2e pilier)

### Définition

- Une classe peut **hériter** d'une autre. La classe fille a accès à **tous les membres qui ne sont pas privés** de la classe mère, comme si c'étaient les siens.
- Classe mère = **classe de base**. Classe fille = **classe dérivée**.
- **Intérêt** : quand une classe est un cas particulier d'une autre ; évite de redéfinir des membres qui existent déjà.
- Mot-clé Java : **`extends`** (`public class Chat extends Mammifere`).

### Règles

- Une classe **ne peut hériter que d'UNE seule** autre classe.
- Une classe peut être **dérivée plusieurs fois** (plusieurs filles pour une même mère).
- Les membres `private` de la mère ne sont pas accessibles directement dans la fille ; les membres `protected` et `public` le sont.

### Exemple du cours

Mammifere (poids, couleur ; manger, seDeplacer, digerer protégée) → Chat (pattes ; miauler) et Dauphin (nageoires ; sauter). Si `digerer()` est `protected`, seules Mammifere, Chat et Dauphin y ont accès.

### Héritage multiple

- Une classe hérite de plusieurs classes. **Existe en C++, n'existe PAS en Java ni en C#** (jugé trop dangereux).
- **Problème** : conflit d'héritage si les classes mères ont des membres de même nom. Exemple du canard : il devrait hériter de Animal volant, Animal courant, Animal nageant, qui héritent toutes de Animal → il hériterait trois fois des champs `vitesse` et `poids`.
- **Solution en Java : les interfaces** (voir section 12).

## 6. Polymorphisme (3e pilier)

**Définition** : il y a polymorphisme lorsque **plusieurs méthodes portent le même nom**. Deux types : la **surcharge** et la **redéfinition**.

|  | Surcharge (overload) | Redéfinition (override) |
| --- | --- | --- |
| Nom | identique | identique |
| Signature | **différente** (nombre ou type de paramètres) | **identique** |
| Où ? | dans la même classe | dans **deux classes** dont l'une hérite de l'autre |
| Exemple | constructeur sans paramètre + constructeur avec paramètres ; `manger(float)` et `manger(Mammifere)` | `seDeplacer()` réécrite dans Chat et Dauphin |

- **Signature** d'une méthode = son nom + le nombre et le type de ses paramètres. Deux méthodes ont des signatures différentes si elles n'ont pas le même nombre de paramètres OU des paramètres de types différents.
- **Surcharge de constructeur** : un constructeur par défaut (sans argument) + un constructeur avec arguments (TP3).
- **Redéfinition** : Chat et Dauphin réécrivent `seDeplacer(float x, float y)` de Mammifere (affichent « Je marche en reniflant l'air » / « Je nage et je saute »).
- **`toString()`** : méthode de la classe `Object` (dont **toutes les classes héritent**), redéfinie dans chaque classe pour afficher les attributs (TP3).

## 7. this et super

- **`this`** : désigne **l'instance de la classe actuelle**.
- **`super`** : désigne **l'instance de la classe mère**.

```java
public class Chat extends Mammifere {
    public void seDeplacer(float x, float y) { ... }
    public void maFonction() {
        this.seDeplacer(1,2);   // méthode de la classe Chat
        super.seDeplacer(2,-1); // méthode de la classe Mammifere
    }
}
```

- `this.poids = poids;` dans un constructeur/setter : distingue l'attribut (`this.poids`) du paramètre (`poids`).
- `super(poids);` dans le constructeur d'une fille : appelle le constructeur de la classe mère (ex. `Chat(float poids) { super(poids); }`).
- **TP3** : dans `Laptop` et `Server`, `toString()` fait appel à `super.toString()` pour afficher les attributs de Computer, afin de **ne pas écrire deux fois les mêmes instructions**.

## 8. Le mot-clé final

`final` permet d'**interdire** :

- l'**héritage d'une classe** (`public final class Chaton extends Chat` → `ChatonSiamois extends Chaton` est interdit) ;
- la **redéfinition d'une méthode** ;
- la **modification d'une propriété** (`final int pattes = 4;` → `this.pattes = pattes;` dans un setter est interdit).

Idée : `final` = « on ne peut plus changer / étendre / redéfinir ».

## 9. Classe métier vs classe technique

- **Classe métier** : décrit un objet qui a une **vie propre** (ex. `Chat`, `Computer`).
- **Classe technique** : classe « **boîte à outils** » qui facilite certaines manipulations ; **réutilisable d'un projet à l'autre** ; beaucoup existent déjà (ex. `Date`, `ArrayList`).
- On peut créer une classe héritant d'une classe technique existante pour ajouter des fonctionnalités.

## 10. Collections et itérateurs

### Collections

- Parmi les classes techniques, la **collection** est plus adaptée que les **tableaux** pour regrouper des objets : on peut **ajouter et supprimer facilement**.
- C'est une **classe générique** : elle manipule un type non défini à l'avance. En Java le type générique est noté **`E`** (comme *Elements*) : `Collection<E>`.
- Méthodes principales : `size()` (nombre d'objets), `add(E e)` (ajoute), `remove(Object o)` (supprime l'objet), `contains(Object o)` (vrai si présent).

```java
ArrayList<Mammifere> mammiferes = new ArrayList<Mammifere>();
mammiferes.add(monMammifere);
mammiferes.get(k).seDeplacer();       // élément au rang k
for (Mammifere m : mammiferes) { m.seDeplacer(); }   // foreach
```

### Pourquoi les itérateurs ?

- Avec `ArrayList` on peut utiliser un foreach ou une boucle avec `get(i)`.
- Mais si on veut **s'arrêter dès qu'on a trouvé** l'objet → on préfère un `while` (pas de foreach).
- Si on remplace `ArrayList` par `ConcurrentLinkedQueue`, **`get(i)` n'existe plus** → le code ne compile plus.
- **Solution : les itérateurs**, qui fonctionnent avec tous les types de collections :

```java
Iterator<Mammifere> it = mammiferes.iterator();
while (it.hasNext()) {
    it.next().seDeplacer();
}
```

- `hasNext()` : vrai s'il reste un élément ; `next()` : renvoie l'élément suivant et avance.
- **TP4** : si le code fonctionne toujours en passant d'`ArrayList` à `ConcurrentLinkedQueue`, c'est qu'on a bien utilisé les itérateurs.

## 11. Composition, agrégation, cardinalité

### Composition

- Un objet complexe est **composé d'autres objets** ; l'association qui les unit est la **composition**.
- Définie au niveau des **classes**, mais les liens sont bâtis entre les **instances**.
- Les objets qui forment l'objet composé sont les **composants**.
- Exemple : Cheval composé de Tete et Jambe. **Appartenance forte** : un composant n'est pas partagé et **disparaît avec l'objet composé**.
- UML : **losange PLEIN** côté objet composé.

### Agrégation

- **Appartenance faible** : les composants **peuvent être partagés** entre plusieurs objets complexes et **ne disparaissent pas** avec le propriétaire.
- Exemple : ChevalHarnache = Tete + Jambes (composition) + Selle (agrégation, la selle survit à la mort du cheval et peut être partagée).
- UML : **losange VIDE**.

|  | Composition | Agrégation |
| --- | --- | --- |
| Force du lien | forte | faible |
| Partage des composants | non | oui |
| Si l'ensemble disparaît | les composants disparaissent | les composants survivent |
| Losange UML | plein | vide |

### Cardinalité

La cardinalité à une extrémité d'une association indique **à combien d'instances de la classe située à cette extrémité une instance de la classe de l'autre extrémité est liée**.

| Notation | Signification |
| --- | --- |
| `0..1` | zéro ou une fois |
| `1` | une et une seule fois |
| `*` | de zéro à plusieurs fois |
| `1..*` | de une à plusieurs fois |
| `M..N` | entre M et N fois |
| `N` | N fois |

Exemple : un cheval harnaché possède 1 tête, 4 jambes, 1 selle ; une tête, une jambe et une selle n'appartiennent qu'à un seul cheval.

### Implémentation en Java

C'est le cheval (le tout) qui possède les attributs :

```java
private Tete tete;               // une seule → attribut simple
private ArrayList<Jambe> jambes; // plusieurs → collection
private Selle selle;             // une seule → attribut simple
```

La limitation à 4 jambes se fait **dans le code des méthodes**, de même que la gestion de la survie de la selle à la mort du cheval.

## 12. Classes abstraites

- Une **classe abstraite** définit un **concept abstrait, incomplet ou théorique**. Elle rassemble des éléments communs à plusieurs classes dérivées. **Elle n'est pas destinée à être instanciée** (on ne peut pas faire `new` dessus).
- Elle s'oppose aux **classes concrètes**, qui sont **instanciables**.
- Mot-clé : **`abstract`**, sur la classe et sur les méthodes abstraites.

```java
public abstract class Mammifere {
    public abstract void seDeplacer(float x, float y); // pas de corps
}
public class Chat extends Mammifere {
    public void seDeplacer(float x, float y) { ... }   // on la définit
}
```

### Déclarer vs définir (distinction très « QCM »)

- **Déclarer** une méthode : dire **ce qu'elle doit faire**, sans dire comment (signature seule, pas de corps).
- **Définir** une méthode : dire **comment** elle le fait = l'**implémenter** (écrire le corps).
- Une méthode abstraite est seulement **déclarée** ; cela **oblige toutes les classes qui en héritent à la définir** (l'implémenter).

### UML

Classe ou méthode abstraite en *italique* ; classe concrète en **gras**.

### TP5

- Ajout d'une méthode abstraite `update()` dans `Computer` (mise à jour de l'OS) + attribut `version` (getter public, `setVersion` **protégé**).
- `Laptop.update()` : demande l'autorisation à l'utilisateur en ligne de commande ET batterie ≥ 50 %. `Server.update()` : automatique.
- Une fois `Computer` abstraite, on ne peut plus faire `new Computer(...)` pour le desktop. **Solution : créer une classe concrète `Desktop` qui hérite de `Computer`** et définit `update()`.

## 13. Interfaces

### Pourquoi ?

L'héritage multiple est interdit en Java (et dans beaucoup de langages, autorisé en C++) → il est **remplacé par la notion d'interface**.

### Caractéristiques d'une interface

- C'est une sorte de **classe abstraite** : elle **déclare** des méthodes que doivent avoir les objets qui en dérivent.
- Elle **ne définit pas le comportement** de ses méthodes.
- Elle **ne possède pas de champs**, sauf des **constantes de classe** (**publiques, statiques et finales**).
- Une classe qui dérive d'une interface **l'implémente** (mot-clé **`implements`**).
- C'est un **contrat** : une classe mère « vide » qui oblige les classes qui l'implémentent à **définir obligatoirement** ses méthodes.
- **On ne récupère aucune méthode déjà écrite** (contrairement à l'héritage).
- **Une interface peut hériter d'une autre interface.**
- Une classe peut **implémenter plusieurs interfaces** (virgules) tout en n'héritant que d'une seule classe.
- UML : stéréotype «interface» ; **flèche pointillée à triangle vide** = implémentation ; **flèche pleine à triangle vide** = héritage.

### Exemple du canard

```java
public abstract class Animal { private float poids; public Animal(float poids){ this.poids = poids; } public void seDeplacer(float vitesse){...} }
interface Volant  { void voler(); }
interface Courant { void courir(); }
interface Nageant { void nager(); }

public class Chat extends Animal implements Courant { ... }
public class Canard extends Animal implements Volant, Courant, Nageant { ... }
```

- Le chat **hérite** d'Animal et **implémente** Courant. Le canard hérite d'Animal et implémente Volant, Courant, Nageant ; il a ses propres vitesses (vol, course, nage) et appelle `super.seDeplacer(vitesse)`.
- Les problèmes de champs triplés (poids, vitesse) disparaissent car une interface n'a pas de champs.

### TP6

- Deux interfaces : **`Connected`** (`connect()`, `disconnect()`) et **`Gamer`** (`play()`, `stop()`).
- `Computer` est abstraite ; `Server`, `Laptop`, `Desktop` en héritent.
- **Server** implémente Connected. **Laptop** implémente Connected et Gamer. **Desktop** implémente Connected et Gamer.

## 14. Synthèse des TP (parc d'ordinateurs)

| TP | Notion | Ce qu'on fait |
| --- | --- | --- |
| TP1 | Attributs, accesseurs, mutateurs, constructeur, instanciation | Classe `Computer` (id, brand, model, ram, cpuFrequency), attributs privés, constructeur complet, getters ; setters seulement pour ram et cpuFrequency ; menu console |
| TP2 | Héritage | `Laptop` (screen, batteryLoad) et `Server` (bayNumber, raid) héritent de `Computer` ; attribut `status` ; `start()`, `halt()` ; `sleep()`, `load()` (100 %), `run(time)` (−10 % par heure) pour le portable ; `setStatus()` **protégé** |
| TP3 | Polymorphisme | Surcharge de constructeurs (sans marque ni modèle ; constructeur par défaut) ; redéfinition de `toString()` avec `super.toString()` ; ajout du Desktop |
| TP4 | Collections, itérateurs, composition | Collection de `Computer` (menu voir/ajouter/modifier/supprimer) ; `instanceof` + cast ; `Computer` composé de `Partition` (cardinalité 1 — 1..\*) ; ArrayList puis ConcurrentLinkedQueue grâce aux itérateurs |
| TP5 | Classes abstraites | `Computer` abstraite, `update()` abstraite ; création de la classe concrète `Desktop` |
| TP6 | Interfaces | `Connected` et `Gamer` implémentées par Server / Laptop / Desktop |

### instanceof et cast (TP4)

```java
if (myComputer instanceof Laptop) {
    Laptop laptop = (Laptop) myComputer; // cast nécessaire
    laptop.load();                        // méthode propre à Laptop
}
```

- `instanceof` teste si l'objet est bien (une instance de) cette classe.
- Le **cast** est nécessaire pour utiliser les méthodes **propres à la classe fille** quand la variable est typée avec la classe mère (`Computer`).
- Une collection de `Computer` peut contenir des `Laptop`, `Server`, `Computer` (principe de l'héritage).

### Composition Computer / Partition (TP4)

- Un `Computer` est composé de plusieurs `Partition` (C:, D:, E:...) : cardinalité **1 côté Computer, 1..\* côté Partition** (losange plein).
- `Partition` : letter, size ; `Partition(letter, size)`, `getLetter()`, `getSize()`, `setSize(size)`.
- Méthodes de `Computer` : `add(partition)`, `remove(partition)`, `remove(int index)`, `modify(partition, newSize)`, `modify(int index, newSize)`, `set(int index, partition)` (remplace la partition à l'index). Plusieurs méthodes du même nom = **surcharge**.

## 15. Glossaire express

| Terme | Définition courte |
| --- | --- |
| Classe | Plan de fabrication des objets |
| Objet / instance | Réalisation concrète d'une classe |
| Attribut | Variable de la classe |
| Méthode | Fonction de la classe |
| Accesseur / getter | Lit un attribut privé |
| Mutateur / setter | Modifie un attribut privé |
| Constructeur | Crée l'instance, même nom que la classe, pas de type de retour |
| Garbage Collector | Libère la mémoire automatiquement (pas de destructeur en Java) |
| Encapsulation | Protéger les membres (attributs privés, accès via méthodes publiques) |
| Héritage | `extends`, la fille reprend les membres non privés de la mère |
| Surcharge | Même nom, signatures différentes |
| Redéfinition | Même nom, même signature, classe fille |
| this / super | Instance courante / instance de la classe mère |
| final | Interdit héritage, redéfinition ou modification |
| Classe métier | Objet avec vie propre |
| Classe technique | Boîte à outils réutilisable |
| Collection | Regroupe des objets, générique `<E>` |
| Itérateur | `hasNext()` / `next()`, parcourt toute collection |
| Composition | Appartenance forte, losange plein |
| Agrégation | Appartenance faible, losange vide |
| Cardinalité | Nombre d'instances liées (1, 0..1, *, 1..*, M..N) |
| Classe abstraite | Non instanciable, `abstract`, peut avoir des méthodes déclarées sans corps |
| Interface | Contrat de méthodes déclarées, `implements`, pas de champs sauf constantes |

## 16. Pièges classiques de QCM (Vrai / Faux corrigés)

1. *Un constructeur a un type de retour `void`.* **Faux** : aucun type de retour, nom = nom de la classe.
2. *Java possède un destructeur `~Chat()`.* **Faux** : c'est le Garbage Collector.
3. *Une classe Java peut hériter de deux classes.* **Faux** : une seule classe (`extends`), mais plusieurs interfaces.
4. *Une classe peut implémenter plusieurs interfaces.* **Vrai.**
5. *Une interface peut contenir des attributs d'instance.* **Faux** : seulement des constantes (public static final).
6. *Une classe qui implémente une interface récupère le code des méthodes.* **Faux** : aucune méthode déjà écrite, elle doit toutes les définir.
7. *On peut instancier une classe abstraite.* **Faux.**
8. *Une classe qui hérite d'une classe abstraite doit définir ses méthodes abstraites.* **Vrai** (sinon elle reste abstraite).
9. *Surcharge = même nom ET même signature dans deux classes liées par héritage.* **Faux** : c'est la **redéfinition**. La surcharge = signatures différentes.
10. *Un membre `private` de la mère est accessible dans la fille.* **Faux.** Il faut `protected` ou `public`.
11. *Un membre `protected` est accessible depuis l'extérieur (n'importe quelle classe).* **Faux** (selon le cours : classe + classes dérivées).
12. *Un attribut `final` peut être modifié par un setter.* **Faux.**
13. *Une classe `final` peut avoir des classes filles.* **Faux.**
14. *`super` désigne la classe mère, `this` la classe actuelle.* **Vrai.**
15. *Composition = losange vide.* **Faux** : plein. Le losange vide est l'agrégation.
16. *En agrégation, si le tout disparaît, les composants disparaissent.* **Faux** (c'est la composition).
17. *Le polymorphisme se limite à la redéfinition.* **Faux** : surcharge + redéfinition.
18. *Avec `ConcurrentLinkedQueue`, on peut utiliser `get(i)`.* **Faux** : d'où les itérateurs.
19. *Un itérateur se parcourt avec `hasNext()` et `next()`.* **Vrai.**
20. *Les attributs doivent normalement être publics.* **Faux** : privés (encapsulation).
21. *Toutes les classes Java héritent de `Object`, donc de `toString()`.* **Vrai.**
22. *Déclarer une méthode = écrire son corps.* **Faux** : c'est la **définir**.
23. *L'héritage multiple existe en C++ mais pas en Java.* **Vrai.**
24. *Dans `Chat extends Mammifere`, `Chat` est la classe de base.* **Faux** : Chat = classe dérivée/fille, Mammifere = classe de base/mère.
25. *Une collection est une classe générique notée `<E>`.* **Vrai.**

## 17. Questions d'auto-évaluation (réponses courtes)

1. **Citer les 3 piliers de la POO.** Encapsulation, héritage, polymorphisme.
2. **Différence classe / objet ?** La classe est le plan, l'objet est une instance concrète.
3. **Pourquoi mettre les attributs en `private` ?** Pour les protéger et contrôler l'accès via getters/setters.
4. **Qu'est-ce qu'un accesseur, un mutateur ?** Méthodes publiques de lecture (`get`) et d'écriture (`set`) d'un attribut privé.
5. **Quel mécanisme remplace le destructeur en Java ?** Le Garbage Collector.
6. **Quel mot-clé pour l'héritage ? pour implémenter une interface ?** `extends` ; `implements`.
7. **Pourquoi l'héritage multiple est-il interdit en Java ?** Risque de conflits (membres de mêmes noms, duplication des champs comme poids/vitesse du canard) ; on utilise les interfaces.
8. **Différence entre abstract class et interface ?** La classe abstraite peut avoir des attributs et des méthodes définies, et on en hérite (une seule) ; l'interface ne fait que déclarer des méthodes (contrat, pas de champs sauf constantes), et une classe peut en implémenter plusieurs.
9. **Que signifie « déclarer » et « définir » une méthode ?** Déclarer = dire ce qu'elle fait (signature) ; définir = implémenter comment.
10. **Que fait `final` sur une classe ? sur une méthode ? sur un attribut ?** Interdit d'en hériter ; interdit de la redéfinir ; interdit de modifier sa valeur.
11. **Composition vs agrégation avec exemple ?** Composition : tête/jambes du cheval (disparaissent avec lui). Agrégation : selle (partageable, survit).
12. **Que signifie la cardinalité `1..*` ?** De une à plusieurs fois (au moins une).
13. **À quoi sert `instanceof` ?** Tester le type réel d'un objet avant de le caster pour utiliser ses méthodes spécifiques.
14. **Pourquoi utiliser un itérateur ?** Parcourir n'importe quelle collection (même sans `get()`), et pouvoir s'arrêter en cours de route avec un `while`.
15. **Pourquoi `toString()` de `Laptop` appelle `super.toString()` ?** Pour ne pas dupliquer l'affichage des attributs de `Computer` : chaque classe affiche ses propres attributs.
16. **Que faire quand on rend `Computer` abstraite et qu'on avait un `desktop` instancié directement ?** Créer une classe concrète `Desktop extends Computer`.
17. **Donner la différence entre surcharge et redéfinition avec un exemple du cours.** Surcharge : `manger(float)` / `manger(Mammifere)` ou constructeurs. Redéfinition : `seDeplacer()` dans Chat/Dauphin.
18. **Quelle classe est « classe métier », laquelle est « technique » ?** Chat = métier ; Date = technique.
19. **Quelle est la visibilité de `setStatus()` dans `Computer` (TP2) et pourquoi ?** Protégée (#) : utilisable par la classe et ses filles (start, halt, sleep) mais pas de l'extérieur.
20. **Quelles interfaces implémente chaque classe au TP6 ?** Server : Connected ; Laptop : Connected + Gamer ; Desktop : Connected + Gamer.

## 18. Mémo UML (symboles)

- `+` public, `−` privé, `#` protégé.
- **Héritage** : trait plein, triangle vide vers la mère.
- **Implémentation d'interface** : trait pointillé, triangle vide vers l'interface.
- **Composition** : losange plein côté composé. **Agrégation** : losange vide.
- *Italique* = abstrait ; **gras** = concret ; «interface» = interface.

## 19. Sources conseillées par le cours

- Documentation Java officielle (docs.oracle.com/javase/7/docs/api/)
- Tutoriels Java (w3schools.com/java)
- « La bible de Java » (jmdoudoux.fr/java/dej/index.htm)
