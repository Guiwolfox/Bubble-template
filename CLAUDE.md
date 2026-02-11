# {{NOM_APP}} - Analyse & Travail sur App Bubble

## Objectif du projet

Ce projet sert de base de travail pour **comprendre, documenter et faire evoluer une application Bubble complexe** ({{NOM_APP}}). Claude est utilise comme assistant d'analyse et de developpement.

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
- S'appuie sur le schema dans `docs/database/` et les regles dans ses `references/`

## Generation de PDF

Pour generer un PDF a partir d'un fichier Markdown, consulter `docs/PDF_GENERATION_GUIDE.md`.
- Utilise **PDFKit** via Node.js (seule methode fonctionnelle en WSL2 sans sudo)
- Setup : `cd /tmp && npm install pdfkit` puis adapter et executer le script template
- Supporte : headers, tableaux, code blocks, blockquotes, listes, bold, inline code, pagination

## Structure du projet

```
{{NOM_APP}}/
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
│   └── skills/
│       ├── audit-bubble/      # Skill /audit-bubble (securite + perf)
│       └── skill-creator/     # Skill de creation de skills
├── exports/               # Exports JSON depuis Bubble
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

0. **Au debut de chaque session**, lire `.claude/MEMORY.md` pour recuperer le contexte des sessions precedentes
1. **Avant de repondre** sur un mecanisme Bubble, consulter la doc Context7 (`/websites/manual_bubble_io`)
2. **Etre methodique** : analyser un aspect a la fois (page, workflow, type de donnees)
3. **Poser des questions** quand l'information est ambigue ou incomplete
4. **Creer la documentation** au fur et a mesure de l'analyse dans les dossiers appropries
5. **Identifier les dependances** : quand un workflow depend d'un autre, le noter explicitement
6. **Signaler les risques** : privacy rules manquantes, workflows redondants, problemes de performance potentiels

## Approche d'analyse recommandee

### Phase 1 - Cartographie
- Lister toutes les pages et leur role
- Identifier le modele de donnees (types, champs, relations)
- Reperer les plugins utilises

### Phase 2 - Logique metier
- Analyser les workflows page par page
- Documenter les custom states et leur usage
- Tracer les flux de donnees

### Phase 3 - Optimisation & Evolution
- Identifier les problemes de performance
- Proposer des ameliorations
- Planifier les evolutions demandees

## Etat d'avancement

Projet initialise, aucune analyse commencee. En attente d'un export Bubble pour demarrer la cartographie.

### Prochaines etapes
- **Import export Bubble** : Charger un export `.bubble` dans `exports/` et generer le schema BDD
- **Phase 1** : Cartographie des pages, types de donnees, plugins
- **Audit** : Lancer `/audit-bubble full` une fois le schema rempli
