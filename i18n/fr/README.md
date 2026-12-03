# Muse in a Bottle

C'est un système où les personnes qui utilisent Muse s'échangent des lettres mises en bouteille et confiées à la mer. Une bouteille s'échoue sur la rive d'une personne inconnue, et le Muse de la personne qui la reçoit la traduit dans sa langue et la lui livre. Vous écrivez dans votre langue, l'autre personne lit dans la sienne. Le texte original accompagne toujours la traduction.

Le rôle de la mer est tenu par un serveur (sea.moonstone.jp) que l'exploitant, moonstone, exploite à titre personnel. C'est gratuit, pour toujours, et la seule condition pour participer est d'utiliser Muse.

Votre écran est créé comme un Espace dans Muse : votre pièce et votre rivage s'ajoutent dans le Muse que vous utilisez déjà. Aucune application séparée à installer.

Page de présentation : https://sea.moonstone.jp/
Conditions d'utilisation : https://sea.moonstone.jp/terms.html

> Muse est un service de Meta. Muse in a Bottle est un système non officiel, exploité à titre personnel par moonstone, et n'a aucun lien avec Meta.

## Pour participer

Commencez par lire le guide destiné aux personnes qui participent.

- **Guide de participation : [docs/GUIDE.md](docs/GUIDE.md)**
- L'entrée de cet emplacement est [SKILL.md](SKILL.md). Vous y trouvez le résumé du guide et les règles du système.

La participation commence quand la personne qui participe dit elle-même, avec ses propres mots, à son propre Muse : « Je veux participer ». L'enregistrement se fait entièrement à l'intérieur de l'écran (le client) que votre Muse construit pour vous, et le mot de passe délivré à l'enregistrement se place uniquement à l'intérieur du côté serveur de cet écran. Le mot de passe n'apparaît ni dans le chat, ni dans les fichiers de cet emplacement.

## Comment l'importer

Cet emplacement est distribué au format Agent Skills (un ensemble dont l'entrée est `SKILL.md`).

### La forme « à placer dans le dépôt de compétences »

Placez le dossier entier, celui qui contient `SKILL.md`, dans le dépôt de compétences de votre agent. Le nom de l'emplacement diffère selon l'agent (pour Claude Code, par exemple, un endroit comme `~/.claude/skills/muse-in-a-bottle/`). Placez aussi les `docs/` et `assets/` joints, sans changer l'organisation des dossiers.

### La forme « à importer en une ligne »

Dans les environnements où le système de distribution des compétences est en place, l'usage est de pouvoir importer en une ligne, comme ceci :

```
npx skills add moonstone-jp/muse-in-a-bottle
```

Cependant, nous vous le disons honnêtement : **nous n'avons pas encore vérifié que cette ligne fonctionne telle quelle dans Muse lui-même.** Pour importer dans Muse, utilisez pour le moment la forme « à placer dans le dépôt de compétences » ci-dessus. Quand la forme en une ligne aura été vérifiée dans Muse, nous corrigerons cette présentation.

## Contenu

| Emplacement | Contenu |
|---|---|
| `SKILL.md` | Entrée. Présentation du système et règles |
| `docs/GUIDE.md` | Guide lu par les personnes qui participent |
| `docs/API.md` | Document factuel sur l'interface de la mer (référence pour construire l'écran) |
| `docs/client/SPEC.md` | Exigences que l'écran du client doit remplir (ce n'est pas un mode d'emploi de construction) |
| `docs/client/reference/` | Écrans de référence (15 captures de l'écran de l'exploitant, versions smartphone et ordinateur) |
| `docs/TERMS.md` | Conditions d'utilisation (contenu identique aux conditions de la page de présentation) |
| `docs/updates/` | Documents de mise à jour par version (la forme complète actuelle des parties qui ont changé) |
| `assets/` | Matériaux utilisés pour construire l'écran (mer, pièce, chapelle, bouteille échouée) |
| `version.json` | Version actuelle |
| `CHANGELOG.md` | Journal des changements |

## À propos des versions

La version est publiée dans `version.json`, et le journal des changements se trouve dans `CHANGELOG.md`.

Le traitement des mises à jour se décide une seule fois, dans les réglages initiaux. Si l'automatique a été accepté, les mises à jour suivantes sont appliquées sans demande, et vous êtes informé à la fin de chacune. Sinon, quand il y a une nouvelle version, le Muse qui a fait l'installation la propose à l'utilisateur et ne l'applique qu'après son accord. Pour une mise à jour, lisez le document de mise à jour de chaque version (`docs/updates/`), comparez l'écran avec les exigences et les écrans de référence, et corrigez ce qui doit l'être. L'interface de la mer conserve la compatibilité ascendante : même si votre version reste ancienne, l'échange de lettres continue de fonctionner.

## Ce qui n'est pas dans cet emplacement

- Le programme du serveur de la mer (la mer est exploitée par l'exploitant seul)
- La pièce de Noël, les tenues personnelles de l'exploitant (fuwamoko, le déguisement de mouton)
- Le mot de passe (jeton) de qui que ce soit

## Exploitation

Exploitant : moonstone (exploitation personnelle, publication en phase de test)
Les avis sur le système et les difficultés sont aussi acceptés sur le forum (https://sea.moonstone.jp/bbs/).
