# CSS Uebungen: Complex Selectors und Background Image

Dieses Repository enthaelt zwei praktische CSS-Uebungen:

- `complex-selectors/`: Demo und Uebung zu komplexen CSS-Selektoren
- `background-image/`: Uebung zu `background-*` Eigenschaften und Parallax-Effekt

## Projektstruktur

```text
background-image/
  background-image-exercise-de.md
  background-image-exercise-en.md
complex-selectors/
  index-de.html
  index.html
  style.css
```

## Inhalte

### 1) Complex Selectors (`complex-selectors/`)

Die Demo-Seite zeigt unter anderem:

- `z-index` und Positionierung
- Attributselektoren (`[href^=]`, `[href$=]`, `[href*=]`, `input[type=...]`)
- Pseudoklassen (`:hover`, `:active`, `:focus`, `:nth-child`, `:first-child`, `:last-child`, `:first-of-type`)
- Kombinatoren (` `, `>`, `+`, `~`)
- Verkettete Selektoren (z. B. `p.highlight`, `input[type="checkbox"]:checked + label`)

Sprachversionen:

- Deutsch: `complex-selectors/index-de.html`
- Englisch: `complex-selectors/index.html`

### 2) Background Image (`background-image/`)

Die Uebung fuehrt schrittweise durch:

- `background-image`
- `background-repeat: no-repeat`
- `background-size: cover`
- `background-position: center`
- `background-attachment: fixed`
- Overlay mit `rgba(...)` (inkl. Hinweis auf multiple backgrounds)
- Bonus: alles als `background`-Shorthand schreiben

Anleitungen:

- Deutsch: `background-image/background-image-exercise-de.md`
- Englisch: `background-image/background-image-exercise-en.md`

## Schnellstart

1. Oeffne `complex-selectors/index-de.html` oder `complex-selectors/index.html` im Browser.
2. Experimentiere direkt in `complex-selectors/style.css` mit den Selektoren.
3. Bearbeite danach die Aufgaben in `background-image/background-image-exercise-de.md`.

## Lernziel

Nach den Uebungen kannst du komplexe CSS-Selektoren sicher anwenden und Hintergrundbilder inklusive Parallax-Effekt gezielt gestalten.
