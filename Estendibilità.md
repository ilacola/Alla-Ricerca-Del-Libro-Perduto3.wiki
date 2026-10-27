# Estendibilità
L'architettura è pensata per aggiungere funzionalità con modifiche piccole e localizzate. Ecco i punti di estensione, con i passi da seguire.
### Aggiungere un nuovo mondo o nuove stanze
Basta scrivere o modificare un file JSON in `src/main/resources/mondi/`, senza toccare il codice (vedi Dati e persistenza). Per caricarlo si passa il nome della risorsa a `CaricatoreMondo.carica(...)`. Per avere più mondi selezionabili serve aggiungere una schermata di scelta e un identificativo del mondo nel salvataggio.
### Aggiungere un nuovo tipo di elemento (per esempio un enigma o un alleato)
1. Creare una classe che implementa `Interagibile` (posizione, tipo, `interagisci`, `isEsaurito`).
Se serve, ridefinire i comportamenti di default: `alIngresso` (reazione all'ingresso nella cella), `isVisibileA` (visibilità), `bloccaUscita`, `getStato`/`ripristinaStato` (salvataggio).
2. Aggiungere un valore a `TipoElemento`.
3. Registrare la creazione in `FabbricaElementi` (`registra("ENIGMA", ...)`), così può comparire nei file JSON.
4. Aggiungere in `style.css` la regola `.elemento-<tipo>` con la sua immagine.
`Stanza`, `GameEngine` e `VistaStanza` non cambiano: trattano ogni elemento tramite l'interfaccia.
### Aggiungere un nuovo tipo di cella (per esempio acqua, tappeto)
1. Aggiungere un valore a `TipoTile` con il suo simbolo e se è attraversabile.
2. Aggiungere in `style.css` la regola `.tile-<tipo>` con la sua immagine.
3. Usare il simbolo nelle mappe dei file JSON.
### Aggiungere un nuovo tipo di bonus (per esempio esperienza)
Aggiungere un valore a `TipoBonus`, indicando come si applica alle `Statistiche`. I tesori nei file JSON possono subito usarlo.
### Aggiungere un nuovo effetto delle interazioni
Aggiungere un valore a `EffettoInterazione` e il caso corrispondente in `GameEngine.applicaEffetto`.
### Cambiare il modo di salvare o caricare
`Main` dipende dalle interfacce `RepositoryPartita` e `CaricatoreMondo`. Per salvare su un database o su un server basta scrivere una nuova implementazione e passarla a `Main`: nient'altro cambia.
### Cambiare l'interfaccia (web, mobile, altro desktop)
I package `model`, `entity`, `interactable`, `controller` e `data` non dipendono da JavaFX.
Una nuova interfaccia deve solo:
* creare un `GameEngine` (con un mondo e un giocatore);
* tradurre l'input dell'utente in chiamate a `muovi(Direzione)` e `interagisci()`;
* mostrare lo stato leggendo `getStanza()`, `getGiocatore()` e i risultati restituiti (`EsitoMovimento`, `RisultatoInterazione`).
### Possibili sviluppi
* Sistema di livelli basato sull'esperienza.
* Inventario e oggetti (chiavi, armi).
* Mostrare la descrizione della stanza all'ingresso.
* Aspetto diverso per ogni tipo di mostro.
* Test automatici sulle regole del model e del motore.