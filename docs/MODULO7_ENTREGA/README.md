# Módulo 7 — Carpeta de entrega y dependencias

Esta carpeta reúne **la documentación de requisitos**, el **listado de dependencias npm** y los **manifiestos** (`package.json` / `package-lock.json`) para reproducir el entorno del proyecto **ClimaTorre** sin ambigüedad.

> El **código fuente** de la aplicación está en la raíz del repositorio (`src/`, `index.html`, `vite.config.js`, etc.). Aquí no se duplica todo el código: se documenta qué cumple la rúbrica y cómo instalar dependencias.

## Contenido

| Archivo / carpeta | Propósito |
|-------------------|-----------|
| [01_LEEME_PRIMERO.md](./01_LEEME_PRIMERO.md) | Cómo usar esta carpeta y orden sugerido de lectura |
| [02_REQUISITOS_RUBRICA.md](./02_REQUISITOS_RUBRICA.md) | Rúbrica M7 completa con criterio → evidencia en el proyecto |
| [03_DEPENDENCIAS_NPM.md](./03_DEPENDENCIAS_NPM.md) | Paquetes directos y rol de cada uno respecto a la rúbrica |
| [04_MAPA_CODIGO_REQUISITOS.md](./04_MAPA_CODIGO_REQUISITOS.md) | Rutas, store, servicios y vistas clave |
| `dependencias_manifiestos/` | Copia de `package.json` y `package-lock.json` para `npm ci` / `npm install` |
| `scripts/` | Scripts para instalar dependencias desde la raíz del repo |

## Instalación rápida de dependencias (desde la raíz del repo)

Desde la **raíz del repositorio** (`weather-frontend-m3/`):

```bash
npm install
```

O instalación **reproducible** usando el lockfile:

```bash
npm ci
```

En Windows puedes ejecutar `scripts\instalar_dependencias.bat` (desde `docs\MODULO7_ENTREGA`).

## Requisito de entrega (ZIP)

Para la entrega académica, comprime el **proyecto completo** (incluyendo `src/`, configuración y, si tu docente lo permite, **sin** `node_modules` para reducir tamaño; basta con `package-lock.json` + `npm install`). Incluye este directorio `docs/MODULO7_ENTREGA/` dentro del ZIP como **anexo de requisitos y dependencias**.
