# Progettista

Una skill per Claude che ti porta da un'idea a un progetto pronto da realizzare. Prima di costruire, controlla se esiste già.

Si usa con `/proget` seguito dalla tua idea, anche in una riga:

```text
/proget vorrei qualcosa che mi mette in ordine le foto, ne ho tantissime doppie
```

Vale per software, elettronica, fai-da-te e automazioni.

## Come funziona

```mermaid
flowchart TD
  A[La tua idea] --> B[Domande<br/>massimo 5, in un messaggio]
  B --> C[Ricerca online<br/>cosa esiste già?]
  C --> D{Scegli tu}
  D -->|A| E[Installare<br/>qualcosa di pronto]
  D -->|B| F[Usarlo come base]
  D -->|C| G[Costruire da zero]
  E --> H[Ricerca su come farlo bene]
  F --> H
  G --> H
  H --> I[PROGETTO.md]
  I --> J{Va bene?}
  J -->|sì| K[Realizzazione]
  J -->|no| I
```

1. **Domande.** Chiede solo ciò che può cambiare il risultato. Se rispondi «fai tu», usa ipotesi prudenti e te le dichiara.
2. **Ricerca.** Cerca alternative reali e controlla costo, licenza, stato e difetti. Ciò che non riesce a verificare è segnato come «da confermare».
3. **Scelta.** Ti dà un consiglio preciso con il costo, le tre strade e i dubbi che potrebbero farti cambiare idea. Poi si ferma e aspetta.
4. **Progetto.** Scrive `PROGETTO.md`: lista della spesa, passi con «fatto quando…», rischi, prove da superare, fonti separate dalle stime.
5. **Realizzazione.** Parte solo dopo il tuo ok.

## Principi

- **A volte la cosa giusta è non costruire.** Se esiste già qualcosa che basta, te lo dice.
- **Verificare, non ricordare.** Prezzi, versioni e licenze si controllano online.
- **Prima misura, poi compra.** Il rischio più grande si prova per primo, spendendo poco.
- **Decidi tu cosa si costruisce.** Le domande e i due stop ci sono sempre, anche per le cose piccole.
- **Poco da leggere.** Tre messaggi; i dettagli stanno nel documento. Per le cose piccole il progetto resta entro 40 righe.

## Installazione

**Claude Code:** copia la cartella `proget` in `~/.claude/skills/`, poi apri una sessione nuova.

**Claude (app o web):** comprimi la cartella `proget` in un file zip e caricala dove gestisci le tue skill.

Per la ricerca serve l'accesso al web. Se la rete blocca dei siti, la skill lo dice invece di inventare.

## Stato: in prova

Versione attuale: **8**, non ancora provata.

### Prova dal vivo (versione 6)

La stessa frase in tre sessioni: «vorrei creare un sito locale in 2D con un acquario ASCII, vorrei però che l'utente possa interagirci».

| | Con `proget` | Con `agent-office` | Claude senza niente installato |
|---|---|---|---|
| Prima del codice | Si ferma al progetto | Si ferma all'architettura | Costruisce subito, senza chiedere |
| Cerca cosa esiste già | Sì, 4 progetti confrontati | Non risulta dai documenti | Non risulta dai documenti |
| Documenti | 1 | 5 | 1, scritto dopo e su richiesta |

Chi l'ha provata non ha gradito che Claude da solo costruisse senza chiedere. Il progetto di `proget` era però troppo lungo per una cosa così piccola, e metteva al primo passo la velocità invece del piacere d'uso: le versioni successive correggono questi due punti. Resta da valutare la comodità.

### Prove simulate

Confronti tra agenti con le stesse informazioni, uno con la skill e uno senza. Punteggi su 100.

| Prova | Versione | Con la skill | Senza |
|---|---|---|---|
| Irrigazione del balcone in vacanza | 2 | 74 | 61 |
| Foto doppie da riordinare | 6 | 87 | 80 |

Da leggere con cautela: sono due sole prove simulate, e 60 punti su 100 li ha assegnati Claude, che ha anche scritto la skill. Gli altri 40 sono di una persona, che nella seconda prova ha votato senza sapere quale fosse quale.

**Limiti noti**
- Nella seconda prova simulata il distacco è sotto i 10 punti fissati come obiettivo.
- In entrambe le prove simulate, il voto al solo progetto è stato più alto senza la skill.
- È stata provata dal vivo una sola volta, su un'idea piccola.
- Se è presente anche la skill `agent-office`, non è verificato quale delle due parta da sola: usa `/proget`.

## File

- [`proget/SKILL.md`](proget/SKILL.md): le istruzioni complete che Claude segue
