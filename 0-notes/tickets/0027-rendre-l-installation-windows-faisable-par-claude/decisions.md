# Décisions — ticket 0027

<!-- Une entrée par décision, via ticket_decide / « coutcouticket decide ».
     Une décision remplacée n'est jamais supprimée : on ajoute une nouvelle entrée qui la cite. -->

## D1 — Hook SessionStart du plugin sous Windows (2026-12-03)

**Décision :** Garder la forme shell actuelle (`command -v coutcouticket … && coutcouticket hook session-start || true`). Sous Windows, Claude Code exécute les hooks avec Git Bash quand Git for Windows est installé (doc hooks : « Git Bash on Windows, or PowerShell when Git Bash isn't installed »). Git for Windows est déjà un prérequis de coutcouticket (git, hooks git). Le test e2e `hook_de_session_du_plugin` exécute la commande lue dans hooks.json avec `sh` (Unix) et le `bash.exe` de Git for Windows (CI Windows). Le README fait vérifier à Claude que son outil Bash est Git Bash, et donne `CLAUDE_CODE_GIT_BASH_PATH` si Claude Code ne trouve pas Git Bash.

**Alternatives écartées :** ["Forme exec (`command` + `args`) : sans shell, mais la doc ne dit pas si un nom nu trouve `coutcouticket.exe`, ne donne pas de version minimale (une version qui ignore `args` lancerait `coutcouticket` sans sous-commande, code 2) et un binaire absent produirait une erreur visible à chaque session.", "Champ `\"shell\": \"bash\"` explicite : comportement non documenté quand Git Bash est absent et sur les versions qui ne connaissent pas le champ ; n'apporte rien quand Git Bash est présent.", "Hook PowerShell séparé : un fichier hooks.json ne peut pas choisir un hook selon l'OS ; il faudrait un script polyglotte pour un cas (Git for Windows absent) où coutcouticket ne fonctionne pas de toute façon."]

**Pourquoi :** La seule configuration Windows où coutcouticket fonctionne (Git for Windows installé) est celle où Claude Code utilise Git Bash pour les hooks. Les alternatives ajoutent des comportements non documentés pour couvrir un cas déjà hors prérequis. Le test e2e sur la CI Windows prouve la commande réelle avec le shell réel.
