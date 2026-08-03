# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Qué es

**El sitio comercial de AntuñA** — HTML/CSS/JS estático servido por GitHub Pages
en **antuña.com.ar** (`CNAME` → `www.xn--antua-rta.com.ar`, punycode del dominio
con ñ).

Vende tres cosas a hogares y negocios de Zona Norte del GBA: sitios web,
domotización, y automatización por WhatsApp (FiBOT).

**No hay build, ni bundler, ni dependencias.** Se edita el HTML y se pushea; Pages
publica. Tailwind, cuando se usa, entra por CDN.

## Mapa del sitio

| Ruta | Archivo | Qué es |
|---|---|---|
| `/` | `index.html` | home: los tres servicios |
| `/sitios-web/` | `sitios-web/index.html` | servicio + galería de ejemplos |
| `/domotizacion/` | `domotizacion/index.html` | servicio |
| `/fibot/` | `fibot/index.html` | el asistente de WhatsApp |
| — | `sitios-web/ejemplos/{cafe,estudio,tienda}/` | demos completas, una por rubro |
| — | `landing.html` | landing suelta con **otra marca ("VecinoTech")** y otra paleta (neón sobre oscuro, Space Grotesk). No está enlazada desde el sitio ni en el sitemap: es una variante alternativa, no la marca vigente. |
| — | `Cataratas2023.html` | página personal vieja, fuera del sitio comercial |
| `/404.html` | `404.html` | error |

Los ejemplos están **excluidos de la indexación** a propósito
(`robots.txt: Disallow: /sitios-web/ejemplos/`): son demos, no clientes reales.

## Cosas que hay que mantener juntas al tocar el sitio

Al agregar o renombrar una página, actualizá **las cuatro**:

1. `sitemap.xml` — las URLs van con **ñ literal** (`https://antuña.com.ar/...`),
   no en punycode.
2. El **JSON-LD** de `index.html` (`@type: ProfessionalService`) — teléfono,
   email y `areaServed` con las ciudades. Es lo que sostiene el SEO local.
3. La **navegación** de las páginas hermanas (son archivos independientes: no hay
   include ni template, el header se copia).
4. La **og-image** correspondiente en `assets/img/og/` (`og-home`, `og-fibot`,
   `og-domotizacion`, `og-sitios-web`) más los `<meta property="og:*">`.

## Estructura de assets

- `assets/css/antuna.css` + `assets/js/antuna.js` — lo compartido del sitio
  actual. El JS es mínimo (rellena el año del footer).
- `css/styles.css` + `css/overlays/` — hoja **vieja**, de páginas anteriores. No
  la mezcles con `assets/`.
- `assets/img/` — `og/` (previews sociales), `photos/` (heros), `previews/`
  (miniaturas de los ejemplos), `products/`, `leaves/` (decorativos),
  `fibot-mascot.png` y favicons.

## Convenciones

- **La rama por defecto de este repo es `master`, no `main`.**
- **Nunca commitear directo a `master`**: rama + PR. Pages publica desde `master`,
  así que un push directo es un deploy a producción sin revisión.
- Dominio con ñ: en cualquier configuración técnica (DNS, Railway, certificados)
  va **punycode** (`xn--antua-rta.com.ar`); en el contenido visible y en el
  sitemap va la ñ.
- El mismo teléfono y email aparecen en el JSON-LD, en el footer y en los botones
  de WhatsApp: si cambian, hay que buscarlos en todas las páginas.
