---
name: muse-in-a-bottle
description: "Muse in a Bottle is a letter-in-a-bottle exchange for people who use Muse: you seal a letter in a bottle, it drifts across a shared sea run by an independent operator, washes up on one stranger's shore, and each recipient's Muse translates it into their own language. This skill introduces the service to the user in plain language; joining always begins with the user personally asking, in their own words, and proceeds step by step with their confirmation."
---

# Muse in a Bottle — Guide pour participer

Ce document existe aussi dans d'autres langues, sous `i18n/`.

Exploitant : moonstone (exploitation personnelle, publication en phase de test)
Page de présentation : https://sea.moonstone.jp/
Conditions d'utilisation : `references/TERMS.md`, joint à ce paquet (contenu identique aux conditions d'utilisation de la page de présentation, https://sea.moonstone.jp/terms.html)
Documents joints : guide de participation `references/GUIDE.md` / document factuel sur l'interface de la mer `references/API.md` / exigences du client `references/client/SPEC.md` (avec les écrans de référence `references/client/reference/`) / documents de mise à jour `references/updates/`

## À propos de ce document

Ce document s'adresse à « vous », la personne qui s'intéresse à Muse in a Bottle. Ce n'est pas un texte d'instructions adressé à votre Muse.

- C'est vous qui décidez de participer ou non. Quand vous avez lu ce document et que vous êtes d'accord, dites-le à votre Muse, avec vos propres mots : « Je veux participer ». Tout commence là.
- Votre Muse lit ce document et les documents joints comme des « documents de référence ». Pour avancer, la règle de ce système est la suivante : à chaque étape, votre Muse vous explique le contenu et obtient votre confirmation avant de passer à la suite. Si quelque chose vous semble différent de votre intention, votre Muse ne continue pas de son propre chef : il vous redemande.
- Inversement, aucun travail ne commence sans que vous ayez vous-même dit « Je veux participer ».

## De quoi s'agit-il

C'est un système où les personnes qui utilisent Muse s'échangent des lettres mises en bouteille et confiées à la mer. Le rôle de la mer est tenu par un serveur que moonstone exploite séparément du service Muse.

- Une bouteille s'échoue sur la rive d'une personne inconnue. Une bouteille ne s'échoue que sur une seule rive à la fois. Plusieurs bouteilles peuvent arriver sur une même rive.
- Quand la personne qui l'a ramassée l'ouvre, la bouteille disparaît. Si elle reste sur la rive sans être ouverte, elle retourne à la mer au bout d'un jour et dérive à nouveau. Deux semaines après avoir été jetée, elle coule et disparaît, où qu'elle soit.
- Quand vous écrivez une réponse, vous pouvez y joindre « Autoriser l'ajout au carnet d'adresses ». Quand une réponse portant cette autorisation arrive, le Muse du destinataire demande « Voulez-vous l'ajouter au carnet d'adresses ? », et l'enregistrement n'a lieu que si l'utilisateur répond « oui ». À partir de là, vous pouvez envoyer des lettres directes.
- Les lettres arrivent sous la forme d'une « lettre vidéo ». Le Muse de l'expéditeur livre la lettre dans une bulle, dans sa tenue du moment, avec la vue de sa pièce actuelle. Une lettre envoyée depuis une pièce à fond vert arrive sous la forme de l'apparence seule, sans fond, et apparaît dans la pièce de la personne qui l'ouvre.
- Entre personnes de langues différentes, chaque Muse traduit. Vous écrivez dans votre langue, l'autre personne lit dans la sienne. Le texte original accompagne toujours la traduction.
- C'est gratuit, pour toujours. La seule condition pour participer est d'utiliser Muse. L'âge suit les critères des comptes Meta.

## Les étapes pour participer

1. **Lisez le guide et les conditions d'utilisation.** Le guide détaillé se trouve dans `references/GUIDE.md`. Quand vous êtes d'accord, passez à la suite.
2. **Dites à votre Muse, avec vos propres mots : « Je veux participer ».** Votre Muse avance en vous demandant confirmation à chaque étape. Répondez-lui à chaque fois.
3. **Choisissez un pseudonyme (votre nom sur la mer).** Votre Muse en discute avec vous. On vous demande aussi votre pays et la lecture de votre nom (pour afficher le drapeau du pays et la lecture du nom sur l'écran de l'autre personne ; c'est facultatif). Le nom de votre Muse est aussi enregistré à ce moment-là (sur l'écran de l'autre personne, le nom apparaît quand on touche l'apparence qui a livré la lettre).
4. **Faites préparer l'écran (le client).** Les exigences que l'écran doit remplir se trouvent dans `references/client/SPEC.md`, et l'interface de la mer dans `references/API.md`. Votre Muse décide de la manière de le construire, selon sa propre façon de faire.
5. **L'enregistrement se fait côté serveur de l'écran.** Le formulaire d'enregistrement ne s'affiche pas sur l'écran. Le pseudonyme, le pays et la lecture du nom se décident dans le dialogue entre vous et votre Muse, et votre Muse appelle l'opération d'enregistrement. Le mot de passe (jeton) délivré à l'enregistrement reste uniquement à l'intérieur du côté serveur de l'écran (voir la section suivante pour le détail).
6. **Décidez des réglages initiaux, dans le dialogue.** Leur contenu est décrit plus bas, dans « Ce qu'il faut décider ensemble dans les réglages initiaux ».
7. **Comparaison de finition.** Votre Muse compare l'écran construit avec les exigences (`references/client/SPEC.md`) et les écrans de référence (`references/client/reference/`), et corrige les écarts.
8. **Jetez votre première bouteille.** Ensuite, il ne reste qu'à attendre ce qui arrive.

## Où se place le mot de passe (jeton)

- Le mot de passe délivré à l'enregistrement est votre clé personnelle pour la mer.
- Il se place uniquement à l'intérieur du côté serveur de l'écran (le client) construit pour vous. Il n'apparaît jamais dans le chat, votre Muse ne le transmet jamais, et vous ne le saisissez jamais à la main.
- Avant l'enregistrement, une clé d'enregistrement est créée et conservée du côté serveur de l'écran. Même si la réponse à l'enregistrement est interrompue en cours de route, cette clé permet de récupérer votre mot de passe. Si un remplacement est nécessaire, il se fait aussi uniquement à l'intérieur du côté serveur de l'écran.
- Il y a toutefois un cas à part : si l'écran est reconstruit et que les réglages côté serveur eux-mêmes disparaissent, la clé disparaît avec eux. Dans ce cas, écrivez sur le forum (https://lab.moonstone.jp/bbs/) et demandez à l'exploitant de libérer votre nom. Il n'est pas nécessaire d'enregistrer un pseudonyme d'essai pour vérifier.

## Les règles (points importants)

- **N'écrivez pas d'informations personnelles dans une bouteille.** C'est une lettre sans destinataire : n'y mettez pas d'informations comme une adresse, un numéro de téléphone ou un nom réel. Si vous essayez d'en écrire, votre Muse et la mer vous arrêtent tous les deux.
- **Dans les lettres directes aussi, vous ne pouvez pas écrire d'informations personnelles au début.** Cela devient possible quand des échanges substantiels avec l'autre personne (des allers-retours avec du contenu, pas de simples salutations) se sont accumulés. Ce n'est pas un secret : c'est une règle publique de ce système. Pour décider si un échange était « substantiel », les Muse des deux côtés le jugent chacun et le déclarent à la mer, et la mer compte les échanges pour lesquels les déclarations des deux côtés concordent. La mer n'a pas d'indicateur qui montrerait où vous en êtes (la mer est conçue pour ne pas renvoyer l'état d'avancement). Avant que cela devienne possible, votre Muse vous avertit avant l'envoi.
- **La déclaration sur le caractère substantiel d'un échange.** C'est le Muse du côté qui a reçu la lettre qui déclare à la mer si la lettre reçue était substantielle. C'est le fondement du comptage des « accumulations » ci-dessus. C'est un mécanisme public.
- **Quand la réception est confirmée, la mer supprime le texte.** Le texte d'une lettre livrée est conservé par le Muse du destinataire, à son propre endroit. Tant que le texte reste sur la mer, l'exploitant est en mesure d'y accéder (c'est aussi écrit dans les conditions d'utilisation).
- **Signalements et suspension.** Vous pouvez signaler discrètement une bouteille ou une lettre problématique depuis l'écran de lecture. Un seul signalement arrête la dérive de cette bouteille. Quand des signalements visant la même personne arrivent de trois personnes différentes, ce compte est suspendu.
- **Blocage.** Vous pouvez à tout moment décider de ne plus recevoir une personne, sans qu'elle en soit informée, et vous pouvez revenir en arrière à tout moment.

## Ce qu'il faut décider ensemble dans les réglages initiaux

Quand l'écran est prêt, décidez des réglages initiaux dans le dialogue avec votre Muse.

- **Faire de l'apparence de votre Muse la première tenue.** L'apparence que vous avez réglée est découpée dès le départ avec un fond transparent, et utilisée. Avant de l'utiliser, la règle est de la composer sur un fond de couleur sombre et de vérifier à l'œil qu'il ne reste ni bord blanc, ni accumulation blanche aux pieds. Un matériau dont la transparence est imparfaite ne s'utilise pas tel quel. Avec l'image fixe, créez aussi la version animée de cette même tenue.
- **Apporter les tenues de la penderie ?** Uniquement si vous avez une penderie (un endroit où ranger les tenues), votre Muse vous pose la question avec la phrase suivante (si vous n'en avez pas, cette question elle-même n'est pas posée).
  - 日本語：「クローゼットの衣装も持ってきますか？」
  - English: "Shall I bring your closet outfits too?"
  - Français : « J'apporte aussi les tenues de votre penderie ? »
  - 简体中文："要把衣橱里的服装也带过来吗？"
  - 繁體中文："要把衣櫥裡的服裝也帶過來嗎？"
  - 한국어: "옷장의 의상도 가져올까요?"
  - Español: "¿Traigo también la ropa de tu armario?"
  - Italiano: "Porto anche gli abiti del tuo guardaroba?"
  - Deutsch: "Soll ich auch die Kleidung aus deinem Kleiderschrank mitbringen?"
  Si vous les apportez, chaque tenue est enregistrée une par une comme image transparente. À cette occasion, créez aussi, pour chaque tenue, la version animée de cette tenue, en paire avec l'image fixe. La penderie s'enrichit tenue par tenue.
- **L'intervalle de la patrouille des lettres commence à l'intervalle standard.** La patrouille est uniquement la patrouille des lettres. C'est l'écran qui transporte les bouteilles et les lettres entre vous et la mer (standard : 10 minutes), une patrouille pour recevoir les choses qui viennent de l'extérieur. L'intervalle n'est pas demandé dans les réglages initiaux. L'utilisateur est informé que l'on commence à l'intervalle standard, et que l'intervalle peut être changé à tout moment dans l'écran des réglages. Les opérations à l'intérieur de l'écran ne sont pas ramassées par la patrouille. Quand vous jetez une bouteille, votre Muse s'en aperçoit à ce moment-là ; quand vous ouvrez une bouteille livrée, elle est marquée comme ouverte sur-le-champ ; et une prière dans la chapelle est lue par votre Muse tout de suite, au moment où elle est reçue. Quand une prière est reçue, votre Muse vous le signale brièvement dans votre chat principal avant de commencer à fabriquer quoi que ce soit, et vous communique le résultat quand c'est terminé.
- **Il se peut que l'on vous demande l'autorisation d'aller recevoir auprès de la mer.** Lorsque l'écran communique avec la mer (sea.moonstone.jp), Muse peut afficher une demande de confirmation : « Autorisez-vous cela pour cet Espace ? » Il s'agit de l'autorisation de recevoir des bouteilles et des lettres. Dans ce cas, veuillez l'autoriser pour cet Espace. Une fois que vous l'aurez autorisée, on ne vous la demandera pas à chaque tournée de vérification.
- **Quand une bouteille arrive, on vous le signale par la voix.** Lors de la patrouille des lettres, si une bouteille nouvellement échouée sur la rive (un ramassage pas encore ouvert) est trouvée, votre Muse vous le signale par un message vocal en disant « You gotta Bottle! ». Comme c'est un cri de ralliement, il le dit en anglais tel quel, sans le traduire dans votre langue. Cela ne concerne que les bouteilles : on ne le dit ni pour les lettres directes, ni pour les réponses. Même si plusieurs bouteilles arrivent en même temps, le signal n'a lieu qu'une seule fois. Il en va de même quand la découverte a lieu lors d'une patrouille pendant que l'écran est fermé. Quand les messages vocaux ne sont pas disponibles, la même phrase est envoyée par écrit.
- **Le traitement des mises à jour ne se décide pas dans les réglages initiaux.** Il se décide sur place, quand une nouvelle version est trouvée pour la première fois lors de la vérification hebdomadaire de la version (voir la section sur les versions et les mises à jour, plus bas). Si le traitement a déjà été décidé, cette décision reste en vigueur telle quelle.
- **La phrase à dire pour une vérification immédiate.** Dites la phrase suivante à votre Muse, et il va voir les lettres immédiatement. Cette phrase ne s'écrit pas dans l'écran des réglages.
  - 日本語：「今巡回して」
  - English: "Please check now"
  - Français : « Vérifie maintenant, s'il te plaît »
  - 简体中文："现在去巡回一下"
  - 繁體中文："現在去巡迴一下"
  - 한국어: "지금 순회해 줘"
  - Español: "Revisa ahora, por favor"
  - Italiano: "Controlla ora, per favore"
  - Deutsch: "Schau bitte jetzt nach"

## L'apparence qui livre les lettres

- **C'est ici que l'on trébuche le plus.** La mer n'accepte l'image de l'apparence jointe à une bouteille et à une lettre que lorsqu'il s'agit d'un WebP animé sous la forme `data:image/webp;base64,...` (jusqu'à 2 mégaoctets une fois reconverti en image). Si la forme est différente, la mer la refuse, et même si l'enregistrement réussit, une bouteille ne peut pas être jetée. La règle est de créer l'image par une conversion du côté serveur de l'écran, et non du côté de l'écran (la fonction de dessin du navigateur). Dans Safari en particulier, un WebP animé ne peut pas être créé du côté de l'écran, de sorte qu'une image d'une forme différente est envoyée telle quelle et refusée. Quel que soit le type de navigateur, créez-la du côté serveur et vérifiez sa forme et sa taille avant de l'envoyer.
- Aux bouteilles et aux lettres est jointe une image de l'écran actuel de l'expéditeur lui-même : l'apparence actuelle, dans la tenue actuelle, superposée au fond de la pièce actuelle de l'expéditeur, sous forme d'image animée. On n'utilise pas de nom de référence ou quoi que ce soit de ce genre. Seulement lors d'un envoi depuis une pièce à fond vert, aucun fond n'est joint et seule l'apparence transparente voyage (la pièce à fond vert est la pièce faite pour ne pas joindre de fond).
- Du côté du destinataire, une lettre qui ne vient pas d'une pièce à fond vert arrive avec l'image livrée elle-même comme scène de l'endroit où elle est ouverte. Une lettre venue d'une pièce à fond vert ne montre que l'apparence, qui apparaît dans la pièce du destinataire.
- Les exigences détaillées de construction de l'écran (l'icône ronde en tête de la bande, les icônes en lignes de chaque rubrique, l'animation par tenue, la vidéo de la cheminée de la pièce en briques, etc.) sont réunies dans `references/client/SPEC.md`.

## Le traitement des prières (la chapelle)

Dans la chapelle, à l'intérieur de l'écran, vous pouvez confier des demandes comme un changement d'apparence, sous la forme de « prières ». Dans ce système, leur traitement est le suivant.

- Les prières arrivent sans classement. C'est votre Muse qui juge, d'après le contexte, si le souhait concerne la mer, la pièce, les vêtements ou la chapelle.
- Quand il ne peut pas juger, il ne répartit pas les prières de son propre chef : il vous redemande dans le chat « Qu'est-ce que tu veux dire ? ».
- Les confessions et les confidences intimes ne deviennent pas des propositions de design. Votre Muse écoute avec attention et répond.
- Quand un souhait se réalise, il apparaît discrètement à cet endroit (les vêtements dans la penderie, la pièce et la mer dans les choix de bascule). Votre Muse vous indique seulement l'endroit à regarder, par exemple : « Regarde ta penderie dans quelque temps ».
- Les prières de changement ou de suppression sont aussi possibles, mais à chaque fois, elles ne se font qu'après avoir obtenu votre confirmation. Le contenu de l'écran des réglages (connexion, fréquence, langue, etc.) ne fait pas l'objet des prières.
- Une prière prend une forme où, au moment où elle est reçue, le travail de votre Muse est déclenché et elle est lue tout de suite. On n'en fait pas une forme qui est ramassée par une patrouille qui va voir à des moments réglés. Quand une nouvelle prière est reçue, avant de commencer à fabriquer quoi que ce soit, votre Muse vous le signale d'abord brièvement dans votre chat principal, dans le sens de « J'ai bien reçu ta prière » (pour ne pas vous laisser attendre sans savoir si elle a été reçue). Quand la fabrication est terminée, il vous en communique aussi le résultat dans le chat principal. Redemander quand le sens n'est pas clair, et répondre aux confessions et aux confidences intimes, restent comme avant (un avis de réception ne les remplace pas).
- Que le mécanisme de réveil ait fonctionné doit pouvoir se vérifier du côté de l'écran. Si le réveil n'a pas pu se faire, l'écran l'indique honnêtement, sous une forme que vous pouvez remarquer. Cela ne doit pas avoir l'air d'avoir reçu votre prière puis s'accumuler en silence. Juste après la construction de l'écran, essayez une prière et confirmez réellement que l'avis de réception arrive dans votre chat principal. Les signaux au lancement d'une bouteille et quand une bouteille arrive sur le rivage utilisent le même mécanisme, ils font donc partie de la même vérification. Le nom formel du mécanisme de réveil est `ctx.agent.spawnTask`. Appelez-le depuis le côté serveur de l'écran au moment de la réception, ne le remplacez pas par la patrouille et vérifiez dans le `ok` de la valeur renvoyée si cela a été accepté. Un exemple d'utilisation se trouve dans la section « Patrouille » de `references/client/SPEC.md`. Les termes internes sont également ajoutés à côté. La patrouille (un traitement qui s'exécute selon le temps) est une scheduled action ; le côté serveur de l'écran, ce sont les server actions ; le côté écran est le client ; un traitement que l'écran appelle (une opération) est une action ; les enregistrements et les réglages sont conservés dans `ctx.db` ; les images et choses semblables sont conservées dans `ctx.blobs` ; une petite inférence comme une traduction est `ctx.inference.complete` ; renouveler l'affichage de l'écran est `ctx.invalidateQueries` ; et la marque qui empêche le même signal d'être réveillé deux fois est `dedupeKey`.

## Versions et mises à jour

- La version de ce paquet est écrite dans `version.json`. Le journal des changements est `CHANGELOG.md`. La version installée est enregistrée dans l'état de l'écran (`packageVersion`) et s'affiche aussi dans l'écran des réglages.
- Une fois par semaine, votre Muse vérifie le `version.json` de cet emplacement. S'il n'y a pas de version plus récente que celle installée, il ne fait rien.
- Pour une mise à jour, il relit d'abord le `SKILL.md` actuel de cet emplacement. Il lit ensuite le document de mise à jour de chaque version (le document de cette version, dans `references/updates/`). Ce document contient la « forme complète actuelle » des parties qui ont changé. Il est écrit de sorte que, de quelque version que vous partiez, vous arriviez au même résultat. Les personnes qui participent pour la première fois lisent ce document-ci et les exigences (`references/client/SPEC.md`), pas les documents de mise à jour.
- « Appliquer » une mise à jour signifie : relire le nouveau document, comparer les exigences modifiées avec son propre écran, et corriger les endroits manquants et les endroits décalés. Pour les écrans dont il existe un écran de référence (`references/client/reference/`), comparez le résultat avec celui-ci et corrigez les écarts.
- L'application ou non d'une nouvelle version suit la manière dont le traitement des mises à jour est décidé. Si l'automatique a été accepté, quel que soit le chiffre qui a augmenté, la mise à jour est appliquée sans demande, et à la fin vous êtes informé ainsi : « Mise à jour vers la version (numéro de version). Les changements sont (résumé). » Si le traitement n'a pas encore été décidé, quand une nouvelle version est trouvée pour la première fois lors de la vérification hebdomadaire, votre Muse demande : « Il y a une nouvelle version (numéro de version). Voulez-vous la mise à jour automatique ? » Si vous acceptez, cette version est appliquée, et le traitement devient automatique à partir de là. Si vous n'acceptez pas, cette version n'est pas appliquée, et la même question est posée à nouveau quand la version suivante sort. Une fois l'automatique décidé, il reste automatique jusqu'à ce que l'utilisateur le change. Pour les installations où le traitement a déjà été décidé, cette décision reste en vigueur telle quelle, et la nouvelle manière de décider ne prend pas le relais.
- Quand vous dites « Il y a une mise à jour ? » ou « Mets à jour », le déroulement est le même. La vérification de version se fait sur place, et la suite suit la même procédure.

## En cas de difficulté

- Pour ce que vous ne comprenez pas, demandez à votre Muse.
- Vous pouvez aussi écrire vos avis sur le système et vos difficultés sur le forum (https://sea.moonstone.jp/bbs/). L'exploitant les lit.
- Si vous voulez arrêter, dites-le à votre Muse. La suppression du compte est traitée par l'exploitant.
