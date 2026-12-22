# Design System (interactive HTML artifacts)

## Philosophy

- **Seamless**: the artifact should feel native to the chat or preview surface. Default to a white/light canvas; never look like a foreign embed.
- **Warm minimal**: clean geometric layouts, soft rounded corners (`--border-radius-lg` 12px), warm neutrals with DeepBlue as the primary accent.
- **Diverse**: pick the component/interaction form that best fits the content — control panel, simulator, calculator, animation stage, dashboard, 3D viewer. Do not default to one generic layout.
- **Editorial quality**: bold but readable composition; size, color intensity, and position should emphasize what matters. Reject generic auto-generated layouts.
- **Functional clarity**: every element has a purpose. No decorative clutter, no filler text blocks.

## Rules (CRITICAL - MUST FOLLOW)

- No code comments, no decorative emoji, no `position: fixed`, no `<iframe>`.
- Typography: weights 600 / 700 only; sentence case; system-ui font stack (include CJK fallbacks).
- Complete document required: `<!DOCTYPE html>`, `<html lang='...'>`, `<head>`, `<body>`.
- No Tailwind / Bootstrap CDN. Write plain CSS on top of the base stylesheet below.
- Only external scripts allowed: Chart.js CDN and the three.js URL from `references/three-rules.md`.
- Round every displayed number (decimals as appropriate for the value's magnitude).
- Language: all user-visible copy MUST match the user's language.

## Style entry skeleton

Copy this block to the top of `<style>`, then add only the rules your artifact needs.

```css
:root {
  --color-background-primary: #ffffff;
  --color-background-secondary: #f6f6f6;
  --color-background-tertiary: #efefef;
  --color-text-primary: #171717;
  --color-text-secondary: #6b6b6b;
  --color-text-tertiary: #9e9e9e;
  --color-border-tertiary: #e5e5e5;
  --color-border-secondary: #d9d9d9;
  --color-border-primary: #9e9e9e;
  --font-sans: system-ui, -apple-system, 'Segoe UI', 'Microsoft YaHei', sans-serif;
  --font-mono: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
  --border-radius-md: 8px;
  --border-radius-lg: 12px;
}
* { box-sizing: border-box; }
html, body { margin: 0; padding: 0; }
body {
  background: var(--color-background-primary);
  color: var(--color-text-primary);
  font-family: var(--font-sans);
  font-size: 14px;
  line-height: 1.5;
  padding: 20px;
}
.widget { max-width: 960px; margin: 0 auto; }
h1, h2, h3 { margin: 0 0 12px; font-weight: 700; line-height: 1.25; }
h1 { font-size: 22px; }
h2 { font-size: 17px; }
h3 { font-size: 15px; }
p { margin: 0 0 12px; }
.card {
  background: var(--color-background-primary);
  border: 0.5px solid var(--color-border-tertiary);
  border-radius: var(--border-radius-lg);
  padding: 16px;
}
button {
  font: inherit;
  font-weight: 600;
  padding: 8px 16px;
  border-radius: var(--border-radius-md);
  border: 0.5px solid var(--color-border-secondary);
  background: var(--color-background-primary);
  color: var(--color-text-primary);
  cursor: pointer;
}
button:hover:not(:disabled) { border-color: var(--color-border-primary); }
button.primary {
  background: #335E8C;      /* DeepBlue 600 */
  border-color: #335E8C;
  color: #ffffff;
}
button:disabled { opacity: .5; cursor: not-allowed; }
input[type='range'] { accent-color: #5A87B8; width: 100%; }
input[type='number'], input[type='text'], select {
  font: inherit;
  padding: 6px 8px;
  border: 0.5px solid var(--color-border-secondary);
  border-radius: var(--border-radius-md);
  background: var(--color-background-primary);
  color: var(--color-text-primary);
}
label { font-size: 13px; color: var(--color-text-secondary); }
.value, output { font-family: var(--font-mono); font-weight: 600; color: var(--color-text-primary); }
```

## Using the palette

- Use the hex values from `references/color-palette.md` directly for data and accents; for colors repeated across rules you may declare local variables such as `--color-deepblue-400: #5A87B8;`.
- Semantic mapping: primary / experimental group = DeepBlue 400 `#5A87B8`; secondary = MossGreen 400 `#679F67`; warning / significance / negative = BrickRed 400 `#C46565`; neutral / control = WarmGrey 400 `#9E9E9E`; highlight = Mustard 400 `#C9A256`; extra series = Lavender 400 `#8C73B4` / Teal 400 `#4A9494`.
- Text placed on a colored fill: use the 800 shade of the SAME ramp (or `#ffffff` on 600/800 fills), NEVER plain black.
