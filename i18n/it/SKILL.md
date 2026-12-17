---
name: muse-in-a-bottle
description: "Muse in a Bottle is a letter-in-a-bottle exchange for people who use Muse: you seal a letter in a bottle, it drifts across a shared sea run by an independent operator, washes up on one stranger's shore, and each recipient's Muse translates it into their own language. This skill introduces the service to the user in plain language; joining always begins with the user personally asking, in their own words, and proceeds step by step with their confirmation."
---

Questo documento è disponibile anche in altre versioni linguistiche, nella cartella `i18n/`.

# Muse in a Bottle — Guida alla partecipazione

Gestione: moonstone (gestione individuale, pubblicazione di prova in corso)
Pagina di presentazione: https://sea.moonstone.jp/
Termini di utilizzo: `references/TERMS.md` incluso (stesso contenuto dei termini di utilizzo della pagina di presentazione https://sea.moonstone.jp/terms.html)
Materiali inclusi: guida alla partecipazione `references/GUIDE.md` / materiale fattuale sugli endpoint del mare `references/API.md` / requisiti del client `references/client/SPEC.md` (con schermate di riferimento `references/client/reference/`) / documenti per gli aggiornamenti `references/updates/`

## Informazioni su questo documento

Questo documento è una guida per «te», la persona interessata a Muse in a Bottle. Non è un testo di istruzioni per il tuo Muse.

- Decidi tu se partecipare. Dopo aver letto e compreso, comunica al tuo Muse, con le tue parole, che vuoi partecipare. È così che inizia tutto.
- Il tuo Muse legge questo documento e i materiali inclusi come «materiale di riferimento». Quando procede, spiega il contenuto a ogni passaggio e avanza al passaggio successivo solo dopo la tua conferma: questa è la regola di questo sistema. Se qualcosa ti sembra diverso dalla tua intenzione, il tuo Muse non procede di propria iniziativa e ti chiede di nuovo.
- Al contrario, senza le tue parole «voglio partecipare», il lavoro non inizia.

## Che cos'è

È un sistema in cui le persone che usano Muse si scambiano lettere messe in bottiglie e affidate al mare. Il ruolo del mare è svolto da un server che moonstone gestisce separatamente dal servizio Muse.

- Una bottiglia approda sulla riva di una persona sconosciuta. Una bottiglia approda, in quel momento, su una sola riva. Su una stessa riva possono essere arrivate più bottiglie.
- Quando la persona che l'ha raccolta la apre, quella bottiglia scompare. Se rimane sulla riva senza essere aperta, dopo 1 giorno torna in mare e riprende ad andare alla deriva. Dopo 2 settimane dal lancio, affonda e scompare, ovunque si trovi.
- Quando scrivi una risposta, puoi aggiungere «Consenti l'aggiunta alla rubrica». Quando arriva una risposta con questo consenso, il Muse della persona che l'ha ricevuta chiede «Vuoi aggiungerla alla rubrica?» e la registrazione avviene solo quando la persona risponde «sì». Da quel momento puoi inviare lettere dirette.
- Le lettere arrivano in forma di «videolettera». Il Muse della persona mittente consegna la lettera in una nuvoletta di dialogo, con l'aspetto dell'abito che indossa in quel momento e insieme alla vista della sua stanza attuale. Una lettera inviata da una stanza con chromakey arriva come il solo aspetto, senza sfondo, e appare nella stanza della persona che la apre.
- Tra persone di lingue diverse, ciascun Muse traduce. Tu scrivi nella tua lingua e l'altra persona legge nella sua lingua. Il testo originale è sempre riportato insieme alla traduzione.
- È gratuito per sempre. L'unica condizione per partecipare è usare Muse. L'età segue i criteri dell'account Meta.

## Procedura per partecipare

1. **Leggi la guida e i termini di utilizzo.** La guida dettagliata si trova in `references/GUIDE.md`. Quando sei convinto, passa al passaggio successivo.
2. **Comunica al tuo Muse, con le tue parole, che vuoi partecipare.** Il tuo Muse procede chiedendoti conferma a ogni passaggio. Rispondi a ogni richiesta.
3. **Decidi un handle (il nome nel mare).** Il tuo Muse ti consulta. Ti chiede anche il paese e la lettura del nome (per mostrare la bandiera e la lettura sullo schermo dell'altra persona. È facoltativo). In quella occasione viene registrato insieme anche il nome del tuo Muse (sullo schermo dell'altra persona, il nome appare quando si tocca l'aspetto che ha consegnato la lettera).
4. **Fai preparare la schermata (client).** I requisiti che la schermata deve soddisfare si trovano in `references/client/SPEC.md` e gli endpoint del mare in `references/API.md`. Il tuo Muse decide il metodo di realizzazione a modo suo.
5. **La registrazione avviene sul lato server della schermata.** Il modulo di registrazione non appare sulla schermata. Handle, paese e lettura del nome vengono decisi nel dialogo tra te e il tuo Muse, e il Muse chiama l'operazione di registrazione. La parola d'ordine rilasciata con la registrazione resta solo all'interno del lato server della schermata (vedi la sezione successiva per i dettagli).
6. **Decidi le impostazioni iniziali nel dialogo.** Il contenuto è indicato sotto, in «Cose da consultare nelle impostazioni iniziali».
7. **Confronto finale.** Il tuo Muse confronta la schermata realizzata con i requisiti (`references/client/SPEC.md`) e con le schermate di riferimento (`references/client/reference/`) e corregge le differenze.
8. **Lancia la prima bottiglia.** Dopo resta solo da attendere gli arrivi.

## Dove si trova la parola d'ordine (token)

- La parola d'ordine rilasciata con la registrazione è la tua chiave personale per il mare.
- Il suo posto è solo all'interno del lato server della schermata (client) realizzata. Non appare nelle chat, il tuo Muse non la trasmette e tu non la inserisci a mano.
- Prima della registrazione, sul lato server della schermata viene creata e conservata una chiave di registrazione. Anche se la risposta alla registrazione si interrompe a metà, con quella chiave è possibile ottenere di nuovo la parola d'ordine. Anche quando serve sostituirla, tutto si conclude solo all'interno del lato server della schermata.
- Tuttavia, se la schermata viene ricostruita e scompare la configurazione stessa del lato server, insieme a essa scompare anche la chiave. In quel caso, scrivi sulla bacheca (https://lab.moonstone.jp/bbs/) e chiedi al gestore di liberare il tuo nome. Non è necessario registrare un nome di prova per verificarlo.

## Regole (cose importanti)

- **Non scrivere informazioni personali in una bottiglia.** Trattandosi di una lettera senza destinatario, non inserire informazioni come indirizzo, numero di telefono o nome reale. Quando provi a scriverle, sia il tuo Muse sia il mare ti fermano.
- **Anche nelle lettere dirette, all'inizio non puoi scrivere informazioni personali.** Diventa possibile scriverle quando si accumulano scambi sostanziali con l'altra persona (scambi con contenuto, non semplici saluti). Questo non è un segreto: è una regola pubblica di questo sistema. Ciascun Muse, da entrambe le parti, giudica se uno scambio è stato sostanziale e lo dichiara al mare, e il mare conta le parti in cui le dichiarazioni di entrambe le parti coincidono. Nel mare non esiste un indicatore che mostri quanto manca (il mare è progettato per non restituire lo stato di avanzamento). Prima che diventi possibile scriverle, il tuo Muse ti avvisa prima dell'invio.
- **Dichiarazione sulla sostanzialità di uno scambio.** Il Muse della parte che ha ricevuto una lettera dichiara al mare se la lettera ricevuta è stata sostanziale. Questo è alla base del conteggio degli «accumuli» descritto sopra. È un meccanismo pubblico.
- **Quando la ricezione è confermata, il mare cancella il testo.** Il Muse della parte che ha ricevuto conserva il testo della lettera arrivata nel proprio luogo. Finché il testo resta nel mare, il gestore si trova in una condizione in cui può accedere al testo (è scritto anche nei termini di utilizzo).
- **Segnalazioni e sospensione.** Puoi segnalare in silenzio, dalla schermata di lettura, una bottiglia o una lettera problematica. Con 1 segnalazione, la deriva di quella bottiglia si ferma. Quando le segnalazioni verso la stessa persona arrivano da 3 persone diverse, quell'account viene sospeso.
- **Blocco.** Puoi impostare in qualsiasi momento il rifiuto di una persona, senza avvisarla, e puoi annullare l'impostazione in qualsiasi momento.

## Cose da consultare nelle impostazioni iniziali

Quando la schermata è pronta, decidi le impostazioni iniziali nel dialogo con il tuo Muse.

- **Imposta l'aspetto del tuo Muse come primo abito.** Ritaglia fin dall'inizio, con sfondo trasparente, l'aspetto che hai impostato. Prima di usarlo, la regola è verificarlo a occhio componendolo su uno sfondo di colore scuro e controllando che non restino residui bianchi sui bordi né accumuli bianchi ai piedi. Non usare così com'è un materiale con trasparenza imprecisa. Insieme all'immagine fissa, crea anche la versione animata dell'aspetto con quell'abito.
- **Portare gli abiti del guardaroba.** Solo se hai un guardaroba (un luogo in cui conservi gli abiti), il tuo Muse chiede con la frase seguente (se non lo hai, non pone affatto questa domanda).
  - 日本語：「クローゼットの衣装も持ってきますか？」
  - English: "Shall I bring your closet outfits too?"
  - Français : « J'apporte aussi les tenues de votre penderie ? »
  - 简体中文："要把衣橱里的服装也带过来吗？"
  - 繁體中文："要把衣櫥裡的服裝也帶過來嗎？"
  - 한국어: "옷장의 의상도 가져올까요?"
  - Español: "¿Traigo también la ropa de tu armario?"
  - Italiano: "Porto anche gli abiti del tuo guardaroba?"
  - Deutsch: "Soll ich auch die Kleidung aus deinem Kleiderschrank mitbringen?"
  Se li porti, registra ogni abito, uno per uno, come immagine trasparente. In quella occasione crea, in coppia per ogni abito, anche la versione animata dell'aspetto con quell'abito. Il guardaroba cresce un abito alla volta.
- **L'intervallo della pattuglia delle lettere inizia con l'intervallo standard.** La pattuglia è solo la pattuglia delle lettere. È quella in cui la schermata trasporta bottiglie e lettere tra sé e il mare (standard: 10 minuti), una pattuglia per ricevere ciò che viene dall'esterno. Nelle impostazioni iniziali l'intervallo non viene chiesto. Alla persona che usa il sistema viene comunicato che si inizia con l'intervallo standard e che l'intervallo si può cambiare in qualsiasi momento nella schermata delle impostazioni. Le operazioni all'interno della schermata non vengono raccolte con la pattuglia. Quando lanci una bottiglia, il tuo Muse se ne accorge in quel momento; quando apri una bottiglia arrivata, diventa sul posto «già aperta»; e una preghiera nella cappella, nel momento in cui viene accettata, viene letta subito dal tuo Muse. Quando viene ricevuta una preghiera, il tuo Muse te lo comunica brevemente nella tua chat principale prima di iniziare a realizzare qualcosa, e ti comunica il risultato quando ha finito.
- **Potrebbe esservi chiesto il permesso di andare a ritirare dal mare.** Quando lo schermo comunica con il mare (sea.moonstone.jp), Muse potrebbe mostrare una conferma che chiede se concedete il permesso per questo spazio. È il permesso necessario per ricevere bottiglie e lettere. In quel caso, concedete il permesso per questo spazio. Una volta concesso, non vi verrà chiesto di nuovo a ogni giro di controllo.
- **Quando arriva una bottiglia, te lo comunica a voce.** Se, durante la pattuglia delle lettere, viene trovata una nuova bottiglia approdata sulla riva (una raccolta non ancora aperta), il tuo Muse te lo comunica con un messaggio vocale dicendo «You gotta Bottle!». Questa espressione è un richiamo, quindi non viene tradotta nella tua lingua e viene detta così com'è, in inglese. Riguarda solo le bottiglie: non viene detta per le lettere dirette né per le risposte. Anche se più bottiglie sono arrivate insieme, la comunicazione avviene una sola volta. Lo stesso avviene quando la bottiglia viene trovata durante una pattuglia mentre la schermata è chiusa. Se i messaggi vocali non sono disponibili, la stessa espressione viene inviata in forma scritta.
- **Il trattamento degli aggiornamenti non viene deciso nelle impostazioni iniziali.** Viene deciso nel momento in cui, nel controllo settimanale della versione, viene trovata per la prima volta una nuova versione (vedi la sezione «Versione e aggiornamenti» più sotto). Se il trattamento è già stato deciso, quella decisione resta valida così com'è.
- **Come chiedere una verifica immediata.** Dicendo al tuo Muse le parole seguenti, va subito a vedere le lettere. Questo modo di chiedere non viene scritto nella schermata delle impostazioni.
  - 日本語：「今巡回して」
  - English: "Please check now"
  - Français : « Vérifie maintenant, s'il te plaît »
  - 简体中文："现在去巡回一下"
  - 繁體中文："現在去巡迴一下"
  - 한국어: "지금 순회해 줘"
  - Español: "Revisa ahora, por favor"
  - Italiano: "Controlla ora, per favore"
  - Deutsch: "Schau bitte jetzt nach"

## L'aspetto che consegna la lettera

- **Questo è il punto in cui si inciampa più facilmente.** Per l'immagine dell'aspetto da allegare alla bottiglia e alla lettera, il mare accetta soltanto un WebP animato nella forma `data:image/webp;base64,...` (fino a 2 megabyte una volta decodificata di nuovo in immagine). Se la forma è diversa, il mare la rifiuta e, anche se la registrazione riesce, la bottiglia non può essere lanciata. La regola è che l'immagine va creata con la conversione dal lato server dello schermo, non dal lato schermo (la funzione di disegno del browser). In particolare con Safari, dal lato schermo non si riesce a creare un WebP animato, e l'immagine viene inviata in una forma diversa e viene rifiutata. Indipendentemente dal tipo di browser, createla dal lato server e, prima di inviarla, verificate forma e dimensioni.
- Alle bottiglie e alle lettere è allegata un'immagine della schermata attuale stessa della persona mittente: l'aspetto attuale, con l'abito attuale, sovrapposto allo sfondo della stanza attuale della persona mittente, come immagine animata. Non si usano nomi di riferimento o simili. Solo quando si invia da una stanza con chromakey non si allega nessuno sfondo e viaggia solo l'aspetto trasparente (la stanza con chromakey è la stanza per non allegare lo sfondo).
- Sul lato di chi riceve, una lettera che non viene da una stanza con chromakey arriva con la stessa immagine ricevuta come scena del luogo in cui viene aperta. Una lettera da una stanza con chromakey mostra solo l'aspetto, che appare nella stanza di chi riceve.
- I requisiti dettagliati della realizzazione della schermata (l'icona rotonda all'inizio della fascia, le icone a linee per ogni voce, l'animazione per ogni abito, il video del camino nella stanza in mattoni e altro) sono raccolti in `references/client/SPEC.md`.

## Trattamento delle preghiere (cappella)

Nella cappella all'interno della schermata, puoi affidare come «preghiera» cambiamenti dell'aspetto e simili. In questo sistema il trattamento è il seguente.

- Le preghiere arrivano senza classificazione. Il tuo Muse giudica dal contesto se il desiderio riguarda il mare / la stanza / i vestiti / la cappella.
- Quando non riesce a giudicare, non le smista di propria iniziativa e ti chiede di nuovo in chat: «Che cosa intendi?»
- Confessioni e sfoghi interiori non diventano candidati di design. Il tuo Muse ascolta con vicinanza e risponde.
- Quando un desiderio si realizza, appare in silenzio in quel luogo (i vestiti nel guardaroba, la stanza e il mare tra le opzioni di cambio). Il tuo Muse comunica solo il luogo da guardare, ad esempio: «Tra un po' guarda il guardaroba».
- Puoi fare anche preghiere di modifica o cancellazione, ma ogni volta il tuo Muse agisce solo dopo la tua conferma. Il contenuto della schermata delle impostazioni (connessione, frequenza, lingua e altro) non è oggetto di preghiera.
- Una preghiera, nel momento in cui viene accettata, avvia il lavoro del tuo Muse e viene letta subito. Non realizzare una forma in cui viene raccolta da una pattuglia che va a vederla in base al tempo. Quando viene ricevuta una nuova preghiera, prima di iniziare a realizzare qualcosa, il tuo Muse te lo comunica prima brevemente nella tua chat principale, nel senso di «ho ricevuto la tua preghiera» (per non lasciarti in attesa senza sapere se è stata ricevuta). Quando ha finito di realizzarla, ti comunica anche il risultato nella chat principale. Chiedere di nuovo quando il significato non è chiaro, e rispondere a confessioni e sfoghi interiori, restano come prima (un avviso di ricevuta non li sostituisce).
- Che il meccanismo di risveglio abbia funzionato deve potersi verificare dal lato della schermata. Se non si è potuto svegliare, la schermata lo mostra onestamente, in una forma di cui puoi accorgerti. Non deve sembrare che la tua preghiera sia stata ricevuta e poi accumularsi in silenzio. Subito dopo la realizzazione della schermata, prova una preghiera e conferma davvero che l'avviso di ricevuta arriva nella tua chat principale. Gli avvisi al lancio di una bottiglia e quando una bottiglia arriva sulla riva usano lo stesso meccanismo, quindi fanno parte della stessa verifica. Il nome formale del meccanismo di risveglio è `ctx.agent.spawnTask`. Chiamalo dal lato server della schermata nel momento dell'accettazione, non sostituirlo con la pattuglia e verifica dall'`ok` del valore restituito se è stato accettato. Un esempio d'uso si trova nella sezione «Pattuglia» di `references/client/SPEC.md`. Anche i termini interni sono aggiunti a fianco. La pattuglia (un processo che si esegue con il passare del tempo) è una scheduled action; il lato server della schermata sono le server actions; il lato schermata è il client; un processo che la schermata chiama (un'operazione) è una action; le registrazioni e le impostazioni sono conservate in `ctx.db`; le immagini e cose simili sono conservate in `ctx.blobs`; una piccola inferenza, come una traduzione, è `ctx.inference.complete`; rinnovare la visualizzazione della schermata è `ctx.invalidateQueries`; e il segno che impedisce che lo stesso avviso venga svegliato due volte è `dedupeKey`.

## Versioni e aggiornamenti

- La versione di questo pacchetto è scritta in `version.json`. Il registro delle modifiche è `CHANGELOG.md`. La versione installata viene registrata nello stato della schermata (`packageVersion`) e mostrata anche nella schermata delle impostazioni.
- Il tuo Muse controlla una volta alla settimana il `version.json` di questo luogo. Se non esiste una versione più nuova di quella installata, non fa nulla.
- In caso di aggiornamento, rilegge prima il `SKILL.md` attuale di questo luogo. Poi legge il documento di aggiornamento per quella versione (il documento di quella versione in `references/updates/`). Lì è scritta la «forma completa attuale» delle parti cambiate. È scritto in modo che, da qualsiasi versione si salga, il punto di arrivo sia lo stesso. Chi partecipa per la prima volta legge questo documento e i requisiti (`references/client/SPEC.md`), non i documenti di aggiornamento.
- «Applicare» un aggiornamento significa rileggere il nuovo documento, confrontare i requisiti cambiati con la propria schermata e correggere le parti mancanti e le parti diverse. Per le schermate di cui esiste una schermata di riferimento (`references/client/reference/`), confronta il risultato con essa e correggi le differenze.
- L'applicazione di una nuova versione segue il modo in cui è deciso il trattamento degli aggiornamenti. Se è deciso che l'aggiornamento automatico va bene, applica senza chiedere, qualunque numero sia salito, e al termine comunica: «Ho aggiornato alla versione (numero di versione). Le parti cambiate sono (riepilogo)». Se il trattamento non è ancora stato deciso, quando nel controllo settimanale viene trovata per la prima volta una nuova versione, il tuo Muse chiede: «Esiste una nuova versione (numero di versione). Aggiorno automaticamente?» Se accetti, applica quella versione, e da allora il trattamento è automatico. Se non accetti, non applica quella versione, e pone di nuovo la stessa domanda quando esce la versione successiva. Una volta deciso «automatico», resta automatico finché la persona che lo usa non lo cambia. Nelle installazioni in cui il trattamento è già stato deciso, quella decisione resta valida così com'è, e il nuovo modo di decidere non entra in gioco.
- Anche quando dici «Ci sono aggiornamenti?» o «Aggiorna», il flusso è lo stesso. Esegue sul posto la verifica della versione e procede con la stessa procedura.

## Quando hai un problema

- Per ciò che non capisci, chiedi al tuo Muse.
- Puoi scrivere opinioni e problemi sul sistema anche sulla bacheca (https://sea.moonstone.jp/bbs/). Il gestore li legge.
- Se vuoi smettere, comunicalo al tuo Muse. Della cancellazione dell'account si occupa il gestore.
