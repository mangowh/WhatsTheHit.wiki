# Esempi

## Classifica per un singolo anno

La più classica query da eseguire è quella che richiede di trovare la classifica annuale delle hit.
Nel caso delle canzoni si può interrogare l'API con questo body, considerando di richiedere la classifica dell'anno 1980:

```javascript
{
  "from": ["canzone", "artista"],
  "select": ["titolo as canzone", "nome as artista", "punteggio"],
  "where": {
    "anno": "1980"
  },
  "orderby": "punteggio",
  "desc": true
}
```