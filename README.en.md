# Visual Math

<p align="right">
  <a href="README.md">
    <img src="https://img.shields.io/badge/Russian%20version-README-blue?style=for-the-badge" alt="Russian version">
  </a>
</p>

Interactive math trainers for students of the Russian Foreign Trade Academy (VAVT): graphs you can transform by hand, problems solved step by step, and a built-in glossary that explains concepts both intuitively and rigorously.

**Open online:** [Visual Math — trainers for VAVT students](https://musalimov.github.io/VAVT-Math/)

| | App | What's inside |
|---|---|---|
| ![](screenshots/linear-algebra.png) | [**Linear Algebra**](https://musalimov.github.io/VAVT-Math/linear-algebra.html) | Matrices as transformations of the plane and space, determinant, eigenvectors, rank, 2D and 3D |
| ![](screenshots/integrals.png) | [**Integrals**](https://musalimov.github.io/VAVT-Math/integrals.html) | Step-by-step solution of any integral (substitution, by parts, partial fractions, trigonometric), definite, indefinite and improper integrals, Riemann sums |
| ![](screenshots/optimization.png) | [**Optimization Methods**](https://musalimov.github.io/VAVT-Math/optimization.html) | Graphical method, dual problem, complementary slackness, simplex tableaus, all optimal solutions, shadow prices and sensitivity; “as in the seminar” mode |
| ![](screenshots/probability.png) | [**Probability Theory**](https://musalimov.github.io/VAVT-Math/probability.html) | All 9 chapters of the VAVT problem book: combinatorics, classical probability, addition and multiplication rules, Bayes, Bernoulli and de Moivre–Laplace, discrete, bivariate and continuous random variables, normal distribution |
| ![](screenshots/microeconomics.png) | [**Microeconomics**](https://musalimov.github.io/VAVT-Math/microeconomics.html) | Based on Seryakov's textbook (VAVT), drawing on Mankiw and Pindyck–Rubinfeld: PPF, supply and demand (tax, subsidy, price ceiling and floor, quota), elasticity, consumer choice (Hicks and Slutsky effects), production and isoquants, costs, perfect competition, monopoly and price discrimination, monopolistic competition, oligopoly and HHI, labor market and monopsony, capital and discounting, externalities and public goods |
| ![](screenshots/macroeconomics.png) | [**Macroeconomics**](https://musalimov.github.io/VAVT-Math/macroeconomics.html) | Based on Mankiw's *Macroeconomics*: GDP, deflator and CPI, natural unemployment and Okun's law, loanable funds market, quantity theory and money multiplier, small open economy, Solow model and the Golden Rule, Keynesian cross, IS–LM, Mundell–Fleming, AD–AS, Phillips curve |
| ![](screenshots/game-theory.png) | [**Game Theory**](https://musalimov.github.io/VAVT-Math/game-theory.html) | 14 game types in five sections: matrix, continuous and Bayesian games, Cournot, Stackelberg, Bertrand, Hotelling, game trees and backward induction, repeated and evolutionary games, bargaining problem, core, Shapley value and prenucleolus, power indices, Gale–Shapley, auctions, Braess's paradox |

## How to use

- **Online** — follow the link above; nothing to install, works on phones too.
- **Offline** — open the trainer you need, save the page (`Ctrl+S` / “Save as”) and open the file with a double click in any browser. Without internet, system fonts replace the web fonts; everything else works.

Settings, panel order and “read” marks in the glossary are stored only in your browser. No accounts, no analytics.

The interface is available in Russian and English.

## Sources

The trainers follow the notation and methods of the VAVT courses, so your solutions match what is expected in seminars. Problem numbers and short statements are given for convenience; full statements are in the original textbooks.

- **Linear Algebra** — the visual approach of 3Blue1Brown's [Essence of linear algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) video series (Grant Sanderson).
- **Optimization Methods** — D. D. Kiselev, *Selected Lectures on Optimization Methods* (VAVT, 2020), and seminar materials.
- **Probability Theory** — A. A. Basistov et al., *Probability Theory. Guidelines and Problem Book* (VAVT, 2014). As in the problem book, Φ(x) is the CDF of N(0; 1), i.e. the integral from −∞. If your course uses Φ₀(x) (the Laplace function from 0), switch to it with the toggle. Answers are checked against the problem book.
- **Microeconomics** — S. G. Seryakov, *Microeconomics* (VAVT, 2010); additionally, textbooks by N. G. Mankiw and R. Pindyck & D. Rubinfeld.
- **Macroeconomics** — N. G. Mankiw, *Macroeconomics*; chapter and table numbers in the examples refer to it.
- **Game Theory** — chapters 6–9 of D. D. Kiselev's textbook (Nash equilibrium, bargaining problem, cooperative games, auctions) plus standard course topics.

The trainers are an unofficial supplement to the courses and do not replace the textbooks. Rights to the textbooks and problems belong to their authors. Titles of Russian textbooks are translated for reference; the originals are in Russian.

## How it works

Each student-facing app is a single self-contained HTML file: markup, styles and JavaScript, no frameworks. The only external dependency is Google Fonts.

Student files are built from `src/` with `npm run build` into `dist/`; GitHub Actions publishes it to Pages under the same URLs as before.

UI state is exposed as `<body>` attributes: in every trainer — `data-drawer` (`none` · `gloss` · `keys` · `settings`) and `data-rec` (`idle` · `recording`); in Linear Algebra also `data-anim` (`idle` · `playing` · `queued` · `scrub`), `data-gesture`, `data-mode`, `data-shape`. Toggles report their state via `aria-pressed`. These attributes are handy for styling and automated tests.

## Development

Requires Node ≥ 20. Building and testing need no dependencies; Playwright is only needed for visual comparison (`npm run e2e`).

```
npm run build        # dist/ — one self-contained HTML per trainer
npm run watch        # rebuild on every change in src/
npm test             # node --test: math, solvers, settings, builder
npm ci && npx playwright install chromium
npm run e2e          # compare dist/ with the reference: all example texts and screenshots
npm run e2e -- integrals   # only the listed trainers
```

### Structure

```
src/
  shared/            shared by all trainers (no frameworks)
    i18n.js          current language: langFrom(() => P.lang), lang()
    format.js        numbers: fmt, fN, fNsci (m·10ᵏ), decimal comma in Russian
    prefs.js         settings: schema 2, migration from schema 1, backup in -bak
    state.js         pub(): UI state in <body data-*>
    dom.js           $, clone, setOn (.on class + aria-pressed)
    toast.js  drawers.js  panels.js  glossary.js  keys.js  settings.js
    home.js          “← home” arrow: ./ on the site, site URL for a local file
    export.js        PNG, copy, video (if the trainer wants it)
    esc.js           escaping user text for HTML
    econ/            shared by macro, micro, game theory and probability
      app.js         createEconApp(…) skeleton: section, input, recompute, canvas, startup
      curves.js      macro and micro curves: dragging, shocks, “factors and shifts”
      expr-xy.js     parsing expressions in x, y;  txb.js — shared texts
  math/              pure math, no DOM — tested in Node
    fractions.js     exact BigInt fractions;  simplex.js — simplex method
    linalg.js        2×2 and 3×3 matrices: det, inv, kernel, eigenvalues
    expr/            expressions in x: parsing, simplification, printing, derivative,
                     numeric and symbolic integration, limits
  apps/<trainer>/
    index.html       page skeleton (includes ./app.css and ./app.js)
    app.js           UI: scene, drawing, own handlers
    app.css
    solvers/         solvers: input → result + steps, no DOM
    content/         texts (tx.js), glossary (glossary.js), examples, shortcuts
tests/
  *.test.mjs         node --test
  golden/*.json      reference solver outputs (captured by capture.mjs)
  e2e/compare.mjs    build vs reference; references in tests/e2e/refs.json
build.mjs            builder: ES modules → one <script>, CSS → <style>
```

Sources are plain ES modules (`import` / `export`). Browsers won't load them from `file://`, so students get the built file, where each module lives in its own scope. Supported syntax is described at the top of `build.mjs` (one declaration per `export const`, no `export let` or `export default`).

### How to add…

**A problem (example) to a section.** Add a line to `PRE` of the section (`src/apps/<trainer>/content/topics.js` or `examples.js`): id, input, captions in both languages. Then capture the reference: `node tests/golden/capture.mjs <trainer>` — and make sure `npm test` passes.

**A section to an economics trainer.** In `content/topics.js` — the section in `TOPICS` and its input form in `FORMS`; in `solvers/compute.js` — `COMP[section](input) → result` (input errors — `throw { msg }` with the text in `content/tx.js`); in `solvers/steps.js` — `SOLVE[section](result, input) → { ans, st }`; drawing — in `app.js`. The skeleton (`createEconApp`) picks up the section automatically.

**A glossary term.** `content/glossary.js`: an entry in `TERMS` (ru, en), optionally a formal tab in `FORMAL`, “see also” in `REL`, a demo in `DEMOS`.

**A new trainer.** Folder `src/apps/<name>/` with `index.html`, `app.css`, `app.js`; take the shell from `src/shared` (following any existing trainer), economics ones via `createEconApp`. The builder finds the folder itself; add a link on the landing page (`src/apps/index`) and to the table above.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the rules.

## Bugs and ideas

If you find a wrong answer or a typo, open an [Issue](https://github.com/Musalimov/VAVT-Math/issues): name the app, section and input data (a screenshot is easiest).

## License

[MIT](LICENSE) — free to use and modify, provided attribution is kept.
