# vx-latex-theme

LaTeX-inspired light and dark themes for [VNote](https://github.com/vnotex/vnote).

![LaTeX Light Preview](preview.png)

## Themes Included

- **LaTeX Light** (`latex-light`): Paper-and-ink light theme with serif body text, a capped measure, weight-led headings, and booktabs-style tables.
- **LaTeX Dark** (`latex-dark`): Dark counterpart to LaTeX Light with matching typography and layout.

## Installation

### Remote Installation (Recommended)

In VNote:

1. Open **Settings → Appearance → Theme**.
2. Click **Add**.
3. Select **Remote**, choose **GitHub**, and enter:
   ```
   vnotex/vx-latex-theme
   ```
4. Confirm to download and install both `latex-light` and `latex-dark`.

To update later, select a theme from this repository and click **Update** in the Theme settings page.

### Manual Installation

Download or clone this repository and copy the `latex-light` and `latex-dark` folders into your VNote configuration `themes` directory, then restart VNote or refresh themes.

## Fonts

No fonts are bundled. The stylesheets prefer **Latin Modern Roman** / **Latin Modern Mono** and fall back through Times / Georgia / `serif` and Consolas / `monospace`. Installing [Latin Modern](https://www.gust.org.pl/projects/e-foundry/latin-modern) — and, for Chinese text, Noto Serif CJK or Source Han Serif — gives the intended look.

## Attribution & License

Originally authored as built-in themes for [VNote](https://github.com/vnotex/vnote) and extracted into a standalone remote theme pack.

The *visual language* of these themes is inspired by [typora-latex-theme](https://github.com/Keldos-Li/typora-latex-theme). Every file in this repository was authored natively against VNote's palette-token model and QtWebEngine viewer DOM; no upstream code, stylesheets, or assets were copied.

Licensed under the [GNU Lesser General Public License v3.0 (LGPL-3.0)](LICENSE).
