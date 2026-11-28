# lyrica-content

Contenuti del sito **Lyrica**: testi originali, traduzioni e cover, in Markdown con
front-matter YAML. Il codice del sito sta in `filippogrande/lyrica` e **non serve**
per modificare un testo.

## Struttura

```
content/bands/<band>/band.md
content/bands/<band>/<album>/album.md            # tracklist = indice del disco
content/bands/<band>/<album>/tracks/<slug>/song.md
content/bands/<band>/<album>/tracks/<slug>/original-<lang>.md
content/bands/<band>/<album>/tracks/<slug>/<lang>.md
covers/<slug>.webp                               # 600x600
```

## Come si modifica

- **Fix a un testo esistente**: commit diretto su `main`. Niente PR: la CI valida,e il
  sito pubblica solo se la validazione passa — se non passa resta online l'ultima
  versione buona.
- **Brano nuovo o lotto nuovo**: branch + PR, come sempre: lì la revisione serve.

## Contratto con il codice

`schema: 1` (file `SCHEMA`). Le regole che tengono questo repo indipendente dal codice
— campi nuovi solo opzionali, layout congelato, enum additive, nuove regole del
validatore introdotte come warning — stanno in `docs/CONTENT.md` del repo `lyrica`.

## CI

`valida.yml` esegue il validatore dell'immagine di produzione su questo contenuto.
Rosso = non si pubblica.
