# metaltura/platform

> **Dépôt archivé.** La bibliothèque metaltura tient maintenant dans un seul dépôt, [`metaltura/library`](https://github.com/metaltura/library), à partir de son étiquette [`v3.0.0`](https://github.com/metaltura/library/tree/v3.0.0) (PLAT-1780). Ce dépôt reste lisible à ses étiquettes `v1.0.0` à `v2.1.0`.

La pile de la plateforme Kogitec : les patrons qui écrivent, depuis un modèle de domaine ou un modèle d'entités déjà dessinées, une application de la plateforme, puis son projet npm sur les paquets `@kogitec/*` publiés. Contrairement aux deux autres piles, elle écrit directement dans le modèle `Platform` sans passer par une Application.

## Ce qu'il contient

- `models/DomainToPlatform.yaml` — la pile depuis un domaine (PLAT-720), dans le paquet `platform`. Le patron de tête `domainToPlatform` produit une entité modélisée par entité du domaine (`Platform:Entity`, qui hérite de `Platform:Doc` : un document rangé dans Mongo, avec une copie des champs de ses parents et ses relations, dont l'opposée est recopiée), puis le module du domaine, son menu et son application (PLAT-1324). Le module porte deux routes par entité qui a un écran : la route de sa liste (`Clients`, à l'adresse `/boutique/clients`) et la route d'un document (`Client`, à l'adresse `/boutique/client/<clé>`), écrites par `entityToScreen`. Le menu a une entrée par entité (`ClientMenu`) qui ouvre sa liste. L'application (`BoutiqueApplication`) nomme le module, sans route d'accueil. Chaque entité qui a un écran reçoit aussi, à la racine du modèle produit, sa liste, son écran et sa publication (PLAT-1046) ; la page de chacune de ses routes est une `Page` qui tient le document choisi et pose une carte de son écran. Sur la route d'un document, le document choisi est calculé d'après la clé de l'adresse, puis un clic dans la liste en choisit un autre sans changer l'adresse. Le modèle produit dépend de `PlatformComponents`, le catalogue des composantes que ces écrans posent. Le patron de tête est la classe `DomainToPlatformStack`, et son instance `domainToPlatform`. Le module, ses routes, son menu, l'application et l'écran de chaque entité sont écrits par les fonctions de `EntitiesToPlatform:platform.ScreenPattern` (PLAT-1459) : une correction de l'écran vaut pour les deux patrons.
- `models/EntitiesToPlatform.yaml` — le patron d'un modèle d'entités déjà dessinées (PLAT-1459), dans le paquet `platform`. Le patron de tête `entitiesToPlatform` se branche sur un modèle ou un package dont les éléments sont des entités de la plateforme (`Platform:Entity`). Il n'écrit aucune entité : il écrit dans la cible de son Mapping le module de la source et son application (`BibliothequeApplication`), et rien d'autre.
  - Le module porte le nom de la source en minuscules (`bibliotheque`) et son titre est ce nom mis en mots.
  - Chaque document de la source, packages compris et dans l'ordre de lecture, a la route de sa liste (`Livres`, à l'adresse `/bibliotheque/livres`), la route d'un document (`Livre`, à l'adresse `/bibliotheque/livre/<clé>`) et une entrée du menu (`LivreMenu`). Sa liste, son écran et sa publication sont écrits dans la cible comme pour un domaine, et la page de sa route pose l'écran. Ils nomment l'entité là où elle est dessinée (`Bibliotheque:Livre`).
  - Un document est une entité dont la chaîne `extends` atteint `Platform:Doc`. Une entité qui n'en est pas un n'a ni route ni écran, et le journal du serveur le dit avec son chemin (« Bibliotheque:Adresse: not a document, no screen »). Une seconde entité du même nom est sautée, et une source sans document n'écrit rien : le journal le dit aussi.
  - Une entité dont la liste, l'écran ou la publication prendrait un nom déjà pris n'a ni écran, ni route, ni entrée du menu, et le journal du serveur le dit (« Bibliotheque:Auteur: the name AuteurScreen is already taken, no screen »). De même pour ses deux routes et son entrée du menu, quand une entité qui la précède a déjà pris l'un de ces noms : une entité `Clients` après `Client` n'a pas d'écran.
  - Le modèle cible dépend du modèle source et de `PlatformComponents` : sans ces dépendances, l'onglet « Erreurs » signale l'écran qui nomme une entité ou une composante introuvable.

  La classe abstraite `ScreenPattern` porte les fonctions que les deux patrons partagent :

  - `isDocument` ;
  - `screenOf` : la route de la liste d'une entité, sans adresse écrite ;
  - `documentRouteOf` : la route d'un document, son paramètre et le document choisi d'après la clé ;
  - `moduleOf` : le module, ses routes et son menu ;
  - `applicationOf` : l'application qui nomme le module ;
  - `targetOf` : le document au bout d'un lien, l'entité elle-même ou celle de ce nom parmi les entités gardées ;
  - `labelFieldOf` : le champ qui nomme un document, par la règle de la plateforme (le premier texte simple, sinon `_id`) ;
  - `screenCompositionsOf` : la liste (`<Entité>List`) et l'écran (`<Entité>Screen`) d'une entité, sur le patron d'`EssaiClients` de PLAT-1009 et la mise en page de PLAT-1046 ;
  - `publicationOf` : la publication (`<Entité>Publication`) que l'écran demande, avec le document de chaque lien vers un seul document ;
  - `screenedOf` : les entités qui ont un écran, celles dont aucun de ces trois noms, ni ceux de leurs deux routes et de leur entrée du menu, n'est déjà pris.

  `isDocument` prend une entité ; `screenOf`, `documentRouteOf`, `moduleOf` et `applicationOf` prennent des noms et des chemins. `DomainToPlatform` s'en sert pour un domaine. Son diagramme `PatternsClassDiagram` montre `ScreenPattern` et les deux patrons du paquet.
- `models/PlatformToCode.yaml` — le patron de génération de la pile, dans le paquet `platform` : le projet npm d'une application plateforme (PLAT-721), sur les paquets `@kogitec/*` publiés. Le patron de tête `platformToCode` part du modèle ou du package qu'écrit `domainToPlatform` ou `entitiesToPlatform` et rend un seul projet, de la forme de l'app minimale de la plateforme : sa configuration (`package.json` · `tsconfig.json` · `vite.config.ts` · `.npmrc` · `index.html` · `README.md`), un schéma `docSchema` par entité que l'application emploie (`src/common/entities.ts`) : celles du modèle, puis celles que les écrans nomment dans un autre modèle, puis celles que visent leurs relations, celles qu'elles héritent des entités qu'elles étendent comprises (PLAT-1459), les textes traduits du modèle en français et en anglais (`src/common/i18n.ts`), un fichier par module et la page de chaque route qui tient le document choisi et pose l'écran de son entité, un fichier par composition que ses pages posent, directement ou par une autre composition (`src/client/ClientList.tsx` et `src/client/ClientScreen.tsx` pour la Boutique), ce que ces fichiers partagent (`src/client/values.tsx`), et le serveur de la plateforme, qui sert l'interface, les documents de chaque schéma et chaque publication que les écrans demandent (`src/server/publications.ts`). Le code est écrit sur les composantes publiées de la plateforme : `Page`, `Row`, `Table`, `SchemaForm`, `DocFieldControl`.

  Un module de la nouvelle forme, avec des routes et un menu (PLAT-1322), suit le contrat des routes de `@kogitec/core` (PLAT-1156, PLAT-1324) :

  - chaque route est une constante exportée par `defineRoute` : son nom, son titre traduit, ses paramètres typés (`'string'`, `'number'`, ou `{ type, optional: true }`) et sa page. Une route enfant se déclare sous sa parente. Aucune adresse n'est écrite, sauf le `path` qu'une personne a écrit sur une route dessinée à la main ;
  - la page d'une route est une composante `<Route>Page` qui reçoit les paramètres de sa route et de ses parentes, et ses expressions les lisent par leur nom ;
  - le module est écrit par `defineModule`, et chaque entrée du menu par `menuItem`, avec son titre, son icône et ses arguments. Une entrée vers une route à paramètre obligatoire sans ses arguments ne compile pas ;
  - un état calculé qu'une action écrit aussi garde la valeur de l'action jusqu'à ce que le calcul rende un autre contenu, comme dans Metaltura ;
  - quand le modèle porte une application (`Platform:Application`), `src/client/main.tsx` prend son titre, son logo, ses modules dans son ordre et sa route d'accueil.

  Un module encore dessiné avec des boutons et une seule route s'écrit comme avant (`ModuleProps`). Un élément qu'il ne sait pas écrire est sauté, et le journal du serveur le dit avec son chemin. Chaque projet porte un `Dockerfile` et un `.dockerignore` qui le construisent en image Docker (PLAT-1461).

  Le schéma d'une entité est celui que la plateforme construit au vol pour la même entité (PLAT-1460) :

  - un document qui nomme sa table (`table`) est gardé dans PostgreSQL : son schéma porte `storage: 'postgres'`, la table, la colonne de sa clé (`keyColumn`) quand il la nomme, et la colonne de chaque champ et de chaque lien dès qu'elle diffère de la clé du champ dans le schéma (`date_depart` est gardé sous `dateDepart` et lu dans la colonne `date_depart`). La table ne s'hérite pas, une colonne si ;
  - un document sans table reste dans MongoDB : son schéma ne change pas ;
  - les six sortes d'une base existante deviennent `long()`, `decimal({ scale })`, `localDate()`, `dateTime()`, `time()` et `json()` ;
  - les droits que l'entité déclare (`readRoles`… `deleteRoles`), ou la première de ses ancêtres qui en déclare, deviennent son `access`.

  Quand une entité nomme sa table, le `README.md` du projet produit gagne la section « An existing PostgreSQL base » : les tables, `POSTGRES_URL` et `POSTGRES_PUBLICATION`, les droits du compte de la base et le réglage qui fait voir en direct ce que d'autres applications écrivent.

`metaltura/examples` montre la pile sur le domaine d'une boutique (`BoutiquePlatform`), sur un modèle d'entités déjà dessinées (`BibliothequePlatform`) et sur une table PostgreSQL existante (`TrajetsPlatform`).

## Passer à la nouvelle forme

Un modèle produit par `v2.0.1` porte un module de l'ancienne forme : des boutons et une seule route. Le passage à `v2.1.0`, qui écrit les routes et le menu, se fait en deux gestes, par le serveur MCP de Metaltura, avant de pousser la branche :

1. changer la ligne `depends` du modèle. Ce changement remappe déjà, mais le moteur reconnaît les éléments produits par leur seul nom : la route `Client` du document reprend l'enregistrement de l'ancien bouton `Client`. Le module reste mixte, l'onglet « Erreurs » montre `mixedForms`, et le journal du serveur des erreurs « apply failed » ;
2. retirer **seulement** l'enregistrement du module dans `mappedElements` du mapping (`BoutiquePlatform:application.versPlateforme.boutique`). Dans la même passe, le moteur remplace le module par un module neuf de la nouvelle forme, et l'onglet « Erreurs » se vide.

Ne retirez jamais le module lui-même ensuite : ce second geste viserait le module neuf, et le modèle produit n'aurait plus de module. Les retouches faites à la main dans l'ancien module sont perdues, comme toute retouche d'un élément produit.

## Ce dont il dépend

| Dépôt | Ce qu'il en emploie | Ligne `depends` |
| --- | --- | --- |
| `metaltura/domain` | `Domain`, que lit `DomainToPlatform` | `metaltura/domain/Domain@v2.1.0` |
| `metaltura/application` | `DomainPattern` de `DomainToApplication`, qu'étendent `DomainToPlatform` et `EntitiesToPlatform`, et `CodePattern` d'`ApplicationToCode`, qu'étend `PlatformToCode` | `metaltura/application/DomainToApplication@v2.1.0`<br>`metaltura/application/ApplicationToCode@v2.1.0` |

Ces modèles système de Metaltura s'écrivent par leur nom seul :

- `Platform` ;
- `PlatformComponents` ;
- `Mapping` ;
- `FileSystem` ;
- `Diagram` ;
- `Uml`.

Un modèle de ce dépôt nomme un autre modèle du dépôt par son nom seul (`DomainToPlatform` nomme `EntitiesToPlatform`).

Un clone de ce dépôt seul s'ouvre dans Metaltura : il récupère `metaltura/domain` et `metaltura/application`, sans `metaltura/examples`.

## L'utiliser depuis un autre dépôt

Un modèle qui branche la pile sur un modèle d'entités déjà dessinées écrit dans sa liste `depends` :

```yaml
depends:
  - metaltura/platform/EntitiesToPlatform@v2.1.0
  - metaltura/platform/PlatformToCode@v2.1.0
```

C'est la liste de `BibliothequePlatform` dans `metaltura/examples`. Elle nomme en plus, par leur nom seul :

- `Mapping` ;
- son modèle d'entités, `Bibliotheque` ;
- `Platform` ;
- `PlatformComponents`, le catalogue des composantes que ses écrans posent ;
- `FileSystem`.

Un modèle qui part d'un domaine nomme `metaltura/platform/DomainToPlatform@v2.1.0` à la place d'`EntitiesToPlatform`, et `metaltura/application/DomainToApplication@v2.1.0` en plus, comme `BoutiquePlatform`.

Metaltura clone chaque dépôt nommé à l'étiquette `v2.1.0`. Toute la librairie est à `v2.1.0` : Metaltura refuse qu'un même dépôt soit demandé à deux versions.

## D'où il vient

Ce dépôt vient du dépôt privé `Kogitec/simple-mda`, `main` à `96a1a75` (PLAT-1461), rangé par sujet par PLAT-1498 en un seul commit : ses modèles étaient sous `models/applications/platform/`. L'historique de ses fichiers reste dans `simple-mda`, archivé.
