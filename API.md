## Introduzione

Una volta inizializzato il server, sarà possibile indirizzare le richieste al route `/api`, quindi, idealmente, testando localmente un server sulla propria macchina dovremmo inviare a:
* `http://localhost:8080/api` nel caso di connessione senza SSL
* `https://localhost:8443/api` nel caso di connessione SSL

A questo indirizzo sono disponibili diversi route per diverse richieste:
1. **Richieste al database**
   * [`/select`](#Select) per richieste di dati al database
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
### Select