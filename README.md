# AI Project Template

Template GitHub pour demarrer rapidement un projet avec une configuration claire d'agents IA, des conventions de travail reutilisables et une documentation de base.

## Ce que contient ce template

- `CLAUDE.md` : contrat principal de collaboration avec l'agent ;
- `CLAUDE.local.md` : personnalisation locale ;
- `.claude/settings.json` : preferences de projet ;
- `.claude/agents/` : sous-agents specialises ;
- `.claude/commands/` : commandes de workflow ;
- `.claude/rules/` : conventions d'ingenierie ;
- `.claude/skills/` : checklists reutilisables.

## Pour quel usage

Ce template est adapte a :

- applications web ;
- APIs ;
- prototypes IA ;
- outils internes ;
- SaaS naissants ;
- projets personnels que vous souhaitez faire grandir proprement.

## Demarrage rapide

1. Creer un nouveau repository depuis ce template GitHub.
2. Remplacer toutes les occurrences `A_PERSONNALISER_*`.
3. Adapter `CLAUDE.md` au contexte produit.
4. Completer `.claude/settings.local.json` avec vos commandes locales.
5. Ajouter la stack technique reelle du projet.
6. Completer la documentation de lancement et de deploiement.

## Recommandations apres duplication

- ajouter un vrai `README` produit ;
- ajouter `.gitignore` adapte a la stack ;
- ajouter CI minimale ;
- ajouter `env.example` ;
- ajouter scripts `dev`, `test`, `lint`, `build` ;
- conserver les agents et ne garder que ceux utiles au projet.

## Philosophie

Le but n'est pas d'avoir "plus d'IA", mais une IA mieux cadree :

- roles explicites ;
- execution previsible ;
- regles lisibles ;
- prompts de travail reutilisables ;
- securite et qualite pensees des le debut.

## Structure

```text
claude_template/
  CLAUDE.md
  CLAUDE.local.md
  README.md
  TEMPLATE_SETUP.md
  .gitignore
  .claude/
    settings.json
    settings.local.json
    agents/
    commands/
    design/
    engineering/
    rules/
    skills/
```

## Personnalisation recommandee

- projet backend : renforcer `backend-architect.md`, `api-conventions.md`, `security-auditor.md`
- projet frontend : renforcer `frontend-developer.md`, `ui-designer.md`, `brand-guardian.md`
- projet IA : renforcer `ai-engineer.md`, ajouter evaluation, guardrails et gestion des prompts
- projet infra : renforcer `devops-automator.md`, ajouter runbooks et checklists d'exploitation
