# ClimaTorre

Soy Miguel Lucero y este es mi proyecto **ClimaTorre**: una SPA (Single Page Application) para consultar el clima en Torres del Paine (circuitos W y O). En el módulo actual incorporo autenticación, estado global con Vuex y rutas condicionadas por sesión.

## Alcance

| Área | Descripción |
|------|-------------|
| Front-end | Vue 3, Vue Router 4, Vuex 4 |
| Datos climáticos | API Open-Meteo (coordenadas por lugar) |
| Autenticación | Simulación en cliente (`src/services/authService.js`); sin backend obligatorio |

## Modelo de usuario y persistencia

Gestiono el estado de autenticación y las preferencias en Vuex (`src/store/index.js`). La persistencia en el navegador usa las claves de la tabla siguiente.

| Campo en el estado | Contenido |
|--------------------|-----------|
| Identidad | `id`, `nombre`, `email` (sin contraseña en memoria de aplicación) |
| Favoritos | `favoriteIds` (identificadores numéricos de lugares) |
| Preferencias | `tempUnit` (Celsius o Fahrenheit), `theme` (claro u oscuro) |

| Clave `localStorage` | Uso |
|----------------------|-----|
| `climatorre_vuex_session` | Sesión de usuario autenticado |
| `climatorre_guest_*` / `tempUnit` / `theme` | Preferencias de invitado y compatibilidad |

## Rutas de autenticación y áreas restringidas

| Ruta | Acceso | Función |
|------|--------|---------|
| `/login` | Público | Formulario de inicio de sesión |
| `/registro` | Público | Registro simulado (persistencia local) |
| `/favoritos` | Autenticado | Listado de lugares marcados como favoritos |
| `/preferencias-clima` | Autenticado | Configuración de unidad térmica y tema visual |

Sin sesión, las rutas protegidas redirigen a `/login` con el parámetro `redirect` para volver tras un inicio de sesión válido.

## Credenciales de prueba (entorno demo)

| Usuario | Contraseña |
|---------|------------|
| demo@climatorre.cl | demo123 |
| explorador@example.com | paine2025 |

## Requisitos previos

- Node.js 18 LTS o superior (recomendado)
- npm (incluido con Node.js)

## Instalación

```bash
git clone https://github.com/miguellucero123/weather-frontend-m3.git
cd weather-frontend-m3
npm install
```

## Ejecución en desarrollo

```bash
npm run dev
```

El servidor de desarrollo de Vite queda en el puerto **5174** por defecto (`vite.config.js`). URL local: `http://localhost:5174/`. Si el puerto está ocupado, Vite elige el siguiente disponible.

## Compilación y vista previa de producción

```bash
npm run build
npm run preview
```

## Stack tecnológico

| Componente | Versión declarada (referencia) |
|------------|--------------------------------|
| Vue | 3.x |
| Vue Router | 4.x |
| Vuex | 4.x |
| Vite | 5.x |
| Iconografía | Lucide Vue Next |
| Estilos | CSS / SCSS (según rutas del proyecto) |

## Repositorio

Código fuente: [miguellucero123/weather-frontend-m3](https://github.com/miguellucero123/weather-frontend-m3)

## Documentación complementaria

En [`docs/MODULO7_ENTREGA/`](./docs/MODULO7_ENTREGA/) documenté la matriz de requisitos del módulo, el listado de dependencias npm y copias de `package.json` y `package-lock.json` para un despliegue reproducible. El resto de guías está en [`docs/`](./docs/).

## Mejoras pendientes

Las mejoras que propongo sobre el estado actual están en [`docs/MEJORAS_ENFOQUE_SENIOR.md`](./docs/MEJORAS_ENFOQUE_SENIOR.md), con criterios de priorización y límites respecto a la rúbrica del módulo.

## Resolución de incidencias (desarrollo local)

Si otra aplicación en el mismo origen registró un Service Worker en `localhost:5173`, pueden aparecer errores de caché o respuestas inconsistentes. En ese caso, desregistra los Service Workers desde las herramientas de desarrollo del navegador (Application → Service Workers) o usa una ventana privada. El puerto 5174 en Vite reduce el solapamiento con otros proyectos locales.

---

Proyecto académico — Módulo 7 (autenticación y personalización con Vuex).
