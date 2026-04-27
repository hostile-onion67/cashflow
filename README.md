# 🚀 Runway Calculator
### *Know when your startup runs out of cash — before it happens.*

A production-grade, mobile-first financial health dashboard for founders. Zero dependencies. Pure HTML/CSS/JavaScript.

**[Live Demo →](#)** &nbsp; **[GitHub →](#)**

---

## Why I Built It This Way

Most runway calculators are glorified spreadsheets — a field, a divide, a number. That's not useful. A founder at 4am, stressed about payroll, doesn't need a number; they need **clarity, context, and a path forward**.

Every design and engineering decision here was made with that person in mind.

---

## Features

### Core
| Feature | Description |
|---|---|
| **Runway Calculation** | `Runway = Total Cash ÷ Monthly Burn` with real-time updates |
| **Visual Status System** | Green (≥6mo) / Yellow (3-6mo) / Red (<3mo) with color psychology |
| **Days to Zero** | Countdown in months, weeks, days + exact zero date |

### Input Flexibility
| Feature | Description |
|---|---|
| **Manual Burn Entry** | Simple single-field entry for quick checks |
| **Expense Breakdown** | Rent · Salaries · Marketing · Tools · Cloud · Misc — auto-calculates burn |
| **Currency Toggle** | ₹ INR / $ USD switching with locale-aware formatting |

### Advanced Analysis
| Feature | Description |
|---|---|
| **Cash Depletion Chart** | Smooth bezier curve showing cash over time with gradient fill, threshold markers, and zero line |
| **Scenario Planner** | Add expected revenue + upcoming funding to see improved runway |
| **Burn Cut Simulator** | Slider to compare "What if I cut burn by X%?" instantly |
| **Insight Messages** | Dynamic feedback: "You're in a safe zone", "Critical: Under 3 months" |
| **Runway Tips** | Personalized, data-driven tips based on expense breakdown and runway health |

### UX & Polish
| Feature | Description |
|---|---|
| **Dark / Light Mode** | Auto-detects system preference, manually toggleable (`Cmd+D`) |
| **Local Storage** | Results auto-saved; persists across browser sessions |
| **Shareable URLs** | Base64-encoded state in URL — share your exact scenario with a co-founder |
| **JSON Export** | Download your runway data as structured JSON |
| **Input Validation** | No negative values, error states with clear messages |
| **Empty State** | Clean UX before inputs — no broken zeroes or NaN |
| **Mobile-First** | Every layout tested at 375px. Readable, tappable, useful. |
| **Keyboard Shortcuts** | `Enter` to calculate · `Cmd+D` to toggle dark mode |

---

## Design Decisions

### Why dark mode as default?
Founders often check financial health late at night. Dark mode reduces eye strain and feels more appropriate for a "mission control" vibe — you're monitoring critical metrics, not filling out a form.

### Why `Space Mono` for numbers?
Monospace fonts make financial numbers more scannable — digits are fixed-width, so changes in value are immediately visible without re-reading. `Syne` for headings adds a modern, tech-forward personality.

### Why the progress bar goes to 24 months?
Research from Y Combinator and First Round Capital shows 18-24 months is considered "excellent" runway. Anchoring the bar at 24 months makes 6-12 months feel appropriately urgent without making it feel hopeless.

### Why color psychology matters
- **Green `#0DCC88`** — calming, permission, growth (safe to proceed)
- **Yellow `#F5A623`** — caution, attention needed (not danger, but act)
- **Red `#FF3B5C`** — urgency, visceral stop (this is an emergency)

The red was specifically chosen to feel *urgent*, not just "warning." The background glow on the result card reinforces the mood at an ambient level.

### Why bezier curves on the chart instead of straight lines?
The cash depletion is effectively linear, but a straight line chart feels harsh and mechanical. A smooth curve with gradient fill communicates the same math while feeling more like a living, breathing thing — appropriate for a financial health tool.

### Why breakdown mode?
Many founders don't know their total monthly burn off the top of their head, but they know what they're paying for rent, salaries, and tools. Breaking it down also surfaces which categories are driving the burn — which directly feeds the Tips section.

---

## Tech Stack

| Choice | Reasoning |
|---|---|
| **Vanilla HTML/CSS/JS** | Zero build step, instant load, no dependency hell. Perfect for a tool that needs to work reliably. |
| **CSS Custom Properties** | Theme switching (dark/light) without JS class toggling chaos. Also makes the color system obvious and maintainable. |
| **Canvas API for chart** | No Chart.js bloat. A custom canvas draw gives pixel-perfect control over gradients, bezier curves, and responsive sizing. |
| **Space Mono + Syne + DM Sans** | Monospace for numbers (scanability), Syne for bold headings (personality), DM Sans for body (readability). |
| **localStorage + URL state** | Two-layer persistence: browser saves for solo use, URL encoding for sharing. No backend needed. |

---

## Runway Health Thresholds

| Runway | Status | Recommended Action |
|---|---|---|
| ≥ 18 months | 🟢 Healthy | Invest in growth, build moats |
| 12–18 months | 🟢 Safe | Start planning next raise |
| 6–12 months | 🟡 Caution | Begin fundraising immediately |
| 3–6 months | 🟡 Warning | Urgent outreach to investors, cut non-essentials |
| < 3 months | 🔴 Critical | Emergency mode — bridge, cut burn, or generate revenue |

---

## Getting Started

```bash
# No build step needed — just open the file
open index.html

# Or serve locally
npx serve .
python3 -m http.server 8080
```

---

## Project Structure

```
runway-calculator/
├── index.html        # Everything — HTML, CSS, JS in one file
└── README.md         # This file
```

The single-file approach was intentional: a financial health tool should be portable, sendable, and deployable anywhere without configuration.

---

## Formula

```
Runway (Months) = Total Cash on Hand ÷ Monthly Burn Rate

Effective Burn   = Monthly Burn − Monthly Revenue
Adjusted Runway  = (Total Cash + Upcoming Funding) ÷ Effective Burn

Days to Zero     = Runway Months × 30.44
Zero Date        = Today + Days to Zero
```

---

## License

MIT — use it, fork it, ship it.

---

*Built for the founder who checks their bank account at 2am wondering if they'll make it.*
