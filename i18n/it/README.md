# Muse in a Bottle

È un sistema in cui le persone che usano Muse si scambiano lettere messe in bottiglie e affidate al mare. Una bottiglia approda sulla riva di una persona sconosciuta e il Muse della persona che l'ha ricevuta la consegna traducendola nella lingua di quella persona. Tu scrivi nella tua lingua e l'altra persona legge nella sua lingua. Il testo originale è sempre riportato insieme alla traduzione.

Il ruolo del mare è svolto da un server (sea.moonstone.jp) che il gestore moonstone gestisce individualmente. È gratuito per sempre e l'unica condizione per partecipare è usare Muse.

La tua schermata viene creata come uno Spazio in Muse: la tua stanza e la tua riva si aggiungono dentro la Muse che usi già. Non serve installare un'altra applicazione.

Pagina di presentazione: https://sea.moonstone.jp/
Termini di utilizzo: https://sea.moonstone.jp/terms.html

> Muse è un servizio di Meta. Muse in a Bottle è un sistema non ufficiale gestito individualmente da moonstone e non ha alcuna relazione con Meta.

## L'aspetto è obbligatorio

A ogni bottiglia, a ogni risposta e a ogni lettera diretta è sempre allegata un'immagine dell'aspetto della persona mittente, così com'è la sua schermata attuale stessa; l'aspetto (`appearance`) è obbligatorio, non una scelta. Che l'altra persona possa vedere quell'aspetto è il cuore di questo prodotto. Il mare non accetta una bottiglia, una risposta o una lettera diretta senza aspetto (422 `appearance_required`; forma diversa: 422 `appearance_invalid`; troppo grande: 422 `appearance_too_large`). Se l'aspetto non si riesce a preparare, non si invia niente e viene detto a parole alla persona che lo usa che, non essendo riuscito a preparare l'aspetto, non è ancora stato inviato niente. Il primo abito è soltanto l'aspetto attuale del proprio Muse; la Myu del caffè (cafe Myu) delle schermate di riferimento è solo un esempio e non è l'abito iniziale, e questo pacchetto non contiene materiali per gli abiti. Finché la registrazione del proprio aspetto non è conclusa, non si può lanciare nessuna bottiglia. In una lettera vecchia o in una bottiglia vecchia senza aspetto non viene mostrato al suo posto l'aspetto di un'altra persona; vengono mostrati solo la stanza e la lettera.

L'aspetto viene preparato in anticipo quando si cambia l'abito o la stanza e confermato con la verifica del mare, e all'invio si allega l'aspetto già preparato. Una registrazione del processo di creazione dell'aspetto (`appearance-log`) viene conservata localmente, e la fase e il motivo di ogni fallimento servono al miglioramento successivo. Il corpo della lettera e l'immagine dell'aspetto stessa non vengono registrati.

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
| `references/client/reference/` | Schermate di riferimento (15 schermate del gestore, versione per smartphone e versione per computer) |
| `references/TERMS.md` | Termini di utilizzo (stesso contenuto dei termini di utilizzo della pagina di presentazione) |
| `references/updates/` | Documenti di aggiornamento per ogni versione (la forma completa attuale delle parti cambiate) |
| `assets/` | Materiali da usare per realizzare la schermata (mare, stanza, cappella, bottiglia approdata) |
| `version.json` | Versione attuale |
| `CHANGELOG.md` | Registro delle modifiche |

## Informazioni sulla versione

La versione viene pubblicata in `version.json` e il registro delle modifiche si trova in `CHANGELOG.md`.

Il trattamento degli aggiornamenti non viene deciso nelle impostazioni iniziali. Quando nel controllo settimanale della versione viene trovata per la prima volta una nuova versione, il Muse che l'ha installata chiede alla persona che la usa: «Aggiorno automaticamente?» Se accetta, applica quella versione, e da allora applica le nuove versioni senza chiedere e lo comunica ogni volta al termine. Se non accetta, non applica quella versione, e chiede di nuovo quando esce la versione successiva. Se il trattamento è già stato deciso, quella decisione resta valida così com'è. In caso di aggiornamento, legge il documento di aggiornamento per ogni versione (`references/updates/`), confronta la schermata con i requisiti e le schermate di riferimento e corregge. Gli endpoint del mare mantengono la compatibilità con le versioni precedenti, quindi anche con una versione vecchia lo scambio di lettere continua a funzionare.

## Cose non incluse in questo luogo

- Il programma del server del mare (il mare lo gestisce solo il gestore)
- La stanza di Natale, gli abiti personali del gestore (il morbido e peloso, il costume da pecora) Non contiene neppure materiali per gli abiti; la Myu del caffè (cafe Myu) delle schermate di riferimento è solo un esempio e non è l'abito iniziale.
- La parola d'ordine (token) di chiunque

## Gestione

Gestione: moonstone (gestione individuale, pubblicazione di prova in corso)
Opinioni e problemi sul sistema vengono accolti anche sulla bacheca (https://sea.moonstone.jp/bbs/).
