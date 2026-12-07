# Audit de BMAD

- **Dépôt examiné :** https://github.com/bmad-code-org/BMAD-METHOD
- **Paquet npm :** bmad-method
- **Version :** 6.12.4
- **Date :** 18/10/2026
- **Auditeur :** Amal nekhdou

## Ce que l'installation ajoute au projet
Installation effectuée avec `npx bmad-method@6.12.4 install --modules bmm --tools opencode` (résultat observé via `git status`) :
- `.agents/` : 29 skills BMAD pour OpenCode (`.agents/skills/`, 214 fichiers).
- `.opencode/` : 29 commandes BMAD (`.opencode/commands/`, 29 fichiers).
- `_bmad/` : modules `core` et `bmm` (`6.12.4`), configuration et manifests (21 fichiers).
- `_bmad-output/` : dossier de sortie des artefacts BMAD créé à la racine.
- Aucun secret ni fichier `.env` ajouté ou modifié.

## Scripts ou téléchargements externes
- Aucun script `preinstall`, `install` ou `postinstall` dans package.json.
- Recherche dans `tools/installer/` : aucun accès à `.ssh`, aucun envoi
  de données vers un domaine inconnu.
- Appels réseau : registre npm et API GitHub (lecture des versions).
- Commandes lancées par l'installeur : `npm view`, `git clone/fetch`
  et `npm install` (seulement pour les modules externes), `npx yaml-lint`,
  `uv --version`.
- channel-resolver.js relu en entier : le token GitHub (s'il existe) n'est
  envoyé qu'à `https://api.github.com`.
- Dépendance @kayvan/markdown-tree-parser : pas encore vérifiée.

## Accès à des données ou secrets
- Variables lues : BMAD_DEBUG, BMAD_VERBOSE_INSTALL, USER/USERNAME,
  GITHUB_TOKEN (optionnel).
- Écriture hors du dépôt : cache dans `~/.bmad/cache`.
- Mesure : aucun GITHUB_TOKEN défini pendant l'installation.

## Conclusion
Installation autorisée avec précautions : module de base uniquement,
aucun module externe ou personnalisé, aucun secret exposé.