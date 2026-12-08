<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="public/logo-dark.svg">
  <img src="public/logo-light.svg" alt="IVANDEV" width="180">
</picture>

### Portfolio personal · Full-Stack Developer

Landing de una sola página construida con Astro y Tailwind, con un diagrama de arquitectura animado solo con CSS.
Producción: **[landing-ivandev.vercel.app](https://landing-ivandev.vercel.app/)**

![Astro](https://img.shields.io/badge/Astro-161616?style=flat-square&logo=astro&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-161616?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-161616?style=flat-square&logo=tailwindcss&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-161616?style=flat-square&logo=greensock&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-161616?style=flat-square&logo=vercel&logoColor=white)

</div>

<!--
  Captura del sitio. Guarda una imagen en public/screenshot.png y descomenta:

  <p align="center">
    <img src="public/screenshot.png" alt="Vista del portfolio" width="100%">
  </p>
-->

## Sobre el proyecto

Portfolio personal de Ivan Diaz. Es un sitio estático de una sola ruta: Astro genera el HTML plano, sin JavaScript de framework; solo se envían scripts pequeños para las animaciones on-scroll, el menú móvil y el filtro de certificados. El objetivo es una página rápida, con SEO cuidado y una ilustración propia en el hero.

## Características

- **Diagrama de arquitectura** — Ilustración del hero en SVG: el stack como un sistema (frontend, APIs, datos, nube y CI/CD) con paquetes de datos viajando entre nodos. Todas las animaciones son CSS; cero JavaScript.
- **Animaciones on-scroll** — Reveal de cada sección con GSAP + ScrollTrigger. Respeta `prefers-reduced-motion`.
- **Fondo con spotlight** — Grid de puntos estilo blueprint que se revela en morado alrededor del cursor, con una máscara radial.
- **SEO y social** — Meta tags, Open Graph, Twitter Card y datos estructurados JSON-LD (`Person`).
- **Fuentes self-hosted** — Inter y JetBrains Mono vía Fontsource, sin peticiones a Google Fonts.
- **Responsive** — Layout adaptado a móvil, con menú desplegable en el navbar.

## Stack

| Capa        | Tecnologías                                          |
| ----------- | ---------------------------------------------------- |
| Framework   | Astro 5                                              |
| Lenguaje    | TypeScript                                           |
| Estilos     | Tailwind CSS 4                                        |
| Animación   | GSAP + ScrollTrigger                                 |
| Iconos      | Lucide · Simple Icons                                |
| Analytics   | Vercel Analytics                                     |
| Despliegue  | Vercel                                               |

## Instalación

Requisitos: **Node.js 18.20+ o 20.3+** y npm.

```bash
git clone https://github.com/freykill/landing-ivandev.git
cd landing-ivandev
npm install
npm run dev
```

El sitio queda en `http://localhost:4321`.

## Scripts

| Comando           | Descripción                                    |
| ----------------- | ---------------------------------------------- |
| `npm run dev`     | Servidor de desarrollo en `localhost:4321`     |
| `npm run build`   | Compila el sitio de producción en `./dist/`    |
| `npm run preview` | Sirve localmente el build de `./dist/`         |
| `npm run astro`   | CLI de Astro (`astro add`, `astro check`, …)   |

## Estructura

```text
landing-ivandev/
├── public/                  # assets servidos tal cual (favicon, logos, CV, og-image, robots, sitemap)
├── src/
│   ├── components/          # secciones: Hero, About, TechStack, Projects, CTA…
│   │   └── components/      # piezas internas: ArchDiagram (diagrama del hero), navegador
│   ├── layouts/
│   │   └── Layout.astro     # <head>, SEO, fondo global y footer
│   ├── pages/
│   │   └── index.astro      # ruta única
│   └── styles/              # CSS global (Tailwind + fuentes)
├── astro.config.mjs         # site + Tailwind
├── tsconfig.json
└── package.json
```

## Despliegue

El sitio se despliega en **Vercel**. Cada push a `main` genera un deploy automático. Para un build de producción local:

```bash
npm run build        # salida en ./dist/
npx vercel --prod    # (opcional) deploy manual con la CLI de Vercel
```

---

<div align="center">

Hecho por **Ivan Diaz** — [GitHub](https://github.com/freykill) · [LinkedIn](https://www.linkedin.com/in/ifabridiaz/) · [Sitio](https://landing-ivandev.vercel.app/)

</div>
