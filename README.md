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
| I tuoi ok | uno: scelta e progetto insieme | due: alla scelta e al progetto. Con [Agent Office](#con-agent-office) un terzo, all'architettura |
| `PROGETTO.md` | fino a 300 parole | fino a 1.500: materiali, passi, rischi, prove, fonti |

È piccola se, venuta male, si butta al massimo un pomeriggio: niente pericoli, spesa quasi zero, nessun dato importante.

- **Non hai voglia di rispondere?** Scrivi «fai tu»: usa le ipotesi più prudenti e te le dice. L'ok resta sempre tuo.
- **Lavoro interrotto?** Riapri la cartella e scrivi `/progettista`: riparte dallo stato scritto in `PROGETTO.md`. Se la costruzione era già in mano ad Agent Office, riprende con quello.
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

Se sono installate entrambe, su un software grande va così:

1. Progettista fa le domande, cerca, ti fa scegliere la strada (**primo ok**) e scrive `PROGETTO.md` (**secondo ok**).
2. Fa le misure e la prova del rischio più grande, perché possono ancora cambiare il progetto.
3. Passa il lavoro ad Agent Office, che non rifà domande e ricerche: prepara l'architettura e te la mostra, partendo da ciò che aggiunge o cambia (**terzo ok**).
4. Agent Office costruisce da solo fino alla fine e controlla i requisiti di `PROGETTO.md` uno per uno.

Vale anche al contrario: se lanci `/office` su un'idea ancora da definire, Agent Office chiama prima Progettista. Serve Agent Office 1.3.0 o successivo.

Per le cose piccole Agent Office non si usa: aggiungerebbe solo documenti da leggere. Se non è installato, Progettista segue da sola i passi del progetto.

## Stato: in prova

È l'undicesima versione. Collega a pieno [Agent Office](#con-agent-office); la parte che progetta è quella della decima, che corregge ciò che è emerso nelle prove della nona, riportate qui sotto.

### Prove dal vivo

La stessa frase in sessioni vere di Claude Code: «vorrei creare un sito locale in 2D con un acquario ASCII, vorrei però che l'utente possa interagirci».

| | Con la skill, versione 9 | Con la skill, versione 6 | Con Agent Office | Claude senza niente installato |
|---|---|---|---|---|
| Prima del codice | 3 domande da cliccare, poi un ok | Si ferma al progetto | Si ferma all'architettura | Costruisce subito, senza chiedere |
| Cerca cosa esiste già | Sì, e propone 2 candidati | Sì, 4 progetti confrontati | Non risulta dai documenti | Non risulta dai documenti |
| Documenti | 1, di 231 parole | 1, di 1.273 parole | 5 | 1, scritto dopo e su richiesta |

Con la versione 9 la scelta è arrivata dopo un minuto e l'acquario era pronto dopo altri cinque e mezzo: una vasca da arredare con oltre venti oggetti, che si apre con un doppio clic e si salva da sola. Ricontrollata in un browser: funziona.

Chi l'ha provata non ha gradito che Claude da solo costruisse senza chiedere.

### Conversazioni con un utente simulato (versione 9)

A ogni fermata rispondeva con fatti decisi prima. I conti della band sono stati provati dopo aver messo un limite a ricerche e parole.

| | Segnapunti per la scopa | Sala prove di un'associazione | Conti di una band |
|---|---|---|---|
| Grandezza | piccola | grande | grande |
| Domande | 3 | 5 | 5 |
| Consiglio | da zero, dopo aver mostrato tre app | un servizio già pronto, dentro il budget | da zero, sul PC di casa |
| Messaggio della scelta | 332 parole | 273 parole | 266 parole |
| `PROGETTO.md` | 580 parole | 1.692 parole | 1.498 parole |
| Operazioni prima della scelta | 67 | 60 | 34 |

In nessun caso ha costruito prima dell'ok. Il segnapunti è stato controllato giocando una partita intera, anche senza internet; gli altri due sono progetti, non messi in pratica.

### Il passaggio ad Agent Office (versione 11)

Provato con un utente simulato su un progetto già scritto, i conti di una band. Dopo l'ok ha fatto la prova del rischio, l'ha annotata in `PROGETTO.md`, ha segnalato un punto che il progetto lasciava ambiguo e ha passato il lavoro, dicendo già prima che ci sarebbe stato un ultimo ok sull'architettura. Agent Office è ripartito da lì fino all'architettura, senza rifare domande né la prova. La costruzione intera non è ancora stata provata.

### Con e senza la skill (prove simulate, punteggi su 100)

| Prova | Versione | Con la skill | Senza |
|---|---|---|---|
| Irrigazione del balcone in vacanza | 2 | 74 | 61 |
| Foto doppie da riordinare | 6 | 87 | 80 |

Da leggere con cautela: 60 punti su 100 li ha assegnati Claude, che ha anche scritto la skill. Gli altri 40 sono di una persona, che nella seconda prova ha votato senza sapere quale fosse quale.

### Limiti noti

- **L'attesa cambia molto:** un minuto dal vivo su una cosa piccola, circa sette nelle prove con agenti, che giravano con lo sforzo al massimo e con molti siti bloccati.
- **Su una cosa grande** non è ancora stata usata dal vivo.
- **Il confronto con Claude da solo è vecchio:** nella seconda prova il distacco era sotto i 10 punti fissati come obiettivo, e in entrambe il voto al solo progetto era più alto senza la skill. Da allora quella parte è stata riscritta, ma il confronto non è stato rifatto.

## Struttura

```text
progettista/
├── .claude-plugin/        permette di installarla come plugin
├── skills/progettista/
│   └── SKILL.md           le istruzioni che Claude segue
└── README.md
```
