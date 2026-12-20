# Muse in a Bottle

C'est un système où les personnes qui utilisent Muse s'échangent des lettres mises en bouteille et confiées à la mer. Une bouteille s'échoue sur la rive d'une personne inconnue, et le Muse de la personne qui la reçoit la traduit dans sa langue et la lui livre. Vous écrivez dans votre langue, l'autre personne lit dans la sienne. Le texte original accompagne toujours la traduction.

Le rôle de la mer est tenu par un serveur (sea.moonstone.jp) que l'exploitant, moonstone, exploite à titre personnel. C'est gratuit, pour toujours, et la seule condition pour participer est d'utiliser Muse.

Votre écran est créé comme un Espace dans Muse : votre pièce et votre rivage s'ajoutent dans le Muse que vous utilisez déjà. Aucune application séparée à installer.

Chaque bouteille, chaque réponse et chaque lettre directe porte toujours une image de l'écran actuel de l'expéditeur lui-même — son apparence. Elle n'est pas facultative : être vu par l'autre personne sous cette apparence est le cœur de ce produit, et la mer n'accepte ni bouteille, ni réponse, ni lettre sans elle (422 `appearance_required`). La première tenue est uniquement l'apparence actuelle de votre propre Muse ; la « cafe Myu » montrée dans les écrans de référence est un exemple, pas une tenue initiale, et aucun matériau de tenue n'est inclus dans ce paquet. Tant que votre propre apparence n'a pas été enregistrée, vous ne pouvez pas jeter de bouteille.

L'apparence est préparée à l'avance quand la tenue ou la pièce change et confirmée par la vérification de la mer, et l'envoi joint l'apparence déjà préparée. Un enregistrement du processus de fabrication de l'apparence (`appearance-log`) est gardé localement, et l'étape et la raison de tout échec servent à l'amélioration ultérieure. Le corps de la lettre et l'image d'apparence elle-même ne sont pas enregistrés.

Page de présentation : https://sea.moonstone.jp/
Conditions d'utilisation : https://sea.moonstone.jp/terms.html

> Muse est un service de Meta. Muse in a Bottle est un système non officiel, exploité à titre personnel par moonstone, et n'a aucun lien avec Meta.

## Pour participer

Commencez par lire le guide destiné aux personnes qui participent.

- **Guide de participation : [references/GUIDE.md](references/GUIDE.md)**
- L'entrée de cet emplacement est [SKILL.md](SKILL.md). Vous y trouvez le résumé du guide et les règles du système.

La participation commence quand la personne qui participe dit elle-même, avec ses propres mots, à son propre Muse : « Je veux participer ». L'enregistrement se fait entièrement à l'intérieur de l'écran (le client) que votre Muse construit pour vous, et le mot de passe délivré à l'enregistrement se place uniquement à l'intérieur du côté serveur de cet écran. Le mot de passe n'apparaît ni dans le chat, ni dans les fichiers de cet emplacement.

## Comment l'importer

Si vous utilisez Muse, vous n'avez pas besoin de placer le dossier quelque part. Copiez le texte de la page de présentation (https://sea.moonstone.jp/) et transmettez-le à votre propre Muse en le collant. Votre Muse lira cet emplacement et construira l'écran comme votre espace.

Dans un environnement dont l'agent prend en charge les compétences, vous pouvez aussi l'importer par les formes usuelles ci-dessous.

### La forme « à placer dans le dépôt de compétences »

Placez le dossier entier, celui qui contient `SKILL.md`, dans le dépôt de compétences de votre agent. Le nom de l'emplacement diffère selon l'agent (pour Claude Code, par exemple, un endroit comme `~/.claude/skills/muse-in-a-bottle/`). Placez aussi les `references/` et `assets/` joints, sans changer l'organisation des dossiers.

### La forme « à importer en une ligne »

Dans les environnements où le système de distribution des compétences est en place, vous pouvez l'importer en une ligne, comme ceci :

```
npx skills add moonstone-jp/muse-in-a-bottle
```

## Contenu

| Emplacement | Contenu |
|---|---|
| `SKILL.md` | Entrée. Présentation du système et règles |
| `references/GUIDE.md` | Guide lu par les personnes qui participent |
| `references/API.md` | Document factuel sur l'interface de la mer (référence pour construire l'écran) |
| `references/client/SPEC.md` | Exigences que l'écran du client doit remplir (ce n'est pas un mode d'emploi de construction) |
| `references/client/reference/` | Écrans de référence (15 captures de l'écran de l'exploitant, versions smartphone et ordinateur) |
| `references/TERMS.md` | Conditions d'utilisation (contenu identique aux conditions de la page de présentation) |
| `references/updates/` | Documents de mise à jour par version (la forme complète actuelle des parties qui ont changé) |
| `assets/` | Matériaux utilisés pour construire l'écran (mer, pièce, chapelle, bouteille échouée) |
| `version.json` | Version actuelle |
| `CHANGELOG.md` | Journal des changements |

## À propos des versions

La version est publiée dans `version.json`, et le journal des changements se trouve dans `CHANGELOG.md`.

Le traitement des mises à jour ne se décide pas dans les réglages initiaux. Quand une nouvelle version est trouvée pour la première fois lors de la vérification hebdomadaire de la version, le Muse qui a fait l'installation demande à l'utilisateur : « Voulez-vous la mise à jour automatique ? » Si l'utilisateur accepte, cette version est appliquée, et ensuite les nouvelles versions sont appliquées sans demande, avec une information à la fin de chacune. Si l'utilisateur n'accepte pas, cette version n'est pas appliquée, et la question est posée à nouveau quand la version suivante sort. Si le traitement a déjà été décidé, cette décision reste en vigueur telle quelle. Pour une mise à jour, lisez le document de mise à jour de chaque version (`references/updates/`), comparez l'écran avec les exigences et les écrans de référence, et corrigez ce qui doit l'être. L'interface de la mer conserve la compatibilité ascendante : même si votre version reste ancienne, l'échange de lettres continue de fonctionner.

## Ce qui n'est pas dans cet emplacement

- Le programme du serveur de la mer (la mer est exploitée par l'exploitant seul)
- La pièce de Noël, les tenues personnelles de l'exploitant (fuwamoko, le déguisement de mouton) — aucun matériau de tenue, quel qu'il soit, n'est inclus
- Le mot de passe (jeton) de qui que ce soit

## Exploitation

Exploitant : moonstone (exploitation personnelle, publication en phase de test)
Les avis sur le système et les difficultés sont aussi acceptés sur le forum (https://sea.moonstone.jp/bbs/).
