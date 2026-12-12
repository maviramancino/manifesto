# Manifesto per la valutazione della ricerca nel GSD 13/STAT-04/A

Sito statico Jekyll (compatibile con GitHub Pages) con il testo del Manifesto e l'elenco dei firmatari.

## Struttura

- `index.md` – testo del manifesto (note a piè di pagina in Markdown)
- `_data/firmatari.yml` – elenco dei 52 firmatari (modificabile senza toccare il testo)
- `_layouts/default.html` – layout con indice laterale
- `assets/css/style.css` – stili (tema chiaro/scuro, stampa, mobile)
- `_config.yml`, `Gemfile` – configurazione

## Pubblicazione su GitHub Pages

1. Crea un repository su GitHub e carica il contenuto di questa cartella.
2. In `_config.yml` imposta `baseurl: "/nome-repo"` (e `url`) se è un *project site*; lascialo vuoto per `utente.github.io`.
3. Su GitHub: **Settings → Pages → Build and deployment → Deploy from a branch**, scegli `main` e `/ (root)`.
4. Il sito sarà online su `https://<utente>.github.io/<nome-repo>/`.

## Anteprima locale

```bash
bundle install
bundle exec jekyll serve
```

Poi apri <http://localhost:4000>.
