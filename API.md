## Introduzione

Una volta inizializzato il server, sarà possibile indirizzare le richieste al route `/api`, quindi, idealmente, testando localmente un server sulla propria macchina dovremmo inviare a:
* `http://localhost:8080/api` nel caso di connessione senza SSL
* `https://localhost:8443/api` nel caso di connessione SSL

A questo indirizzo sono disponibili diversi route per diverse richieste:
1. **Richieste al database**
   * [`/select`](#Select) per richieste di dati al database
     * [`from`](#From)
     * [`select`](#select-1)
     * [`where`](#Where)
     * [`orderby`](#order-by)
     * [`limit`](#Limit)
2. **Richieste al database protette**
   * [`/insert`](#Insert) per inserire dati nel database
   * [`/delete`](#Delete) per rimuovere dati dal database

3. **Richieste a wikidata**
   * [`/genre`](#Genere)
   * [`/img`](#Immagine)
   * [`/lang`](#Lingua)

## Requisiti
Per effettuare le varie richiesta occorre utilizzare un qualsiasi REST client come cURL, Wget o Postman.

Il server accetta **soltanto** richieste con header `Content-Type` settato a `application/json`.

## Richieste al database
Nel body della richiesta HTTP occorre inserire un oggetto JSON formattato similmente a una query SQL:
```javascript
{
  "from": "tabella",
  "select": "riga",
  "where": "condizione"
}
```

Le tabelle dei record internazionali disponibili hanno questa struttura:
* **`artista`**
  * `nome` _stringa_
* **`album`**
  * `titolo`_stringa_
  * `anno`_intero_ [1945 - 2016]
  * `punteggio`_float_ [0 - 36.7]
* **`canzone`**
  * `titolo`_stringa_
  * `anno`_intero_ [1900 - 2016]
  * `punteggio`_float_ [0 - 36.7]

E' inoltre disponibile la tabella **`artisti_italia`** per le classifiche nazionali italiane, che è così formattata:
* **`artisti_italia`**
  * `posizione` _intero_ [0 - 100]
  * `titolo` _stringa_
  * `artista` _stringa_
  * `anno`_intero_ [1947 - 2016]

[`Torna in cima alla pagina`](#Introduzione)

### Select
#### From
Per formattare una query di tipo select al server occorre obbligatoriamente impostare il campo **from**.

Nel campo è possibile inserire:
* Il nome della singola tabella che si vuole interrogare, nel caso in cui non si necessitino join:
  ```javascript
  {
    "from": "artista"
  }
  ```
  In questo caso la query risulta l'intera tabella artista perchè, come vedremo in seguito, nel caso in cui non venga indicato il select si considera come simbolo wildcard.
  
  E' possibile anche interrogare in questo modo la tabella `artisti_italia`:
  ```javascript
  {
    "from": "artisti_italia"
  }
  ```
* Le tabelle che vogliamo interrogare tramite join sottoforma di array di stringhe di nomi delle tabelle:
  ```javascript
  {
    "from": ["artista","canzone"]
  }
  ```
  Questa query verrà eseguita sul join della tabella artista e canzone sulla base dei loro indici e la tabella di associazione molti a molti.
  Non è purtroppo possibile fare join utilizzando la tabella `artisti_italia` perchè è strutturata in maniera diversa dalle altre, pertanto interrogarla solo singolarmente.

[`Torna in cima alla pagina`](#Introduzione)

#### Select
Il campo **select** serve a selezionare le colonne che si vogliono selezionare dalla query.

E' possibile, similmente al from, inserire:
* Il nome della singola colonna che si vuole selezionare:
  ```javascript
  {
    "from": "artista",
    "select": "nome"
  }
  ```

* Le colonne che vogliamo selezionare sottoforma di array di stringhe di nomi delle colonne:
  ```javascript
  {
    "from" : "canzone",
    "select": "titolo", "anno", "punteggio"]
  }
  ```
  Nel caso di join il meccanismo è identico:
  ```javascript
  {
    "from" : ["artista","canzone"],
    "select": ["nome", "titolo", "anno", "punteggio"]
  }
  ```
  Basta solo ricordarsi di risolvere eventuali ambiguità delle colonne:
  ```javascript
  {
    "from" : ["artista","canzone","album"],
    "select": ["nome", "album.titolo", "album.anno", "album.punteggio"]
  }
  ```
* La stringa `count` che risulta il numero di righe risultanti
  ```javascript
  {
    "from" : "canzone",
    "select": "count"
  }
  ```

Il campo select non è obbligatorio da inserire all'interno del corpo della richiesta. Nel caso in cui non venga inserito la query viene formata come se si fosse inserito `"select": "*"`, ovvero come se si volessero avere tutte le righe della tabella.

[`Torna in cima alla pagina`](#Introduzione)

#### Where
Il campo **where** definisce le condizioni attraverso cui filtrare i risultati della query.

Il campo deve contenere un oggetto json che indica il singolo o le più righe con associato il valore che si cerca. Entrambi devono essere sottoforma di stringa tra virgolette.
```javascript
{
  "from": "canzone",
  "select": "titolo",
  "where": {
    "anno": "1980"
  }
}
```

Si possono cercare valori numerici minori/maggiori anteponendo rispettivamente il segno "<"/">" nella stringa del valore
```javascript
{
  "from": "canzone",
  "select": "titolo",
  "where": {
    "anno": "<1980"
  }
}
```

Per cercare valori intermedi occorre invece inserire al posto del valore un array contenente il valore minimo e massimo inclusi:
```javascript
{
  "from": "canzone",
  "select": "count",
  "where": {
    "anno": ["1980", "1992"]
  }
}
```

Nel caso di più condizioni, si cercano non le combinazioni ma solo i valori che rispettano entrambe le regole (in sostanza, un AND logico).
```javascript
{
  "from": "canzone",
  "select": "titolo",
  "where": {
    "anno": "1980",
    "punteggio": "<1"
  }
}
```

[`Torna in cima alla pagina`](#Introduzione)

#### Order By
Il campo **orderby** definisce secondo quale attributo bisogna ordinare la tabella risultato.

Il campo deve contenere una stringa il cui valore corrisponde con il nome della colonna che si vuole ordinare
```javascript
{
  "from": "canzone",
  "select": "titolo",
  "where": {
    "anno": "1980"
  },
  "orderby": "punteggio"
}
```

E' possibile inserire anche un array, così da dare in caso di uguaglianza del primo valore, un secondo con cui ordinare.
```javascript
{
  "from": "canzone",
  "select": "titolo",
  "where": {
    "anno": "1980"
  },
  "orderby": ["punteggio", "titolo"]
}
```

Per avere invece un ordine casuale è possibile inserire la stringa `rand`.
```javascript
{
  "from": "canzone",
  "select": "titolo",
  "where": {
    "anno": "1980"
  },
  "orderby": "rand"
}
```

Nel caso invece avessimo bisogno di una stringa decrescente occorrerà inserire un altro attributo `desc` con valore `true`:
```javascript
{
  "from": "canzone",
  "select": "titolo",
  "where": {
    "anno": "1980"
  },
  "orderby": ["punteggio", "titolo"],
  "desc": true
}
```

[`Torna in cima alla pagina`](#Introduzione)

#### Limit
Il campo **limit** indica la quantità di risultati da ricevere nella query.

Il campo può contenere un singolo valore, che sta a indicare il numero di risultati a partire dalla prima riga
```javascript
{
  "from": "canzone",
  "select": "titolo",
  "where": {
    "anno": "1980"
  },
  "orderby": "punteggio",
  "limit": 10
}
```

In alternativa, se si cerca di ottenere un range, è possibile inserire un array di due valori che indicano i valori del range.

```javascript
{
  "from": "canzone",
  "select": "titolo",
  "where": {
    "anno": "1980"
  },
  "orderby": "punteggio",
  "limit": [10, 20]
}
```

[`Torna in cima alla pagina`](#Introduzione)