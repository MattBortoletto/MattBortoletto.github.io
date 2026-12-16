# Style guide for matteobortoletto.org

A short, text-first academic homepage. The look is "botanical, in an abstract way": warm cream paper, deep moss-black text, a soft serif for headings, and small leaves as list bullets. No plant pictures or illustrations; the feeling comes from colour, type and one leaf shape.

All styling lives in the `<style>` block of `index.html`. There is no build step, no framework and no JavaScript. Keep it that way.

## Principles

- Plain HTML first. The site is inspired by motherfuckingwebsite.com and bettermotherfuckingwebsite.com: one narrow column, readable text, almost no chrome.
- Botany is abstract: colour, the soft serif and the leaf bullet. Never add plant images, icons or emoji.
- Add style sparingly. If a change needs more than a few lines of CSS, it is probably too much.

## Colour

| Token | Hex | Use |
| --- | --- | --- |
| background | `#faf7ee` | Page background (light cream, set on `body`). |
| `--ink` | `#1d261d` | All text, links and headings. A moss-black, never pure black. |
| `--moss` | `#365536` | The leaf bullets. |
| `--geranium` | `#b13c27` | Palette accent (coral red). Defined, currently unused. |
| `--mustard` | `#a87a0e` | Palette accent (deep mustard). Defined, currently unused. |
| `--amber` | `#8b5a1a` | Palette accent (amber glass). Defined, currently unused. |
| `--bark` | `#5b3f2c` | Palette accent (timber brown). Defined, currently unused. |

- Light theme only. Do not add a dark mode or `prefers-color-scheme` rules.
- Links are the same colour as the text (`--ink`), with the browser's default underline.
- Every palette colour has at least 3:1 contrast on the background (fine for the 40px title); all except `--mustard` pass 4.5:1 for body text. Don't use `--mustard` for small text.
- `index.html` also has classes `.c-moss`, `.c-geranium`, `.c-mustard`, `.c-amber`, `.c-bark` (one per palette colour). They were used to colour the title letter by letter, which is currently switched off.

## Type

Fonts load from Google Fonts in the `<head>`: Fraunces (variable, with the `opsz` and `SOFT` axes) and Geist.

| Element | Font | Size / line height | Notes |
| --- | --- | --- | --- |
| Body, links, lists | Geist | 11pt / 1.4 | Fallback: Verdana, Arial, Helvetica, sans-serif. |
| Page title (`h1.hb-title`) | Fraunces | 40px / 44px, weight 400 | `letter-spacing: -0.01em`, `font-variation-settings: "SOFT" 100, "opsz" 72`. |
| Section headings (`h2.hb-section`) | Fraunces | 24px / 30px, weight 400 | Upright, never italic. `"SOFT" 100, "opsz" 36`. 40px above, 16px below. |

- Geist is the only sans serif. Fraunces is only for the title and section headings.
- Section headings are sentence case: "Selected publications", not "Selected Publications".
- Section headings have no decoration: no leaf, no horizontal line, no italic.

## Layout

- One column, `max-width: 650px`, centred, `margin: 40px auto`, `padding: 0 10px`.
- Images (such as `assets/thought-exchange.webp`) sit inline in the column with `max-width: 100%`.
- The footer is a plain `<hr>` followed by one line of text.

## Leaf bullets

Leaves are used only as list bullets, nowhere else. Every `ul > li` gets an 8px moss leaf instead of a dot:

```css
ul { list-style: none; padding-left: 0; }
li { position: relative; padding-left: 24px; margin-bottom: 8px; }
li::before {
  content: "";
  position: absolute;
  left: 4px;
  top: 6px;
  width: 8px;
  height: 8px;
  background: var(--moss);
  border-radius: 100% 0; /* two opposite corners fully rounded: a lens-shaped leaf */
}
```

## Content conventions

- Voice: first person, plain and friendly ("Hi, I'm Matteo!"). Short sentences, facts first.
- Links to papers, code and profiles are written in brackets: `[ArXiv]`, `[Code]`, `[Poster]`, `[GitHub]`.
- Publication entries, newest first, each a `<p>`:
  ```html
  <p>
    <strong>Paper title exactly as published</strong><br>
    C Ruhdorfer, <u>M Bortoletto</u>, A Bulling<br>
    <em>VENUE YEAR</em> (oral)<br>
    <a href="…" target="_blank">[ArXiv]</a> <a href="…" target="_blank">[Code]</a>
  </p>
  ```
  The owner's name is underlined with `<u>`. Honours go in parentheses after the venue, lowercase: "(oral, top 0.7%)".
- External links open in a new tab (`target="_blank"`).
- Email addresses are obfuscated as `name [dot] surname [at] domain [dot] de`.

## Don't

- Don't add dark mode, gradients, shadows, cards, rounded boxes or animations in CSS.
- Don't add icons, emoji or plant imagery.
- Don't use leaves anywhere except list bullets.
- Don't add a second sans serif or a monospace font.
- Don't restyle `computers.html`; it is intentionally unstyled.
