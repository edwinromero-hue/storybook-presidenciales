# Storybook Presidenciales

Documentación interactiva del Design System **Actores Electorales 2026** del Consejo Nacional Electoral de Colombia (CNE).

## Live demo

Deploy en Vercel — abre `index.html` directamente en el navegador o visita la URL de producción.

## Contenido

Storybook organizado en 8 páginas dentro de 4 grupos navegables:

- **Atoms** — Foundations (colores · tipografía · spacing · radius · sombras · gradientes · iconos · A11y) · Buttons & Forms · Badges & Breadcrumbs
- **Molecules** — Cards (7 tipologías + detail-card + ally-hex + KPI + purpose) · Lists & Progress (numlist · módulos · countdown · FAQ acordeón v2 · diag stats)
- **Organisms** — Navigation (header · footer · hub 5 nodos · pagination · tabs prensa) · Heroes & Banners (4 themes · press marquee · video extendido)
- **Templates** — Press, Locator & Templates (diagrama radial CNE · locator regiones · event detail · contact info · chat widget · press kit)

## Stack

- HTML/CSS/JS vanilla, archivo único
- Sin servidor, sin build, sin frameworks
- Solo dependencia externa: Google Fonts (Inter, Manrope, Outfit, JetBrains Mono)

## Shell UI

Réplica pixel-perfect del shell del **LinkTIC Control Panel**: sidebar fijo + topbar con búsqueda ⌘K + animación de entrada de páginas + copy-to-clipboard en cada code block.

## Estructura

```
presidenciales-storybook/
├── index.html       # Storybook completo (~5k líneas)
├── vercel.json      # Configuración deploy
├── .gitignore
└── README.md
```

## Desarrollo local

```bash
# No requiere build. Abre directamente:
open index.html
```
