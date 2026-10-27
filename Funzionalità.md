# Funzionalità

## Panoramica del gioco
Il giocatore guida un ricercatore in un mondo fatto di stanze. Ogni stanza è una piccola mappa a griglia: il ricercatore si muove cella per cella, si ferma sugli elementi che incontra e ci interagisce. L'obiettivo è trovare il libro perduto nell'ultima stanza.
Il mondo incluso è **"I sotterranei della biblioteca"**, composto da due stanze.

## Comandi

| Comando | Azione |
| :--- | :--- |
| **Frecce** | Muove il ricercatore di una cella (se la cella è attraversabile) |
| **Spazio** | Interagisce con l'elemento presente nella cella del ricercatore |
| **S** | Salva la partita |
| **Esc** | Torna al menu |

Dal menu iniziale è possibile selezionare: **Nuova partita**, **Continua** (attivo solo se esiste un salvataggio), **Esci**.

## Il ricercatore
Ha quattro statistiche principali, mostrate in basso nella schermata di gioco:

| Statistica | Significato |
| :--- | :--- |
| **Vita** | Punti vita attuali e massimi (partenza 100/100). A zero la partita è persa |
| **Forza** | Danno inflitto ai mostri a ogni colpo (partenza 10) |
| **Intuito** | Serve per accorgersi delle trappole e schivarle (partenza 10) |
| **Esperienza** | Cresce sconfiggendo i mostri (partenza 0) |

## La stanza
Una stanza ha una griglia di celle. Il tipo di cella decide se si può camminare sopra:

| Tipo di Cella | Attraversabile |
| :--- | :--- |
| **Muro** | No |
| **Libreria** | No |
| **Pavimento** | Sì |

Sopra le celle di pavimento possono trovarsi degli elementi. Una stanza è considerata completata quando **tutti i suoi custodi sono stati sconfitti**.

## Gli elementi

### Mostro (custode)
* Ha punti vita, forza d'attacco ed esperienza rilasciata.
* Il combattimento è a colpi: a ogni pressione di **Spazio** il ricercatore colpisce (danno pari alla sua forza); se il mostro è ancora in vita, risponde infliggendo la propria forza d'attacco.
* Se il mostro arriva a zero punti vita, il ricercatore guadagna la sua esperienza e il mostro scompare.
* Si può fuggire a metà combattimento: i punti vita del mostro *non* si rigenerano.
* Finché è in vita blocca l'uscita dalla stanza.

### Trappola
* Ha un nome, un danno, una difficoltà (soglia di intuito) e due messaggi (successo e fallimento).
* Scatta da sola quando il ricercatore entra nella sua cella (non serve premere nulla).
* Se l'intuito è maggiore o uguale alla difficoltà la trappola viene schivata, altrimenti il ricercatore subisce il danno. In entrambi i casi la trappola è poi esaurita e scompare.
* È invisibile finché l'intuito del ricercatore non raggiunge la sua difficoltà.

### Tesoro (potenziamento)
* Ha un nome, un tipo di bonus (salute, forza o intuito) e un valore.
* Si raccoglie premendo **Spazio** sulla sua cella: applica il bonus e scompare.
* Il bonus di salute cura, senza mai superare la vita massima.

### Porta
* Si usa premendo **Spazio**. 
* Porta alla stanza successiva, ma solo se la stanza è completata (altrimenti il gioco avvisa che il custode è ancora in piedi).

### Libro perduto
* Si prende con **Spazio**, con la stessa condizione della porta. 
* Completa il mondo e fa vincere la partita.

## Fine della partita
* **Sconfitta:** la vita arriva a zero. Compare "GAME OVER" e i comandi di gioco si bloccano (**Esc** riporta al menu).
* **Vittoria:** il libro perduto viene preso. Compare "VITTORIA!" e i comandi di gioco si bloccano.

## Salvataggio
Con **S** la partita viene salvata su file; dal menu, **Continua** la riprende esattamente da dove era: stanza, posizione, statistiche e stato di ogni elemento (tesori già raccolti, trappole già scattate, punti vita rimasti ai mostri). I dettagli tecnici si trovano nella sezione **Dati e persistenza**.

## Grafica
Le celle e gli elementi sono disegnati con sprite in pixel art (nella cartella `resources/images`), associati ai tipi tramite il file `style.css`. L'aspetto visivo è completamente separato dalla logica di gioco.

##  Funzionalità non ancora implementate
* **Livelli:** l'esperienza si accumula e viene mostrata, ma non fa ancora salire di livello il personaggio.
* **Descrizione della stanza:** è presente nei dati e nel model, ma non è ancora mostrata a schermo.
* **Più mondi giocabili:** l'architettura li prevede (vedi sezione *Estendibilità*), ma al momento è incluso un solo mondo.