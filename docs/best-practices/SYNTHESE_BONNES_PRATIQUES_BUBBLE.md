# Synthese des bonnes pratiques Bubble - Securite & Optimisation

Ce fichier est une synthese de 5 documents de reference lus et analyses.
Il sert de base pour creer un **skill Claude Code** d'audit d'apps Bubble.

## Sources

| # | Document | Auteur | Pages | Theme |
|---|----------|--------|-------|-------|
| 1 | The Ultimate Guide to Bubble Performance (2nd ed.) | Petter Amlie | ~200 | Performance, BDD, workflows |
| 2 | The Ultimate Guide to Bubble Security | Petter Amlie | ~300 | Securite complete, GDPR, API |
| 3 | Bubble Security Cheat Sheet v1.1 | Flusk (Wesley Wasielewski) | 73 | Audit securite pratique |
| 4 | Better Boilerplate Documentation | Not Quite Unicorns | ~15 | Conventions, patterns |
| 5 | Differences between traditional DB & Bubble DB | message.txt (communaute) | 2 | Design BDD Bubble |

Les fichiers texte extraits sont dans `docs/best-practices/` :
- `Guide_Bubble_Performance.txt` (3472 lignes)
- `Guide_Bubble_Security.txt` (5063 lignes)
- `Bubble_Security_Cheat_Sheet.txt` (1332 lignes)
- `Better_Boilerplate_by_Not_Quite_Unicorns.md` (190 lignes)
- `message.txt` (95 lignes)

---

## PARTIE 1 : OPTIMISATION / PERFORMANCE

### 1.1 Structure de la base de donnees

#### Regles fondamentales

- **Structure plate (flat), pas chainee** : eviter les expressions du type `X's Y's Z's field`. Si tu as besoin de ce type d'expression, la BDD n'est pas bien concue.
- **Reverse referencing (inverse linking)** : le child reference le parent plutot que le parent stocke une liste de children. Meilleur pour la scalabilite et la performance.
  - BON : `BankAccount` a un champ `Owner (User)`
  - MAUVAIS : `User` a un champ `AccountNumbers (list of BankAccount)`
- **Eviter les listes de Things** : les listes augmentent massivement la complexite des recherches. Pour chaque enregistrement, Bubble doit charger tous les IDs de la liste.
- **Ajouter des champs redondants "shortcut"** : dupliquer un champ parent sur un child pour eviter les lookups chains. Exemple : `Task` a un champ `company (Company)` meme si on pourrait le retrouver via `Task > Project > Company`.
- **Maintenir la coherence des champs redondants** : utiliser des backend triggers pour synchroniser automatiquement.
- **Denormaliser pour la lecture** : contrairement aux BDD traditionnelles, Bubble favorise la denormalisation pour des lectures plus rapides.

#### Satellite Data Types (source : Petter Amlie)

Quand un Data Type est trop lourd pour etre recherche efficacement, le separer en :
- **Search Data Type** : leger, contient uniquement les champs necessaires a la recherche (nom, email, type...). Utilise dans les Repeating Groups.
- **Content Data Type** : lourd, contient les donnees completes (description, notes, fichiers). Affiche uniquement quand l'utilisateur selectionne un enregistrement.
- **Link Data Type** : represente plusieurs types dans un seul champ pour des recherches cross-type.
- **Merged Data Types** : fusionner des concepts similaires (ex: Client + Vendor = Company avec un Option Set `Company Type`).

#### Complexite des champs

| Categorie | Exemples | Impact sur la recherche |
|-----------|----------|----------------------|
| Leger | text court, number, yes/no, date | Minimal |
| Moyen | text long (articles, descriptions HTML) | Significatif sur gros volumes |
| Lourd | list of Things, references multiples | Tres eleve, chaque enregistrement charge les IDs de la liste |

#### Taille des enregistrements

- Un enregistrement vide = ~168 bytes (Unique ID, dates, Created By, All fields)
- Bubble telecharge TOUS les champs d'un Data Type meme si tu n'en affiches qu'un
- 10 000 enregistrements legers = ~1.8 MB ; avec un champ article = ~55 MB
- Les Privacy Rules reduisent la taille du download en ne renvoyant que les champs autorises

### 1.2 Recherches

- **Plus de contraintes = mieux** : chaque contrainte server-side reduit les resultats a traiter
- **Eviter les recherches dupliquees** : un meme "Do a Search for" sur la meme page = double travail
- **:filtered est client-side** : les donnees completes sont telechargees PUIS filtrees localement. Bon pour petites listes (<quelques centaines), mauvais pour gros volumes ou donnees sensibles
- **:count sur un search pur est server-side**, mais :count apres un :filtered est client-side
- **:merge with et :intersect with sont client-side** : attention aux gros volumes
- **Nested searches** (search dans un search) : a eviter, consomment plus de WUs et sont plus lentes
- **Option Sets plutot que lookup tables** pour les donnees fixes (categories, statuts)

### 1.3 Page et chargement

- **Cible : 2-4 MB par page** ; au-dela de 6 MB c'est lourd, 8-10 MB impacte le SEO
- **Cacher les elements par defaut** (uncheck "visible on page load") : les elements invisibles ne sont PAS telecharges
- **Pagination obligatoire** sur les Repeating Groups : un RG de 300 lignes avec 3 elements = 900 elements DOM
- **Lazy loading** : ne charger le contenu que quand l'utilisateur scrolle ou clique
- **Limiter les polices** : chaque police = 100-200 KB a telecharger
- **Un seul pack d'icones** : FontAwesome OU Material Icons, pas les deux
- **Compresser les images** : 40% compression + tinypng.com, format SVG pour logos
- **Single-page app vs multi-page** : SPA rapide a naviguer mais peut devenir lourde. Mettre les features secondaires (settings, profil, aide) sur des pages separees

### 1.4 Workflows

- **Front-end vs back-end** : privilegier les actions client-side pour la reactivite, server-side pour les gros traitements
- **Custom events sont sequentiels** : Bubble termine toutes les actions du Custom Event avant de continuer. Utile comme garde-fou contre les inconsistances.
- **Schedule API workflow on a list** : les workflows tournent en parallele, pas sequentiellement
- **Recursive workflows** : prevoir un delai d'au moins 1 seconde entre chaque iteration
- **Backend triggers** : pour garder les donnees synchronisees (ex: mettre a jour un champ redondant)
- **Ne pas surcharger le page load** : reporter les recherches non essentielles apres le chargement initial
- **DRY (Don't Repeat Yourself)** : utiliser Custom Events et Reusable Elements

### 1.5 Indexation (PostgreSQL sous le capot)

- Bubble cree automatiquement des index quand une requete est lente (>20ms) de maniere repetee sur une heure
- Les index ne sont crees que sur les apps avec un volume de donnees significatif
- Un index trie les donnees pour permettre des binary searches (division par 2 a chaque etape)
- Chaque index prend de l'espace serveur et ralentit les ecritures : Bubble fait le compromis automatiquement
- Plus d'utilisateurs = plus de requetes = plus d'index = recherches potentiellement plus rapides

---

## PARTIE 2 : SECURITE

### 2.1 Privacy Rules (CRITIQUE)

- **Regle #1 : sans Privacy Rules, toutes les donnees sont publiques par defaut**
- **Configurer les Privacy Rules DES la creation d'un Data Type**, pas apres
- Les Privacy Rules s'appliquent aussi a la Data API et aux recherches front-end
- **Toujours ajouter un check `is not empty`** : si une reference est supprimee et que le Current User est deconnecte, les deux cotes de la condition sont vides = match = donnees exposees
- Les Privacy Rules **reduisent aussi la taille du download** (performance + securite)
- Un meme "Do a Search for" peut retourner des resultats differents selon les Privacy Rules de l'utilisateur
- **Search constraints ne remplacent PAS les Privacy Rules** : les constraints filtrent cote client, les Privacy Rules protegent cote serveur

### 2.2 Ce qui est PUBLIC dans une app Bubble

Tout le contenu du JSON Object accessible via `console.log(app)` dans le navigateur :

| Element | Public ? | Risque |
|---------|----------|--------|
| Noms des pages | Oui | Decouverte de pages admin |
| Structure BDD (types, champs, valeurs par defaut) | Oui | Exposition de la structure |
| Option Sets (noms, attributs, valeurs) | Oui | Ne JAMAIS y stocker de donnees sensibles |
| Plugins installes | Oui | Identification de vulnerabilites |
| Workflows front-end (actions, valeurs statiques) | Oui | Fuite de credentials, logique metier |
| Custom states | Oui | Valeurs accessibles |
| Google Maps API Key | Oui | Restreindre au domaine dans Google Cloud Console |
| Conditions sur les elements | Oui | URL parameters devinables |

### 2.3 Redirections de pages

| Evenement | Type de redirect | Securise ? |
|-----------|-----------------|-----------|
| Page is loaded | Server-side (302) | OUI |
| Current User is logged in/out | Server-side (302) | OUI |
| Do when condition is true | Client-side (200) | NON - la page est telechargee avant la redirection |

- **Toujours utiliser "Page is loaded" ou "User is logged out"** pour les redirections de securite
- **Ne JAMAIS ajouter une condition client-side** sur un event server-side : ca transforme le redirect en client-side
- **Les popups ne sont PAS une protection** : `display: none` dans le DevTools les supprime
- Verifier avec un redirect checker (ex: tools.sureoak.com) que le code est bien 302

### 2.4 Workflows et actions

- **Toute valeur statique dans un workflow front-end est publique** : ne JAMAIS y mettre de credentials
- **Les valeurs client-side ne sont pas fiables** : un utilisateur technique peut modifier les proprietes d'un reusable element (ex: changer le User cible d'un "Make changes")
- **Toujours verifier cote serveur** que l'utilisateur a le droit de faire l'action : ajouter une condition `Current User = UserProfile's User OR Current User's role is admin`
- **Deplacer les actions sensibles en backend** : 2FA, mots de passe temporaires, etc.
- **"Result of Step X"** peut exposer des donnees sensibles dans les reponses reseau (DevTools > Network > mget)

### 2.5 API et Backend Workflows

- **API Workflows sont publics par defaut** : decocher "Expose as a public API workflow" quand le workflow est uniquement interne
- **Authentication** : decocher "This workflow can be run without authentication" pour exiger un token
  - Attention : "require authentication" = n'importe quel utilisateur connecte, PAS seulement un admin
  - Pour verifier un admin token : `Current User's unique ID contains admin`
- **Swagger file** : desactiver si non necessaire (`Settings > API`), accessible a `/api/1.1/meta/swagger.json`
- **Webhooks** : securiser avec un API token par provider (header `Authorization: Bearer TOKEN` ou URL param `?api_token=TOKEN`)
- **Toujours re-fetch depuis la source** (ex: Stripe) avant de sauvegarder en BDD pour eviter les faux webhooks

### 2.6 API Connector

- **Shared headers** : toujours privees par defaut = le meilleur endroit pour les cles API
- **Call headers/parameters** : penser a cocher la case "Private" a chaque fois
- **URLs d'endpoints** : peuvent etre rendues privees en les traitant comme un parametre
- **Body JSON** : utiliser des parametres dynamiques `<param_name>` pour les valeurs sensibles
- **Reponse d'API** : supprimer les champs sensibles via "Edit raw data" ou "Ignore field"

### 2.7 Data API

- **Desactiver si non necessaire** (`Settings > API`)
- **3 niveaux d'authentification** :
  1. API Token admin : bypass TOUTES les Privacy Rules (acces total)
  2. Cookies utilisateur : Privacy Rules appliquees normalement
  3. OAuth 2.0 Token : Privacy Rules appliquees pour l'utilisateur associe
- **"Death Combo"** (a eviter absolument) :
  1. Data API ouverte
  2. Privacy Rules definies sur User
  3. "Create via API" autorise pour non-admin
  - = n'importe qui peut creer un utilisateur admin via l'API

### 2.8 Securite de base

- **Mot de passe minimum** : 8 caracteres, majuscule, chiffre, caractere special (`Settings > General`)
- **SSL** : toujours active (checkbox dans `Settings > Domain/email`)
- **Editeur en mode prive** : JAMAIS "Everyone can view/edit"
- **Collaborateurs** : limiter les droits, surveiller la liste, ne donner que le necessaire
- **Version test** : proteger avec username/password forts, supprimer les pages test, ne pas laisser de donnees sensibles
- **Stripe en dev** : verifier que la carte test (4242...) ne fonctionne pas en live
- **Optimize Application** : lancer regulierement pour nettoyer les donnees obsoletes (`Settings > General`)

### 2.9 Compliance (GDPR, HIPAA)

- Bubble stocke les donnees sur des serveurs AWS aux USA
- GDPR : Bubble fournit un DPA (Data Processing Agreement) ; responsabilite du developpeur de configurer privacy rules, retention, droit a l'oubli
- HIPAA : Bubble n'est pas HIPAA-compliant par defaut ; plan Dedicated + BAA necessaires
- Toujours avoir une Security & Privacy Policy documentee

---

## PARTIE 3 : CONVENTIONS & PATTERNS

### 3.1 Nommage (source : Better Boilerplate)

- **Data Types et Option Sets** : singulier, PascalCase (ex: `Billing Account`, `Invoice`)
- **Pas de prefixe** `[OS]` ou `[DT]` : le contexte suffit a distinguer
- **Champs reference** : meme nom que le Data Type cible (ex: champ `Billing Account` de type `Billing Account`)
- **Champs primitifs** : camelCase (ex: `stripeCustomerId`, `firstName`)
- **Elements** : nommer seulement ceux qui ont de la logique (boutons, inputs, headers). Pas besoin de nommer chaque groupe.

### 3.2 Patterns recommandes

- **Popups = Reusable Elements** : un seul `PopupConfirm` generique reutilisable partout
- **Ouvrir les popups via Custom Event** avec parametres de donnees
- **Reusable Elements pour tout ce qui se repete** : pas uniquement header/sidebar
- **Navigation via Option Set** : `Navigation Item` option set + Repeating Group dans la sidebar
- **Emails via backend workflow routeur** : un seul workflow `Send Email` qui centralise l'envoi

---

## PARTIE 4 : CHECKLIST D'AUDIT

### Securite
- [ ] Privacy Rules configurees sur CHAQUE Data Type
- [ ] Privacy Rules incluent un check `is not empty`
- [ ] Redirections de pages via events server-side (Page loaded / User logged out)
- [ ] Pas de valeurs statiques sensibles dans les workflows front-end
- [ ] API Workflows internes non exposes publiquement
- [ ] Authentication requise sur les API Workflows exposes
- [ ] Swagger file desactive si non necessaire
- [ ] API Connector : tous les headers/params sensibles en "Private" ou "Shared"
- [ ] Data API desactivee si non utilisee
- [ ] Pas de "Create via API" sans restriction sur User
- [ ] Option Sets ne contiennent pas de donnees sensibles
- [ ] Editeur Bubble en mode prive
- [ ] Version test protegee (username/password forts)
- [ ] Pages test supprimees de la production
- [ ] Google Maps API Key restreinte au domaine
- [ ] Webhooks securises avec API tokens
- [ ] SSL active
- [ ] Mot de passe minimum configure
- [ ] Verification server-side des permissions dans les workflows de modification

### Performance BDD
- [ ] Pas de Data Types avec >100 champs (signe de structure non optimisee)
- [ ] Pas de chaines d'expressions X > Y > Z dans les recherches
- [ ] Listes de Things evitees en faveur du reverse referencing
- [ ] Champs redondants "shortcut" pour aplatir la structure
- [ ] Satellite Data Types pour les types lourds frequemment recherches
- [ ] Types dupliques ou de test nettoyes
- [ ] Types avec 0 champs supprimes
- [ ] Champs supprimes nettoyes (Optimize Application)

### Performance Page
- [ ] Taille de page < 6 MB
- [ ] Repeating Groups avec pagination
- [ ] Elements lourds caches par defaut
- [ ] Un seul pack d'icones
- [ ] Images compressees
- [ ] Nombre de polices minimal
- [ ] Pas de plugins inutilises

---

## INSTRUCTIONS POUR CREER LE SKILL

Le skill a creer doit :
1. Etre invocable avec `/audit-bubble`
2. Lire la structure de la BDD depuis `docs/database/schema.md` et les fichiers dans `docs/database/types/`
3. Appliquer la checklist ci-dessus
4. Generer un rapport d'audit avec les problemes trouves classes par severite (critique, important, mineur)
5. Proposer des corrections concretes pour chaque probleme

Structure du skill :
```
.claude/skills/audit-bubble/SKILL.md
```

Le frontmatter YAML doit inclure :
```yaml
---
name: audit-bubble
description: Audite une application Bubble pour les bonnes pratiques de securite et de performance. Utilise ce skill quand l'utilisateur demande un audit, une review securite, ou une optimisation de son app Bubble.
argument-hint: "[security|performance|full]"
---
```

Pour construire le skill, lire ce fichier (`docs/best-practices/SYNTHESE_BONNES_PRATIQUES_BUBBLE.md`) et en extraire les regles applicables.
Pour les references detaillees, les fichiers source sont dans `docs/best-practices/`.
