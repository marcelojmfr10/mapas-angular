# AGENTS.md — 08-maps-app

Mapas con Mapbox GL: pantalla completa, marcadores y listado de propiedades con mini-mapas.

## Stack

- Angular 19.0.0
- TypeScript 5.6.2
- Tailwind CSS 4.1.10
- daisyUI 5.0.43
- RxJS 7.8.0
- Mapbox GL 3.13.0

## Comandos

Gestor de paquetes: `pnpm`.

| Comando | Ejecuta |
|---|---|
| `pnpm start` | `ng serve` |
| `pnpm run build` | `ng build` |
| `pnpm run watch` | `ng build --watch --configuration development` |
| `pnpm test` | `ng test` |
| `pnpm run set-envs` | `node ./scripts/set-envs.js` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/app/pages/` | fullscreen-map, markers, houses |
| `src/app/maps/components/` | mini-map |
| `src/app/shared/` | navbar |
| `scripts/set-envs.js` | Genera `src/environments/*` desde `.env` |

## Arquitectura

- Cada página instancia su mapa Mapbox sobre un elemento del DOM y mantiene estado con signals/componente.
- La API key se inyecta en build vía `set-envs`.

## Convenciones

- Componentes standalone (sin NgModules), bootstrap con `bootstrapApplication` y providers en `app.config.ts`.
- Rutas en `app.routes.ts`; una pantalla nueva = página en `pages/` + entrada en rutas.
- Archivos `*.component.ts` con plantilla `.html` separada.

## Precauciones

- Ejecutar `set-envs` antes de arrancar: sin `MAPBOX_KEY` falla.
- No editar `src/environments/*` a mano: se sobrescriben.
- Variables de entorno: `MAPBOX_KEY`. No versionar valores reales.

Más detalle en [README.md](./README.md).
