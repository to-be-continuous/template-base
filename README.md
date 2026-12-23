# template-base

Harness de base réutilisable pour les dépôts pilotés par des agents de coding (Antigravity, Pi, Mistral Vibe).

Ce dépôt sert à la fois :
- de **GitHub Template repository** (copie initiale simple),
- de **template Copier** (génération et mises à jour versionnées `copier update`).

## Contenu fourni à la racine du projet généré

| Fichier | Rôle |
|---|---|
| `AGENTS.md` | Règles de style, permissions, `ctx7` et garde-fous d'exécution (*ratcheting*) |
| `.agents/goal-template.md` | Templates structurés pour prompts `/goal` (batch et ciblé) |
| `.agents/subagent-common.md` | Contrat versionné pour sous-agents en worktrees (remplace `/tmp/subagent-common.md`) |
| `lefthook.yml` | Orchestration des hooks Git (`pre-commit`, `pre-push`, silencieux en cas de succès) |
| `.githooks/pre-commit` | Détecte secrets, fichiers `.env`/clés et marqueurs de conflit dans les fichiers stagés |
| `.githooks/pre-push` | Bloque tout push direct sur la branche par défaut |
| `.worktreeinclude` | Liste des fichiers locaux ignorés (`.env`) à copier dans chaque worktree |
| `scripts/verify.sh` | Wrapper de vérification silencieux en cas de succès |
| `scripts/new-worktree.sh` | Création propre d'un worktree isolé par issue |
| `agent-state/issues.json` | Verrou d'état pour éviter les doublons entre sous-agents |

## Utilisation avec Copier

```bash
# Créer un nouveau projet
copier copy gh:to-be-continuous/template-base ./mon-projet

# Appliquer dans un projet existant
copier copy gh:to-be-continuous/template-base .

# Mettre à jour quand template-base évolue
copier update
```

## Activer les hooks Git (Lefthook)

```bash
# Méthode recommandée (gère pre-commit + pre-push + lint en parallèle)
lefthook install

# Lancer les hooks manuellement
lefthook run pre-commit
lefthook run pre-push
```

Fallback si `lefthook` n’est pas installé dans un environnement minimal :

```bash
git config core.hooksPath .githooks
```
