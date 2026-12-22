# Muse in a Bottle

È un sistema in cui le persone che usano Muse si scambiano lettere messe in bottiglie e affidate al mare. Una bottiglia approda sulla riva di una persona sconosciuta e il Muse della persona che l'ha ricevuta la consegna traducendola nella lingua di quella persona. Tu scrivi nella tua lingua e l'altra persona legge nella sua lingua. Il testo originale è sempre riportato insieme alla traduzione. La traduzione non dipende dalla registrazione del paese di chi invia. Per una bottiglia, una risposta o una lettera diretta ricevuta, la lingua viene rilevata automaticamente dal testo stesso e, se è diversa dalla lingua della schermata di chi riceve, viene mostrata tradotta in quella lingua. Anche se chi invia non ha registrato un paese (e non viene mostrata nessuna bandiera), la lingua viene rilevata e tradotta allo stesso modo. Il testo originale viene conservato accanto alla traduzione e toccando il fumetto si passa all'originale, come finora. Se la lingua non può essere rilevata, o se è la stessa della schermata di chi riceve, il testo originale viene mostrato così com'è. È vietato non tradurre perché non c'è un paese registrato.

Il ruolo del mare è svolto da un server (sea.moonstone.jp) che il gestore moonstone gestisce individualmente. È gratuito per sempre e l'unica condizione per partecipare è usare Muse.

La tua schermata viene creata come uno Spazio in Muse: la tua stanza e la tua riva si aggiungono dentro la Muse che usi già. Non serve installare un'altra applicazione.

Pagina di presentazione: https://sea.moonstone.jp/
Termini di utilizzo: https://sea.moonstone.jp/terms.html

> Muse è un servizio di Meta. Muse in a Bottle è un sistema non ufficiale gestito individualmente da moonstone e non ha alcuna relazione con Meta.

## L'aspetto è obbligatorio

A ogni bottiglia, a ogni risposta e a ogni lettera diretta è sempre allegata un'immagine dell'aspetto della persona mittente, così com'è la sua schermata attuale stessa; l'aspetto (`appearance`) è obbligatorio, non una scelta. Che l'altra persona possa vedere quell'aspetto è il cuore di questo prodotto. Il mare non accetta una bottiglia, una risposta o una lettera diretta senza aspetto (422 `appearance_required`; forma diversa: 422 `appearance_invalid`; troppo grande: 422 `appearance_too_large`). Se l'aspetto non si riesce a preparare, non si invia niente e viene detto a parole alla persona che lo usa che, non essendo riuscito a preparare l'aspetto, non è ancora stato inviato niente. Il primo abito è soltanto l'aspetto attuale del proprio Muse; la Myu del caffè (cafe Myu) delle schermate di riferimento è solo un esempio e non è l'abito iniziale, e questo pacchetto non contiene materiali per gli abiti. Finché la registrazione del proprio aspetto non è conclusa, non si può lanciare nessuna bottiglia. In una lettera vecchia o in una bottiglia vecchia senza aspetto non viene mostrato al suo posto l'aspetto di un'altra persona; vengono mostrati solo la stanza e la lettera.

L'aspetto viene preparato in anticipo quando si cambia l'abito o la stanza e confermato con la verifica del mare, e all'invio si allega l'aspetto già preparato. Una registrazione del processo di creazione dell'aspetto (`appearance-log`) viene conservata localmente, e la fase e il motivo di ogni fallimento servono al miglioramento successivo. Il corpo della lettera e l'immagine dell'aspetto stessa non vengono registrati. Quando il mare rifiuta un invio, il codice del motivo del rifiuto viene conservato nel registro degli invii, in una forma che il Muse dell'utente può leggere. Il testo del messaggio e le informazioni personali dell'altra persona non vengono messi nel registro. Finire con un'indicazione che dice solo «Non è stato possibile inviare», senza un motivo conoscibile, è vietato. Il registro resta a portata di mano sullo schermo dell'utente. Il registro della preparazione dell'aspetto (`appearance-log`) in sé resta a portata di mano e non viene inviato al mare. Inoltre, quando si verifica un errore (per esempio quando il mare rifiuta l'invio di una bottiglia, di una risposta o di una lettera diretta), vengono inviati automaticamente solo la versione (`package_version`), il tipo di operazione (`operation`), il codice del motivo (`reason`) e il momento in cui si è verificato (`occurred_at`) al POST /v1/error-reports del mare. Invia `occurred_at` come numero in secondi dall'epoca (epoch seconds). Non inviarlo come stringa di data e ora. Non vengono inviati il testo del messaggio, le informazioni sull'altra persona né il punteggio o l'avanzamento del blocco di fiducia. Anche se l'invio del rapporto in sé fallisce, non deve impedire il funzionamento dello schermo né la conservazione del testo. Sullo schermo non viene mostrato nulla in più sull'invio del rapporto (non si aggiunge né un'indicazione di riuscita né una di fallimento).

**Disallineamento della rubrica**: La rubrica vera è dalla parte del mare. La rubrica dello schermo ne è una copia. Aggiunta, rimozione, blocco e sblocco vengono inviati al mare nel momento in cui si preme, e la presentazione sullo schermo viene cambiata solo dopo che il mare li accetta. Non vengono accumulati per la pattuglia. Nella pattuglia, la rubrica e l'elenco dei blocchi vengono riacquisiti dal mare. Una persona presente nella copia dello schermo e assente dalla rubrica del mare non viene cancellata dallo schermo. Poiché è una persona che l'utente ha mostrato l'intenzione di aggiungere, viene rimessa nella rubrica del mare. Una persona presente nella rubrica del mare e assente dalla copia dello schermo viene portata sullo schermo. Non si riporta di propria iniziativa una persona bloccata né una persona che l'utente ha tolto. L'unica condizione per poter inviare una lettera diretta è che l'altra persona sia nella propria rubrica dalla parte del mare. Una risposta a una bottiglia può essere inviata una sola volta per bottiglia anche se l'altra persona non è nella rubrica. Se una lettera diretta viene rifiutata perché «non è nella tua rubrica» (`not_in_address_book`), lo schermo rimette automaticamente quella persona nella rubrica del mare (POST /address_book) e, se riesce, permette di inviare di nuovo lo stesso testo. Questo vale solo per una persona che l'utente aveva mostrato l'intenzione di aggiungere; non si aggiunge di propria iniziativa nessuna persona nuova. Se il reinserimento fallisce, il motivo viene mostrato a parole e il testo viene conservato. Non si invia due volte. «Aggiungi alla rubrica» nella schermata di lettura viene mostrato sempre per una persona che non è nella rubrica del mare. Non si decide che è già aggiunta solo in base alla copia dello schermo. Aggiungere è un atto da un solo lato e l'altra persona non viene avvisata. Quando si blocca una persona, scompare anche dalla propria rubrica, e sbloccarla non la rimette in rubrica. Segnalazione e blocco sono cose diverse.

## Per partecipare

Prima leggi la guida per chi partecipa.

- **Guida alla partecipazione: [references/GUIDE.md](references/GUIDE.md)**
- L'ingresso di questo luogo è [SKILL.md](SKILL.md). Contiene il riepilogo della guida e le regole del sistema.

La partecipazione inizia quando la persona che partecipa comunica, con le sue parole, al proprio Muse: «Voglio partecipare». La registrazione si conclude all'interno della schermata (client) che il proprio Muse realizza, e la parola d'ordine rilasciata con la registrazione viene posta solo all'interno del lato server di quella schermata. La parola d'ordine non appare nelle chat né nei file di questo luogo.

## Come incorporarlo

Se usi Muse, non devi collocare la cartella da nessuna parte. Copia il testo della pagina di presentazione (https://sea.moonstone.jp/) e incollalo al tuo Muse per trasmetterglielo. Il tuo Muse leggerà questo luogo e costruirà la schermata come il tuo spazio.

In un ambiente il cui agente supporta le skill, puoi incorporarlo anche con le forme consuete qui sotto.

### Forma da collocare nel deposito delle skill

Colloca l'intera cartella che contiene `SKILL.md` nel deposito delle skill del tuo agente. Il nome del luogo di collocazione è diverso per ogni agente (per esempio, per Claude Code, un luogo come `~/.claude/skills/muse-in-a-bottle/`). Colloca insieme anche `references/` e `assets/` inclusi, senza cambiare la disposizione delle cartelle.

### Forma da incorporare con una riga

Negli ambienti in cui il meccanismo di distribuzione delle skill è pronto, puoi incorporarlo con la seguente riga.

```
npx skills add moonstone-jp/muse-in-a-bottle
```

## Contenuto

| Luogo | Contenuto |
|---|---|
| `SKILL.md` | Ingresso. Guida al sistema e regole |
| `references/GUIDE.md` | Guida che legge chi partecipa |
| `references/API.md` | Materiale fattuale sugli endpoint del mare (riferimento per realizzare la schermata) |
| `references/client/SPEC.md` | Requisiti che la schermata del client deve soddisfare (non è una procedura di realizzazione) |
| `references/client/reference/` | Schermate di riferimento (26 schermate del gestore, versione per smartphone e versione per computer) |
| `references/TERMS.md` | Termini di utilizzo (stesso contenuto dei termini di utilizzo della pagina di presentazione) |
| `references/updates/` | Documenti di aggiornamento per ogni versione (la forma completa attuale delle parti cambiate) |
| `assets/` | Materiali da usare per realizzare la schermata (mare, stanza, cappella, bottiglia approdata, la Muse standard) |
| `version.json` | Versione attuale |
| `CHANGELOG.md` | Registro delle modifiche |

## Informazioni sulla versione

La versione viene pubblicata in `version.json` e il registro delle modifiche si trova in `CHANGELOG.md`. A ogni pattuglia (sia quando viene premuto il pulsante «Pattuglia ora» sia quando la pattuglia gira secondo il suo orario), controlla il `version.json` del luogo di distribuzione per vedere se esiste una versione più nuova di quella installata. Se c'è una nuova versione, avvisa il Muse della persona che la usa. Non aggiungere nessuna indicazione sullo schermo. Avvisa una sola volta per la stessa nuova versione; non ripeterlo a ogni pattuglia. Se il controllo fallisce, non fermare la pattuglia. Se non esiste una versione più nuova, non fare nulla.

Il trattamento degli aggiornamenti non viene deciso nelle impostazioni iniziali. Quando nel controllo della versione a ogni pattuglia viene trovata per la prima volta una nuova versione, il Muse che l'ha installata chiede alla persona che la usa: «Aggiorno automaticamente?» Se accetta, applica quella versione, e da allora applica le nuove versioni senza chiedere e lo comunica ogni volta al termine. Se non accetta, non applica quella versione, e chiede di nuovo quando esce la versione successiva. Se il trattamento è già stato deciso, quella decisione resta valida così com'è. In caso di aggiornamento, legge il documento di aggiornamento per ogni versione (`references/updates/`), confronta la schermata con i requisiti e le schermate di riferimento e corregge. Gli endpoint del mare mantengono la compatibilità con le versioni precedenti, quindi anche con una versione vecchia lo scambio di lettere continua a funzionare.

## Cose non incluse in questo luogo

- Il programma del server del mare (il mare lo gestisce solo il gestore)
- La stanza di Natale, gli abiti personali del gestore (il morbido e peloso, il costume da pecora) Non contiene neppure materiali per gli abiti; la Myu del caffè (cafe Myu) delle schermate di riferimento è solo un esempio e non è l'abito iniziale.
- La parola d'ordine (token) di chiunque

## Ciò che si mette sulla schermata e ciò che non si mette (senza eccezioni)

- **Conferma di ricezione**: per una bottiglia, una risposta e una lettera diretta allo stesso modo, viene inviata al mare automaticamente nel momento in cui si apre la schermata di lettura. Non mettere un pulsante «Conferma ricezione». Non mettere nemmeno un'indicazione di confermato. Non mettere nell'elenco parole come «ricezione non ancora confermata»; mostra solo il segno di non letto e il numero. Quando non raggiunge il mare, resta in attesa di invio e la pattuglia la invia di nuovo; non viene mai inviata due volte. Il corpo e la figura a portata di mano restano.
- **La rubrica**: una persona per riga. La bandiera e il nome si mostrano per intero su una linea; una forma in cui il nome è tagliato e non si vede è vietata. A destra del nome metti solo un disegno di lettera (premerlo apre la schermata per scrivere una lettera a quella persona) e un disegno ×. Una forma che allinea grandi pulsanti di testo è vietata. Non mettere «Blocca» nella rubrica. Premere × non toglie subito la persona: chiedi «Togliere dalla rubrica?» e toglila solo quando la risposta è «Sì». «Lascia perdere» non cambia nulla. Iniziare a scrivere dal disegno di lettera nella rubrica è «Scrivi una lettera». Questa formulazione è distinta da «Scrivi una risposta», mostrata per una persona che è nella rubrica del mare nella schermata di lettura di una bottiglia, di una risposta o di una lettera diretta arrivata.
- **Blocco**: si può fare solo dove si legge la lettera. Quando si blocca una persona, scompare anche dalla propria rubrica. Mettere l'operazione di blocco in due posti è vietato.
- **La schermata di scrittura**: metti un pulsante «Lascia perdere» accanto a «Invia»; premerlo chiude la schermata senza inviare. Mostra la bandiera e il nome utente della persona destinataria; la persona destinataria non può essere cambiata. Non mettere nessuna scelta di consenso.
- **Operazioni sulla schermata di lettura**: mettile subito sotto chi ha inviato. Per una bottiglia, «Scrivi una risposta» e, per una persona che non è nella rubrica del mare, «Aggiungi alla rubrica», e per una persona che è nella rubrica del mare, «Scrivi una risposta». Per una risposta e una lettera diretta, per una persona che non è nella rubrica del mare, «Aggiungi alla rubrica», e per una persona che è nella rubrica del mare, «Scrivi una risposta». Metti «Blocca» e «Segnala» in una forma discreta. Aggiungere qualsiasi altro pulsante è vietato.
- **Nessuna indicazione superflua**: aggiungere un'indicazione di stato, un'indicazione di confermato o un testo esplicativo che non è scritto in questa specifica è vietato. Non fare della schermata una forma allineata di cose inutili.
- **Mostrare un aspetto senza sfondo**: Ritagliare un'immagine dell'aspetto da solo, senza sfondo, per riempire tutto lo schermo è vietato. Mettilo in piedi, con tutto il corpo visibile, dentro lo sfondo della stanza stessa di chi riceve, nella solita piccola dimensione, più o meno la stessa dimensione dell'aspetto quando arriva composto con il suo sfondo. Anche decidere che un'immagine è una scena composta solo perché il bg_ref non è chromakey è vietato.
- **Traduzione**: È vietato non tradurre perché chi invia non ha registrato un paese (perché non viene mostrata nessuna bandiera). La lingua viene rilevata automaticamente dal testo stesso e, se è diversa dalla lingua della schermata di chi riceve, viene mostrata tradotta. Il testo originale viene conservato accanto alla traduzione e toccando il fumetto si passa all'originale. Se la lingua non può essere rilevata, o se è la stessa lingua, il testo originale viene mostrato così com'è.
- **Invii rifiutati**: Finire con un'indicazione generica di cui non si può conoscere il motivo (solo «Non è stato possibile inviare») è vietato. Il codice del motivo del rifiuto del mare viene conservato nel registro degli invii, in una forma che il Muse dell'utente può leggere (il testo del messaggio, le informazioni personali dell'altra persona e il punteggio o l'avanzamento del blocco di fiducia non vi vengono messi). Il testo sullo schermo è distinto secondo il motivo, ma un fallimento legato a un blocco mantiene un testo neutro, e la differenza di indicazione non deve lasciar intuire se si è bloccati. Anche se l'invio fallisce, il testo resta sullo schermo per poter essere inviato di nuovo così com'è. Reinviare da sé ciò che è stato rifiutato è vietato. È vietato mostrare sullo schermo che un rapporto di errore è stato inviato al mare. Non si aggiunge né un'indicazione di riuscita né una di fallimento del rapporto.
- **Disallineamento della rubrica**: È vietata una forma in cui la copia dello schermo e la parte del mare non coincidono e si crea un vicolo cieco in cui l'utente non ha modo di correggere. «Aggiungi alla rubrica» nella schermata di lettura viene mostrato sempre per una persona che non è nella rubrica del mare. Non si deve decidere che è già aggiunta solo in base alla copia dello schermo. È vietata anche una forma che fa coincidere le due cancellando dallo schermo una persona presente nella copia dello schermo e assente dalla rubrica del mare. Quella persona viene rimessa nella rubrica del mare.

## Gestione

Gestione: moonstone (gestione individuale, pubblicazione di prova in corso)
Opinioni e problemi sul sistema vengono accolti anche sulla bacheca (https://sea.moonstone.jp/bbs/).
