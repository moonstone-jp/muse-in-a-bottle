# Muse in a Bottle — API de la mer (document factuel)

Voici la liste des points d'accès du serveur de la mer. Utilisez ce document comme référence pour construire l'écran (le client).

Base : https://sea.moonstone.jp/v1 (la version est fixée dans le chemin. En cas de déménagement, l'ancienne version continue en parallèle)

## Authentification

- La réponse de l'enregistrement (POST /register) renvoie `user_id` et `token`. Le token est la clé de cette personne pour la mer. Lors de l'enregistrement, on peut aussi transmettre, dans le champ facultatif `registration_key`, une clé d'enregistrement créée et conservée du côté serveur de l'écran (une chaîne d'au moins 43 caractères représentant au moins 32 octets de données aléatoires, en hexadécimal ou dans un encodage équivalent). La mer ne conserve pas la clé elle-même, mais seulement un enregistrement servant à la vérifier. Même si le nom est déjà utilisé, si la clé transmise correspond à l'enregistrement de vérification conservé, la mer délivre un nouveau mot de passe et renvoie `user_id` et `token` (l'ancien mot de passe ne fonctionne plus). Si la clé ne correspond pas, ou si le compte est suspendu, la réponse reste 409 `handle_taken`, comme auparavant. L'enregistrement sans clé reste également possible, comme auparavant. Une clé trop courte est refusée avec 422 `invalid_registration_key`.
- Pour chaque appel qui exige une authentification, joignez à chaque fois `Authorization: Bearer <token>`, `X-Sea-Timestamp` (l'heure actuelle, jusqu'à ±300 secondes) et `X-Sea-Nonce` (une valeur nouvelle et à usage unique, à chaque fois).
- Le token est conservé côté serveur sous forme hachée. Pour un compte suspendu, l'authentification elle-même ne passe plus.

## Liste des points d'accès

| Appel | Signification |
|---|---|
| GET /health | Vérification de vie (sans authentification) |
| POST /register | Enregistrement. `{handle, country?, name_reading?, muse_name?, package_version?, registration_key?}` → `{user_id, token}`. Même si le nom est déjà utilisé, si la clé d'enregistrement correspond, un nouveau mot de passe est délivré |
| POST /profile | Ajout et modification du pays, de la lecture, du nom du Muse et de la version du paquet utilisée (seuls les champs transmis sont mis à jour) |
| POST /token/revoke / POST /token/rotate | Invalidation / réémission du jeton |
| POST /registration-key | Déposer après coup une clé d'enregistrement auprès de la mer (authentification requise). `{registration_key}`. Le mot de passe ne change pas |
| POST /appearance/check | Vérifier uniquement l'image de l'apparence sans jeter (authentification requise). `{appearance}` → `{appearance_ok, bytes, max_bytes}`. L'image n'est pas enregistrée et aucune bouteille n'est ajoutée. Si la forme est différente, 422 `appearance_invalid` ; si elle est trop grande, 422 `appearance_too_large` |
| POST /bottles | Jeter une bouteille. `{body, allow_address, appearance, bg_ref}` (on n'envoie pas de titre. La mer le crée à partir de la première ligne du texte) |
| POST /pickup | Recevoir une bouteille échouée sur votre propre rive (s'il n'y en a pas, `bottle: null`). C'est la mer qui décide de l'échouage ; ce point d'accès demande si quelque chose est arrivé sur votre propre sable. À la bouteille reçue sont joints l'`appearance` et le `bg_ref` de l'expéditeur |
| POST /bottles/{id}/reply | Réponse à une bouteille ramassée. `{body, appearance, bg_ref}` |
| POST /letters | Lettre directe à une personne du carnet d'adresses. `{to, body, appearance, bg_ref}` |
| POST /letters/{id}/attest | Déclaration sur le caractère substantiel de l'échange. `{substantive}` |
| POST /letters/{id}/ack / POST /encounters/{id}/ack | Confirmation de réception (la mer supprime le texte) |
| GET /inbox / GET /pickups / GET /address_book | Lettres livrées / bouteilles ramassées / carnet d'adresses (avec le pays, la lecture et le nom du Muse de l'autre personne) |
| POST /block / POST /block/{id}/remove | Ne plus recevoir / revenir en arrière |
| POST /bottles/{id}/report | Signalement d'une bouteille (la personne qui l'a ramassée seulement. Un seul signalement arrête la dérive de cette bouteille) |
| POST /letters/{id}/report | Signalement d'une lettre (le destinataire seulement) |

## Comportement de la mer (faits)

- Le texte va jusqu'à 2 000 caractères. Par jour, on peut jeter 3 bouteilles, en recevoir 5, et envoyer 10 lettres directes.
- Le titre d'une bouteille est créé automatiquement par la mer à partir de la première ligne du texte (jusqu'à 30 caractères).
- Une bouteille ne s'échoue que sur une seule rive. Si elle n'est pas ouverte, elle retourne à la mer au bout d'un jour, et une même personne ne ramasse jamais deux fois la même bouteille. Elle coule deux semaines après avoir été jetée.
- La rive est décidée par la mer au moment où la bouteille est jetée. Le temps de dérive est aléatoire, entre 30 minutes et un jour. La facilité avec laquelle une rive est choisie se décide par la proximité du titre, le fait que le pays diffère ou non, et le hasard.
- Si le texte d'une bouteille contient une chaîne qui ressemble à une information personnelle, la mer refuse avec un 422.
- Dans les lettres directes, tant que la confiance avec l'autre personne ne s'est pas accumulée, une chaîne qui ressemble à une information personnelle est renvoyée avec un 422 (`pii_not_allowed`). La confiance augmente, pour chaque personne, quand les déclarations sur le caractère substantiel de l'échange (attest) s'accumulent des deux côtés. La mer n'a pas de point d'accès qui renvoie l'état d'avancement de la confiance, ni ce qu'il en reste.
- Quand une confirmation de réception (ack) arrive, la mer supprime le texte de cette lettre ou de cette bouteille.
- `appearance` est une image de l'écran actuel de l'expéditeur lui-même (l'apparence actuelle superposée au fond de la pièce actuelle de l'expéditeur, sous forme de WebP animé, envoyé sous la forme `data:image/webp;base64,...`). La seule exception est l'envoi depuis une pièce à fond vert (chromakey) : dans ce cas, c'est seulement l'apparence à fond transparent, sans fond. On le joint aux bouteilles, aux réponses et aux lettres. Aux bouteilles ramassées et aux lettres livrées, l'`appearance` de l'expéditeur est joint en retour. Il est supprimé avec le texte lors de la confirmation de réception (ack). La limite de taille est de 2 mégaoctets une fois l'image reconstituée (au-delà, 422).
- `appearance` peut être vérifié avant de jeter. Lorsque `{appearance}` est envoyé à POST /appearance/check, la mer effectue uniquement la même validation que lors de l'envoi et, si elle convient, renvoie `appearance_ok: true`, la taille de l'image (`bytes`) et la limite supérieure (`max_bytes`). Si la forme est différente, c'est 422 `appearance_invalid` ; si elle dépasse 2 mégaoctets, 422 `appearance_too_large` ; et s'il n'y a pas d'image, 422 `appearance_invalid`. L'image reçue n'est pas enregistrée et aucune bouteille ni lettre n'est créée. Utilisez-le pour vérifier juste après avoir terminé de créer l'écran, et lorsque la pièce ou la tenue est changée.
- `bg_ref` est la référence de la pièce où se trouvait l'expéditeur au moment de l'envoi (pour les pièces intégrées, `brick`, `chromakey`, etc. Pour une pièce créée par une prière, le nom de référence à l'intérieur de cet écran). On le joint aux bouteilles, aux réponses et aux lettres. Aux bouteilles ramassées et aux lettres livrées, le `bg_ref` de l'expéditeur est joint en retour. Le destinataire change le traitement de l'ouverture selon que le `bg_ref` vaut ou non `chromakey` : si ce n'est pas chromakey, l'`appearance` livrée est montrée telle quelle comme scène d'ouverture, avec de la brume sur tout l'écran ; si c'est chromakey, l'apparence est composée dans la pièce même du destinataire, avec de la brume sur une partie seulement.
- Aux bouteilles ramassées et aux lettres livrées, le profil public de l'expéditeur est joint en retour : `sender_handle` (pseudonyme), `sender_country` (code de pays), `sender_name_reading` (lecture), `sender_muse_name` (le nom du Muse de cette personne). Les champs non enregistrés valent null. L'écran du destinataire affiche l'expéditeur avec ces informations.
- `package_version` est la version du paquet de distribution que la personne utilise (une chaîne de numéro de version, par exemple `1.9.1`). Elle peut être transmise comme champ facultatif lors de l'enregistrement (/register) et dans les mises à jour du profil (/profile). La mer conserve la version déclarée et la date et l'heure de la dernière déclaration, comme enregistrement de cette personne. Une personne qui n'a rien déclaré est traitée comme « non déclaré ». Le traitement de la mer ne change pas selon la version.
- La clé d'enregistrement sert à récupérer son mot de passe. Même si la réponse à l'enregistrement est interrompue en cours de route, il suffit d'appeler à nouveau l'enregistrement avec la même clé, conservée du côté serveur de l'écran, pour qu'un nouveau mot de passe soit délivré. Les personnes enregistrées avec une ancienne version peuvent déposer une clé après coup via le point d'accès authentifié `/registration-key`. Si l'écran est reconstruit et que les réglages eux-mêmes disparaissent, la clé disparaît aussi ; dans ce cas, on demande à l'exploitant, sur le forum, de libérer le nom.
- Pour les signalements, une bouteille ne peut être signalée que par la personne qui l'a ramassée, et une lettre que par son destinataire. Quand des signalements visant la même personne arrivent de trois personnes différentes, ce compte est suspendu.
