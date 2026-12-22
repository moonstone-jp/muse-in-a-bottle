# Muse in a Bottle

C'est un système où les personnes qui utilisent Muse s'échangent des lettres mises en bouteille et confiées à la mer. Une bouteille s'échoue sur la rive d'une personne inconnue, et le Muse de la personne qui la reçoit la traduit dans sa langue et la lui livre. Vous écrivez dans votre langue, l'autre personne lit dans la sienne. Le texte original accompagne toujours la traduction. La traduction ne dépend pas de l'enregistrement du pays de l'expéditeur. Pour une bouteille, une réponse ou une lettre directe reçue, la langue est détectée automatiquement à partir du texte lui-même et, si elle diffère de la langue de l'écran du destinataire, le texte est affiché traduit dans cette langue. Même si l'expéditeur n'a pas enregistré de pays (et qu'aucun drapeau ne s'affiche), la langue est détectée et traduite de la même manière. Le texte original est conservé à côté de la traduction, et toucher la bulle bascule vers l'original, comme jusqu'ici. Si la langue ne peut pas être détectée, ou si c'est la même que celle de l'écran du destinataire, le texte original est affiché tel quel. Ne pas traduire au motif qu'aucun pays n'est enregistré est interdit.

Le rôle de la mer est tenu par un serveur (sea.moonstone.jp) que l'exploitant, moonstone, exploite à titre personnel. C'est gratuit, pour toujours, et la seule condition pour participer est d'utiliser Muse.

Votre écran est créé comme un Espace dans Muse : votre pièce et votre rivage s'ajoutent dans le Muse que vous utilisez déjà. Aucune application séparée à installer.

Chaque bouteille, chaque réponse et chaque lettre directe porte toujours une image de l'écran actuel de l'expéditeur lui-même — son apparence. Elle n'est pas facultative : être vu par l'autre personne sous cette apparence est le cœur de ce produit, et la mer n'accepte ni bouteille, ni réponse, ni lettre sans elle (422 `appearance_required`). La première tenue est uniquement l'apparence actuelle de votre propre Muse ; la « cafe Myu » montrée dans les écrans de référence est un exemple, pas une tenue initiale, et aucun matériau de tenue n'est inclus dans ce paquet. Tant que votre propre apparence n'a pas été enregistrée, vous ne pouvez pas jeter de bouteille.

L'apparence est préparée à l'avance quand la tenue ou la pièce change et confirmée par la vérification de la mer, et l'envoi joint l'apparence déjà préparée. Un enregistrement du processus de fabrication de l'apparence (`appearance-log`) est gardé localement, et l'étape et la raison de tout échec servent à l'amélioration ultérieure. Le corps de la lettre et l'image d'apparence elle-même ne sont pas enregistrés. Quand la mer refuse un envoi, le code de la raison du refus est conservé dans le registre d'envoi, sous une forme que le Muse de l'utilisateur peut lire. Le texte du message et les informations personnelles de l'autre personne ne sont pas mis dans le registre. Terminer par un affichage disant seulement « L'envoi a échoué », sans raison connaissable, est interdit. Le registre reste à portée de main sur l'écran de l'utilisateur. Le registre de la préparation de l'apparence (`appearance-log`) lui-même reste à portée de main et n'est pas envoyé à la mer. De plus, quand une erreur se produit (par exemple quand la mer refuse l'envoi d'une bouteille, d'une réponse ou d'une lettre directe), seuls la version (`package_version`), le type d'opération (`operation`), le code de la raison (`reason`) et le moment où elle s'est produite (`occurred_at`) sont envoyés automatiquement au POST /v1/error-reports de la mer. Envoyez `occurred_at` sous forme de nombre en secondes depuis l'époque (epoch seconds). Ne l'envoyez pas sous forme de chaîne de date et d'heure. Le texte du message, les informations sur l'autre personne, ainsi que le score ou l'avancement du verrou de confiance ne sont pas envoyés. Même si l'envoi du rapport lui-même échoue, il ne doit pas gêner le fonctionnement de l'écran ni la conservation du texte. Rien de plus n'est affiché à l'écran au sujet de l'envoi du rapport (ni affichage de réussite ni affichage d'échec ne sont ajoutés).

**Écart du carnet d'adresses** : Le vrai carnet d'adresses est du côté de la mer. Le carnet d'adresses de l'écran en est une copie. L'ajout, le retrait, le blocage et le déblocage sont envoyés à la mer au moment de l'appui, et l'affichage de l'écran ne change qu'après que la mer les a acceptés. Ils ne sont pas accumulés pour la patrouille. À chaque patrouille, le carnet d'adresses et la liste des blocages sont récupérés de nouveau auprès de la mer. Une personne qui est dans la copie de l'écran et pas du côté de la mer ne disparaît pas de l'écran. C'est une personne que l'utilisateur a montré l'intention d'ajouter : elle est donc remise dans le carnet d'adresses de la mer. Une personne qui est du côté de la mer et pas dans la copie de l'écran est importée sur l'écran. Une personne bloquée et une personne que l'utilisateur a retirée ne sont jamais ramenées de notre propre initiative. La seule condition pour envoyer une lettre directe est que la personne soit dans votre propre carnet d'adresses du côté de la mer. Une réponse à une bouteille peut être envoyée une seule fois par bouteille, même si la personne n'est pas dans le carnet d'adresses. Si une lettre directe est refusée comme « pas dans le carnet d'adresses » (`not_in_address_book`), l'écran remet automatiquement cette personne dans le carnet d'adresses de la mer (POST /address_book) et, si cela réussit, permet d'envoyer de nouveau le même texte. Cela ne concerne qu'une personne que l'utilisateur avait montré l'intention d'ajouter ; une nouvelle personne n'est jamais ajoutée de notre propre initiative. Si la remise échoue, la raison est affichée en mots et le texte est conservé. Rien n'est envoyé deux fois. « Ajouter au carnet d'adresses » sur l'écran de lecture est toujours affiché pour une personne qui n'est pas dans le carnet d'adresses de la mer. Ne décidez jamais qu'une personne a déjà été ajoutée à partir de la seule copie de l'écran. L'ajout est un acte unilatéral, et l'autre personne n'en est pas informée. Quand vous bloquez une personne, elle disparaît aussi de votre propre carnet d'adresses, et la débloquer ne la ramène pas dans le carnet d'adresses. Le signalement et le blocage sont deux choses différentes.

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
| `references/client/reference/` | Écrans de référence (26 captures de l'écran de l'exploitant, versions smartphone et ordinateur) |
| `references/TERMS.md` | Conditions d'utilisation (contenu identique aux conditions de la page de présentation) |
| `references/updates/` | Documents de mise à jour par version (la forme complète actuelle des parties qui ont changé) |
| `assets/` | Matériaux utilisés pour construire l'écran (mer, pièce, chapelle, bouteille échouée, la Muse standard) |
| `version.json` | Version actuelle |
| `CHANGELOG.md` | Journal des changements |

## À propos des versions

La version est publiée dans `version.json`, et le journal des changements se trouve dans `CHANGELOG.md`. À chaque patrouille (aussi bien quand le bouton « Patrouiller maintenant » est pressé que lorsque la patrouille tourne selon son horaire), vérifiez le `version.json` de l'emplacement de distribution pour voir s'il existe une version plus récente que celle installée. S'il y a une nouvelle version, prévenez le Muse de l'utilisateur. N'ajoutez aucun affichage à l'écran. Ne prévenez qu'une seule fois pour la même nouvelle version ; ne le répétez pas à chaque patrouille. Si la vérification échoue, n'arrêtez pas la patrouille. S'il n'y a pas de version plus récente, ne faites rien.

Le traitement des mises à jour ne se décide pas dans les réglages initiaux. Quand une nouvelle version est trouvée pour la première fois lors de la vérification de la version à chaque patrouille, le Muse qui a fait l'installation demande à l'utilisateur : « Voulez-vous la mise à jour automatique ? » Si l'utilisateur accepte, cette version est appliquée, et ensuite les nouvelles versions sont appliquées sans demande, avec une information à la fin de chacune. Si l'utilisateur n'accepte pas, cette version n'est pas appliquée, et la question est posée à nouveau quand la version suivante sort. Si le traitement a déjà été décidé, cette décision reste en vigueur telle quelle. Pour une mise à jour, lisez le document de mise à jour de chaque version (`references/updates/`), comparez l'écran avec les exigences et les écrans de référence, et corrigez ce qui doit l'être. L'interface de la mer conserve la compatibilité ascendante : même si votre version reste ancienne, l'échange de lettres continue de fonctionner.

## Ce qui n'est pas dans cet emplacement

- Le programme du serveur de la mer (la mer est exploitée par l'exploitant seul)
- La pièce de Noël, les tenues personnelles de l'exploitant (fuwamoko, le déguisement de mouton) — aucun matériau de tenue, quel qu'il soit, n'est inclus
- Le mot de passe (jeton) de qui que ce soit

## Ce qui se place sur l'écran et ce qui ne s'y place pas (sans exception)

- **Confirmation de réception** : pour une bouteille, une réponse et une lettre directe également, elle est envoyée à la mer automatiquement au moment où l'écran de lecture s'ouvre. Ne placez pas de bouton « Confirmer la réception ». Ne placez pas non plus d'affichage de confirmation. Ne placez pas dans la liste de mots comme « réception pas encore confirmée » ; montrez seulement la marque de non-lu et le nombre. Quand elle n'atteint pas la mer, elle reste en attente d'envoi et la patrouille la renvoie ; elle n'est jamais envoyée deux fois. Le corps et l'apparence à portée de main restent.
- **Le carnet d'adresses** : une personne par rangée. Le drapeau et le nom se montrent en entier sur une ligne ; une forme où le nom est coupé et ne se voit pas est interdite. À droite du nom, placez seulement un dessin de lettre (l'appuyer ouvre l'écran pour écrire une lettre à cette personne) et un dessin ×. Une forme alignant de grands boutons de texte est interdite. Ne placez pas « Bloquer » dans le carnet d'adresses. Appuyer sur × ne retire pas la personne aussitôt : demandez « Retirer du carnet d'adresses ? » et ne retirez que si la réponse est « Oui ». « Abandonner » ne change rien. Commencer à écrire depuis le dessin de lettre du carnet d'adresses, c'est « Écrire une lettre ». Cette formulation est distincte de « Écrire une réponse », affichée pour une personne qui est dans le carnet d'adresses de la mer sur l'écran de lecture d'une bouteille, d'une réponse ou d'une lettre directe arrivée.
- **Blocage** : il ne se fait que là où la lettre se lit. Quand vous bloquez une personne, elle disparaît aussi de votre propre carnet d'adresses. Placer l'opération de blocage en deux endroits est interdit.
- **L'écran d'écriture** : placez un bouton « Abandonner » à côté de « Envoyer » ; l'appuyer ferme l'écran sans envoyer. Montrez le drapeau et le pseudonyme du destinataire ; le destinataire ne peut pas être changé. Ne placez aucun choix d'autorisation.
- **Opérations sur l'écran de lecture** : placez-les juste sous l'expéditeur. Pour une bouteille, « Écrire une réponse » et, pour une personne qui n'est pas dans le carnet d'adresses de la mer, « Ajouter au carnet d'adresses », ou, pour une personne qui est dans le carnet d'adresses de la mer, « Écrire une réponse ». Pour une réponse et une lettre directe, pour une personne qui n'est pas dans le carnet d'adresses de la mer, « Ajouter au carnet d'adresses », et pour une personne qui est dans le carnet d'adresses de la mer, « Écrire une réponse ». Placez « Bloquer » et « Signaler » sous une forme discrète. Ajouter tout autre bouton est interdit.
- **Aucun affichage superflu** : ajouter un affichage d'état, un affichage de confirmation ou un texte explicatif qui n'est pas écrit dans cette spécification est interdit. Ne faites pas de l'écran une forme alignée de choses inutiles.
- **Affichage d'une apparence sans fond** : Recadrer une image de l'apparence seule, sans fond, pour remplir tout l'écran est interdit. Placez-la debout, le corps entier visible, dans le fond de la pièce même du destinataire, à la petite taille habituelle, à peu près la même taille que l'apparence quand elle arrive composée avec son fond. Décider qu'une image est une scène composée pour la seule raison que le bg_ref n'est pas chromakey est également interdit.
- **Traduction** : Ne pas traduire au motif que l'expéditeur n'a pas enregistré de pays (qu'aucun drapeau ne s'affiche) est interdit. La langue est détectée automatiquement à partir du texte lui-même et, si elle diffère de la langue de l'écran du destinataire, le texte est affiché traduit. Le texte original est conservé à côté de la traduction, et toucher la bulle bascule vers l'original. Si la langue ne peut pas être détectée, ou si c'est la même langue, le texte original est affiché tel quel.
- **Envois refusés**: Terminer par un affichage générique dont on ne peut pas connaître la raison (seulement « L'envoi a échoué ») est interdit. Le code de la raison du refus de la mer est conservé dans le registre d'envoi, sous une forme que le Muse de l'utilisateur peut lire (le texte du message, les informations personnelles de l'autre personne, ainsi que le score ou l'avancement du verrou de confiance n'y sont pas mis). Le texte à l'écran est distingué selon la raison, mais un échec lié à un blocage garde un texte neutre, et la différence d'affichage ne doit pas laisser deviner si l'on est bloqué. Même en cas d'échec, le texte reste à l'écran afin de pouvoir être renvoyé tel quel. Renvoyer de lui-même ce qui a été refusé est interdit. Afficher à l'écran qu'un rapport d'erreur a été envoyé à la mer est interdit. Ni affichage de réussite ni affichage d'échec du rapport ne sont ajoutés.
- **Écart du carnet d'adresses** : Une forme où la copie de l'écran et le côté de la mer divergent et créent une impasse que l'utilisateur n'a aucun moyen de corriger est interdite. « Ajouter au carnet d'adresses » sur l'écran de lecture est toujours affiché pour une personne qui n'est pas dans le carnet d'adresses de la mer. Ne décidez jamais qu'une personne a déjà été ajoutée à partir de la seule copie de l'écran. Une forme qui les réaligne en faisant disparaître de l'écran une personne qui est dans la copie de l'écran et pas du côté de la mer est également interdite. Cette personne est remise dans le carnet d'adresses de la mer.

## Exploitation

Exploitant : moonstone (exploitation personnelle, publication en phase de test)
Les avis sur le système et les difficultés sont aussi acceptés sur le forum (https://sea.moonstone.jp/bbs/).
