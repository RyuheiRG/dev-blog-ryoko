# Ryoko

Sitio personal de **Ricardo Reyes Gómez (Ryoko / RyuheiRG)**: landing, bitácora y portafolio.
Frontend estático en Astro que consume la Content API de FastAPI en build time, con mocks como fallback para desarrollo.

- Sitio objetivo: `https://ryuheirg.dev` (dominio aún no comprado).
- Idioma: español `es-MX`.
- Tema: oscuro editorial, negro + carmesí + rojo.
- Deploy: Vercel, salida estática.

La documentación de producto, diseño, contrato y arquitectura vive en [`docs/`](./docs) y las reglas de trabajo en [`AGENTS.md`](./AGENTS.md).

## Stack

- Astro 5 + TypeScript estricto.
- Tailwind CSS 4 con tokens propios en `src/styles/global.css`.
- Zod para validar todo lo que llega del CMS.
- Markdown con unified/remark/rehype, sanitize y Shiki.
- Fuentes locales: Instrument Serif, Inter Variable y JetBrains Mono Variable.
- OG images generadas en build como PNG con `sharp`.

> TypeScript está fijado en 6.x porque `astro check` todavía no funciona con el compilador nativo de TypeScript 7.

## Requisitos

- Node.js 22 o superior.
- pnpm 12.6.0, fijado en `package.json` con `packageManager`. No usar npm ni yarn.

## Comandos

| Comando               | Qué hace                                                         |
| --------------------- | ---------------------------------------------------------------- |
| `pnpm install`        | Instala dependencias.                                            |
| `pnpm dev`            | Servidor de desarrollo en `http://localhost:4321`.               |
| `pnpm build`          | Build estático en `dist/`, con OG images e imágenes optimizadas. |
| `pnpm preview`        | Sirve el build local.                                            |
| `pnpm check`          | `astro check`: tipos y diagnósticos de Astro/TS.                 |
| `pnpm test`           | Tests unitarios con Vitest.                                      |
| `pnpm validate:mocks` | Valida los mocks contra los schemas Zod.                         |
| `pnpm format`         | Formatea con Prettier.                                           |
| `pnpm format:check`   | Verifica formato sin escribir.                                   |

## Variables de entorno

Copia `.env.example` a `.env` para desarrollo local. El archivo `.env` está ignorado por Git.

| Variable            | Uso                                                                                    |
| ------------------- | -------------------------------------------------------------------------------------- |
| `PUBLIC_SITE_URL`   | URL canónica del sitio. Default: `https://ryuheirg.dev`.                               |
| `CMS_USE_MOCKS`     | `false` consume la Content API real; `true` usa `src/data/mock/*` como fallback local. |
| `CMS_API_URL`       | Base de la Content API. Local: `http://localhost:8000`.                                |
| `CMS_API_TOKEN`     | Token público de lectura para el build. Nunca se expone al cliente.                    |
| `CMS_PREVIEW_TOKEN` | Token opcional para builds de preview con drafts (v1.1).                               |
| `METRICS_API_URL`   | Endpoint GraphQL de métricas. Local: `http://localhost:8002/graphql`.                  |
| `METRICS_SITE_KEY`  | Clave pública del sitio para métricas. No permite leer datos. Local: `dev-site-key`.   |
| `METRICS_DEBUG`     | `true` imprime errores de métricas en consola.                                         |
| `GITHUB_TOKEN`      | Token opcional para el script de datos de GitHub.                                      |

La Content API se consume en build; las métricas se envían desde el navegador. `CMS_API_TOKEN` y `CMS_PREVIEW_TOKEN` nunca llegan al HTML.

### Desarrollo con el CMS local

1. Levanta el stack de `ryoko-platform` con `docker compose up -d`. Content API queda en `:8000`, Metrics API en `:8002` y el admin en `:8080`.
2. Usa los valores locales de `.env.example`: `CMS_USE_MOCKS=false`, `CMS_API_URL=http://localhost:8000` y el token público configurado en el CMS.
3. Ejecuta `pnpm dev` o `pnpm build`. El cliente valida cada respuesta con Zod antes de renderizar.
4. Si el CMS no está disponible, vuelve a `CMS_USE_MOCKS=true` para trabajar con los mocks.

El CMS devuelve las portadas como URLs absolutas (`MEDIA_PUBLIC_BASE_URL`); en local apuntan a `http://localhost:8000/media`. En producción esa variable debe ser una URL pública HTTPS o las imágenes no cargarán.

Mientras el CMS no esté desplegado, `CMS_USE_MOCKS=true` en Production genera el sitio con mocks y emite un warning. No es el modo recomendado para el dominio final.

## Contenido y placeholders

- Los mocks viven en `src/data/mock/`; los textos largos, en `src/data/mock/posts/` y `src/data/mock/projects/`.
- Con `CMS_USE_MOCKS=false`, el contenido viene de la Content API. El seed del CMS replica los mocks.
- Frame-Data-Bayes todavía no tiene capturas. Su portada es tipográfica y muestra el aviso **Sin imagen todavía**.
- El correo público es un placeholder: `hola@ryuheirg.dev`.
- El dominio es configurable con `PUBLIC_SITE_URL`; no está comprado.
- Las imágenes locales se mapean por UUID en `src/lib/images.ts`. Las portadas nuevas del CMS se sirven por URL remota como `<img>` y no pasan por la optimización de Astro.

## Estructura

```text
src/
├── components/   # UI, layout, blog, proyectos, hero
├── data/         # schemas Zod y mocks
├── layouts/      # BaseLayout
├── lib/          # CMS, markdown, SEO, JSON-LD, fechas, media
├── pages/        # rutas Astro
├── scripts/      # analítica y comportamiento del UI
└── styles/       # tokens, global, prose
tests/            # Vitest
docs/             # producto, diseño, contrato, arquitectura
```

## Rutas principales

| Ruta                | Contenido                                 |
| ------------------- | ----------------------------------------- |
| `/`                 | Landing con hero de 3 etapas.             |
| `/blog`             | Índice de la bitácora.                    |
| `/blog/[slug]`      | Post con TOC, related posts y navegación. |
| `/proyectos`        | Índice de proyectos.                      |
| `/proyectos/[slug]` | Case study con ficha y galería.           |
| `/etiquetas`        | Índice de etiquetas.                      |
| `/sobre-mi`         | Biografía, stack, trayectoria y contacto. |
| `/privacidad`       | Política de privacidad.                   |
| `/rss.xml`          | Feed RSS.                                 |
| `/robots.txt`       | Reglas para crawlers.                     |
| `/og/[...slug].png` | OG images generadas en build.             |

## Deploy

1. Conecta el repo a Vercel.
2. Build command: `pnpm build`.
3. Output directory: `dist`.
4. Define `PUBLIC_SITE_URL`, `CMS_API_URL`, `CMS_API_TOKEN`, `CMS_USE_MOCKS=false`, `METRICS_API_URL` y `METRICS_SITE_KEY`.
5. En el CMS, configura `MEDIA_PUBLIC_BASE_URL` con una URL pública y agrega `https://ryuheirg.dev` a `CORS_ORIGINS` de Metrics API.
6. No configures `CMS_USE_MOCKS=true` en el dominio final.

## Estado

Integración local con la Content API validada: el build consume posts, proyectos, tags, landing y settings del CMS real, y el navegador envía métricas a la Metrics API. Pendientes: desplegar las APIs y apuntar `CMS_API_URL` a producción, dominio, correo definitivo, capturas de Frame-Data-Bayes, retrato en mayor resolución y generación de páginas de redirect.
