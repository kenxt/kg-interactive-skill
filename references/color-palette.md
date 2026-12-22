# Color Palette

| Ramp | 50 (light fill) | 200 (medium fill) | 400 (bold fill) | 600 (subtitle) | 800 (title) |
|------|-----------|-------------|-------------|----------------|-------------|
| DeepBlue | #F3F7FB | #B8CFE4 | #5A87B8 | #335E8C | #203F63 |
| MossGreen | #F4F9F4 | #B7D4B7 | #679F67 | #3F753F | #284E28 |
| ClayBrown | #F9F4EF | #DFC5B0 | #B47F59 | #8C5A37 | #633C21 |
| WarmGrey | #F6F6F6 | #D9D9D9 | #9E9E9E | #6B6B6B | #444444 |
| BrickRed | #FAF1F1 | #E8B4B4 | #C46565 | #9E3C3C | #702424 |
| Teal | #F2F9F9 | #A8D1D1 | #4A9494 | #286B6B | #174747 |
| Lavender | #F6F3FA | #D4C5E6 | #8C73B4 | #644A8C | #443063 |
| Mustard | #F9F6ED | #E6D3A4 | #C9A256 | #9E7830 | #6B4F1A |
| Terracotta | #FAF3F0 | #E9BFAF | #C77A5F | #9E4F36 | #702F1E |

## Role -> shade mapping

- Card / panel / stage background: 50 (solid or 50 -> 200 gradient)
- Stroke / border of a filled element: 200 of the SAME ramp
- Accent / emphasis / single-series data fill: 400
- Secondary label, caption, axis text: 600
- Title, heading and body text on a light fill: 800 of the SAME ramp
- Text on a 400 / 600 / 800 fill: `#ffffff` (NEVER black)

## Critical Contrast Rules (MANDATORY)

- **Text on fills**: MUST use the 800 shade from the same ramp, NEVER black, no exceptions.
- **Two-group comparison**: DeepBlue 400 #5A87B8 (experimental group) + WarmGrey 400 #9E9E9E (control group).
- **Three-group bar chart**: DeepBlue, MossGreen, Mustard.
- **Four-group multi-category plot**: DeepBlue, MossGreen, BrickRed, Lavender.
- **Significance marker**: BrickRed 400 #C46565.
- **Recommended gradient for heatmap**: DeepBlue 50 -> DeepBlue 200 -> DeepBlue 400 -> DeepBlue 600 -> DeepBlue 800.
- MAX 4 color ramps per artifact (DeepBlue is the primary ramp; WarmGrey is structural/neutral and does not count toward the limit).
- User's explicit color requests take priority and must be followed exactly.
