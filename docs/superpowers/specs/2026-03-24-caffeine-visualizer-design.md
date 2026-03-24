# Caffeine Visualizer — Design Spec

A polished, single-page web application that visualizes how caffeine is metabolized over time. Users enter coffee or other caffeine intakes, configure their metabolism profile (including CYP1A2 genotype), and see a real-time chart of caffeine levels in their bloodstream. Available in 9 languages.

## Architecture

### Single File, Namespaced Modules

One `index.html` file containing all HTML, CSS (`<style>`), and JavaScript (`<script>`). Chart.js loaded via CDN.

JavaScript is organized into IIFE-wrapped namespaces:

- `App.i18n` — translation loading, locale detection, DOM binding
- `App.data` — brewing method database, non-coffee sources, caffeine lookup
- `App.metabolism` — Bateman equation, CYP1A2 presets, modifier calculations
- `App.chart` — Chart.js initialization, rendering, updates, theming
- `App.storage` — localStorage read/write, auto-pruning
- `App.ui` — DOM event handlers, form logic, theme toggle, intake list management
- `App.init` — bootstrap: restore state, detect locale, render chart

### External Dependencies

- **Chart.js v4.x** (pinned minor version via cdnjs, e.g. `4.4.x`) — line/time-series chart
  - Also include the `chartjs-adapter-date-fns` adapter (pinned compatible version) for time-scale axes
- No other dependencies

## Data Model

### Caffeine Intake Entry

```
{
  id: string,              // crypto.randomUUID()
  time: string,            // ISO 8601 datetime
  caffeineAmount: number,  // always stored in mg
  inputMethod: 'direct' | 'brew' | 'other',
  brewMethod?: string,     // e.g. 'espresso', 'filter'
  coffeeGrams?: number,    // original weight if entered by brew
  otherSource?: string     // e.g. 'green_tea', 'energy_drink'
}
```

### Brewing Method Database

Caffeine extracted per gram of ground coffee, by brewing method:

| Method | mg per g coffee | Typical dose (g) | Typical caffeine (mg) |
|---|---|---|---|
| Espresso | 10-12 | 7-9 | 63-108 |
| Filter/Drip | 6-8 | 10-12 | 60-96 |
| French Press | 5-7 | 12-15 | 60-105 |
| Cold Brew | 6-8 | 15-20 | 90-160 |
| Moka Pot | 9-11 | 8-10 | 72-110 |
| Instant | 30-40 | 2-3 | 60-120 |

For the calculation, use the midpoint of each range as the default.

### Non-Coffee Sources

| Source | Caffeine (mg) |
|---|---|
| Black tea (240ml) | 47 |
| Green tea (240ml) | 28 |
| Matcha (240ml) | 70 |
| Energy drink (250ml) | 80 |
| Cola (330ml) | 34 |

## Metabolism Model

### Bateman Equation

Simplified two-phase pharmacokinetic model: first-order absorption followed by first-order elimination. The output represents "effective caffeine remaining" in mg — a simplified model, not a true plasma concentration (which would require body weight and volume of distribution). The formula is calibrated so the peak value approaches the original dose, which is appropriate for an educational visualization.

```
C(t) = (dose * k_abs / (k_abs - k_elim)) * (e^(-k_elim * t) - e^(-k_abs * t))
```

Where:
- `k_abs = ln(2) / T_abs` — absorption rate constant
- `k_elim = ln(2) / T_half` — elimination rate constant
- `T_abs` = 0.375h (22.5 min) — absorption half-life. Note: this is the absorption *half-life*, not the time-to-peak. The time-to-peak is a function of both k_abs and k_elim and will be approximately 30-50 minutes depending on the elimination half-life, which matches empirical data.
- `T_half` — elimination half-life, determined by CYP1A2 preset + modifiers
- `t` — time since intake (hours)

For `t < 0` (before intake), `C(t) = 0`.

Multiple intakes are computed independently and summed to produce the total caffeine curve.

### CYP1A2 Genotype Presets

| Preset | Half-life (default) | CYP1A2 Variant | Description |
|---|---|---|---|
| Ultra Fast | 2.75h | *1A/*1A + smoker | Fast genotype with CYP1A2 induction |
| Fast | 3.5h | *1A/*1A | Homozygous fast metabolizer |
| Average | 5h | *1A/*1F | Heterozygous, typical adult |
| Slow | 7h | *1F/*1F | Homozygous slow metabolizer |
| Very Slow | 9h | *1F/*1F + modifiers | Slow genotype compounded by other factors |
| Custom | 5h (initial) | — | Manual slider input, range 2-12h |

Each preset uses a single fixed value (the midpoint of the physiological range) as its default half-life.

Default: Average (5h).

### Modifiers

Applied multiplicatively to the base half-life:

| Modifier | Effect |
|---|---|
| Smoker | ×0.7 (reduces half-life by 30%) |
| Oral contraceptives | ×1.5 (increases half-life by 50%) |
| Pregnancy (3rd trimester) | ×2.0 (doubles half-life) |

Modifiers stack multiplicatively. Example: Slow (*1F/*1F, base 7h) + oral contraceptives = 7 × 1.5 = 10.5h.

**Modifier interaction with presets:** The Smoker modifier is disabled when "Ultra Fast" is selected (since that preset already factors in smoking). All other modifier/preset combinations are valid.

## UI Layout

Single page, top to bottom, max-width container centered:

### 1. Header Bar

- App title with coffee icon
- Language picker dropdown (auto-detected, manually overridable)
- Light/dark theme toggle (sun/moon icon)

### 2. Input Panel

- **Time picker** — defaults to current time
- **Input method toggle** — three modes:
  - **mg** — direct caffeine amount input
  - **Brew** — coffee weight (g) + brewing method dropdown → shows estimated mg
  - **Other** — dropdown of non-coffee sources with pre-filled mg values
- **Add button** — appends to intake list

**Input validation:**
- Caffeine (mg): 1–2000 mg (prevents zero, negative, or absurd values)
- Coffee weight (g): 1–100 g
- Time: any valid time (past or future within the visible chart range)
- Duplicate timestamps are allowed (e.g., two espressos at the same time)

### 3. Intake List

- Each entry: time, source/method description, caffeine amount (mg), delete button
- Sorted by time ascending
- Empty state message when no intakes entered

### 4. Chart

- **Chart.js line chart** with time (X) vs caffeine mg (Y)
- Resolution: 1 data point per minute
- **Main line:** solid amber with gradient fill
- **Individual contributions:** thin dotted lines per intake (toggleable via legend)
- **Reference lines:**
  - 400mg — FDA daily limit (dashed red)
  - 200mg — moderate threshold (dashed yellow, subtle)
- **"Now" marker:** vertical dashed line at current time, updated every minute
- **Intake markers:** dots on curve at intake times
- **Tooltip:** hover shows exact time and mg
- **Time range buttons:** Today, 24h, 36h, 48h (default: "Today")
  - "Today" = midnight of current day through end of day (24:00). If the latest intake's decay extends beyond midnight, auto-extend to show the full tail.
- **"Now" marker** uses `setInterval` (60s) to update position
- Chart re-renders on any intake or metabolism setting change
- **Y-axis**: auto-scales to fit data, with a minimum ceiling of 400mg so the FDA reference line is always visible
- **Performance**: for 36h and 48h ranges, resolution drops to 1 point per 2 minutes to keep rendering smooth on mobile (max ~1440 points per line)

### 5. Metabolism Settings Panel

- **CYP1A2 genotype** — radio buttons for presets (Ultra Fast through Custom)
- **Modifiers** — checkboxes (Smoker, Oral contraceptives, Pregnancy)
- **Custom slider** — visible only when Custom is selected, range 2h-12h, displays current value
- **Info box** — brief explanation of CYP1A2 with "Not sure? Pick Average" guidance

### 6. Footer

- Disclaimer: "For educational purposes. Not medical advice."
- Model description: "Based on Bateman equation with first-order absorption and elimination kinetics."

## Theming

### CSS Custom Properties

All colors defined as CSS custom properties on `:root`, switched via `data-theme` attribute on `<html>`.

### Dark Theme (default)

| Property | Value |
|---|---|
| Background | `#0f0f1a` |
| Card background | `#1a1a2e` |
| Input background | `#252540` |
| Accent | `#c0935a` (warm amber) |
| Text | `#e8e8e8` |
| Muted text | `#888888` |
| Border | `#333333` |

### Light Theme

| Property | Value |
|---|---|
| Background | `#f5f2ed` |
| Card background | `#ffffff` |
| Input background | `#f0ede6` |
| Accent | `#c0935a` (same amber) |
| Text | `#2a2a2a` |
| Muted text | `#666666` |
| Border | `#d4d0c8` |

### Toggle Behavior

1. Check localStorage `caffeine-theme`
2. If not set, check `prefers-color-scheme` media query
3. Default to dark
4. Toggle saves to localStorage immediately

Chart.js colors (grid, labels, tooltip) read from CSS custom properties and update on theme change.

## Internationalization

### Supported Languages

| Code | Language |
|---|---|
| `en` | English |
| `es` | Spanish |
| `fr` | French |
| `it` | Italian |
| `de` | German |
| `pt-PT` | Portuguese (Portugal) |
| `pt-BR` | Portuguese (Brazil) |
| `zh` | Chinese (Simplified) |
| `ja` | Japanese |

### Implementation

- Single `TRANSLATIONS` object keyed by locale code
- Each locale contains all UI strings organized by section (header, input, intake, chart, metabolism, footer)
- DOM elements use `data-i18n="section.key"` attributes
- `data-i18n-placeholder` and `data-i18n-title` for input placeholders and tooltips
- `App.i18n.apply()` walks all `[data-i18n]` elements and sets `textContent`

### Locale Detection

1. Read localStorage `caffeine-locale`
2. If not set, read `navigator.language`
3. Match to closest supported locale:
   - Exact match first (e.g., `pt-BR`)
   - Language prefix match (e.g., `es-MX` → `es`)
   - Bare `pt` → `pt-BR` (more Portuguese speakers are Brazilian; Portugal users typically report `pt-PT`)
4. Fallback to `en`

### What Gets Translated

- All UI labels, buttons, headings
- Input placeholders
- Brewing method names and non-coffee source names
- CYP1A2 preset descriptions and modifier labels
- Chart axis labels, reference line labels
- Time range button labels
- Footer text and disclaimers
- Info/help text

## LocalStorage Persistence

### Keys

| Key | Value |
|---|---|
| `caffeine-intakes` | JSON array of intake entries |
| `caffeine-metabolism` | JSON: `{ preset, modifiers, customHalfLife }` |
| `caffeine-theme` | `"light"` or `"dark"` |
| `caffeine-locale` | locale code string |

### Behavior

- Auto-save on every change (no save button)
- Restore all state on page load
- Intakes older than 48 hours are pruned on load (intentional — they have fully decayed and are no longer visible on any chart view)
- **localStorage unavailable** (e.g., private browsing): app works normally, just without persistence. All localStorage calls wrapped in try/catch — silent fallback, no error shown to user.

## Responsive Design

### Breakpoints

- **Desktop** (>768px): horizontal layout for input fields, side-by-side metabolism settings
- **Mobile** (≤768px): single column, all sections stacked vertically

### Mobile Adaptations

- Input panel fields stack vertically
- Intake list entries use compact layout
- Chart takes full width, slightly taller
- Metabolism genotype and modifiers stack vertically
- Header remains horizontal (title left, controls right)
- No horizontal scrolling
