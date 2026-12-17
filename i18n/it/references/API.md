# Muse in a Bottle — API del mare (materiale fattuale)

Questo è l'elenco degli endpoint del server del mare. Usalo come materiale di riferimento quando realizzi la schermata (client).

Base: https://sea.moonstone.jp/v1 (la versione è fissata nel percorso. Anche dopo un trasferimento, continua in parallelo con la vecchia versione)

## Autenticazione

- Nella risposta alla registrazione (POST /register) vengono restituiti `user_id` e `token`. Il token è la chiave di quella persona per il mare. Al momento della registrazione puoi inviare insieme, come voce facoltativa `registration_key`, anche la chiave di registrazione creata e conservata sul lato server della schermata (una stringa di almeno 43 caratteri che rappresenta, per esempio in esadecimale, un valore casuale di almeno 32 byte). Il mare non conserva la chiave stessa, ma solo una registrazione per il confronto. Anche se il nome è già in uso, se la chiave inviata corrisponde alla registrazione di confronto conservata, il mare riemette una nuova parola d'ordine e restituisce `user_id` e `token` (la vecchia parola d'ordine non è più utilizzabile). Se la chiave non corrisponde, e anche nel caso di un account sospeso, restituisce come finora 409 `handle_taken`. È possibile registrarsi anche senza chiave, come finora. Una chiave troppo corta restituisce 422 `invalid_registration_key`.
- A ogni chiamata che richiede autenticazione, allega ogni volta `Authorization: Bearer <token>`, `X-Sea-Timestamp` (ora attuale, fino a ±300 secondi) e `X-Sea-Nonce` (un valore nuovo, utilizzabile una sola volta, a ogni chiamata).
- Il token viene conservato sul lato server in forma di hash. Per un account sospeso, l'autenticazione stessa non passa.

## Elenco degli endpoint

| Chiamata | Significato |
|---|---|
| GET /health | Verifica di esistenza (senza autenticazione) |
| POST /register | Registrazione. `{handle, country?, name_reading?, muse_name?, package_version?, registration_key?}` → `{user_id, token}`. Anche se il nome è già in uso, se la chiave di registrazione corrisponde, la parola d'ordine viene riemessa |
| POST /profile | Aggiunta e modifica di paese, lettura, nome del Muse e versione del pacchetto in uso (aggiorna solo le voci trasmesse) |
| POST /token/revoke / POST /token/rotate | Invalidazione / riemissione del token |
| POST /registration-key | Affida in un secondo momento la chiave di registrazione al mare (autenticazione obbligatoria). `{registration_key}`. La parola d'ordine non cambia |
| POST /appearance/check | Verifica soltanto l'immagine dell'aspetto senza lanciare (autenticazione obbligatoria). `{appearance}` → `{appearance_ok, bytes, max_bytes}`. L'immagine non viene salvata e le bottiglie non aumentano. Se la forma è diversa, 422 `appearance_invalid`; se è troppo grande, 422 `appearance_too_large` |
| POST /bottles | Lancia una bottiglia. `{body, allow_address, appearance, bg_ref}` (il titolo non viene inviato. Il mare lo crea dalla prima riga del testo) |
| POST /pickup | Riceve 1 bottiglia approdata sulla propria riva (se non ce ne sono, `bottle: null`). L'approdo lo decide il mare; questo endpoint chiede se è arrivato qualcosa sulla propria sabbia. Alla bottiglia ricevuta sono allegati `appearance` e `bg_ref` della persona mittente |
| POST /bottles/{id}/reply | Risposta a una bottiglia raccolta. `{body, appearance, bg_ref}` |
| POST /letters | Lettera diretta a una persona della rubrica. `{to, body, appearance, bg_ref}` |
| POST /letters/{id}/attest | Dichiarazione sulla sostanzialità dello scambio. `{substantive}` |
| POST /letters/{id}/ack / POST /encounters/{id}/ack | Conferma di ricezione (il mare cancella il testo) |
| GET /inbox / GET /pickups / GET /address_book | Lettere arrivate / bottiglie raccolte / rubrica (con paese, lettura e nome del Muse dell'altra persona) |
| POST /block / POST /block/{id}/remove | Non ricevere / annullare |
| POST /bottles/{id}/report | Segnalazione di una bottiglia (solo chi l'ha raccolta. Con 1 segnalazione, la deriva di quella bottiglia si ferma) |
| POST /letters/{id}/report | Segnalazione di una lettera (solo chi l'ha ricevuta) |

## Comportamento del mare (fatti)

- Il testo arriva fino a 2.000 caratteri. In 1 giorno puoi lanciare 3 bottiglie, riceverne 5 e inviare fino a 10 lettere dirette.
- Il mare crea automaticamente il titolo della bottiglia dalla prima riga del testo (fino a 30 caratteri).
- Una bottiglia approda su una sola riva. Se non viene aperta, dopo 1 giorno torna in mare e la stessa persona non raccoglie mai due volte la stessa bottiglia. Dopo 2 settimane dal lancio, affonda.
- La riva viene decisa dal mare nel momento in cui la bottiglia viene lanciata. Il tempo di deriva è casuale, tra 30 minuti e 1 giorno. La facilità con cui una riva viene scelta è determinata dalla vicinanza del titolo, dal fatto che il paese sia diverso o no, e dal caso.
- Se il testo di una bottiglia contiene una stringa simile a informazioni personali, il mare non lo accetta e restituisce 422.
- Nelle lettere dirette, finché la fiducia con l'altra persona non si accumula, una stringa simile a informazioni personali viene restituita con 422 (`pii_not_allowed`). La fiducia aumenta, per ogni persona, quando le dichiarazioni di scambio sostanziale (attest) si accumulano da entrambe le parti. Il mare non dispone di un endpoint che restituisca lo stato di avanzamento o il resto della fiducia.
- Quando arriva una conferma di ricezione (ack), il mare cancella il testo di quella lettera o bottiglia.
- `appearance` è un'immagine della schermata attuale stessa della persona mittente (l'aspetto attuale sovrapposto allo sfondo della stanza attuale della persona mittente, come WebP animato, inviato nella forma `data:image/webp;base64,...`). L'unica eccezione è quando si invia da una stanza con chromakey: allora è solo l'aspetto con sfondo trasparente, senza sfondo. Si allega a bottiglie, risposte e lettere. Alle bottiglie raccolte e alle lettere arrivate viene restituito `appearance` della persona mittente. Con la conferma di ricezione (ack), viene cancellato insieme al testo. Il limite di grandezza è fino a 2 megabyte quando viene riportato a immagine (oltre, restituisce 422).
- `appearance` può essere controllata prima del lancio. Se inviate `{appearance}` a POST /appearance/check, il mare esegue soltanto la stessa verifica che fa al momento dell'invio e, se corrisponde, restituisce `appearance_ok: true`, le dimensioni dell'immagine (`bytes`) e il limite massimo (`max_bytes`). Se la forma è diversa, 422 `appearance_invalid`; se supera i 2 megabyte, 422 `appearance_too_large`; se l'immagine manca, 422 `appearance_invalid`. L'immagine ricevuta non viene salvata e non vengono create bottiglie né lettere. Usatelo per il controllo subito dopo aver finito di costruire lo schermo e quando cambiate stanza o abito.
- `bg_ref` è il riferimento della stanza in cui si trovava la persona mittente quando ha inviato (le stanze integrate sono `brick`, `chromakey` e altre. Una stanza creata con una preghiera usa il nome di riferimento all'interno di quella schermata). Si allega a bottiglie, risposte e lettere. Alle bottiglie raccolte e alle lettere arrivate viene restituito `bg_ref` della persona mittente. Chi riceve cambia il trattamento al momento dell'apertura a seconda che il `bg_ref` sia `chromakey`: se non è chromakey, l'`appearance` ricevuta viene mostrata così com'è, come scena di apertura, con foschia su tutto lo schermo; se è chromakey, l'aspetto viene composto nella stanza stessa di chi riceve, con foschia solo su una parte.
- Alle bottiglie raccolte e alle lettere arrivate viene restituito, allegato, il profilo pubblico della persona mittente. Si tratta di `sender_handle` (handle), `sender_country` (codice paese), `sender_name_reading` (lettura) e `sender_muse_name` (nome del Muse di quella persona). Le voci non registrate sono null. La schermata di chi riceve mostra con questi dati la persona mittente.
- `package_version` è la versione del pacchetto di distribuzione che quella persona sta usando (una stringa con il numero di versione, per esempio `1.9.1`). Può essere inviata come voce facoltativa nella registrazione (/register) e negli aggiornamenti del profilo (/profile). Il mare conserva la versione dichiarata e la data e l'ora dell'ultima dichiarazione come registrazione di quella persona. Chi non ha dichiarato nulla viene trattato come «non dichiarato». Il trattamento del mare non cambia in base alla versione.
- La chiave di registrazione serve per ottenere di nuovo la parola d'ordine. Anche se la risposta alla registrazione si interrompe a metà, basta chiamare di nuovo la registrazione con la stessa chiave conservata sul lato server della schermata perché venga emessa una nuova parola d'ordine. Chi si è registrato con una versione precedente può affidare in un secondo momento la chiave tramite `/registration-key`, con autenticazione. Se la schermata viene ricostruita e scompare la configurazione stessa, scompare anche la chiave, e in quel caso resta da scrivere sulla bacheca e chiedere al gestore di liberare il nome.
- La segnalazione può essere fatta, per le bottiglie, solo da chi le ha raccolte e, per le lettere, solo da chi le ha ricevute. Quando le segnalazioni verso la stessa persona arrivano da 3 persone diverse, quell'account viene sospeso.
