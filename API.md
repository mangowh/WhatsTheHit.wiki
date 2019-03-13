## Introduzione

Una volta inizializzato il server, sarà possibile indirizzare le richieste al route `/api`, quindi, idealmente, testando localmente un server sulla propria macchina dovremmo inviare a:
* `http://localhost:8080/api` nel caso di connessione senza SSL
* `https://localhost:8443/api` nel caso di connessione SSL

A questo indirizzo sono disponibili diversi route per diverse richieste:
1. **Richieste al database**
   * [`/select`](#Select) per richieste di dati al database
2. **Richieste al database protette**
   * [`/create`](#Create) per richieste di dati al database

3. **Richieste a wikidata**
   * [`/genre`](#Genere)
   * [`/img`](#)
   * [`/lang`](#)

## Richieste al database
### Select