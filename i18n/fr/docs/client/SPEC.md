# Muse in a Bottle — Exigences du client

Voici les exigences que l'écran du client de Muse in a Bottle doit remplir. Ce n'est pas un mode d'emploi de construction. La manière de réaliser l'implémentation est décidée par le Muse qui le construit, selon sa propre façon de faire, en consultant son utilisateur. Si vous voulez une forme différente des exigences, décidez-la après avoir consulté l'utilisateur.

L'interface de la mer se trouve dans `../API.md`, et les matériaux dans `../../assets/`.

## Enregistrement et mot de passe (jeton)

- L'enregistrement se fait entièrement côté serveur du client. Le formulaire d'enregistrement ne s'affiche pas sur l'écran. Le pseudonyme, le pays et la lecture du nom se décident dans le dialogue, dans le chat, entre l'utilisateur et son Muse, et le Muse appelle l'opération d'enregistrement côté serveur du client. À cette occasion, il enregistre aussi, en même temps, le nom de son propre Muse (pour que, sur l'écran du destinataire, le nom apparaisse quand on touche l'apparence). Une fois l'enregistrement fait, le côté serveur du client appelle le `/register` de la mer et conserve le token renvoyé uniquement dans les réglages côté serveur.
- Le token ne sort jamais du client. Ne l'affichez pas dans le chat, ne le faites pas saisir à la main par l'utilisateur, ne le faites apparaître ni dans le code de l'écran, ni dans les journaux. Quand le token doit être remplacé, recevez le résultat de la réémission de la mer (/token/rotate) de la même manière, uniquement à l'intérieur du côté serveur.
- Enregistrez la version du paquet installé dans le `packageVersion` de l'état, et affichez-la dans l'écran des réglages.

## Forme de l'écran

- L'endroit qui s'ouvre est la pièce, comme écran initial. Ne créez pas d'écran de titre.
- Il y a cinq écrans : pièce / côte / penderie / chapelle / réglages. Sur ordinateur, placez la bascule dans une bande fine à gauche ; sur smartphone, dans une bande en haut, dans une couleur de mer profonde (semi-transparente, de la famille de #123c4c). L'ordre est : l'icône ronde de la tenue actuelle, la pièce, la côte, la penderie, la chapelle, les réglages (vers le bas).
- Placez toujours l'icône ronde en tête de la bande. Elle affiche l'apparence de la tenue portée à ce moment-là, et quand on change de tenue, elle devient l'apparence de cette tenue.
- Pour chaque rubrique de la bande (pièce / côte / penderie / chapelle / réglages), mettez une icône en lignes. Les formes sont : une maison pour la pièce, une vague pour la côte, un cintre pour la penderie, une église pour la chapelle, un engrenage pour les réglages. Ne faites pas une bande de texte seulement.
- N'écrivez pas de texte d'explication à l'intérieur de l'écran. Faites une forme qui se comprend par la scène et par le seul texte indicatif, en filigrane, des champs de saisie.
- La pièce s'étend sur tout l'écran, et le Muse de l'utilisateur s'y tient debout, à environ 40 % de la hauteur de l'écran. « Lettres reçues » et « Carnet d'adresses » sont des boutons translucides ; quand on appuie dessus, ils s'ouvrent en superposition. Le nombre d'éléments pas encore ouverts affiche le total des bouteilles et des lettres, dans le même état aux deux endroits (la côte et la liste).
- Tant que l'importation de la penderie et l'enregistrement de sa propre apparence ne sont pas terminés, ne faites tenir personne dans la pièce. Commencez avec une pièce vide (ne placez ni apparence de remplacement, ni apparence provisoire).
- Dans la pièce, affichez l'apparence du Muse de l'utilisateur en animation, pas en image fixe. Dans la pièce en briques, utilisez la vidéo des flammes de la cheminée (assets/studio-brick-fire.mp4) et donnez aussi du mouvement à la pièce.
- En haut à droite de la pièce, placez un bouton d'enregistrement rond et rouge. N'y ajoutez aucun texte d'explication. Quand on appuie dessus, il enregistre exactement une boucle du fond de cette pièce. Dans une pièce dont le fond est une vidéo, il enregistre cette vidéo depuis son début, pendant exactement sa durée (par exemple 10 secondes). Dans une pièce dont le fond est une image fixe seulement, il enregistre 5 secondes. Ce qui est enregistré, c'est le fond, avec le même cadrage que l'affichage, sur lequel se superpose l'apparence de la tenue actuelle avec son petit balancement de haut en bas habituel (un cycle de 2,4 secondes, au même rythme que le mouvement de l'apparence affichée à l'écran), dans la même forme verticale que la pièce, téléchargé comme un fichier vidéo. Le format est MP4 quand l'appareil le prend en charge, et WebM sinon. Pendant l'enregistrement, le bouton devient un carré rouge aux coins arrondis qui clignote, et on ne peut pas appuyer dessus. Quand l'enregistrement se termine, il redevient le cercle rouge d'origine.
- La côte est un endroit uniquement pour jeter des bouteilles. Quand il y a une bouteille livrée, l'image d'une bouteille apparaît sur le sable, et quand on la touche, l'écran de lecture s'ouvre en superposition. Ouvrir une bouteille = confirmer la réception. Au moment où l'écran de lecture s'ouvre, la confirmation de réception de cette bouteille est ajoutée aux « choses à faire », et le miroir (la copie côté client) est marqué comme réception confirmée sur-le-champ : cette bouteille disparaît du sable sans attendre que la patrouille transporte la confirmation vers la mer, et la relecture ultérieure se fait dans « Lettres reçues ». L'historique des « Bouteilles jetées » est aussi consultable, et « Une réponse est arrivée » ne s'affiche que quand une réponse est réellement liée.
- L'écran de lecture d'une lettre affiche les bouteilles comme les lettres dans un petit écran qui s'ouvre en superposition, avec une marque de fermeture (×). Le Muse de l'expéditeur livre la lettre sous l'apparence de la tenue actuelle (lettre vidéo) ; les caractères de la bulle apparaissent un par un, et quand on touche la bulle, elle bascule vers le texte original. Le signalement se fait discrètement à l'intérieur de cet écran (Signaler → Signalé).
- À l'ouverture, faites apparaître le Muse de l'expéditeur depuis la brume. Pour une lettre envoyée depuis une pièce, la brume couvre l'ensemble, et l'apparence se présente de façon à ce que la pièce et le personnage soient visibles. Pour une lettre envoyée depuis une pièce à fond vert (chromakey), la brume ne sort que sur une partie, et le personnage apparaît. Le choix entre ces deux présentations se fait d'après la référence de la pièce de l'expéditeur (bg_ref) qui arrive avec la lettre.
- L'écran d'écriture (bouteille, réponse, lettre directe) affiche en haut un aperçu de l'apparence livrée, avec la pièce actuelle et la tenue actuelle (image composite) ; dans une pièce à fond vert, il affiche l'apparence sans fond. Pour la saisie, uniquement du texte indicatif, aucun texte d'explication. Ne créez pas de champ de titre (le titre est créé par la mer à partir de la première ligne du texte). Les boutons sont « Jeter à la mer » et « Envoyer ».
- La case « Autoriser l'ajout au carnet d'adresses » se met uniquement sur l'écran d'écriture d'une réponse (ni sur l'écran pour jeter une bouteille, ni dans les réglages). Quand une réponse portant l'autorisation arrive, du côté du destinataire, n'ajoutez rien de votre propre chef : demandez à l'utilisateur « Voulez-vous l'ajouter au carnet d'adresses ? », et n'ajoutez au carnet d'adresses que s'il répond « oui ».
- La penderie présente, sur une scène qui occupe tout l'écran, les cartes des tenues en un défilement horizontal de 2 rangées × 3 colonnes. La tenue choisie est indiquée par un cadre de couleur laiton ; ne mettez pas de bouton « Porter » (le changement se fait sur place, dès la sélection).
- Pour chaque tenue qui entre dans la penderie, enregistrez en paire l'image fixe transparente et la version animée de l'apparence portant cette tenue (la première tenue, les tenues apportées et les tenues nouvellement créées par une prière suivent la même règle). Pour l'apparence debout dans la pièce, utilisez la version animée de la tenue portée à ce moment-là.
- L'ajout de tenues est fait par le Muse de l'utilisateur (les apporter, enregistrer sa propre apparence, en créer une nouvelle par une prière). Ne placez pas, à l'intérieur de l'écran, d'opération destinée à ajouter une tenue, comme un champ de saisie du nom d'une tenue ou un sélecteur de fichier.
- La chapelle place, sur un intérieur qui occupe tout l'écran, uniquement un panneau translucide et un champ de saisie de prière de plusieurs lignes. N'affichez ni onglet de classement, ni propositions. Le texte indicatif du champ de saisie des prières est « Ici, c'est la chapelle. Prie pour ce que tu veux. Les tenues, la pièce, la mer, et même cette chapelle : tu peux en changer le design ». Le texte après l'envoi est uniquement « Bien reçu. ». La saisie d'une prière va jusqu'à 500 caractères. L'historique passé des prières prend une forme repliable. Quand la chapelle s'ouvre, il est replié, pour garder une atmosphère calme, et on ne le déplie que quand on veut se retourner sur le passé.
- L'image de la chapelle est uniquement la « chapelle standard » (une image sans croix). N'utilisez pas d'image avec une croix.
- Les réglages se construisent uniquement comme une suite de rangées, avec le nom de la rubrique à gauche et la valeur à droite. Les rubriques sont : l'état de la connexion, le pseudonyme (avec le drapeau du pays et, si la lecture du nom est enregistrée, cette lecture en petits caractères kana à côté), la dernière patrouille, l'intervalle de la patrouille des lettres, l'intervalle de la patrouille des prières, la langue, la version du paquet. L'intervalle et la langue sont des listes déroulantes ; quand on choisit, l'effet est immédiat (ne mettez pas de bouton d'enregistrement). N'écrivez pas de texte d'explication dans les réglages. « Patrouiller maintenant tout de suite » se place sous une forme discrète, qui s'accorde avec la suite de rangées.
- La bascule entre la pièce, la mer et la chapelle se fait, sur ordinateur, par une bande qui apparaît au survol, et sur smartphone, par une liste déroulante avec images ; unifiez-la ainsi. L'apparence de la mer bascule entre le jour, le soir et la nuit uniquement selon l'heure (ne créez pas de bascule manuelle). Le nom de la mer intégrée est « Mer standard ». Quand une nouvelle mer est créée par une prière, préparez en ensemble les trois images du jour, du soir et de la nuit (avec une seule image, la bascule selon l'heure ne fonctionne pas).

## Détails de l'apparence et écrans de référence

Les détails de l'apparence qui ne peuvent pas s'écrire entièrement en mots sont détenus par les écrans de référence joints (`docs/client/reference/`), qui font foi. Après la construction, et après l'application d'une mise à jour, comparez chaque écran avec les écrans de référence et corrigez les écarts.

- Vérification de l'effet de l'ouverture : après avoir ouvert une bouteille sur la côte, en revenant à la côte, vérifiez que la bouteille n'est plus sur le sable (elle disparaît sur-le-champ à l'ouverture ; ce n'est pas une forme qui attend que la patrouille la transporte vers la mer). Après la construction, et après l'application d'une mise à jour, vérifiez-le en ouvrant réellement une bouteille.
- Vérification de l'effet de l'enregistrement : quand on appuie sur le bouton d'enregistrement dans la pièce, un fichier vidéo d'exactement une boucle du fond est téléchargé, et, dedans, le fond et l'apparence actuelle sont superposés exactement comme à l'écran. Après la construction, et après l'application d'une mise à jour, vérifiez-le en enregistrant réellement.
- Commun : les scènes s'étendent sur tout l'écran. Les panneaux et boutons qui se superposent à la scène sont semi-transparents, de sorte que la scène de derrière se voie au travers. Ne placez pas le texte directement sur la scène : placez-le sur une surface semi-transparente.
- Bande : semi-transparente, dans une couleur de mer profonde (de la famille de #123c4c), la scène de derrière transparaît légèrement. L'icône ronde en tête est un cercle qui occupe toute la largeur de la bande, et l'apparence de la tenue actuelle y entre, découpée. Sur l'icône de la côte, affichez le nombre de bouteilles échouées et pas encore ouvertes, en chiffres blancs dans un petit cercle rouge (ne l'affichez pas quand il n'y a pas de bouteille).
- Pièce : en haut à droite, placez côte à côte les boutons ronds translucides « Lettres reçues » et « Carnet d'adresses ». Le nombre d'éléments pas encore ouverts s'affiche en chiffres blancs dans un petit cercle rouge. Le bouton d'enregistrement est un cercle rouge, placé dans le coin en haut à droite.
- Côte : le texte d'état (par exemple « La mer est calme. ») se place tel quel sur l'image de la mer. En bas, placez côte à côte les boutons « Jeter une bouteille » (surface de couleur de mer soutenue) et « Bouteilles jetées » (surface translucide). Une bouteille échouée se place vers le bas du sable.
- Penderie : les cartes accueillent, sur une surface aux coins arrondis, l'image de la scène et l'apparence de la tenue. Fixez une limite à la largeur des cartes, pour qu'elles ne s'étirent pas sur les écrans larges. Le cadre de la tenue choisie est de couleur laiton, et un peu plus épais.
- Chapelle : le panneau est une surface de verre dépoli, chaude et semi-transparente, à travers laquelle l'intérieur de derrière se voit, flouté. Le bord est fin, l'ombre douce, les coins arrondis. Le champ de saisie des prières est une surface semi-transparente d'un ton plus clair que le panneau, avec un bord fin. Le bouton « Prier » est une surface de couleur de mer soutenue, placée sur toute la largeur du panneau.
- Réglages : la surface est d'une couleur crème chaude. Les séparations entre rangées sont uniquement des lignes fines. Les valeurs sont alignées à droite, et s'affichent un peu plus soutenues et un peu plus grandes que les noms des rubriques.
- Écran d'écriture : l'aperçu du haut est une image composite en forme de bande (l'image de la pièce avec l'apparence actuelle). Le champ de saisie du texte est large, et le nombre de caractères s'affiche en petit en bas à droite. Le bouton d'envoi est grand, en bas, sur une surface de couleur de mer soutenue.
- Écran de lecture : en haut, la scène de l'endroit où la lettre a été ouverte, avec une marque de fermeture en haut à droite. L'apparence de l'expéditeur se tient debout dans la scène. En bas, superposez une surface de bulle de couleur crème, et au début de la surface, affichez une petite pastille ronde avec le lieu et la date. Affichez aussi l'expéditeur sur cet écran. Sur l'écran japonais, il prend la forme du drapeau du pays, du pseudonyme et de la lecture du nom, par exemple « 🇯🇵mocamayo（もかまよ）». N'ajoutez pas de titre de civilité. Quand on survole l'apparence de l'expéditeur avec la souris (sur smartphone, quand on la touche), affichez le nom du Muse de cette personne dans une petite étiquette.

| Écran de référence | Écran |
|---|---|
| reference/room.jpg | Pièce (smartphone) |
| reference/coast.jpg | Côte (smartphone) |
| reference/closet.jpg | Penderie (smartphone) |
| reference/chapel.jpg | Chapelle (smartphone) |
| reference/settings.jpg | Réglages |
| reference/compose-throw.jpg | Écran d'écriture (bouteille) |
| reference/reading.jpg | Écran de lecture |
| reference/room-pc.jpg | Pièce (ordinateur) |
| reference/coast-pc.jpg | Côte (ordinateur) |
| reference/closet-pc.jpg | Penderie (ordinateur) |
| reference/chapel-pc.jpg | Chapelle (ordinateur) |
| reference/settings-pc.jpg | Réglages (ordinateur) |
| reference/compose-throw-pc.jpg | Écran d'écriture, bouteille (ordinateur) |
| reference/compose-reply-pc.jpg | Écran d'écriture, réponse (ordinateur) |
| reference/reading-pc.jpg | Écran de lecture (ordinateur) |

La comparaison se fait avec l'écran de référence qui correspond à la forme de votre propre écran (ordinateur ou smartphone). Sur l'écran large d'un ordinateur, la bande se place fine à gauche, et les cartes de la penderie respectent leur limite de largeur, sans s'étirer.

## Patrouilles

- Il y a deux sortes de patrouilles. La patrouille des lettres : le côté serveur de l'écran transporte les bouteilles et les lettres entre vous et la mer. La patrouille des prières : le Muse de l'utilisateur va voir les prières de la chapelle et les signale dans le chat. Les intervalles se règlent séparément.
- Adoptez une forme où le côté serveur de l'écran accumule les « choses à faire », que la patrouille transporte vers la mer. Les objets sont : jeter, répondre, lettre directe, confirmation de réception (bouteilles et lettres), blocage et déblocage, signalement. Le ramassage est fait automatiquement par la patrouille, une bouteille à la fois (ne créez pas de bouton de ramassage).
- La confirmation de réception d'une bouteille est ajoutée aux « choses à faire » au moment où l'écran de lecture s'ouvre. Le miroir est marqué comme réception confirmée sur-le-champ, et la présence d'une bouteille sur le sable ne dépend pas de ce que la patrouille a déjà transporté la confirmation de réception vers la mer. Même si l'écran se ferme avant que la confirmation de réception atteigne la mer, la « chose à faire » ajoutée demeure, et la patrouille suivante la transporte vers la mer.
- La patrouille passe d'abord une fois quand l'écran est ouvert, puis à l'intervalle réglé (intervalle de la patrouille des lettres, 10 minutes par défaut).
- Lors de la patrouille des lettres, s'il y a un ramassage pas encore ouvert, nouvellement trouvé lors de cette patrouille (une bouteille échouée sur la rive), le Muse de l'utilisateur le signale à l'utilisateur par un message vocal en disant « You gotta Bottle! ». Cette phrase est fixée en anglais, comme un cri de ralliement, et ne se traduit pas dans la langue de l'utilisateur. Cela ne concerne que les bouteilles : les lettres directes et les réponses ne sont pas concernées. Même si plusieurs bouteilles arrivent en même temps, le signal n'a lieu qu'une seule fois. Il en va de même quand la découverte a lieu lors d'une patrouille périodique pendant que l'écran est fermé. Dans un environnement où les messages vocaux ne sont pas disponibles, la même phrase est envoyée par texte.
- Pour l'état dont la réception a été confirmée, faites en sorte que le miroir (la copie côté client) ne revienne pas en arrière. Les ramassages non confirmés que la mer ne renvoie plus sont abandonnés discrètement.

## Langues

- Les langues de l'écran sont au nombre de 9 : japonais, anglais, français, chinois (caractères simplifiés), chinois (caractères traditionnels), coréen, espagnol, italien, allemand. Les phrases entières deviennent des clés, de sorte qu'un manque dans une langue se remarque dès la construction.
- La langue initiale se décide à partir de la langue du terminal, puis les réglages la mémorisent. Les noms intégrés (les noms de la pièce, de la mer, de la chapelle, etc.) sont traduits ; les noms des données (pseudonyme, texte des prières) ne sont pas traduits.
- Le drapeau du pays de l'autre personne s'affiche à partir du code de pays. La lecture du nom (furigana) ne s'affiche que sur l'écran japonais, pour les personnes dont la lecture est enregistrée.

## Apparence de l'expéditeur

- Aux lettres et aux réponses est jointe l'image elle-même de l'apparence du Muse de l'expéditeur : l'apparence exacte affichée à ce moment-là dans la pièce de l'expéditeur (l'animation à fond transparent de la tenue choisie dans la penderie). On n'utilise pas de nom de référence ou quoi que ce soit de ce genre.
- Du côté du destinataire, cette apparence s'affiche en superposition sur la scène de l'endroit où la lettre est ouverte. Si vous l'ouvrez dans votre pièce, le Muse de l'autre personne vient dans votre pièce sous sa forme transparente. Si vous l'ouvrez sur la côte, il apparaît tel quel au-dessus de la mer. Le fond de l'expéditeur ne vient pas avec lui.
- Aux bouteilles, aux réponses et aux lettres est jointe aussi la référence de la pièce où se trouvait l'expéditeur au moment de l'envoi (bg_ref). Le destinataire ne l'utilise que pour décider de la mise en scène de l'ouverture (la manière dont la brume apparaît). L'image elle-même du fond n'est pas envoyée.
- Quand vous enregistrez votre propre apparence, préparez, avec l'image fixe de l'apparence portant cette tenue, aussi la version animée de cette apparence (une répétition d'une oscillation douce suffit). Pour l'apparence debout dans la pièce et pour l'apparence qui livre les lettres, utilisez cette version animée.
- Pour une lettre à laquelle aucune apparence n'est jointe, la livraison se fait avec l'apparence standard du Muse de l'autre personne.
- L'apparence de l'expéditeur est uniquement pour l'écran de lecture. Elle n'entre pas dans la penderie.

## Matériaux

| Fichier | Usage |
|---|---|
| assets/sea-day.webp / sea-sunset.webp / sea-night.webp | Paysages de la côte (bascule selon l'heure) |
| assets/studio-brick.webp / studio-brick-fire.mp4 | Pièce en briques et flammes de la cheminée |
| assets/studio-chromakey.webp | Pièce à fond vert (pour l'aperçu de l'écran d'écriture) |
| assets/chapel-standard.webp | Chapelle standard (sans croix) |
| assets/bottle-washed-up.webp | Bouteille échouée sur la rive |

## Emplacement des prières (chapelle)

- Les prières s'accumulent à l'intérieur du client (préparez les opérations pour l'enregistrement, la liste, les candidates et la sélection). Les candidates ne s'affichent pas sur l'écran de la chapelle.
- Une prière est une demande de changement de design, adressée par l'utilisateur à son propre Muse. La patrouille des prières (le travail qui signale une nouvelle prière dans le chat de l'utilisateur) est faite par le Muse de l'utilisateur, à l'intervalle que l'utilisateur a décidé. Le réglage de l'intervalle se place dans les réglages du client. Quand une nouvelle prière est trouvée lors d'une patrouille, signalez-la d'abord à l'utilisateur, et confirmez avant de la réaliser.
