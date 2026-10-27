# Dati e persistenza

I dati persistenti sono di due tipi, con ruoli e luoghi diversi.

| Tipo | Cos'è | Dove sta | Chi lo gestisce |
| :--- | :--- | :--- | :--- |
| **Definizione dei mondi** | Mappe, mostri, trappole, tesori: i dati fissi scritti dall'autore | `src/main/resources/mondi/*.json` (nel progetto) | `CaricatoreMondo` / `CaricatoreMondoJson` |
| **Salvataggio della partita** | Il progresso del giocatore, che cambia mentre si gioca | `~/.alla-ricerca-del-libro-perduto/salvataggio.json` (cartella utente) | `RepositoryPartita` / `GestoreSalvataggi` |

Il formato scelto è JSON: leggibile e modificabile a mano, letto in Java con la libreria Gson.

### Definizione di un mondo
Esempio (estratto di `sotterranei.json`):
```json
{
  "nome": "I sotterranei della biblioteca",
  "stanze": [
    {
      "descrizione": "Una stanza buia piena di ragnatele",
      "partenza": { "riga": 1, "colonna": 1 },
      "mappa": [
        "MMMMMMMM",
        "MPPPPPPM",
        "MPPLLPPM",
        "MPPPPPPM",
        "MMMMMMMM"
      ],
      "elementi": [
        { "tipo": "MOSTRO", "nome": "Ragno Custode", "riga": 1, "colonna": 4,
          "puntiVita": 30, "forzaAttacco": 8, "esperienza": 50 },
        { "tipo": "PORTA", "riga": 1, "colonna": 6 }
      ]
    }
  ]
}
```
* La mappa è un elenco di righe di simboli: `M` muro, `P` pavimento, `L` libreria. I simboli sono definiti in `TipoTile`.
* Ogni elemento ha un `tipo` (che dice quale classe creare) e una posizione; gli altri campi dipendono dal tipo (`puntiVita` per il mostro, `danno` e `difficolta` per la trappola, `bonus` e `valore` per il tesoro, `titolo` per il libro).
* Se un campo manca, il simbolo di una cella o il tipo di un elemento sono sconosciuti, o la struttura non è valida, il caricamento si ferma con una `PersistenzaException` dal messaggio chiaro.
### Come viene letto
1. `CaricatoreMondoJson.carica(...)` apre la risorsa e la interpreta come JSON.
2. Per ogni stanza costruisce la griglia di `TipoTile` (via `TipoTile.daSimbolo`) e crea gli elementi delegando a `FabbricaElementi`, un registro che associa il nome del tipo a una funzione di creazione.
3. Restituisce il `Mondo` completo.
### Salvataggio della partita
Il file di salvataggio contiene solo il progresso, non la definizione del mondo:
```json
{
  "stanzaCorrente": 1,
  "completato": false,
  "giocatore": {
    "nome": "Ricercatore", "riga": 1, "colonna": 1,
    "puntiVitaMax": 100, "puntiVita": 84,
    "forza": 10, "intuito": 15, "esperienza": 50
  },
  "stati": [ [1, 1, 0, 0], [0, 40, 0] ]
}
```
* `stati` contiene, per ogni stanza, un numero per ogni elemento nello stesso ordine in cui compaiono nel file del mondo. Ogni elemento riassume il proprio stato in un numero (`getStato`): 0 o 1 per "esaurito sì/no" (tesoro, trappola), i punti vita rimasti per il mostro.
Per ripristinarlo si usa `ripristinaStato`.
* Per caricare, `GestoreSalvataggi` rilegge il mondo dalle sue definizioni e ci applica sopra il progresso: stanza corrente, stato di ogni elemento, giocatore con le sue statistiche.
* Se il numero di stanze o di elementi nel salvataggio non coincide con il mondo, il caricamento fallisce con un errore invece di caricare dati incoerenti.
Il salvataggio sta nella cartella dell'utente, fuori dal progetto: non finisce nel repository e funziona su qualsiasi computer.
### Limiti
* Il salvataggio riapre il mondo indicato al gestore: con più mondi il `Mondo` dovrebbe avere un identificativo da registrare nel file.
* Il file di salvataggio non ha un numero di versione.
* Lo stato di un elemento è un singolo numero.