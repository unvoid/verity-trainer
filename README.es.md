# Verity Trainer

[![CI](https://github.com/unvoid/verity-trainer/actions/workflows/ci.yml/badge.svg)](https://github.com/unvoid/verity-trainer/actions/workflows/ci.yml)
[![Licencia: MIT](https://img.shields.io/badge/licencia-MIT-blue.svg)](LICENSE)

[English](README.md) · **Español**

Herramienta para practicar los intercambios de símbolos de **Verity**, el cuarto encuentro de la raid *Filo de la Salvación* de Destiny 2.

**Web:** https://veritytrainer.vercel.app/

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/screenshot-dark-es.jpg">
  <img alt="Verity Trainer: callouts de la sala interior, estatuas de la sala de disección y símbolos de los caballeros" src="docs/images/screenshot-light-es.jpg">
</picture>

## Funcionalidades

- **Puntos de partida aleatorios** que cumplen las reglas del encuentro.
- **Recrea tu partida:** elige los callouts de la sala interior y las formas de las estatuas que estás viendo en el juego.
- **Toca o arrastra** los símbolos hasta las estatuas; también se puede jugar con teclado.
- **Solución más corta:** una búsqueda en anchura calcula el mínimo de intercambios y muestra la secuencia óptima al terminar.
- **Pistas:** símbolos de cada estatua, choques con su callout, estatuas válidas y mínimo pendiente.
- **Modo desafío:** además, cada estatua debe acabar como una forma pura (esfera, cubo o pirámide).
- **Símbolos por rondas:** derrota a los caballeros para conseguir sus símbolos, que caducan si no los usas; después, derrota a los ogros para que vuelvan los caballeros.
- **La sala de Verity de fondo**, con niebla y polvo de nieve opcional.
- **Tema claro y oscuro.**
- **Manual de uso** integrado en la web.
- **Español e inglés.**

## Instalación

Requisitos: **Node.js 26** o superior y **npm 11** o superior (ver `.node-version`).

```sh
git clone https://github.com/unvoid/verity-trainer.git
cd verity-trainer
npm install
npm run dev
```

El `.npmrc` del proyecto fija el registro público de npm y activa `engine-strict`: con una versión de Node anterior, la instalación falla desde el principio.

## Scripts

| Comando | Qué hace |
|---|---|
| `npm run dev` | Servidor de desarrollo |
| `npm run build` | Build de producción en `dist/` |
| `npm run preview` | Sirve el build en local |
| `npm run check` | Comprobación de tipos (Svelte y TypeScript) |
| `npm test` | Ejecuta los tests una vez |
| `npm run test:watch` | Tests en modo observación |

## Funcionalidades por versión

Se activan o desactivan al compilar con variables de entorno. La configuración publicada está en `.env.production`; para desarrollo, copia `.env.example` como `.env` (git lo ignora) y activa lo que quieras probar:

```sh
VITE_FEATURE_HINTS=true
VITE_FEATURE_CHALLENGE_MODE=true
VITE_FEATURE_SYMBOL_ROUNDS=true
VITE_SITE_URL=https://veritytrainer.vercel.app
VITE_REPO_URL=https://github.com/unvoid/verity-trainer
```

Una funcionalidad desactivada no aparece en la interfaz y se muestra como "Próximamente" en el manual de uso. Una variable sin definir deja la funcionalidad activada. `VITE_REPO_URL` enlaza el repositorio en el pie de página; déjala vacía para ocultar el enlace.

## Tecnología

- [Svelte 5](https://svelte.dev/) + TypeScript, con [Vite](https://vite.dev/)
- [Vitest](https://vitest.dev/) para la lógica del dominio, los stores y el i18n
- Formas y escena dibujadas en SVG, polvo de nieve en un canvas 2D; sin librerías 3D ni de interfaz
- [Montserrat](https://fonts.google.com/specimen/Montserrat) (SIL Open Font License), alojada con el proyecto mediante `@fontsource-variable/montserrat`
- Web estática: basta con publicar el contenido de `dist/`

## Documentación

En [`docs/`](docs/):

- [Mecánica del encuentro](docs/mecanica.md)
- [Arquitectura](docs/arquitectura.md)
- [Estética](docs/estetica.md)
- [Tono y vocabulario](docs/tono.md)

## Créditos

- Inspirado en **[Verity Simulator](https://verity.cabotmc.dev/)** de EggAllocationService ([repositorio](https://github.com/EggAllocationService/verity-sim)). Este proyecto es una implementación independiente y no reutiliza su código.
- La "Shape Reference Guide" de la comunidad, creada por Nec, se ha usado como referencia.
- Destiny 2 es una marca de Bungie, Inc. Este es un proyecto de fans no oficial, sin relación con Bungie ni respaldado por ella, y no usa recursos oficiales.

## Licencia

[MIT](LICENSE)
