## Alla ricerca del libro perduto - Wiki
Gioco di ruolo in Java con interfaccia grafica JavaFX. 
Il giocatore è un ricercatore di libri perduti che attraversa le stanze di un mondo, sconfigge i custodi, evita le trappole, raccoglie tesori e cerca il libro perduto nell'ultima stanza.
Progetto per Metodologie di Programmazione (A.A. 2025/26), UNICAM.
Package principale: `it.unicam.cs.mpgc.rpg129638`.

### Indice
1. Funzionalità: cosa fa il gioco e quali regole implementa.
2. Architettura e responsabilità: package, classi e interfacce, con il ruolo di ciascuna.
3. Dati e persistenza: come sono organizzati i dati e come vengono salvati.
4. Estendibilità: come aggiungere nuove funzionalità.
5. Uso di strumenti di AI: dichiarazione dettagliata.

### L'idea in breve
L'applicazione è divisa in strati che non si conoscono più del necessario:
* il model (mondo, stanza, celle, personaggio) contiene le regole e non sa nulla della grafica;
* il controller (`GameEngine`) mette in pratica i comandi del giocatore (muovi, interagisci);
* la view (JavaFX e CSS) mostra lo stato e traduce la tastiera in comandi;
* i dati (JSON) descrivono i mondi e conservano i salvataggi.
Per questo la stessa logica di gioco potrebbe essere usata da un'interfaccia diversa
(per esempio web o mobile) sostituendo solo la parte di view.