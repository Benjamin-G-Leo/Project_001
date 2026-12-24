<div align="center">

<img src="docs/icon.svg" width="88" alt="A feasible region with its best point marked">

# LPP Solver

**Solve two-variable linear programming problems in your browser,<br>and see the answer on a graph.**

![JavaScript](https://img.shields.io/badge/JavaScript-no_build_step-F7DF1E?logo=javascript&logoColor=black)
![Method](https://img.shields.io/badge/Method-Two--Phase_Simplex-1D7AFC)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?logo=chartdotjs&logoColor=white)
[![License: all rights reserved](https://img.shields.io/badge/License-All_rights_reserved-6B7280)](LICENSE)

[**Open the solver**](https://benjamin-g-leo.github.io/Project_001/) · [**Try an example**](#try-an-example) · [**How it works**](#how-it-works) · [**The logic**](#the-logic) · [**Run it**](#run-it)

<a href="https://benjamin-g-leo.github.io/Project_001/"><img src="docs/screenshots/solution.jpg" width="820" alt="A solved problem: X = 2, Y = 6, Z = 36, with the feasible region shaded and the best point marked"></a>

</div>

---

## About

Linear programming finds the best way to share limited resources, such as how much of two products to make with the time
and material you have. This tool takes the goal and the limits, finds the best answer and draws it.

- **Maximise or minimise** `Z = c₁X + c₂Y`
- **Any mix of constraints:** `≤`, `≥` and `=`
- **Tells you when there's no answer,** either because the limits conflict (*infeasible*) or because the goal can grow
  forever (*unbounded*)
- **Shows its result:** the feasible region is shaded and the best point is marked

## Try an example

Maximise `Z = 3X + 5Y`, subject to:

| X | Y | | Limit |
|---|---|---|---|
| 1 | 0 | ≤ | 4 |
| 0 | 2 | ≤ | 12 |
| 3 | 2 | ≤ | 18 |

Enter the numbers, using **Add Constraint** for each new row, then click **Solve LPP**. The answer is
**X = 2, Y = 6, Z = 36**, as in the screenshot above.

## How it works

```mermaid
flowchart LR
  A["Goal and<br/>constraints"] --> B["Phase 1<br/>find a valid start"]
  B -->|"none exists"| X["Infeasible"]
  B --> C["Phase 2<br/>improve step by step"]
  C -->|"no limit"| U["Unbounded"]
  C --> D["Best X, Y, Z<br/>and graph"]
```

It uses the **Two-Phase Simplex Method**. `≥` and `=` constraints have no obvious starting point, so Phase 1 adds
temporary "artificial" variables and drives them to zero. If it can't, the problem has no solution. Phase 2 then moves from
corner to corner until the goal can't improve.

**Limits:** two variables, X and Y, both zero or more.

## The logic

1. **Read the form.** The numbers become a goal and a list of constraints.
2. **Make every constraint an equation.** `≤` gets a *slack* variable for what's left over. `≥` gets a *surplus* variable and
   an artificial one. `=` gets an artificial one. To minimise, the goal's signs are flipped.
3. **Pivot.** The solver picks the variable that improves the goal most, then finds the constraint that limits it first
   (the smallest ratio). It swaps the two and repeats until nothing improves.
4. **Check the result.** If nothing limits a variable, the problem is unbounded. If Phase 1 can't remove the artificial
   variables, it's infeasible.
5. **Draw it.** Every pair of lines is crossed to find the corners. Corners that break a constraint are dropped, and the rest
   form the shaded region.

**Why corners?** The best answer to a linear problem, when there is one, is always found at a corner of the region. The solver
only has to visit corners, not every point.

## Why these tools

| Technology | What it does here | Why it fits |
|---|---|---|
| **JavaScript** | The solver and the form | Runs in the browser, so there's nothing to install and no server to pay for |
| **Two-Phase Simplex** | Finds the answer | Handles `≤`, `≥` and `=`, and detects problems with no answer |
| **Chart.js** | Draws the graph | Lines, a shaded area and points without writing chart code |
| **Tailwind CSS** | Styling | Loads from a link, with no build step |
| **GitHub Pages** | Hosting | Free hosting for a plain HTML file |

## Run it

```bash
git clone https://github.com/Benjamin-G-Leo/Project_001.git
cd Project_001
open index.html
```

`open` is for macOS; on other systems, double-click `index.html`. There's nothing to install, but Tailwind CSS and Chart.js
load from the internet.

**Tests** (needs Node.js): `node test_simplex.js` runs five solver checks.

## What each file does

| File | What it does |
|---|---|
| [`index.html`](index.html) | The page, the styles, the solver (`runSimplex` and `solveSimplex`), the form handling and the graph (`plotGraph`) |
| [`test_simplex.js`](test_simplex.js) | Five solver tests. It has its own copy of the solver, so change both together. |
| [`todo.md`](todo.md) | The original build plan |
| [`.nojekyll`](.nojekyll) | Tells GitHub Pages to serve the files as they are |

**Publishing:** the live site is built from the `gh-pages` branch, so update it as well as `main`:
`git push origin main:gh-pages`.

## License

**All rights reserved.** You're welcome to read the code, but you may not copy, reuse, modify or deploy it without written
permission. See [LICENSE](LICENSE).

---

<sub>Built by [Ben Gary Leo](https://github.com/Benjamin-G-Leo) · [More projects](https://personal-website-ben-c6ea.vercel.app)</sub>
