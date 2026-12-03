---
id: "0027"
title: "Rendre l'installation Windows faisable par Claude Code depuis le README"
type: ci
status: in-progress
priority: p1
projects: [core, plugin]
created: 2026-12-03
updated: 2026-12-03
---

## Description

Contexte : coutcouticket va être confié à un développeur sous Windows, dont l'instance de Claude Code doit pouvoir tout installer seule en lisant le README.

Le support Windows existe déjà (ticket 0025 : binaire x64 publié en v0.2.0, `install.ps1`, démon en tâche planifiée, hooks git via le `sh` de Git for Windows, CI `windows-latest`). Mais le README est écrit pour un humain dans PowerShell, alors que Claude Code sous Windows exécute ses commandes dans Git Bash : `irm | iex` n'y existe pas, le PATH mis à jour par `install.ps1` n'est pas vu par la session en cours, et le plugin s'installe par des commandes `/plugin` que Claude ne peut pas taper.

Autres écarts constatés : la dernière release (v0.2.0) ne contient pas le panneau web (`coutcouticket ui`, ticket 0026) ni l'attente de `/health` à la fin de `daemon install`, alors que le README de `main` les documente. Le hook SessionStart du plugin est écrit en syntaxe sh : à vérifier selon le shell utilisé par Claude Code pour les hooks sous Windows.

Objectif : une procédure d'installation que Claude Code peut dérouler seul sous Windows, de bout en bout, et une release alignée sur le README.

## Critères d'acceptation

- [ ] Le README contient une procédure d'installation sous Windows destinée à Claude Code : commandes exécutables depuis son outil Bash (Git Bash), sans dépendre d'un PATH rechargé, plugin installé par la CLI `claude plugin`, vérification de chaque étape et redémarrage de Claude Code indiqués
- [ ] Le hook SessionStart du plugin fonctionne avec le shell que Claude Code utilise pour les hooks sous Windows (vérifié dans la documentation de Claude Code)
- [ ] La release la plus récente contient toutes les commandes documentées dans le README (dont `coutcouticket ui`) et son archive Windows
- [ ] `cargo test` et `cargo clippy --all-targets -- -D warnings` passent ; la CI passe sur macOS et Windows

## Notes

