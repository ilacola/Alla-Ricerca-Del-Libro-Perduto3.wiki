# Alla ricerca del libro perduto - Wiki

**Gioco di ruolo in Java con interfaccia grafica JavaFX.** Il giocatore è un ricercatore di libri perduti che attraversa le stanze di un mondo, sconfigge i custodi, evita le trappole, raccoglie tesori e cerca il libro perduto nell'ultima stanza.

> **Progetto per Metodologie di Programmazione (A.A. 2025/26), UNICAM.**
> Package principale: `it.unicam.cs.mpgc.rpg129638`

## Indice
- **[Funzionalità](wiki/Funzionalità):** cosa fa il gioco e quali regole implementa
- **[Architettura e responsabilità](wiki/Architettura-e-responsabilità):** package, classi e interfacce, con il ruolo di ciascuna
- **[Dati e persistenza](wiki/Dati-e-persistenza):** come sono organizzati i dati e come vengono salvati
- **[Estendibilità](wiki/Estendibilità):** come aggiungere nuove funzionalità
- **[Uso di strumenti di AI](wiki/Uso-di-strumenti-di-AI):** dichiarazione dettagliata

*(Nota: puoi trasformare le voci dell'indice in link reali inserendo il nome della pagina Wiki corrispondente tra parentesi).*

## L'idea in breve
L'applicazione è divisa in strati che non si conoscono più del necessario:

- **Model** (mondo, stanza, celle, personaggio): contiene le regole e non sa nulla della grafica.
- **Controller** (`GameEngine`): mette in pratica i comandi del giocatore (muovi, interagisci).
- **View** (JavaFX e CSS): mostra lo stato e traduce la tastiera in comandi.
- **Dati** (JSON): descrivono i mondi e conservano i salvataggi.

Per questo la stessa logica di gioco potrebbe essere usata da un'interfaccia diversa (per esempio web o mobile) sostituendo solo la parte di view.