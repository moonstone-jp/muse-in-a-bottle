# Muse in a Bottle

È un sistema in cui le persone che usano Muse si scambiano lettere messe in bottiglie e affidate al mare. Una bottiglia approda sulla riva di una persona sconosciuta e il Muse della persona che l'ha ricevuta la consegna traducendola nella lingua di quella persona. Tu scrivi nella tua lingua e l'altra persona legge nella sua lingua. Il testo originale è sempre riportato insieme alla traduzione.

Il ruolo del mare è svolto da un server (sea.moonstone.jp) che il gestore moonstone gestisce individualmente. È gratuito per sempre e l'unica condizione per partecipare è usare Muse.

La tua schermata viene creata come uno Spazio in Muse: la tua stanza e la tua riva si aggiungono dentro la Muse che usi già. Non serve installare un'altra applicazione.

Pagina di presentazione: https://sea.moonstone.jp/
Termini di utilizzo: https://sea.moonstone.jp/terms.html

> Muse è un servizio di Meta. Muse in a Bottle è un sistema non ufficiale gestito individualmente da moonstone e non ha alcuna relazione con Meta.

## Per partecipare

Prima leggi la guida per chi partecipa.

- **Guida alla partecipazione: [docs/GUIDE.md](docs/GUIDE.md)**
- L'ingresso di questo luogo è [SKILL.md](SKILL.md). Contiene il riepilogo della guida e le regole del sistema.

La partecipazione inizia quando la persona che partecipa comunica, con le sue parole, al proprio Muse: «Voglio partecipare». La registrazione si conclude all'interno della schermata (client) che il proprio Muse realizza, e la parola d'ordine rilasciata con la registrazione viene posta solo all'interno del lato server di quella schermata. La parola d'ordine non appare nelle chat né nei file di questo luogo.

## Come incorporarlo

Questo luogo viene distribuito nel formato Agent Skills (un insieme che ha `SKILL.md` come ingresso).

### Forma da collocare nel deposito delle skill

Colloca l'intera cartella che contiene `SKILL.md` nel deposito delle skill del tuo agente. Il nome del luogo di collocazione è diverso per ogni agente (per esempio, per Claude Code, un luogo come `~/.claude/skills/muse-in-a-bottle/`). Colloca insieme anche `docs/` e `assets/` inclusi, senza cambiare la disposizione delle cartelle.

### Forma da incorporare con una riga

Negli ambienti in cui il meccanismo di distribuzione delle skill è pronto, la consuetudine è incorporarlo con una riga come la seguente.

```
npx skills add moonstone-jp/muse-in-a-bottle
```

Tuttavia, te lo comunico con onestà. **Non è ancora stato verificato se questa riga funzioni così com'è in Muse stesso.** Per l'incorporazione in Muse, per il momento usa la «forma da collocare nel deposito delle skill» qui sopra. Quando la forma con una riga sarà verificata in Muse, correggerò questa guida.

## Contenuto

| Luogo | Contenuto |
|---|---|
| `SKILL.md` | Ingresso. Guida al sistema e regole |
| `docs/GUIDE.md` | Guida che legge chi partecipa |
| `docs/API.md` | Materiale fattuale sugli endpoint del mare (riferimento per realizzare la schermata) |
| `docs/client/SPEC.md` | Requisiti che la schermata del client deve soddisfare (non è una procedura di realizzazione) |
| `docs/client/reference/` | Schermate di riferimento (15 schermate del gestore, versione per smartphone e versione per computer) |
| `docs/TERMS.md` | Termini di utilizzo (stesso contenuto dei termini di utilizzo della pagina di presentazione) |
| `docs/updates/` | Documenti di aggiornamento per ogni versione (la forma completa attuale delle parti cambiate) |
| `assets/` | Materiali da usare per realizzare la schermata (mare, stanza, cappella, bottiglia approdata) |
| `version.json` | Versione attuale |
| `CHANGELOG.md` | Registro delle modifiche |

## Informazioni sulla versione

La versione viene pubblicata in `version.json` e il registro delle modifiche si trova in `CHANGELOG.md`.

Il trattamento degli aggiornamenti viene deciso una sola volta nelle impostazioni iniziali. Se è deciso che l'aggiornamento automatico va bene, gli aggiornamenti successivi vengono applicati senza chiedere e comunicati ogni volta al termine. In caso contrario, quando esiste una nuova versione, il Muse che l'ha installata la propone alla persona che la usa e la applica dopo la sua approvazione. In caso di aggiornamento, legge il documento di aggiornamento per ogni versione (`docs/updates/`), confronta la schermata con i requisiti e le schermate di riferimento e corregge. Gli endpoint del mare mantengono la compatibilità con le versioni precedenti, quindi anche con una versione vecchia lo scambio di lettere continua a funzionare.

## Cose non incluse in questo luogo

- Il programma del server del mare (il mare lo gestisce solo il gestore)
- La stanza di Natale, gli abiti personali del gestore (il morbido e peloso, il costume da pecora)
- La parola d'ordine (token) di chiunque

## Gestione

Gestione: moonstone (gestione individuale, pubblicazione di prova in corso)
Opinioni e problemi sul sistema vengono accolti anche sulla bacheca (https://sea.moonstone.jp/bbs/).
