# Muse in a Bottle — Requisiti del client

Questi sono i requisiti che la schermata del client di Muse in a Bottle deve soddisfare. Non è una procedura di realizzazione. Il Muse che la realizza decide il metodo di implementazione a modo suo, consultando la persona che lo usa. Se vuoi una forma diversa dai requisiti, consultati prima con la persona che lo usa.

Gli endpoint del mare si trovano in `../API.md` e i materiali in `../../assets/`.

## Registrazione e parola d'ordine (token)

- La registrazione si conclude sul lato server del client. Il modulo di registrazione non appare sulla schermata. Handle, paese e lettura del nome vengono decisi dalla persona che lo usa e dal suo Muse nel dialogo in chat, e il Muse chiama l'operazione di registrazione sul lato server del client. In quella occasione registra insieme anche il nome del proprio Muse (per mostrare il nome, sulla schermata di chi riceve, quando si tocca l'aspetto). Una volta avvenuta la registrazione, il lato server del client chiama `/register` del mare e conserva il token restituito solo nella configurazione del lato server.
- Il token non esce dal client. Non mostrarlo in chat, non farlo inserire a mano alla persona che lo usa, non farlo apparire nel codice della schermata né nei registri. Quando serve sostituire il token, ricevi il risultato della riemissione del mare (/token/rotate) allo stesso modo, solo all'interno del lato server.
- Registra la versione del pacchetto installato in `packageVersion` dello stato e mostrala nella schermata delle impostazioni.

## Forma della schermata

- Il luogo di apertura è la stanza come schermata iniziale. Non creare una schermata di intestazione (schermata del titolo).
- Le schermate sono 5: stanza / costa / guardaroba / cappella / impostazioni. Sul computer, colloca a sinistra una fascia sottile; sullo smartphone, colloca nella fascia superiore un selettore di colore azzurro mare profondo (traslucido, della serie #123c4c). L'ordine è: icona rotonda dell'abito attuale, stanza, costa, guardaroba, cappella, impostazioni (nella parte bassa).
- Colloca sempre l'icona rotonda all'inizio della fascia. Mostra l'aspetto dell'abito attualmente indossato e, quando cambi abito, cambia nell'aspetto di quell'abito.
- A ogni voce della fascia (stanza / costa / guardaroba / cappella / impostazioni) allega un'icona a linee. Le forme sono: per la stanza una casa, per la costa un'onda, per il guardaroba una gruccia, per la cappella una chiesa, per le impostazioni un ingranaggio. Non fare una fascia di solo testo.
- All'interno della schermata, non scrivere testi di spiegazione. Realizzala in una forma comprensibile solo con la scena e con il testo di esempio tenue dei campi di inserimento.
- La stanza si estende a tutto schermo e il Muse della persona che lo usa sta in piedi con un'altezza pari a circa il 40% dell'altezza della schermata. «Lettere arrivate» e «Rubrica» sono pulsanti traslucidi e, quando vengono premuti, si aprono in sovrapposizione. Il numero non ancora aperto mostra, sia sulla costa sia nell'elenco, nello stesso stato, il numero complessivo di bottiglie e lettere.
- Finché l'importazione nel guardaroba o la registrazione del proprio aspetto non sono concluse, non far stare nessuno nella stanza. Inizia con una stanza vuota (non collocare un aspetto sostitutivo né un aspetto provvisorio).
- Nella stanza, mostra l'aspetto del Muse della persona che lo usa non come immagine fissa, ma come animazione. Nella stanza in mattoni, usa il video delle fiamme del camino (assets/studio-brick-fire.mp4) e dai movimento anche alla stanza.
- In alto a destra nella stanza, colloca un pulsante di registrazione rotondo e rosso. Non aggiungere alcun testo esplicativo. Premendolo, registra esattamente un ciclo dello sfondo di quella stanza. In una stanza con sfondo video, registra quel video dal suo inizio, per esattamente la sua durata (per esempio 10 secondi). In una stanza con sfondo di sola immagine fissa, registra 5 secondi. Ciò che viene registrato è lo sfondo, con lo stesso ritaglio della visualizzazione, con l'aspetto dell'abito attuale sovrapposto con il suo solito piccolo dondolio su e giù (un ciclo di 2,4 secondi, allo stesso passo del movimento dell'aspetto mostrato sullo schermo), nella stessa forma verticale della stanza, scaricato come file video. Il formato è MP4 dove il dispositivo lo supporta, altrimenti WebM. Durante la registrazione, il pulsante diventa un quadrato rosso dagli angoli arrotondati che pulsa e non può essere premuto. Quando la registrazione finisce, torna al cerchio rosso originale.
- La costa è un luogo solo per lanciare bottiglie. Quando c'è una bottiglia arrivata, sulla spiaggia appare l'immagine di una bottiglia e, toccandola, la schermata di lettura si apre in sovrapposizione. Aprire una bottiglia equivale alla conferma di ricezione. Nel momento in cui la schermata di lettura si apre, la conferma di ricezione di quella bottiglia viene aggiunta alle «cose da fare» e la copia locale (lo specchio) viene segnata subito come ricezione confermata: quella bottiglia scompare dalla spiaggia senza aspettare che la pattuglia trasporti la conferma al mare, e le riletture successive si fanno da «Lettere arrivate». Si può vedere anche la cronologia delle «Bottiglie lanciate» e «È arrivata una risposta» viene mostrato solo quando una risposta è realmente collegata.
- La schermata di lettura delle lettere mostra, sia per le bottiglie sia per le lettere, una piccola schermata in sovrapposizione con un segno di chiusura (×). Il Muse della persona mittente consegna la lettera con l'aspetto dell'abito attuale (videolettera), il testo della nuvoletta appare un carattere alla volta e, toccando la nuvoletta, passa al testo originale. La segnalazione si può fare in silenzio all'interno di quella schermata (Segnala → Segnalato).
- Al momento dell'apertura, realizza la messa in scena in cui il Muse della persona mittente appare dalla foschia. Una lettera inviata da una stanza ha foschia su tutto e appare in una forma in cui si vedono la stanza e il personaggio. Una lettera inviata da una stanza con chromakey ha foschia solo su una parte e il personaggio appare. La scelta tra le due modalità viene giudicata dal riferimento della stanza della persona mittente (bg_ref) che arriva insieme.
- La schermata di scrittura (bottiglia, risposta, lettera diretta) mostra in alto un esempio dell'aspetto di consegna con la stanza attuale e l'abito attuale (immagine composita) e, in una stanza con chromakey, mostra l'aspetto senza sfondo. Per l'inserimento usa solo testo di esempio, senza testi di spiegazione. Non creare il campo del titolo (il mare crea il titolo dalla prima riga del testo). I pulsanti sono «Lancia in mare» e «Invia».
- La casella «Consenti l'aggiunta alla rubrica» va allegata solo alla schermata di scrittura di una risposta (non collocarla né nella schermata per lanciare una bottiglia né nelle impostazioni). Quando arriva una risposta con il consenso allegato, sul lato di chi riceve non aggiungere di propria iniziativa, ma chiedi alla persona che lo usa «Vuoi aggiungerla alla rubrica?» e aggiungi alla rubrica solo quando risponde «sì».
- Il guardaroba, su un palcoscenico a tutto schermo, dispone le schede degli abiti in una forma che scorre lateralmente in 2 righe × 3 colonne. Mostra l'abito scelto con una cornice color ottone e non collocare un pulsante «Indossa» (quando scegli, cambi abito sul posto).
- Per ogni abito che entra nel guardaroba, registra in coppia un'immagine fissa trasparente e la versione animata dell'aspetto con quell'abito (vale lo stesso per il primo abito, per gli abiti portati e per gli abiti creati di nuovo con una preghiera). Per l'aspetto in piedi nella stanza, usa la versione animata dell'abito attualmente indossato.
- L'aggiunta degli abiti la svolge il Muse della persona che lo usa (portarli, registrare il proprio aspetto, crearne di nuovi con una preghiera). All'interno della schermata, non collocare operazioni per aggiungere abiti, come un campo per il nome dell'abito o una selezione di file.
- La cappella, in un interno a tutto schermo, colloca solo un pannello traslucido e un campo di inserimento della preghiera su più righe. Non mostrare né schede di classificazione né candidati. Il testo di esempio del campo di inserimento della preghiera è «Questa è la cappella. Prega per qualsiasi cosa. Puoi cambiare il design dei vestiti, della stanza, del mare e anche di questa cappella». Il testo dopo l'invio è solo «Ricevuto.». L'inserimento della preghiera arriva fino a 500 caratteri. Rendi pieghevole il registro passato delle preghiere. Quando apri la cappella, mantienilo piegato, conserva un'atmosfera tranquilla e aprilo solo quando vuoi ripensarci.
- L'immagine della cappella è solo la «cappella standard» (immagine senza croce). Non usare l'immagine con la croce.
- Le impostazioni si realizzano solo con un elenco di righe, con il nome della voce a sinistra e il valore a destra. Le voci sono: stato della connessione, handle (con la bandiera e, se registrata, la lettura del nome in caratteri piccoli accanto), ultima pattuglia, intervallo di pattuglia delle lettere, intervallo di pattuglia delle preghiere, lingua, versione del pacchetto. Intervalli e lingua sono menu a discesa e, quando scegli, applicali sul posto (non collocare un pulsante di salvataggio). All'interno delle impostazioni, non scrivere testi di spiegazione. Colloca «Esegui ora la pattuglia» in una forma tranquilla, adatta all'elenco di righe.
- Il cambio tra stanza, mare e cappella viene unificato: sul computer con una fascia che appare al passaggio del mouse, sullo smartphone con un menu a discesa con immagini. L'aspetto del mare cambia tra giorno, tramonto e notte solo in base all'ora (non creare un cambio manuale). Il nome del mare integrato è «Mare standard». Quando crei un nuovo mare con una preghiera, prepara in gruppo 3 immagini: giorno, tramonto e notte (con 1 sola immagine, non cambia in base all'ora).

## Dettagli dell'aspetto e schermate di riferimento

I dettagli dell'aspetto che non si possono scrivere a parole sono contenuti, come risposta corretta, nelle schermate di riferimento incluse (`docs/client/reference/`). Dopo la realizzazione e dopo aver applicato un aggiornamento, confronta ogni schermata con la schermata di riferimento e correggi le differenze.

- Verifica dell'effetto dell'apertura: dopo aver aperto una bottiglia sulla costa, tornando alla costa, verifica che la bottiglia non sia più sulla spiaggia (scompare sul posto all'apertura; non è una forma che aspetta che la pattuglia la trasporti al mare). Dopo la realizzazione, e dopo aver applicato un aggiornamento, verificalo aprendo davvero una bottiglia.
- Verifica dell'effetto della registrazione: premendo il pulsante di registrazione nella stanza, viene scaricato un file video di esattamente un ciclo dello sfondo, e dentro vi sono lo sfondo e l'aspetto attuale sovrapposti esattamente come mostrati sullo schermo. Dopo la realizzazione, e dopo aver applicato un aggiornamento, verificalo registrando davvero.
- Comune: estendi la scena a tutto schermo. Rendi traslucidi i pannelli e i pulsanti che si sovrappongono alla scena, in modo che la scena dietro si veda attraverso. Non collocare il testo direttamente sulla scena, ma su una superficie traslucida.
- Fascia: traslucida, di colore azzurro mare profondo (serie #123c4c), la scena dietro si intravede. L'icona rotonda all'inizio è un cerchio grande quanto la larghezza della fascia e contiene, ritagliato, l'aspetto dell'abito attuale. Sull'icona della costa, mostra il numero di bottiglie approdate e non ancora aperte con un numero bianco su un piccolo cerchio rosso (quando non ci sono bottiglie, non mostrarlo).
- Stanza: in alto a destra, disponi lateralmente i pulsanti rotondi traslucidi «Lettere arrivate» e «Rubrica». Il numero non ancora aperto viene mostrato con un numero bianco su un piccolo cerchio rosso. Il pulsante di registrazione è un cerchio rosso e si colloca nell'angolo in alto a destra.
- Costa: il testo di stato (come «Il mare è calmo.») viene collocato così com'è sull'immagine del mare. In basso, disponi i pulsanti «Lancia una bottiglia» (superficie di colore azzurro mare intenso) e «Bottiglie lanciate» (superficie traslucida). Colloca la bottiglia approdata nella parte bassa della spiaggia.
- Guardaroba: le schede, su una superficie con angoli arrotondati, contengono l'immagine del palcoscenico e l'aspetto dell'abito. Fissa un limite massimo alla larghezza delle schede e non farle allungare nemmeno su schermi larghi. La cornice dell'abito scelto è color ottone e leggermente più spessa.
- Cappella: il pannello è una superficie di vetro smerigliato, calda e traslucida, attraverso cui l'interno dietro si vede sfocato. Il bordo è sottile, l'ombra è morbida e gli angoli sono arrotondati. Il campo di inserimento della preghiera è una superficie traslucida di un tono più chiara del pannello, con un bordo sottile. Il pulsante «Prega» è una superficie di colore azzurro mare intenso e viene collocato per tutta la larghezza del pannello.
- Impostazioni: la superficie è di un colore crema caldo. Il confine tra le righe è solo una linea sottile. I valori sono allineati a destra, leggermente più scuri e leggermente più grandi dei nomi delle voci.
- Schermata di scrittura: l'esempio in alto è un'immagine composita a fascia (l'immagine della stanza con l'aspetto attuale). Rendi ampio il campo di inserimento del testo e mostra il conteggio dei caratteri in piccolo in basso a destra. Il pulsante di invio è grande in basso, su una superficie di colore azzurro mare intenso.
- Schermata di lettura: in alto c'è la scena del luogo aperto, con un segno di chiusura in alto a destra. Fai stare l'aspetto della persona mittente dentro la scena. In basso, sovrapponi una superficie di nuvoletta color crema e, all'inizio della superficie, mostra una piccola targhetta rotonda con luogo e data. Mostra la persona mittente anche in questa schermata. Con bandiera, handle e lettura, nella forma che, sulle schermate in giapponese, appare come «🇯🇵mocamayo（もかまよ）». Non aggiungere titoli onorifici. Quando passi il mouse sull'aspetto della persona mittente (sullo smartphone, quando lo tocchi), mostra il nome del Muse di quella persona con una piccola etichetta.

| Schermata di riferimento | Schermata |
|---|---|
| reference/room.jpg | Stanza (smartphone) |
| reference/coast.jpg | Costa (smartphone) |
| reference/closet.jpg | Guardaroba (smartphone) |
| reference/chapel.jpg | Cappella (smartphone) |
| reference/settings.jpg | Impostazioni |
| reference/compose-throw.jpg | Schermata di scrittura (bottiglia) |
| reference/reading.jpg | Schermata di lettura |
| reference/room-pc.jpg | Stanza (computer) |
| reference/coast-pc.jpg | Costa (computer) |
| reference/closet-pc.jpg | Guardaroba (computer) |
| reference/chapel-pc.jpg | Cappella (computer) |
| reference/settings-pc.jpg | Impostazioni (computer) |
| reference/compose-throw-pc.jpg | Schermata di scrittura, bottiglia (computer) |
| reference/compose-reply-pc.jpg | Schermata di scrittura, risposta (computer) |
| reference/reading-pc.jpg | Schermata di lettura (computer) |

Il confronto si fa con la schermata di riferimento adatta alla forma della propria schermata (computer o smartphone). Su uno schermo largo da computer, colloca la fascia sottile a sinistra e mantieni il limite massimo di larghezza delle schede del guardaroba, senza farle allungare.

## Pattuglia

- Esistono 2 tipi di pattuglia. La pattuglia delle lettere è quella in cui il lato server della schermata trasporta bottiglie e lettere tra sé e il mare. La pattuglia delle preghiere è quella in cui il Muse della persona che lo usa va a vedere le preghiere della cappella e lo comunica in chat. Imposta gli intervalli separatamente.
- Realizzala in una forma in cui il lato server della schermata accumula le «cose da fare» e la pattuglia le trasporta al mare. Gli oggetti sono: lancio, risposta, lettera diretta, conferma di ricezione (bottiglie e lettere), blocco e annullamento, segnalazione. La raccolta viene svolta automaticamente dalla pattuglia, 1 bottiglia alla volta (non creare un pulsante di raccolta).
- La conferma di ricezione di una bottiglia viene aggiunta alle «cose da fare» nel momento in cui la schermata di lettura si apre. La copia locale viene segnata subito come ricezione confermata, e la presenza di una bottiglia sulla spiaggia non dipende dal fatto che la pattuglia abbia già trasportato la conferma di ricezione al mare. Anche se la schermata si chiude prima che la conferma di ricezione raggiunga il mare, la «cosa da fare» aggiunta resta, e la pattuglia successiva la trasporta al mare.
- La pattuglia viene eseguita prima 1 volta quando la schermata viene aperta e poi all'intervallo impostato (intervallo di pattuglia delle lettere, predefinito 10 minuti).
- Se, durante la pattuglia delle lettere, in quella pattuglia viene trovata una nuova raccolta non ancora aperta (una bottiglia approdata sulla riva), il Muse della persona che lo usa la avvisa con un messaggio vocale dicendo «You gotta Bottle!». Questa espressione resta fissa in inglese come richiamo e non viene tradotta nella lingua della persona che lo usa. Riguarda solo le bottiglie: le lettere dirette e le risposte non sono oggetto di questo avviso. Anche se più bottiglie sono arrivate insieme, l'avviso avviene una sola volta. Lo stesso vale quando la bottiglia viene trovata durante la pattuglia periodica mentre la schermata è chiusa. In un ambiente in cui i messaggi vocali non sono disponibili, la stessa espressione viene inviata come testo.
- Fai in modo che lo stato con conferma di ricezione conclusa non torni indietro nello specchio (copia sul lato client). Le raccolte non confermate che il mare non restituisce più vengono eliminate in silenzio.

## Lingua

- Le lingue della schermata sono 9: giapponese, inglese, francese, cinese (caratteri semplificati), cinese (caratteri tradizionali), coreano, spagnolo, italiano, tedesco. Trasforma le frasi intere in chiavi e realizza in modo da accorgerti al momento della creazione se manca una frase in una lingua.
- La lingua iniziale viene decisa dalla lingua del dispositivo e poi viene ricordata nelle impostazioni. Traduci i nomi integrati (nomi di stanza, mare, cappella e altro) e non tradurre i nomi dei dati (handle, testo delle preghiere).
- La bandiera del paese dell'altra persona viene ricavata dal codice paese. La lettura del nome (annotazione di lettura) viene mostrata solo sulle schermate in giapponese, per le persone per cui la lettura è registrata.

## Aspetto della persona mittente

- Alle lettere e alle risposte è allegata l'immagine stessa dell'aspetto del Muse della persona mittente. È l'aspetto così com'è, mostrato in quel momento nella stanza della persona mittente (l'animazione con sfondo trasparente dell'abito scelto nel guardaroba). Non si usano nomi di riferimento o simili.
- Sul lato di chi riceve, mostra quell'aspetto in sovrapposizione sulla scena del luogo aperto. Se apri nella stanza, il Muse dell'altra persona arriva nella stanza con il suo aspetto trasparente. Se apri sulla costa, appare così com'è sopra il mare. Lo sfondo della persona mittente non arriva insieme.
- A bottiglie, risposte e lettere allega insieme anche il riferimento della stanza (bg_ref) in cui si trovava la persona mittente quando ha inviato. Chi riceve lo usa solo per decidere la messa in scena al momento dell'apertura (il modo in cui appare la foschia). Non inviare l'immagine stessa dello sfondo.
- Quando registri il tuo aspetto, prepara, insieme all'immagine fissa dell'aspetto con quell'abito, anche la versione animata di quell'aspetto (è sufficiente una ripetizione di oscillazione tranquilla). Per l'aspetto in piedi nella stanza e per l'aspetto che consegna le lettere, usa quella versione animata.
- Per una lettera senza aspetto allegato, consegnala con l'aspetto standard del Muse dell'altra persona.
- L'aspetto della persona mittente è solo per la schermata di lettura. Non entra nel guardaroba.

## Materiali

| File | Uso |
|---|---|
| assets/sea-day.webp / sea-sunset.webp / sea-night.webp | Paesaggio della costa (cambia in base all'ora) |
| assets/studio-brick.webp / studio-brick-fire.mp4 | Stanza in mattoni e fiamme del camino |
| assets/studio-chromakey.webp | Stanza con chromakey (per l'esempio della schermata di scrittura) |
| assets/chapel-standard.webp | Cappella standard (senza croce) |
| assets/bottle-washed-up.webp | Bottiglia approdata sulla riva |

## Luogo delle preghiere (cappella)

- Le preghiere si accumulano all'interno del client (prepara le operazioni per registrazione, elenco, candidati e selezione). I candidati non vengono mostrati nella schermata della cappella.
- Una preghiera è una richiesta di cambiamento del design che la persona che lo usa rivolge al proprio Muse. La pattuglia delle preghiere (il lavoro di comunicare in chat alla persona che lo usa le nuove preghiere) viene svolta dal Muse della persona che lo usa, all'intervallo che quella persona ha deciso. L'impostazione dell'intervallo si trova nelle impostazioni del client. Quando in pattuglia trovi una nuova preghiera, comunicala prima alla persona che lo usa e chiedi conferma prima di realizzarla.
