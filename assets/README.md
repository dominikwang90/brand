# DOMINIK® — Asset Replacement Guide

This directory holds official brand assets. The site currently uses placeholder visuals (CSS gradients + text); when final assets are ready, follow the notes below to replace them — no other code changes are needed.

## 1. Brand Logo
- Place the logo file in this directory, named `logo.svg` (SVG recommended, transparent background).
- Replace the `.logo` block inside `<header>` in `index.html`:

```html
<a class="logo" href="#top">
  <img src="assets/logo.svg" alt="DOMINIK" style="height: 34px; width: auto;" />
</a>
```

## 2. Brand 3D Models (GLB)
- Hero (homepage): place the brand model in this directory, named `brand.glb`.
- IP cards (Work / Flagship products): the AI toy / IP models load automatically via Three.js with lazy loading when scrolled into view:
  - Linlong card → `linlong.glb`
  - Futuanzi card → `model.glb`
  - Heima card → `heima.glb`
  - Qinglong card → `qinglong.glb`
  - Yutu card → `yutu.glb`
- No other code changes are needed; each card has its own slot (`#ip-model-slot-linlong`, `#ip-model-slot`, `#ip-model-slot-heima`, `#ip-model-slot-qinglong`, `#ip-model-slot-yutu`).
## 3. Project Images (Work section)
- Place images in this directory, named e.g. `work-1.jpg`, `work-2.jpg`, `work-3.jpg`.
- Add a line inside `.work-visual` in `index.html`:

```html
<img src="assets/work-1.jpg" alt="Atelier Nine" style="position:absolute;inset:0;width:100%;height:100%;object-fit:cover;" />
```

- Also remove the gradient placeholder classes (`v-a`, etc.) from that card's `.work-visual`.

## 4. Copy Placeholders to Replace
| Location | Current content | Status |
| --- | --- | --- |
| Mission quote | Brand mission statement | ✅ Updated |
| Founded | EST. 2019 (founded 2019-01-22) | ✅ Updated |
| Stats | 2 bases (Beijing/Hong Kong), 4+ international awards (MUSE, A' Design, AI Toy of the Year, AI Cross-Industry Innovation) | ✅ Updated |
| Contact | hello@dominik.wang | ⚠️ Email pending confirmation |
| Partners | Hong Kong TVB / JD.COM / Beijing Youli / HKUST / GBA AI Toy Summit | ✅ Updated (logos pending) |
| Awards | 2026 AI Toy of the Year / 2025 MUSE·A' Design / AI Cross-Industry Innovation | ✅ Updated |
| Services | AI hardware R&D, smart companion products, cultural IP, IP licensing & co-branding, enterprise digitalization, cultural product customization | ✅ Updated |

## 5. Before Launch
- Replace placeholder contact and social links (`#`) with real links.
- For a bilingual (CN/EN) site, add a copy-switching mechanism.