<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo/wordmark-dash-dark.svg">
    <img src="assets/logo/wordmark-dash-light.svg" alt="5-5-5" width="240">
  </picture>
</p>

# 555-design

L'identità visiva di [5-5-5](https://555.futbol) in un file solo:
[`tokens.css`](tokens.css), le variabili CSS di colori, bordi, ombre, raggi e
font usate dalla chat e dal sito.

## Lo stile

Uno stile **adesivo**, uguale nei due temi: bordi pieni di 2px e ombra netta,
mai sfumata. I temi hanno la stessa struttura e cambiano solo i colori.

| | Chiaro | Scuro |
|---|---|---|
| Sfondo | crema `#F4F3EF` | grafite `#111214` |
| Superfici | `#FFFFFF` | `#1A1B1E` |
| Testo | inchiostro `#111214` | `#F4F3EF` |
| Bordi e ombre | inchiostro `#111214` | grigio `#6B6E75` |
| Accento | lime `#C6F432` | lime `#C6F432` |

Il font è [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk).

Due regole che i token danno per scontate:

- **il lime non è mai il colore del testo su fondo chiaro**, perché non si
  legge: lì è solo un riempimento, con `--color-on-accent` sopra;
- i contrasti sono verificati WCAG AA: testo almeno 4.5:1, bordi dei campi
  almeno 3:1. Chi aggiunge un colore li verifica.

## Uso

Caricalo prima dei tuoi stili, da una release fissa:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/5-5-5-Fantacalcio/555-design@v1.0.0/tokens.css">
```

oppure copialo nel progetto. Poi usa solo le variabili, mai i valori:

```css
.card {
  background: var(--color-surface);
  border: var(--border-strong);
  border-radius: var(--radius-panel);
  box-shadow: var(--shadow-sticker);
}

.button-primary {
  background: var(--color-accent);
  color: var(--color-on-accent);
  border: var(--border-button);
}
```

Il tema si sceglie con `data-theme="light"` o `data-theme="dark"` su `<html>`.
Senza l'attributo vale quello del sistema (`prefers-color-scheme`).

## I token

| Gruppo | Variabili |
|---|---|
| Superfici | `--color-bg`, `--color-surface`, `--color-surface-2`, `--color-hover`, `--color-mask` |
| Testo | `--color-ink`, `--color-muted`, `--color-primary` |
| Accento | `--color-accent`, `--color-accent-hover`, `--color-on-accent`, `--color-selected`, `--color-on-selected`, `--color-bubble-user`, `--color-on-bubble-user` |
| Bordi | `--color-edge`, `--color-button-edge`, `--color-line`, `--color-field`, `--color-focus`, `--border-strong`, `--border-field`, `--border-button` |
| Ombre | `--shadow-sticker`, `--shadow-sticker-sm` |
| Stati | `--color-danger*`, `--color-info*`, `--color-violet*` |
| Forme | `--radius-control`, `--radius-bubble`, `--radius-tail`, `--radius-panel`, `--radius-sm` |
| Testo | `--font-sans` |

## Versioni

Le release seguono il [Semantic Versioning](https://semver.org/lang/it/):
cambiare un valore è una PATCH o una MINOR, togliere o rinominare una variabile
è una MAJOR.

## Licenza

[`tokens.css`](tokens.css) e il codice di questa repo sono distribuiti con
licenza [MIT](LICENSE).

**Il nome e il logo 5-5-5** (i file in [`assets/logo/`](assets/logo/)) non
rientrano nella licenza MIT: sono qui per comodità di chi lavora ai progetti
di 5-5-5, ma restano riservati e non si usano per altri prodotti.
