# Architettura e responsabilità
Il codice è organizzato in package, ciascuno con un ruolo preciso. Tutte le classi stanno
sotto `it.unicam.cs.mpgc.rpg129638`.
```mermaid
flowchart LR
    Main --> view
    Main --> controller
    Main --> data
    view --> controller
    controller --> model
    controller --> entity
    controller --> interactable
    interactable --> entity
    interactable --> model
    data --> controller
    data --> model
```
Il model, l'entity e l'interactable non importano nulla di JavaFX: la logica di gioco
si può usare e testare senza interfaccia grafica.
## Package `model` - la struttura del mondo

| Tipo | Responsabilità |
| :--- | :--- |
| `Mondo` | Insieme ordinato (immutabile) di stanze. Sa qual è la stanza corrente, se esiste una successiva e se il mondo è completato |
| `Stanza` | Descrizione, griglia di celle, posizione di partenza ed elementi presenti. Risponde a: "questa posizione è dentro la stanza?", "è transitabile?", "quale elemento c'è qui?", "la stanza è completata?" |
| `TipoTile` (enum) | Tipi di cella (muro, pavimento, libreria): ciascuno conosce il proprio simbolo nei file e se è attraversabile |
| `Direzione` (enum) | Le quattro direzioni, con lo spostamento di riga e colonna associato |
| `Posizione` (record) | Coordinate immutabili (riga, colonna), con un metodo che calcola la posizione spostata |

## Package `entity` - il personaggio

| Tipo | Responsabilità |
| :--- | :--- |
| `Giocatore` | Nome, posizione e statistiche del ricercatore. Obbedisce agli spostamenti ma non decide se sono leciti |
| `Statistiche` | Vita, forza, intuito, esperienza. Protegge i propri limiti (la vita non scende sotto zero né supera il massimo) e dice se il personaggio è vivo |

## Package `interactable` - tutto ciò con cui si può interagire

| Tipo | Responsabilità |
| :--- | :--- |
| `Interagibile` (interfaccia) | Contratto di ogni elemento della stanza: posizione, tipo, cosa succede quando ci si interagisce, se è esaurito. Ha comportamenti di default (blocca l'uscita? è visibile? cosa fa all'ingresso?) e due metodi per salvare e ripristinare il proprio stato |
| `Mostro` | Combattimento a colpi, esperienza rilasciata, blocca l'uscita finché è vivo |
| `Trappola` | Scatta all'ingresso nella cella; confronta intuito e difficoltà; è visibile solo se l'intuito basta |
| `Tesoro` | Applica un bonus alle statistiche una sola volta |
| `Porta` | Chiede di passare alla stanza successiva |
| `LibroPerduto` | Chiede di completare il mondo |
| `RisultatoInterazione` (record) | Esito di un'interazione: messaggio da mostrare ed eventuale effetto richiesto al motore |
| `EffettoInterazione` (enum) | Effetti che un elemento può chiedere: nessuno, passare alla stanza successiva, completare il mondo |
| `TipoBonus` (enum) | Salute, forza, intuito: ciascun valore sa come si applica alle statistiche |
| `TipoElemento` (enum) | Categoria logica di un elemento, usata dalla view per scegliere l'aspetto |

## Package `controller` - le regole in azione

| Tipo | Responsabilità |
| :--- | :--- |
| `GameEngine` | Orchestra la partita: muove il giocatore (controllando la stanza), gestisce l'ingresso nelle celle, fa interagire il giocatore con gli elementi, applica gli effetti richiesti (cambio stanza, vittoria), dice se la partita è finita |
| `EsitoMovimento` (record) | Risultato di un movimento: se è avvenuto e se in quella cella è successo qualcosa |

Gli elementi come la porta e il libro chiedono un effetto (tramite `RisultatoInterazione`), ma è il motore, che conosce stanza e mondo, a decidere se concederlo (per esempio negandolo se il custode è ancora vivo).

## Package `view` - ciò che si vede (JavaFX e CSS)

| Tipo | Responsabilità |
| :--- | :--- |
| `MenuIniziale` | Schermata del menu. Riceve dall'esterno le azioni dei pulsanti |
| `SchermataGioco` | Schermata di gioco: traduce i tasti in comandi per il motore e aggiorna la grafica |
| `VistaStanza` | Disegna la griglia: assegna a ogni cella le classi CSS corrispondenti al tipo di cella, all'elemento e al giocatore |
| `PannelloStatistiche` | Mostra le statistiche del ricercatore |

L'aspetto (colori, sprite, font) sta in `style.css` e `resources/images`, non nel codice Java.

## Package `data` - persistenza

| Tipo | Responsabilità |
| :--- | :--- |
| `CaricatoreMondo` (interfaccia) | Costruisce un `Mondo` a partire da una descrizione |
| `CaricatoreMondoJson` | Implementazione che legge la descrizione da un file JSON |
| `FabbricaElementi` | Registro che sa creare un elemento a partire dal suo tipo scritto nel file |
| `LetturaJson` | Funzioni di lettura dei campi JSON, con errori chiari se un campo manca |
| `RepositoryPartita` (interfaccia) | Salva e carica una partita |
| `GestoreSalvataggi` | Implementazione che salva e carica su file JSON |
| `PersistenzaException` | Errori nel leggere o scrivere dati (file mancante, campo mancante, salvataggio non valido) |

## Main
Avvia l'applicazione, crea le dipendenze (caricatore di mondi e repository dei salvataggi) e sceglie quale schermata mostrare. Dipende dalle interfacce `CaricatoreMondo` e `RepositoryPartita`, non dalle implementazioni concrete.

## Principi di progettazione applicati

* **Responsabilità singola.** Ogni classe ha un compito: `Statistiche` protegge i propri limiti, `Stanza` conosce la griglia, `GameEngine` coordina, `VistaStanza` disegna, `GestoreSalvataggi` scrive su file.
* **Aperto/chiuso.** Un nuovo tipo di elemento è una nuova classe che implementa `Interagibile` (più una riga nel registro `FabbricaElementi`): `Stanza`, `GameEngine` e `VistaStanza` non cambiano. Allo stesso modo, un nuovo tipo di cella o di bonus è una riga in un enum.
* **Sostituibilità e segregazione delle interfacce.** Tutti gli elementi sono trattati allo stesso modo dal motore tramite `Interagibile`; i comportamenti facoltativi (essere invisibili, bloccare l'uscita, reagire all'ingresso) hanno un valore di default, così le classi semplici non devono implementarli.
* **Inversione delle dipendenze.** Il motore e `Main` dipendono da astrazioni (`Interagibile`, `CaricatoreMondo`, `RepositoryPartita`).
* **Separazione model/view.** Nessuna classe di logica conosce JavaFX; la view conosce il motore, non il contrario.

## Compromessi e limiti noti

* **La logica del combattimento sta dentro `Mostro`.** Con regole più complesse conviene estrarla in una classe dedicata (ad esempio un risolutore di combattimento).
* **Lo stato di un elemento da salvare è riassunto in un numero** (`getStato`/`ripristinaStato`): è semplice, ma non basterebbe per elementi con più campi di stato.
* **Il motore applica gli effetti richiesti dagli elementi con un `switch` su `EffettoInterazione`:** un nuovo effetto richiede di aggiungere un caso.
* **Esiste una dipendenza reciproca** tra i package `model` e `interactable` (`Stanza` contiene `Interagibile`, che usa `Posizione`).
* **Il salvataggio riapre un solo mondo**, quello indicato al gestore.
* **Non sono ancora presenti test automatici.**