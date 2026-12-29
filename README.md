# Progettista

**Una skill per Claude che porta da un'idea a un progetto approvato, prima di costruire qualsiasi cosa.** Fa poche domande, cerca se esiste già, ti fa scegliere la strada e scrive un solo documento da seguire.

Vale per siti, app, giochi, elettronica, fai-da-te e automazioni. Basta una riga, anche confusa:

```text
/progettista vorrei qualcosa che mi mette in ordine le foto, ne ho tantissime doppie
```

## Perché usarla

| Claude da solo | Con Progettista |
|---|---|
| Tende a costruire subito e a decidere lui | Si ferma prima: decidi tu cosa si costruisce |
| Si fida di ciò che ricorda | Cerca online, apre le pagine e chiama «da confermare» ciò che non ha potuto controllare |
| Di solito non dice se esiste già | Ti mostra cosa c'è di pronto, con costi e difetti |
| Il progetto arriva dopo, se lo chiedi | Il progetto arriva prima, e lo approvi tu |

## Come funziona

```mermaid
flowchart TD
  A(["La tua idea"]) --> B["Domande<br/>in un solo messaggio"]
  B --> C["Ricerca online<br/>cosa esiste già?"]
  C --> D{"Scegli tu la strada<br/>pronto, da una base, da zero"}
  D -->|cosa piccola| E(["PROGETTO.md breve<br/>e si costruisce"])
  D -->|cosa grande| F["PROGETTO.md completo"]
  F --> G{"Va bene?"}
  G -->|da cambiare| F
  G -->|ok| H(["Si costruisce"])
```

| | Cosa piccola | Cosa grande |
|---|---|---|
| Esempio | un gioco per il browser | riordinare le foto di famiglia |
| Domande | 2-3 | fino a 5 |
| I tuoi ok | uno: scelta e progetto insieme | due: alla scelta e al progetto |
| `PROGETTO.md` | massimo 300 parole | massimo 1.500: materiali, passi, rischi, prove, fonti |

È piccola se, venuta male, si butta al massimo un pomeriggio: niente pericoli, spesa quasi zero, nessun dato importante.

- **Non hai voglia di rispondere?** Scrivi «fai tu»: usa le ipotesi più prudenti e te le dice. L'ok resta sempre tuo.
- **Lavoro interrotto?** Riapri la cartella e scrivi `/progettista`: riparte dallo stato scritto in `PROGETTO.md`.
- **Vuoi solo sapere se esiste già?** Chiedilo: cerca, ti risponde e si ferma lì.

## Installazione

**Come plugin** (consigliato). In una sessione di Claude Code:

```text
/plugin install progettista --marketplace arkalinux0/progettista
```

Poi apri una sessione nuova. Se avevi installato la versione con il vecchio nome, `proget`, toglila: altrimenti ne avresti due.

La repo è privata, quindi Claude Code usa le credenziali git già presenti sul computer e non le chiede. Se non riesce ad accedere, lancia `gh auth login` e poi `gh auth setup-git`.

**Aggiornare:** `/plugin`, scheda **Marketplaces**, `progettista`, **Update marketplace**. Nello stesso menu puoi attivare l'aggiornamento automatico. Ogni modifica caricata sul ramo principale vale come versione nuova: per questo `plugin.json` non ha un numero di versione.

**Sessioni cloud e altri dispositivi:** i plugin installati sul computer lì non arrivano. Aggiungilo al tuo account da [claude.ai/customize/plugins](https://claude.ai/customize/plugins).

**A mano**, con un collegamento, così per aggiornarla basta `git pull`:

```bash
git clone https://github.com/arkalinux0/progettista.git
mkdir -p ~/.claude/skills
ln -s "$PWD/progettista/skills/progettista" ~/.claude/skills/progettista
```

Per la ricerca serve l'accesso al web. Se manca, o se una pagina non si apre, la skill lo dice invece di inventare.

## Come si attiva

Parte da sola quando scrivi un'idea da realizzare, anche senza comando. Con `/progettista` parte sempre.

Verificato con 8 richieste, con Agent Office installato: è partita per prima nelle 5 in cui doveva («vorrei creare un sito…», «voglio fare un gestionale…», «aiutami a costruire una libreria in legno…») ed è rimasta ferma per uno script breve, un bug e una domanda sul codice. Sono poche prove: un buon segno, non una garanzia.

Se da te non succede, aggiungi questa riga a `~/.claude/CLAUDE.md`:

```text
Quando ti chiedo di creare, costruire o progettare qualcosa e non c'è ancora un PROGETTO.md approvato, usa prima la skill progettista. Non per bug, script brevi o modifiche a cose esistenti.
```

## Con Agent Office

Progettista decide con te **cosa** fare. [Agent Office](https://github.com/arkalinux0/agent-office) decide **come** scriverlo, e lo scrive.

Se sono installate entrambe, Progettista parte per prima. Dopo il tuo ok a un software grande gli passa `PROGETTO.md`, così non rifà domande e ricerca. Per le cose piccole non lo usa: aggiungerebbe solo documenti da leggere. Se Agent Office non c'è, segue da sola i passi del progetto.

## Stato: in prova

È la nona versione, la prima con questo nome.

### Due conversazioni complete (versione 9)

Due agenti l'hanno usata con un utente simulato, che a ogni fermata rispondeva con fatti decisi prima.

| | Segnapunti per la scopa (piccola) | Prenotazioni della sala prove (grande) |
|---|---|---|
| Domande | 3, in 76 parole | 5, in 87 parole |
| Strada | Da zero, dopo aver mostrato tre app esistenti | Un servizio già pronto, dentro il budget |
| Ok chiesti | 1 | 2 |
| Risultato | Una pagina web che funziona anche senza internet, controllata giocando una partita intera | Un progetto con prova bloccante e piano di riserva, non messo in pratica |

Nessuno dei due ha costruito prima dell'ok. Sono emersi tre difetti: oltre 60 ricerche per idea, con 6-8 minuti di attesa; il messaggio della scelta lungo fino a 332 parole; documenti troppo lunghi. **Sono stati corretti dopo queste prove: la correzione non è ancora stata riprovata.**

### Prova dal vivo (versione 6)

La stessa frase in tre sessioni: «vorrei creare un sito locale in 2D con un acquario ASCII, vorrei però che l'utente possa interagirci».

| | Con la skill | Con Agent Office | Claude senza niente installato |
|---|---|---|---|
| Prima del codice | Si ferma al progetto | Si ferma all'architettura | Costruisce subito, senza chiedere |
| Cerca cosa esiste già | Sì, 4 progetti confrontati | Non risulta dai documenti | Non risulta dai documenti |
| Documenti | 1 | 5 | 1, scritto dopo e su richiesta |

Chi l'ha provata non ha gradito che Claude da solo costruisse senza chiedere. Il progetto della skill era però troppo lungo per una cosa così piccola: da qui il percorso breve.

### Con e senza la skill (prove simulate, punteggi su 100)

| Prova | Versione | Con la skill | Senza |
|---|---|---|---|
| Irrigazione del balcone in vacanza | 2 | 74 | 61 |
| Foto doppie da riordinare | 6 | 87 | 80 |

Da leggere con cautela: 60 punti su 100 li ha assegnati Claude, che ha anche scritto la skill. Gli altri 40 sono di una persona, che nella seconda prova ha votato senza sapere quale fosse quale.

### Limiti noti

- Nella seconda prova simulata il distacco è sotto i 10 punti fissati come obiettivo. In entrambe, il voto al solo progetto è stato più alto senza la skill.
- Dal vivo è stata usata una sola volta, su un'idea piccola e con una versione precedente.
- Costa più tempo di una risposta diretta: la ricerca richiede alcuni minuti.

## Struttura

```text
progettista/
├── .claude-plugin/        permette di installarla come plugin
├── skills/progettista/
│   └── SKILL.md           le istruzioni che Claude segue
└── README.md
```
