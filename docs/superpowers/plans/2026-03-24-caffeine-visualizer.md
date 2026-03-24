# Caffeine Visualizer Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a single-file HTML/JS app that visualizes caffeine metabolism over time with CYP1A2 genotype support, i18n (9 languages), and light/dark theming.

**Architecture:** One `index.html` with IIFE-namespaced modules (`App.i18n`, `App.data`, `App.metabolism`, `App.chart`, `App.storage`, `App.ui`, `App.init`). Chart.js v4.x via CDN for the time-series chart. All CSS via custom properties for theming.

**Tech Stack:** HTML5, vanilla JS (ES2020+), CSS custom properties, Chart.js v4.x + chartjs-adapter-date-fns (CDN)

**Spec:** `docs/superpowers/specs/2026-03-24-caffeine-visualizer-design.md`

---

### Testing Strategy

Since this is a single HTML file with no build step, we use a lightweight approach:
- **`test.html`** — a separate test page that loads `index.html` in an iframe and runs assertions against `App.*` namespaces via `iframe.contentWindow.App`
- Tests validate the pure logic modules (`App.data`, `App.metabolism`, `App.storage`, `App.i18n`) which have no DOM dependencies beyond the namespace pattern
- Manual verification for visual/chart behavior
- `test.html` is opened in a browser; test results display on the page (green/red)

---

### Task 1: HTML Skeleton + CSS Theming

**Files:**
- Create: `index.html`

- [ ] **Step 1: Create `index.html` with base HTML structure**

Write the full HTML skeleton: `<!DOCTYPE html>`, `<head>` with meta tags (charset, viewport), `<title>`, CDN links for Chart.js v4.4.7 and chartjs-adapter-date-fns v3.0.0. The `<body>` contains empty section containers with IDs:

```html
<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Caffeine Visualizer</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.7/chart.umd.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/chartjs-adapter-date-fns/3.0.0/chartjs-adapter-date-fns.bundle.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/chartjs-plugin-annotation/3.1.0/chartjs-plugin-annotation.min.js"></script>
  <style>/* CSS goes here */</style>
</head>
<body>
  <header id="app-header"></header>
  <main>
    <section id="input-panel"></section>
    <section id="intake-list"></section>
    <section id="chart-panel"></section>
    <section id="metabolism-panel"></section>
  </main>
  <footer id="app-footer"></footer>
  <script>/* JS goes here */</script>
</body>
</html>
```

- [ ] **Step 2: Add CSS custom properties and theming**

Inside `<style>`, define all CSS custom properties for dark and light themes on `[data-theme="dark"]` and `[data-theme="light"]` selectors. Include:

```css
[data-theme="dark"] {
  --bg: #0f0f1a;
  --bg-card: #1a1a2e;
  --bg-input: #252540;
  --accent: #c0935a;
  --text: #e8e8e8;
  --text-muted: #888888;
  --border: #333333;
}
[data-theme="light"] {
  --bg: #f5f2ed;
  --bg-card: #ffffff;
  --bg-input: #f0ede6;
  --accent: #c0935a;
  --text: #2a2a2a;
  --text-muted: #666666;
  --border: #d4d0c8;
}
```

Add base styles: `body` (font-family, background, color, margin), `.container` (max-width 720px, centered), `.card` (background, border, border-radius, padding), form elements (inputs, selects, buttons using CSS vars), responsive breakpoint at 768px.

- [ ] **Step 3: Add the Header HTML**

Inside `#app-header`, add: app title (`<h1>` with coffee emoji ☕), language picker `<select id="lang-picker">` with all 9 locale options, and theme toggle `<button id="theme-toggle">`. Style the header as a flex row with space-between.

- [ ] **Step 4: Add the Input Panel HTML**

Inside `#input-panel`, add the form:
- Datetime input: `<input type="datetime-local" id="intake-time">` (defaults to current date/time, allows logging intakes from previous days for 48h view)
- Input method toggle: three `<button>` elements with class `.method-btn` and `data-method="direct|brew|other"`
- Direct mode: `<input type="number" id="caffeine-mg" min="1" max="2000" placeholder="mg">`
- Brew mode (hidden by default): `<input type="number" id="coffee-grams" min="1" max="100">` + `<select id="brew-method">` with 6 options + `<span id="estimated-mg">`
- Other mode (hidden by default): `<select id="other-source">` with 5 options
- Add button: `<button id="add-intake">`

All labels and buttons get `data-i18n` attributes for translation.

- [ ] **Step 5: Add the Intake List HTML**

Inside `#intake-list`, add:
- Heading with `data-i18n="intake.title"`
- `<div id="intake-entries">` — container where entries will be rendered dynamically
- Empty state: `<p id="intake-empty" data-i18n="intake.empty">`

- [ ] **Step 6: Add the Chart Panel HTML**

Inside `#chart-panel`, add:
- Heading with `data-i18n="chart.title"`
- Time range buttons: `<div id="time-range-buttons">` with 4 buttons (Today, 24h, 36h, 48h), each with `data-range` attribute
- `<canvas id="caffeine-chart"></canvas>`

- [ ] **Step 7: Add the Metabolism Settings HTML**

Inside `#metabolism-panel`, add:
- Heading with `data-i18n="metabolism.title"`
- CYP1A2 preset radio buttons: 6 `<label>` elements each containing `<input type="radio" name="cyp-preset" value="ultra-fast|fast|average|slow|very-slow|custom">`
- Modifier checkboxes: 3 `<label>` elements with `<input type="checkbox" id="mod-smoker|mod-contraceptives|mod-pregnancy">`
- Custom slider (hidden by default): `<input type="range" id="custom-half-life" min="2" max="12" step="0.5" value="5">` + `<span id="custom-half-life-display">`
- Info box: `<p>` with CYP1A2 explanation, `data-i18n="metabolism.info"`

All labels get `data-i18n` attributes.

- [ ] **Step 8: Add the Footer HTML**

Inside `#app-footer`, add two `<p>` elements with `data-i18n="footer.disclaimer"` and `data-i18n="footer.model"`.

- [ ] **Step 9: Open in browser and verify**

Open `index.html` in a browser. Verify:
- Dark theme renders with correct colors
- All sections are visible and laid out top-to-bottom
- Form elements are visible and styled
- Responsive: at <768px, elements stack vertically
- No console errors

- [ ] **Step 10: Commit**

```bash
git add index.html
git commit -m "feat: add HTML skeleton with CSS theming (dark/light)"
```

---

### Task 2: Data Module + Metabolism Engine

**Files:**
- Modify: `index.html` (add JS inside `<script>`)
- Create: `test.html`

- [ ] **Step 1: Create `test.html` test harness**

Create `test.html` — a standalone test page. It loads `index.html` in a hidden iframe, waits for load, then accesses `iframe.contentWindow.App` to run assertions. Structure:

```html
<!DOCTYPE html>
<html><head><title>Tests</title>
<style>
  body { font-family: monospace; padding: 20px; }
  .pass { color: green; } .fail { color: red; font-weight: bold; }
  .suite { margin: 10px 0; font-weight: bold; }
</style></head>
<body>
<h1>Caffeine Visualizer Tests</h1>
<div id="results"></div>
<iframe id="app" src="index.html" style="display:none"></iframe>
<script>
const results = document.getElementById('results');
let passed = 0, failed = 0;

function assert(name, condition, detail) {
  if (condition) { passed++; log(name, 'pass'); }
  else { failed++; log(name, 'fail', detail); }
}
function assertApprox(name, actual, expected, tolerance) {
  const ok = Math.abs(actual - expected) <= tolerance;
  assert(name, ok, `expected ~${expected}, got ${actual}`);
}
function suite(name) { const d = document.createElement('div'); d.className = 'suite'; d.textContent = name; results.appendChild(d); }
function log(name, status, detail) {
  const d = document.createElement('div');
  d.className = status;
  d.textContent = `${status === 'pass' ? '✓' : '✗'} ${name}${detail ? ' — ' + detail : ''}`;
  results.appendChild(d);
}
function summary() {
  const d = document.createElement('div');
  d.style.marginTop = '20px'; d.style.fontWeight = 'bold';
  d.textContent = `${passed} passed, ${failed} failed`;
  d.className = failed ? 'fail' : 'pass';
  results.appendChild(d);
}

document.getElementById('app').addEventListener('load', () => {
  const App = document.getElementById('app').contentWindow.App;
  runTests(App);
});

function runTests(App) {
  // Tests will be added in subsequent steps
  summary();
}
</script></body></html>
```

- [ ] **Step 2: Write tests for `App.data`**

Add inside `runTests()`:

```javascript
suite('App.data — Brewing Methods');
assert('has 6 brewing methods', Object.keys(App.data.brewingMethods).length === 6);
assert('espresso mg/g is 11', App.data.brewingMethods.espresso.mgPerGram === 11);
assert('instant mg/g is 35', App.data.brewingMethods.instant.mgPerGram === 35);
assert('espresso typical dose is 8g', App.data.brewingMethods.espresso.typicalDose === 8);

suite('App.data — Non-Coffee Sources');
assert('has 5 sources', Object.keys(App.data.otherSources).length === 5);
assert('green tea is 28mg', App.data.otherSources.green_tea.caffeine === 28);
assert('energy drink is 80mg', App.data.otherSources.energy_drink.caffeine === 80);

suite('App.data — Caffeine Calculation');
assertApprox('espresso 14g = 154mg', App.data.calculateCaffeine('espresso', 14), 154, 0.1);
assertApprox('filter 12g = 84mg', App.data.calculateCaffeine('filter', 12), 84, 0.1);
```

- [ ] **Step 3: Implement `App.data` module**

Add inside `<script>` in `index.html`:

```javascript
var App = App || {};

App.data = (function() {
  const brewingMethods = {
    espresso:     { mgPerGram: 11, typicalDose: 8 },
    filter:       { mgPerGram: 7,  typicalDose: 11 },
    french_press: { mgPerGram: 6,  typicalDose: 13.5 },
    cold_brew:    { mgPerGram: 7,  typicalDose: 17.5 },
    moka_pot:     { mgPerGram: 10, typicalDose: 9 },
    instant:      { mgPerGram: 35, typicalDose: 2.5 }
  };

  const otherSources = {
    black_tea:    { caffeine: 47 },
    green_tea:    { caffeine: 28 },
    matcha:       { caffeine: 70 },
    energy_drink: { caffeine: 80 },
    cola:         { caffeine: 34 }
  };

  function calculateCaffeine(method, grams) {
    return brewingMethods[method].mgPerGram * grams;
  }

  return { brewingMethods, otherSources, calculateCaffeine };
})();
```

- [ ] **Step 4: Write tests for `App.metabolism`**

Add inside `runTests()`:

```javascript
suite('App.metabolism — Presets');
assert('has 6 presets', Object.keys(App.metabolism.presets).length === 6);
assert('average half-life is 5', App.metabolism.presets.average.halfLife === 5);
assert('slow half-life is 7', App.metabolism.presets.slow.halfLife === 7);

suite('App.metabolism — Effective Half-Life');
assertApprox('average no modifiers = 5h', App.metabolism.getEffectiveHalfLife('average', {}), 5, 0.01);
assertApprox('slow + contraceptives = 10.5h', App.metabolism.getEffectiveHalfLife('slow', { contraceptives: true }), 10.5, 0.01);
assertApprox('fast + smoker = 2.45h', App.metabolism.getEffectiveHalfLife('fast', { smoker: true }), 2.45, 0.01);
assert('ultra-fast ignores smoker', App.metabolism.getEffectiveHalfLife('ultra-fast', { smoker: true }) === 2.75);

suite('App.metabolism — Bateman Equation');
// At t=0, caffeine should be 0 (not yet absorbed)
assertApprox('C(0) = 0', App.metabolism.caffeineAt(100, 0, 5), 0, 0.1);
// At t<0, caffeine should be 0
assertApprox('C(-1) = 0', App.metabolism.caffeineAt(100, -1, 5), 0, 0.01);
// Peak should be near dose (within 10%)
const peak = App.metabolism.findPeak(100, 5);
assertApprox('peak near 100mg for 100mg dose', peak.value, 100, 10);
assertApprox('peak around 0.5-0.8h', peak.time, 0.65, 0.25);
// After 5 half-lives (~25h for average), should be near 0
assertApprox('C(25h) near 0', App.metabolism.caffeineAt(100, 25, 5), 0, 5);
// Half-life check: at the half-life time after peak, value should be ~half of peak
const atHalfLife = App.metabolism.caffeineAt(100, peak.time + 5, 5);
assertApprox('at peak+halfLife, ~50% of peak', atHalfLife / peak.value, 0.5, 0.1);
```

- [ ] **Step 5: Implement `App.metabolism` module**

Add inside `<script>` in `index.html`:

```javascript
App.metabolism = (function() {
  const T_ABS = 0.375; // absorption half-life in hours
  const LN2 = Math.LN2;

  const presets = {
    'ultra-fast': { halfLife: 2.75, label: '*1A/*1A + smoker' },
    'fast':       { halfLife: 3.5,  label: '*1A/*1A' },
    'average':    { halfLife: 5,    label: '*1A/*1F' },
    'slow':       { halfLife: 7,    label: '*1F/*1F' },
    'very-slow':  { halfLife: 9,    label: '*1F/*1F + modifiers' },
    'custom':     { halfLife: 5,    label: 'Custom' }
  };

  const modifiers = {
    smoker:         0.7,
    contraceptives: 1.5,
    pregnancy:      2.0
  };

  function getEffectiveHalfLife(preset, activeModifiers, customValue) {
    let base = preset === 'custom' ? (customValue || 5) : presets[preset].halfLife;
    for (const [mod, factor] of Object.entries(modifiers)) {
      if (activeModifiers[mod]) {
        if (mod === 'smoker' && preset === 'ultra-fast') continue;
        base *= factor;
      }
    }
    return base;
  }

  function caffeineAt(dose, t, halfLife) {
    if (t <= 0) return 0;
    const kAbs = LN2 / T_ABS;
    const kElim = LN2 / halfLife;
    return (dose * kAbs / (kAbs - kElim)) * (Math.exp(-kElim * t) - Math.exp(-kAbs * t));
  }

  function findPeak(dose, halfLife) {
    const kAbs = LN2 / T_ABS;
    const kElim = LN2 / halfLife;
    const tPeak = Math.log(kAbs / kElim) / (kAbs - kElim);
    return { time: tPeak, value: caffeineAt(dose, tPeak, halfLife) };
  }

  return { presets, modifiers, getEffectiveHalfLife, caffeineAt, findPeak };
})();
```

- [ ] **Step 6: Run tests and verify all pass**

Open `test.html` in browser. All tests for `App.data` and `App.metabolism` should pass (green). If any fail, fix the implementation.

- [ ] **Step 7: Commit**

```bash
git add index.html test.html
git commit -m "feat: add data module and metabolism engine with tests"
```

---

### Task 3: Storage Module

**Files:**
- Modify: `index.html` (add `App.storage` module)
- Modify: `test.html` (add storage tests)

- [ ] **Step 1: Write tests for `App.storage`**

Add inside `runTests()`:

```javascript
suite('App.storage — Read/Write');
App.storage.saveIntakes([{ id: 'test1', time: new Date().toISOString(), caffeineAmount: 100 }]);
const loaded = App.storage.loadIntakes();
assert('saves and loads intakes', loaded.length === 1);
assert('loaded intake has correct id', loaded[0].id === 'test1');

suite('App.storage — Pruning');
const old = new Date(Date.now() - 49 * 60 * 60 * 1000).toISOString();
const recent = new Date().toISOString();
App.storage.saveIntakes([
  { id: 'old', time: old, caffeineAmount: 50 },
  { id: 'new', time: recent, caffeineAmount: 80 }
]);
const pruned = App.storage.loadIntakes();
assert('prunes entries older than 48h', pruned.length === 1);
assert('keeps recent entry', pruned[0].id === 'new');

suite('App.storage — Metabolism Settings');
App.storage.saveMetabolism({ preset: 'slow', modifiers: { smoker: false, contraceptives: true, pregnancy: false }, customHalfLife: 5 });
const metab = App.storage.loadMetabolism();
assert('loads preset', metab.preset === 'slow');
assert('loads modifier', metab.modifiers.contraceptives === true);

// Cleanup test data
localStorage.removeItem('caffeine-intakes');
localStorage.removeItem('caffeine-metabolism');
```

- [ ] **Step 2: Implement `App.storage` module**

Add inside `<script>` in `index.html`:

```javascript
App.storage = (function() {
  function tryGet(key) {
    try { return JSON.parse(localStorage.getItem(key)); } catch { return null; }
  }
  function trySet(key, value) {
    try { localStorage.setItem(key, JSON.stringify(value)); } catch {}
  }

  function loadIntakes() {
    const data = tryGet('caffeine-intakes') || [];
    const cutoff = Date.now() - 48 * 60 * 60 * 1000;
    const pruned = data.filter(e => new Date(e.time).getTime() > cutoff);
    if (pruned.length !== data.length) trySet('caffeine-intakes', pruned);
    return pruned;
  }
  function saveIntakes(intakes) { trySet('caffeine-intakes', intakes); }

  function loadMetabolism() {
    return tryGet('caffeine-metabolism') || { preset: 'average', modifiers: { smoker: false, contraceptives: false, pregnancy: false }, customHalfLife: 5 };
  }
  function saveMetabolism(settings) { trySet('caffeine-metabolism', settings); }

  function loadTheme() { try { return localStorage.getItem('caffeine-theme'); } catch { return null; } }
  function saveTheme(theme) { try { localStorage.setItem('caffeine-theme', theme); } catch {} }

  function loadLocale() { try { return localStorage.getItem('caffeine-locale'); } catch { return null; } }
  function saveLocale(locale) { try { localStorage.setItem('caffeine-locale', locale); } catch {} }

  return { loadIntakes, saveIntakes, loadMetabolism, saveMetabolism, loadTheme, saveTheme, loadLocale, saveLocale };
})();
```

- [ ] **Step 3: Run tests and verify all pass**

Open `test.html` in browser. All storage tests should pass.

- [ ] **Step 4: Commit**

```bash
git add index.html test.html
git commit -m "feat: add localStorage persistence module with auto-pruning"
```

---

### Task 4: i18n Module + English Translations

**Files:**
- Modify: `index.html` (add `App.i18n` module with English strings)
- Modify: `test.html` (add i18n tests)

- [ ] **Step 1: Write tests for `App.i18n`**

Add inside `runTests()`:

```javascript
suite('App.i18n — Locale Detection');
assert('has 9 supported locales', App.i18n.supportedLocales.length === 9);
assert('resolves pt-BR exactly', App.i18n.resolveLocale('pt-BR') === 'pt-BR');
assert('resolves bare pt to pt-BR', App.i18n.resolveLocale('pt') === 'pt-BR');
assert('resolves pt-PT exactly', App.i18n.resolveLocale('pt-PT') === 'pt-PT');
assert('resolves pt-AO to pt-BR', App.i18n.resolveLocale('pt-AO') === 'pt-BR');
assert('resolves es-MX to es', App.i18n.resolveLocale('es-MX') === 'es');
assert('resolves unknown to en', App.i18n.resolveLocale('xx-YY') === 'en');

suite('App.i18n — Translations');
assert('en has header.title', App.i18n.t('header.title', 'en') !== undefined);
assert('en has input.add', App.i18n.t('input.add', 'en') !== undefined);
assert('en has metabolism.presets.slow', App.i18n.t('metabolism.presets.slow', 'en') !== undefined);
```

- [ ] **Step 2: Implement `App.i18n` module with English translations**

Add inside `<script>` in `index.html`. Include the full English translation object covering all UI strings: header, input panel, intake list, chart, metabolism settings, footer. Implement `resolveLocale()`, `t(key, locale)`, and `apply(locale)`.

The English translations object should cover these keys (abbreviated — implement all):

```javascript
App.i18n = (function() {
  const TRANSLATIONS = {
    en: {
      header: { title: 'Caffeine Visualizer' },
      input: {
        title: 'Add Caffeine Intake',
        time: 'Time',
        method_direct: 'mg',
        method_brew: 'Brew',
        method_other: 'Other',
        caffeine_mg: 'Caffeine (mg)',
        coffee_grams: 'Coffee (g)',
        brew_method: 'Brewing method',
        estimated: 'Estimated:',
        other_source: 'Source',
        add: 'Add',
        // Brewing method names
        brew_espresso: 'Espresso',
        brew_filter: 'Filter / Drip',
        brew_french_press: 'French Press',
        brew_cold_brew: 'Cold Brew',
        brew_moka_pot: 'Moka Pot',
        brew_instant: 'Instant',
        // Other source names
        source_black_tea: 'Black tea (240ml)',
        source_green_tea: 'Green tea (240ml)',
        source_matcha: 'Matcha (240ml)',
        source_energy_drink: 'Energy drink (250ml)',
        source_cola: 'Cola (330ml)'
      },
      intake: {
        title: "Today's Intakes",
        empty: 'No caffeine intakes yet. Add one above!'
      },
      chart: {
        title: 'Caffeine in Bloodstream',
        yAxis: 'Caffeine (mg)',
        xAxis: 'Time',
        total: 'Total caffeine',
        fda_limit: 'FDA daily limit (400mg)',
        moderate: 'Moderate (200mg)',
        now: 'Now',
        range_today: 'Today',
        range_24h: '24h',
        range_36h: '36h',
        range_48h: '48h'
      },
      metabolism: {
        title: 'Metabolism Settings',
        genotype: 'CYP1A2 Genotype',
        modifiers_title: 'Modifiers',
        half_life: 'Half-life',
        custom_label: 'Custom half-life',
        info: 'CYP1A2 metabolizes ~95% of caffeine. Your genotype determines your base metabolization speed. Not sure? Pick Average.',
        presets: {
          'ultra-fast': 'Ultra Fast — *1A/*1A + smoker',
          'fast': 'Fast — *1A/*1A',
          'average': 'Average — *1A/*1F',
          'slow': 'Slow — *1F/*1F',
          'very-slow': 'Very Slow — *1F/*1F + modifiers',
          'custom': 'Custom'
        },
        mod_smoker: 'Smoker (-30%)',
        mod_contraceptives: 'Oral contraceptives (+50%)',
        mod_pregnancy: 'Pregnancy (+100%)'
      },
      footer: {
        disclaimer: 'For educational purposes only. Not medical advice.',
        model: 'Model based on Bateman equation with first-order absorption and elimination kinetics.'
      }
    }
  };

  const supportedLocales = ['en', 'es', 'fr', 'it', 'de', 'pt-PT', 'pt-BR', 'zh', 'ja'];

  function resolveLocale(browserLocale) {
    if (!browserLocale) return 'en';
    if (TRANSLATIONS[browserLocale]) return browserLocale;
    // Portuguese special handling: bare 'pt' and unknown pt-* variants → pt-BR (largest Portuguese-speaking population)
    const lang = browserLocale.split('-')[0];
    if (lang === 'pt') return 'pt-BR';
    const match = supportedLocales.find(l => l === lang || l.split('-')[0] === lang);
    return match || 'en';
  }

  function t(key, locale) {
    const keys = key.split('.');
    let obj = TRANSLATIONS[locale || 'en'];
    for (const k of keys) { if (!obj) return undefined; obj = obj[k]; }
    if (obj === undefined) {
      obj = TRANSLATIONS['en'];
      for (const k of keys) { if (!obj) return key; obj = obj[k]; }
    }
    return obj !== undefined ? obj : key;
  }

  let currentLocale = 'en';

  function apply(locale) {
    currentLocale = locale || currentLocale;
    document.documentElement.lang = currentLocale.split('-')[0];
    document.querySelectorAll('[data-i18n]').forEach(el => {
      const val = t(el.dataset.i18n, currentLocale);
      if (typeof val === 'string') el.textContent = val;
    });
    document.querySelectorAll('[data-i18n-placeholder]').forEach(el => {
      const val = t(el.dataset.i18nPlaceholder, currentLocale);
      if (typeof val === 'string') el.placeholder = val;
    });
    document.querySelectorAll('[data-i18n-title]').forEach(el => {
      const val = t(el.dataset.i18nTitle, currentLocale);
      if (typeof val === 'string') el.title = val;
    });
  }

  function getLocale() { return currentLocale; }
  function getTranslations() { return TRANSLATIONS; }
  function addTranslations(locale, obj) { TRANSLATIONS[locale] = obj; }

  return { supportedLocales, resolveLocale, t, apply, getLocale, getTranslations, addTranslations };
})();
```

- [ ] **Step 3: Run tests and verify all pass**

Open `test.html`. All i18n tests should pass.

- [ ] **Step 4: Commit**

```bash
git add index.html test.html
git commit -m "feat: add i18n module with English translations and locale detection"
```

---

### Task 5: Theme Toggle + UI Event Wiring

**Files:**
- Modify: `index.html` (add `App.ui` module)

- [ ] **Step 1: Implement `App.ui` — theme toggle**

Add inside `<script>`. Note: the full `App.ui` IIFE is built across Steps 1-6. The complete module-level variable declarations and return statement are shown here. Each subsequent step adds functions to this IIFE.

```javascript
App.ui = (function() {
  let intakes = [];
  let activeMethod = 'direct';

  function getIntakes() { return intakes; }
  function setIntakes(list) { intakes = list; renderIntakeList(); }

  function toLocalDatetimeStr(d) {
    return `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}-${String(d.getDate()).padStart(2,'0')}T${String(d.getHours()).padStart(2,'0')}:${String(d.getMinutes()).padStart(2,'0')}`;
  }

  function initTheme() {
    const saved = App.storage.loadTheme();
    const theme = saved || (window.matchMedia('(prefers-color-scheme: light)').matches ? 'light' : 'dark');
    document.documentElement.dataset.theme = theme;
    updateThemeIcon(theme);
  }

  function toggleTheme() {
    const current = document.documentElement.dataset.theme;
    const next = current === 'dark' ? 'light' : 'dark';
    document.documentElement.dataset.theme = next;
    App.storage.saveTheme(next);
    updateThemeIcon(next);
    if (App.chart && App.chart.updateTheme) App.chart.updateTheme();
  }

  function updateThemeIcon(theme) {
    const btn = document.getElementById('theme-toggle');
    if (btn) btn.textContent = theme === 'dark' ? '☀️' : '🌙';
  }

  // ... (more functions added in Steps 2-6 below)

  // IMPORTANT: The return statement must include ALL public methods once all steps are complete:
  return {
    initTheme, toggleTheme,
    initInputPanel, updateEstimate, updateOtherCaffeine,
    addIntake, deleteIntake, renderIntakeList,
    initMetabolismPanel, getMetabolismSettings, onMetabolismChange,
    initLangPicker,
    getIntakes, setIntakes, toLocalDatetimeStr
  };
})();
```

- [ ] **Step 2: Implement `App.ui` — input method toggle**

Add methods to `App.ui` for switching between direct/brew/other input modes. When the user clicks a method button, show/hide the relevant input fields and update the active button style.

```javascript
function initInputPanel() {
  const methodBtns = document.querySelectorAll('.method-btn');
  const panels = {
    direct: document.getElementById('input-direct'),
    brew: document.getElementById('input-brew'),
    other: document.getElementById('input-other')
  };
  // Note: activeMethod is declared at module level, do NOT re-declare with let here

  methodBtns.forEach(btn => {
    btn.addEventListener('click', () => {
      activeMethod = btn.dataset.method;
      methodBtns.forEach(b => b.classList.toggle('active', b === btn));
      Object.entries(panels).forEach(([key, panel]) => {
        panel.style.display = key === activeMethod ? '' : 'none';
      });
    });
  });

  // Brew method change → update estimated mg
  document.getElementById('brew-method').addEventListener('change', updateEstimate);
  document.getElementById('coffee-grams').addEventListener('input', updateEstimate);

  // Other source change → update caffeine display
  document.getElementById('other-source').addEventListener('change', updateOtherCaffeine);

  // Set default time to now (updates each time the input panel is focused)
  const timeInput = document.getElementById('intake-time');
  timeInput.value = App.ui.toLocalDatetimeStr(new Date());
  timeInput.addEventListener('focus', () => {
    if (!timeInput.value) timeInput.value = App.ui.toLocalDatetimeStr(new Date());
  });
}

function updateEstimate() {
  const method = document.getElementById('brew-method').value;
  const grams = parseFloat(document.getElementById('coffee-grams').value) || 0;
  const mg = App.data.calculateCaffeine(method, grams);
  document.getElementById('estimated-mg').textContent = `≈ ${Math.round(mg)} mg`;
}

function updateOtherCaffeine() {
  const source = document.getElementById('other-source').value;
  const mg = App.data.otherSources[source]?.caffeine || 0;
  document.getElementById('other-caffeine-display').textContent = `${mg} mg`;
}
```

- [ ] **Step 3: Implement `App.ui` — add intake handler**

Add the handler for the Add button. It reads the current input mode, validates, creates an intake entry, adds to the list, saves to storage, and triggers chart update.

```javascript
function addIntake() {
  const timeStr = document.getElementById('intake-time').value;
  if (!timeStr) return;

  const time = new Date(timeStr);
  if (isNaN(time.getTime())) return;

  // Reset input to current time for next entry
  document.getElementById('intake-time').value = toLocalDatetimeStr(new Date());

  let entry = { id: crypto.randomUUID(), time: time.toISOString(), inputMethod: activeMethod };

  if (activeMethod === 'direct') {
    const mg = parseFloat(document.getElementById('caffeine-mg').value);
    if (!mg || mg < 1 || mg > 2000) return;
    entry.caffeineAmount = mg;
  } else if (activeMethod === 'brew') {
    const method = document.getElementById('brew-method').value;
    const grams = parseFloat(document.getElementById('coffee-grams').value);
    if (!grams || grams < 1 || grams > 100) return;
    entry.brewMethod = method;
    entry.coffeeGrams = grams;
    entry.caffeineAmount = Math.round(App.data.calculateCaffeine(method, grams));
  } else {
    const source = document.getElementById('other-source').value;
    entry.otherSource = source;
    entry.caffeineAmount = App.data.otherSources[source].caffeine;
  }

  intakes.push(entry);
  intakes.sort((a, b) => new Date(a.time) - new Date(b.time));
  App.storage.saveIntakes(intakes);
  renderIntakeList();
  App.chart.update(intakes);
}
```

- [ ] **Step 4: Implement `App.ui` — intake list rendering + delete**

```javascript
function renderIntakeList() {
  const container = document.getElementById('intake-entries');
  const empty = document.getElementById('intake-empty');
  const locale = App.i18n.getLocale();

  if (intakes.length === 0) {
    container.innerHTML = '';
    empty.style.display = '';
    return;
  }
  empty.style.display = 'none';

  container.innerHTML = intakes.map(e => {
    const t = new Date(e.time);
    const today = new Date();
    const isToday = t.toDateString() === today.toDateString();
    const timeHM = `${String(t.getHours()).padStart(2,'0')}:${String(t.getMinutes()).padStart(2,'0')}`;
    const timeStr = isToday ? timeHM : `${t.getDate()}/${t.getMonth()+1} ${timeHM}`;
    let desc = '';
    if (e.inputMethod === 'brew') {
      desc = `${App.i18n.t('input.brew_' + e.brewMethod, locale)} (${e.coffeeGrams}g)`;
    } else if (e.inputMethod === 'other') {
      desc = App.i18n.t('input.source_' + e.otherSource, locale);
    } else {
      desc = App.i18n.t('input.method_direct', locale);
    }
    return `<div class="intake-entry" data-id="${e.id}">
      <span class="intake-time">${timeStr}</span>
      <span class="intake-desc">${desc}</span>
      <span class="intake-mg">${e.caffeineAmount} mg</span>
      <button class="intake-delete" onclick="App.ui.deleteIntake('${e.id}')">&times;</button>
    </div>`;
  }).join('');
}

function deleteIntake(id) {
  intakes = intakes.filter(e => e.id !== id);
  App.storage.saveIntakes(intakes);
  renderIntakeList();
  App.chart.update(intakes);
}
```

- [ ] **Step 5: Implement `App.ui` — metabolism settings handlers**

Wire up the CYP1A2 preset radio buttons, modifier checkboxes, and custom slider. On any change, recalculate effective half-life, save to storage, and trigger chart update.

```javascript
function initMetabolismPanel() {
  const radios = document.querySelectorAll('input[name="cyp-preset"]');
  const customSlider = document.getElementById('custom-half-life');
  const customDisplay = document.getElementById('custom-half-life-display');
  const customRow = document.getElementById('custom-slider-row');
  const smokerCheckbox = document.getElementById('mod-smoker');

  radios.forEach(r => r.addEventListener('change', () => {
    const preset = r.value;
    customRow.style.display = preset === 'custom' ? '' : 'none';
    smokerCheckbox.disabled = preset === 'ultra-fast';
    if (preset === 'ultra-fast') smokerCheckbox.checked = false;
    onMetabolismChange();
  }));

  [smokerCheckbox, document.getElementById('mod-contraceptives'), document.getElementById('mod-pregnancy')].forEach(cb => {
    cb.addEventListener('change', onMetabolismChange);
  });

  customSlider.addEventListener('input', () => {
    customDisplay.textContent = `${customSlider.value}h`;
    onMetabolismChange();
  });
}

function getMetabolismSettings() {
  const preset = document.querySelector('input[name="cyp-preset"]:checked')?.value || 'average';
  return {
    preset,
    modifiers: {
      smoker: document.getElementById('mod-smoker')?.checked || false,
      contraceptives: document.getElementById('mod-contraceptives')?.checked || false,
      pregnancy: document.getElementById('mod-pregnancy')?.checked || false
    },
    customHalfLife: parseFloat(document.getElementById('custom-half-life')?.value || 5)
  };
}

function onMetabolismChange() {
  const settings = getMetabolismSettings();
  App.storage.saveMetabolism(settings);
  App.chart.update(intakes);
}
```

- [ ] **Step 6: Implement `App.ui` — language picker handler**

```javascript
function initLangPicker() {
  const picker = document.getElementById('lang-picker');
  picker.addEventListener('change', () => {
    const locale = picker.value;
    App.storage.saveLocale(locale);
    App.i18n.apply(locale);
    renderIntakeList();
    App.chart.update(intakes);
  });
}
```

- [ ] **Step 7: Open in browser and verify**

Verify: theme toggle switches colors, input method toggle shows/hides fields, brew method calculates estimated mg, time defaults to now. No console errors.

- [ ] **Step 8: Commit**

```bash
git add index.html
git commit -m "feat: add UI module with theme toggle, input panel, intake list, metabolism settings"
```

---

### Task 6: Chart Module

**Files:**
- Modify: `index.html` (add `App.chart` module)

- [ ] **Step 1: Implement `App.chart` — initialization**

Add inside `<script>`:

```javascript
App.chart = (function() {
  let chart = null;
  let currentRange = 'today';

  function getThemeColors() {
    const style = getComputedStyle(document.documentElement);
    return {
      text: style.getPropertyValue('--text').trim(),
      muted: style.getPropertyValue('--text-muted').trim(),
      accent: style.getPropertyValue('--accent').trim(),
      border: style.getPropertyValue('--border').trim(),
      bg: style.getPropertyValue('--bg-card').trim()
    };
  }

  function init() {
    const ctx = document.getElementById('caffeine-chart').getContext('2d');
    const colors = getThemeColors();

    chart = new Chart(ctx, {
      type: 'line',
      data: { datasets: [] },
      options: {
        responsive: true,
        maintainAspectRatio: false,
        interaction: { mode: 'index', intersect: false },
        scales: {
          x: {
            type: 'time',
            time: { unit: 'hour', displayFormats: { hour: 'HH:mm' } },
            grid: { color: colors.border },
            ticks: { color: colors.muted }
          },
          y: {
            min: 0,
            suggestedMax: 400,
            grid: { color: colors.border },
            ticks: { color: colors.muted }
          }
        },
        plugins: {
          legend: { labels: { color: colors.text } },
          tooltip: {
            backgroundColor: colors.bg,
            titleColor: colors.text,
            bodyColor: colors.text,
            borderColor: colors.border,
            borderWidth: 1
          }
        }
      }
    });

    // Time range buttons
    document.querySelectorAll('#time-range-buttons button').forEach(btn => {
      btn.addEventListener('click', () => {
        currentRange = btn.dataset.range;
        document.querySelectorAll('#time-range-buttons button').forEach(b => b.classList.toggle('active', b === btn));
        update(App.ui.getIntakes());
      });
    });

    // Now marker update
    setInterval(() => { if (chart) update(App.ui.getIntakes()); }, 60000);
  }

  // ... continued in next steps
  return { init, update: function(){}, updateTheme: function(){}, setRange: function(){} };
})();
```

- [ ] **Step 2: Implement `App.chart.update()` — data generation**

The core rendering function. Given an array of intakes, generates the caffeine curve data points and updates the chart.

```javascript
function update(intakes) {
  if (!chart) return;
  const settings = App.ui.getMetabolismSettings();
  const halfLife = App.metabolism.getEffectiveHalfLife(settings.preset, settings.modifiers, settings.customHalfLife);
  const colors = getThemeColors();
  const locale = App.i18n.getLocale();

  // Calculate time range
  const { start, end, resolution } = getTimeRange(intakes);

  // Generate total curve data points
  const totalData = [];
  for (let t = start.getTime(); t <= end.getTime(); t += resolution) {
    const time = new Date(t);
    let total = 0;
    for (const intake of intakes) {
      const hoursElapsed = (t - new Date(intake.time).getTime()) / 3600000;
      total += App.metabolism.caffeineAt(intake.caffeineAmount, hoursElapsed, halfLife);
    }
    totalData.push({ x: time, y: Math.max(0, total) });
  }

  // Generate individual intake curves
  const individualDatasets = intakes.map((intake, i) => {
    const data = [];
    for (let t = start.getTime(); t <= end.getTime(); t += resolution) {
      const hoursElapsed = (t - new Date(intake.time).getTime()) / 3600000;
      const val = App.metabolism.caffeineAt(intake.caffeineAmount, hoursElapsed, halfLife);
      data.push({ x: new Date(t), y: Math.max(0, val) });
    }
    const time = new Date(intake.time);
    const label = `${String(time.getHours()).padStart(2,'0')}:${String(time.getMinutes()).padStart(2,'0')} (${intake.caffeineAmount}mg)`;
    return {
      label,
      data,
      borderColor: `hsla(${(i * 60) % 360}, 50%, 60%, 0.5)`,
      borderWidth: 1,
      borderDash: [4, 4],
      pointRadius: 0,
      fill: false,
      hidden: true
    };
  });

  // Build datasets
  const datasets = [
    {
      label: App.i18n.t('chart.total', locale),
      data: totalData,
      borderColor: colors.accent,
      backgroundColor: hexToRgba(colors.accent, 0.15),
      borderWidth: 2.5,
      pointRadius: 0,
      fill: true,
      tension: 0.3
    },
    ...individualDatasets
  ];

  // Reference line datasets
  datasets.push({
    label: App.i18n.t('chart.fda_limit', locale),
    data: [{ x: start, y: 400 }, { x: end, y: 400 }],
    borderColor: 'rgba(220, 80, 80, 0.5)',
    borderWidth: 1, borderDash: [6, 4],
    pointRadius: 0, fill: false
  });
  datasets.push({
    label: App.i18n.t('chart.moderate', locale),
    data: [{ x: start, y: 200 }, { x: end, y: 200 }],
    borderColor: 'rgba(220, 200, 80, 0.3)',
    borderWidth: 1, borderDash: [4, 4],
    pointRadius: 0, fill: false
  });

  chart.data.datasets = datasets;
  chart.options.scales.x.min = start;
  chart.options.scales.x.max = end;

  // Now marker via annotation (vertical line)
  chart.options.plugins.annotation = {
    annotations: {
      now: {
        type: 'line', xMin: new Date(), xMax: new Date(),
        borderColor: colors.text, borderWidth: 1, borderDash: [4, 4],
        label: { display: true, content: App.i18n.t('chart.now', locale), position: 'start', color: colors.muted, font: { size: 11 } }
      }
    }
  };

  chart.update('none');
}
```

Note: The annotation plugin is loaded via CDN (see `<head>` in Task 1).

- [ ] **Step 3: Implement helper functions for chart**

```javascript
function getTimeRange(intakes) {
  const now = new Date();
  const todayStart = new Date(now.getFullYear(), now.getMonth(), now.getDate());
  let start, end, resolution;

  if (currentRange === 'today') {
    start = todayStart;
    end = new Date(todayStart.getTime() + 24 * 3600000);
    // Auto-extend if caffeine is still significant (>1mg) past midnight
    if (intakes.length > 0) {
      const settings = App.ui.getMetabolismSettings();
      const hl = App.metabolism.getEffectiveHalfLife(settings.preset, settings.modifiers, settings.customHalfLife);
      let testTime = end.getTime();
      let totalAtEnd = 0;
      for (const intake of intakes) {
        totalAtEnd += App.metabolism.caffeineAt(intake.caffeineAmount, (testTime - new Date(intake.time).getTime()) / 3600000, hl);
      }
      while (totalAtEnd > 1 && testTime < start.getTime() + 48 * 3600000) {
        testTime += 3600000; // extend by 1h increments
        totalAtEnd = 0;
        for (const intake of intakes) {
          totalAtEnd += App.metabolism.caffeineAt(intake.caffeineAmount, (testTime - new Date(intake.time).getTime()) / 3600000, hl);
        }
      }
      if (testTime > end.getTime()) end = new Date(testTime);
    }
    resolution = 60000; // 1 min
  } else {
    const hours = parseInt(currentRange);
    start = todayStart;
    end = new Date(start.getTime() + hours * 3600000);
    resolution = hours > 24 ? 120000 : 60000; // 2 min for 36h/48h
  }

  return { start, end, resolution };
}

function hexToRgba(hex, alpha) {
  hex = hex.replace('#', '');
  const r = parseInt(hex.substring(0, 2), 16);
  const g = parseInt(hex.substring(2, 4), 16);
  const b = parseInt(hex.substring(4, 6), 16);
  return `rgba(${r},${g},${b},${alpha})`;
}

function updateTheme() {
  if (!chart) return;
  const colors = getThemeColors();
  chart.options.scales.x.grid.color = colors.border;
  chart.options.scales.x.ticks.color = colors.muted;
  chart.options.scales.y.grid.color = colors.border;
  chart.options.scales.y.ticks.color = colors.muted;
  chart.options.plugins.legend.labels.color = colors.text;
  chart.update('none');
}
```

- [ ] **Step 4: Open in browser and verify**

Verify: chart renders with no intakes (empty, shows reference lines), add an intake and see the curve appear, switch time ranges, toggle theme and see chart colors update.

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add Chart.js visualization with caffeine curves, reference lines, and time ranges"
```

---

### Task 7: App Init + Full Integration

**Files:**
- Modify: `index.html` (add `App.init`, wire everything together)

- [ ] **Step 1: Implement `App.init`**

```javascript
App.init = (function() {
  function boot() {
    // 1. Theme
    App.ui.initTheme();

    // 2. Locale
    const savedLocale = App.storage.loadLocale();
    const browserLocale = navigator.language;
    const locale = savedLocale || App.i18n.resolveLocale(browserLocale);
    document.getElementById('lang-picker').value = locale;
    App.i18n.apply(locale);

    // 3. Restore metabolism settings
    const metab = App.storage.loadMetabolism();
    const presetRadio = document.querySelector(`input[name="cyp-preset"][value="${metab.preset}"]`);
    if (presetRadio) presetRadio.checked = true;
    document.getElementById('mod-smoker').checked = metab.modifiers.smoker;
    document.getElementById('mod-contraceptives').checked = metab.modifiers.contraceptives;
    document.getElementById('mod-pregnancy').checked = metab.modifiers.pregnancy;
    if (metab.preset === 'custom') {
      document.getElementById('custom-slider-row').style.display = '';
      document.getElementById('custom-half-life').value = metab.customHalfLife;
      document.getElementById('custom-half-life-display').textContent = `${metab.customHalfLife}h`;
    }
    if (metab.preset === 'ultra-fast') document.getElementById('mod-smoker').disabled = true;

    // 4. Restore intakes
    const intakes = App.storage.loadIntakes();
    App.ui.setIntakes(intakes);

    // 5. Init UI panels
    App.ui.initInputPanel();
    App.ui.initMetabolismPanel();
    App.ui.initLangPicker();

    // 6. Init chart
    App.chart.init();
    App.chart.update(intakes);

    // 7. Wire event listeners
    document.getElementById('theme-toggle').addEventListener('click', App.ui.toggleTheme);
    document.getElementById('add-intake').addEventListener('click', App.ui.addIntake);
  }

  document.addEventListener('DOMContentLoaded', boot);
  return { boot };
})();
```

- [ ] **Step 2: Verify full integration**

Open `index.html` in browser. Verify the complete flow:
1. Page loads with dark theme (or system preference)
2. Language auto-detected or defaults to English
3. Add a caffeine intake (all three modes: mg, brew, other)
4. Intake appears in list, chart updates with curve
5. Delete an intake, chart updates
6. Change metabolism preset, chart recalculates
7. Toggle theme, everything re-renders
8. Reload page — intakes, theme, and metabolism settings persist

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add app initialization and full integration of all modules"
```

---

### Task 8: Translations — All 8 Remaining Languages

**Files:**
- Modify: `index.html` (add translation objects for es, fr, it, de, pt-PT, pt-BR, zh, ja)

- [ ] **Step 1: Add all 8 remaining translation objects**

Add complete translation objects for all 8 languages to the `TRANSLATIONS` object inside `App.i18n`. **Every key from the `en` object must be present in each locale.** The implementer should translate all keys — do not leave any as English placeholders.

Each locale object must have the exact same nested key structure as `en`: `header`, `input` (including all `brew_*` and `source_*` keys), `intake`, `chart`, `metabolism` (including `presets.*`), `footer`.

Locale codes and header titles for reference:
- `es`: "Visualizador de Cafeína"
- `fr`: "Visualiseur de Caféine"
- `it`: "Visualizzatore di Caffeina"
- `de`: "Koffein-Visualisierer"
- `pt-PT`: "Visualizador de Cafeína" (use European Portuguese: "Chá", "Chávena", formal register)
- `pt-BR`: "Visualizador de Cafeína" (use Brazilian Portuguese: "Chá", "Xícara", informal register)
- `zh`: "咖啡因可视化工具"
- `ja`: "カフェイン ビジュアライザー"

**Important notes for translators/implementers:**
- Brewing method names should use locally recognized terms (e.g., "Cafetière" for French Press in French)
- Unit labels (mg, ml, g) stay as-is across all languages
- CYP1A2 genotype labels (*1A/*1A etc.) stay as-is; only the descriptive text gets translated
- Non-coffee source names should include the volume in parentheses, localized if needed (e.g., Chinese/Japanese may use their own volume conventions)

- [ ] **Step 2: Add tests for all translation completeness**

Add to `test.html`:

```javascript
suite('App.i18n — Translation Completeness');
const enKeys = getAllKeys(App.i18n.getTranslations()['en']);
App.i18n.supportedLocales.forEach(locale => {
  if (locale === 'en') return;
  const localeKeys = getAllKeys(App.i18n.getTranslations()[locale] || {});
  const missing = enKeys.filter(k => !localeKeys.includes(k));
  assert(`${locale} has all keys (missing: ${missing.length})`, missing.length === 0, missing.join(', '));
});

function getAllKeys(obj, prefix) {
  prefix = prefix || '';
  let keys = [];
  for (const [k, v] of Object.entries(obj)) {
    const full = prefix ? prefix + '.' + k : k;
    if (typeof v === 'object' && v !== null) keys = keys.concat(getAllKeys(v, full));
    else keys.push(full);
  }
  return keys;
}
```

- [ ] **Step 3: Run tests and verify all pass**

Open `test.html`. All translation completeness tests should pass.

- [ ] **Step 4: Verify in browser**

Switch between all 9 languages in the language picker. Verify all UI text updates correctly, no missing translations show raw keys.

- [ ] **Step 5: Commit**

```bash
git add index.html test.html
git commit -m "feat: add translations for all 9 languages (es, fr, it, de, pt-PT, pt-BR, zh, ja)"
```

---

### Task 9: Polish + Responsive Design

**Files:**
- Modify: `index.html` (CSS refinements, responsive fixes)

- [ ] **Step 1: Add mobile responsive CSS**

Add media query for `max-width: 768px`:

```css
@media (max-width: 768px) {
  .input-row { flex-direction: column; }
  .method-toggle { flex-wrap: wrap; }
  .metabolism-grid { grid-template-columns: 1fr; }
  .intake-entry { font-size: 0.85em; }
  #caffeine-chart { height: 280px; }
}
```

- [ ] **Step 2: Add CSS transitions and hover states**

Add subtle transitions for theme switching, button hover states, and card hover effects:

```css
body { transition: background-color 0.3s, color 0.3s; }
.card { transition: background-color 0.3s, border-color 0.3s; }
button:hover { opacity: 0.85; }
.intake-delete:hover { color: #ff4444; }
.method-btn.active { background: var(--accent); color: var(--bg); }
```

- [ ] **Step 3: Add intake markers on chart**

In `App.chart.update()`, add intake markers as a separate scatter dataset. This avoids resolution alignment issues:

```javascript
// Add as a dataset after the total curve:
{
  label: 'Intakes',
  type: 'scatter',
  data: intakes.map(intake => {
    const t = new Date(intake.time).getTime();
    let total = 0;
    for (const i of intakes) {
      const h = (t - new Date(i.time).getTime()) / 3600000;
      total += App.metabolism.caffeineAt(i.caffeineAmount, h, halfLife);
    }
    return { x: new Date(intake.time), y: Math.max(0, total) };
  }),
  pointRadius: 5,
  pointBackgroundColor: colors.accent,
  pointBorderColor: colors.text,
  pointBorderWidth: 1,
  showLine: false
}
```

- [ ] **Step 4: Test on mobile viewport**

Using browser dev tools, test at 375px and 768px widths. Verify:
- All sections stack properly
- No horizontal scrolling
- Chart is readable
- Input form is usable
- Text doesn't overflow

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add responsive design, transitions, and chart intake markers"
```

---

### Task 10: Final Verification + Cleanup

**Files:**
- Modify: `index.html` (any final fixes)

- [ ] **Step 1: Run all tests**

Open `test.html`. All tests should pass.

- [ ] **Step 2: Full manual test**

Open `index.html` and run through the complete user journey:
1. Page loads — dark theme, English, empty state
2. Add espresso (brew mode: espresso, 14g) → chart shows curve
3. Add filter coffee (brew mode: filter, 12g, different time) → chart shows combined curve
4. Add green tea (other mode) → third intake visible
5. Switch to Slow CYP1A2 preset → curve extends further
6. Check Oral contraceptives modifier → curve extends even more
7. Switch to Custom, slide to 10h → verify curve matches
8. Delete an intake → chart updates
9. Switch to light theme → all colors update including chart
10. Switch language to each of the 9 options → all text translates
11. Reload page → all state persists
12. Click each time range button → chart adjusts view
13. Test on mobile viewport → responsive layout works

- [ ] **Step 3: Clean up any issues found**

Fix any bugs or visual glitches found during manual testing.

- [ ] **Step 4: Final commit**

```bash
git add index.html test.html
git commit -m "chore: final polish and cleanup"
```
