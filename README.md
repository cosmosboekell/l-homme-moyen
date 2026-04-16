# l'homme moyen — The Statistical Self

> *"Society isolates everyone, the better to dominate them, divides everything up to weaken it. It reigns over the units, over numerical figures agglomerated like grains of wheat in a pile."*
> — Balzac, *Le curé de village*, 1841

A scrollytelling data essay exploring how statistics shifted from a consciously political social science to a neutral mathematical tool — and what that erasure costs us today.

**[→ View the site](https://[your-username].github.io/[your-repo])**

---

## What This Is

This project sits at the intersection of two things:

1. **A data analysis notebook** (`08_distributions.ipynb`) that uses PMF, CDF, and KDE to explore distributions of income, age, and education in the U.S. General Social Survey (GSS)
2. **A reading** of Gigerenzer et al., *The Empire of Chance* (1989), §2–2.2 — tracing how Quetelet's *l'homme moyen* (the average man) became the foundation of statistics as a discipline, and how that political origin was later laundered into pure mathematics

The website asks: **what happens when you run the same code Quetelet ran in 1831, but in Python, in 2026?**

---

## The Argument

In 1831, Adolphe Quetelet invented the "average man" as a deliberate act of governance. Real individuals were too messy to govern; the aggregate was legible. Statistics was a social science — it knew what it was doing and why.

After 1900, Karl Pearson and R. A. Fisher stripped statistics of its social origins and turned it into applied mathematics. A neutral method. A universal tool. The political choice embedded in the average — *whose* average, *what* to measure, *why* deviation is "error" — became invisible.

The same logic now runs in credit scores, recidivism algorithms, BMI calculators, and large language models. The individual is still erased. The budget of crime is still paid. But we no longer argue about whether we should be doing this, because it's just math.

---

## Site Structure

| Chapter | Content |
|---|---|
| **Hero** | Animated particle field, Balzac epigraph |
| **Ch. 1 — L'homme moyen** | Interactive animation: 220 individual dots → histogram → bell curve. Watch the person disappear. |
| **Ch. 2 — The Bell Curve's Travels** | One curve, five eras. Click through: telescope errors (1809) → chest sizes (1835) → criminal propensity (1840s) → IQ (1904) → credit score (1989). Same equation, different politics. |
| **Ch. 3 — The Erasure** | Animated timeline: statistics moves from social science to physics to biology to pure mathematics to algorithms. |
| **Ch. 4 — What the GSS Measures** | Scrollytelling: sticky income CDF chart updates across 5 steps — the curve, the median, the mean (above the 65th percentile), the normal overlay, the divergence that *is* inequality. |
| **Ch. 5 — The Algorithmic Average Man** | BMI, credit scores, COMPAS, LLMs — each mapped back to Quetelet's original logic. |
| **Coda — Where Do You Fall?** | Slide to your income. See your percentile. Read what the mean says about you vs. what the distribution says. |

---

## Tech Stack

- **Vanilla HTML/CSS/JS** — single `index.html`, no build step
- **[D3.js v7](https://d3js.org)** — all charts and animations
- **Google Fonts** — Playfair Display (serif) + Inter (sans)
- **Intersection Observer API** — scroll-triggered animations and scrollytelling
- Income data simulated to match published GSS REALINC statistics (lognormal, median ≈ $29,500, mean ≈ $47,000, 1986 USD)

---

## Data & Sources

| Source | Use |
|---|---|
| General Social Survey (NORC, U. Chicago) | Income, age, education distributions |
| `08_distributions.ipynb` | Python analysis (PMF, CDF, KDE) that the site visualizes |
| Gigerenzer, Gerd et al. *The Empire of Chance: How Probability Changed Science and Everyday Life.* Cambridge UP, 1989. §2–2.2, pp. 37–45, 68–69. | Primary theoretical framework |
| Quetelet, Adolphe. *Sur l'homme et le développement de ses facultés.* 1835. | Historical primary source |

---

## Running Locally

No server required — just open the file:

```bash
open index.html
# or
python3 -m http.server 8000   # then visit localhost:8000
```

---

## Publishing to GitHub Pages

1. Push this folder (or repo) to GitHub
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)` folder
4. Your site will be live at `https://[username].github.io/[repo-name]`

---

## Course Context

**HIPS 18504** — Science, Culture, and Society
Spring 2026 · Week 4 · Vibe Coding

The assignment asked us to connect a data analysis exercise (distributions in Python) with Gigerenzer's history of statistical thinking. This site is that connection made interactive.

---

*Built with D3.js. Inspired by the gap between the normal curve and the data it can't contain.*
