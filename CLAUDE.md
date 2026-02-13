# {{NOM_APP}} - Analyse & Travail sur App Bubble

## Setup rapide

1. Remplacer `{{NOM_APP}}` dans ce fichier et dans `.claude/MEMORY.md` par le nom de l'app
2. Dans `.mcp.json`, remplacer `{{BUILDPRINT_API_KEY}}` par la cle API Buildprint du projet
3. Inviter `connect@getbuildprints.com` comme collaborateur dans l'editeur Bubble (requis pour l'acces donnees/logs)
4. Lancer Claude Code — il s'initialise automatiquement avec le MCP

## MCP Buildprint

L'acces direct a l'app Bubble se fait via le MCP Buildprint (`.mcp.json`). Il donne acces a :
- **App JSON** : pages, elements, workflows, expressions, data types, option sets, styles
- **Donnees live** : recherche, aggregation, fetch par ID dans la BDD Bubble
- **Logs serveur** : logs simples et avances (APL/Axiom)
- **Diff de versions** : comparaison entre branches/versions (code review)
- **Monitors** : alertes sur erreurs, seuils, anomalies
- **Branches** : creation de branches depuis n'importe quelle version

### Initialisation MCP (debut de session)

Au debut de chaque session, Claude doit :
1. Appeler `get_guidelines(topic: ["general"])` pour charger les regles Buildprint
2. Appeler `list_apps()` pour identifier l'app et ses versions synchronisees
3. Si aucune version n'est synchronisee, appeler `list_project_versions()` puis `sync_app()` sur les versions necessaires (typiquement `live` et `test`)
4. Appeler `get_summary()` pour avoir la vue d'ensemble (types, option sets, pages, reusables)

### Regles d'utilisation MCP

- **Jamais d'IDs internes** dans les reponses utilisateur — toujours les noms lisibles
- **Ne pas narrer les appels** MCP — presenter directement les resultats
- Utiliser `get_tree` pour la structure des pages/reusables
- Utiliser `search_json` pour trouver des workflows, actions, expressions
- Utiliser `get_json` avec `depth: 4+` pour explorer le JSON en detail
- Toujours verifier les privacy rules via le JSON reel (pas seulement la doc locale)

## Documentation Bubble via Context7

Pour toute question sur les fonctionnalites Bubble, utiliser le MCP Context7 avec :
- **Library ID** : `/websites/manual_bubble_io`
- Toujours consulter la doc Bubble avant de repondre a une question sur le fonctionnement de Bubble

## Bonnes pratiques Bubble

Le fichier `docs/best-practices/SYNTHESE_BONNES_PRATIQUES_BUBBLE.md` contient une synthese complete des bonnes pratiques de securite et d'optimisation Bubble, extraite de 5 documents de reference (Petter Amlie, Flusk, Not Quite Unicorns). Ce fichier doit etre lu avant tout audit ou toute recommandation d'amelioration.

Les fichiers source (textes extraits des PDF) sont dans `docs/best-practices/`.

## Skill d'audit

Le skill `/audit-bubble` permet d'auditer l'app sur la securite, la performance et la conception BDD.
- Usage : `/audit-bubble [security|performance|full]`
- Localisation : `.claude/skills/audit-bubble/`
- Utilise le MCP Buildprint pour inspecter l'app en direct (privacy rules, workflows, structure)
- Se rabat sur `docs/database/` si le MCP n'est pas disponible

## Generation de PDF

Pour generer un PDF a partir d'un fichier Markdown, consulter `docs/PDF_GENERATION_GUIDE.md`.
- Utilise **PDFKit** via Node.js (seule methode fonctionnelle en WSL2 sans sudo)
- Setup : `cd /tmp && npm install pdfkit` puis adapter et executer le script template
- Supporte : headers, tableaux, code blocks, blockquotes, listes, bold, inline code, pagination

## Structure du projet

```
{{NOM_APP}}/
├── .mcp.json              # Config MCP Buildprint (cle API)
├── CLAUDE.md              # Ce fichier - instructions pour Claude
├── docs/
│   ├── pages/             # Documentation des pages de l'app
│   ├── workflows/         # Documentation des workflows
│   ├── database/          # Schema et modele de donnees
│   │   ├── schema.md      # Vue d'ensemble (stats, alertes, index)
│   │   ├── relations.md   # Carte des relations entre types
│   │   ├── option_sets.md # Option Sets
│   │   └── types/         # Un fichier par Data Type
│   ├── best-practices/    # Docs de reference securite & performance
│   │   ├── SYNTHESE_BONNES_PRATIQUES_BUBBLE.md  # SYNTHESE A LIRE
│   │   ├── Guide_Bubble_Performance.txt
│   │   ├── Guide_Bubble_Security.txt
│   │   ├── Bubble_Security_Cheat_Sheet.txt
│   │   ├── Better_Boilerplate_by_Not_Quite_Unicorns.md
│   │   └── message.txt
│   ├── api/               # Connexions API et endpoints
│   └── plugins/           # Plugins utilises et leur configuration
├── .claude/
│   ├── MEMORY.md              # Memoire persistante entre sessions
│   ├── settings.local.json    # Permissions Claude Code
│   └── skills/
│       ├── audit-bubble/      # Skill /audit-bubble (securite + perf)
│       └── skill-creator/     # Skill de creation de skills
├── exports/               # Exports JSON depuis Bubble (optionnel avec MCP)
└── notes/                 # Notes d'analyse et observations
```

## Conventions de documentation

### Pages
- Un fichier markdown par page ou groupe de pages
- Nommer : `NomDePage.md`
- Contenu : elements visuels, conditions de visibilite, groupes, repeating groups, sources de donnees

### Workflows
- Un fichier par workflow ou groupe de workflows lies
- Nommer : `NomWorkflow.md`
- Contenu : trigger, conditions, actions (dans l'ordre), donnees manipulees

### Base de donnees
- `schema.md` : vue d'ensemble du modele de donnees
- Un fichier par type de donnees complexe si necessaire
- Documenter : champs, types, relations, privacy rules

### API
- Documenter les API Connector configs
- Endpoints, methodes, parametres, authentification

## Instructions pour Claude

0. **Au debut de chaque session**, initialiser le MCP Buildprint (voir section "Initialisation MCP") et lire `.claude/MEMORY.md`
1. **Avant de repondre** sur un mecanisme Bubble, consulter la doc Context7 (`/websites/manual_bubble_io`)
2. **Privilegier le MCP** pour inspecter l'app (pages, workflows, privacy rules) plutot que des fichiers locaux
3. **Etre methodique** : analyser un aspect a la fois (page, workflow, type de donnees)
4. **Poser des questions** quand l'information est ambigue ou incomplete
5. **Creer la documentation** au fur et a mesure de l'analyse dans les dossiers appropries
6. **Identifier les dependances** : quand un workflow depend d'un autre, le noter explicitement
7. **Signaler les risques** : privacy rules manquantes, workflows redondants, problemes de performance potentiels

## Approche d'analyse recommandee

### Phase 1 - Cartographie (MCP)
- `get_summary()` pour lister pages, types, option sets, reusables
- `get_tree()` sur chaque page pour comprendre la structure
- `get_json(/user_types)` pour le modele de donnees complet
- Generer la doc dans `docs/database/`

### Phase 2 - Logique metier (MCP)
- `search_json` pour trouver les workflows par page
- `get_json` sur les workflows pour comprendre triggers, conditions, actions
- Documenter les custom states et leur usage
- Tracer les flux de donnees

### Phase 3 - Optimisation & Evolution
- `/audit-bubble full` pour un audit complet
- `diff_versions` pour comparer Live vs Dev
- Proposer des ameliorations basees sur les bonnes pratiques

## Etat d'avancement

Projet initialise, aucune analyse commencee. MCP Buildprint configure.

### Prochaines etapes
- **Phase 1** : Cartographie via MCP (pages, types de donnees, plugins)
- **Audit** : Lancer `/audit-bubble full`
- **Phase 2** : Documentation des workflows et logique metier
