# Base-inicial# Instrucciones para GitHub Copilot

## Propósito del proyecto
Este repositorio contiene una aplicación web moderna de gestión de tareas (Todo App) construida con React y TypeScript. El objetivo es proporcionar una interfaz rápida, accesible y con buenas prácticas de accesibilidad y testing.

## Tecnologías principales
- React 18 + TypeScript
- Vite como bundler y dev server
- Tailwind CSS para estilos
- React Router v6 para navegación
- Vitest + React Testing Library para tests
- ESLint + Prettier para linting y formateo

## Arquitectura de alto nivel
- Monorepo simple (todo en un solo paquete).
- Componentes funcionales con hooks.
- Estado local con useState/useReducer; no se usa estado global en esta versión inicial.
- Rutas definidas en src/routes/.

## Estructura de carpetas
- `src/`: código fuente principal
  - `components/`: componentes reutilizables
  - `pages/`: componentes de página/ruta
  - `hooks/`: custom hooks
  - `utils/`: funciones de utilidad
  - `types/`: definiciones de tipos TypeScript
  - `App.tsx`: punto de entrada principal
  - `main.tsx`: bootstrap de la app
- `tests/`: tests unitarios y de componentes
- `public/`: assets estáticos
- `.github/`: workflows y configuraciones de GitHub

## Comandos importantes
- `npm install`: instalar dependencias
- `npm run dev`: iniciar servidor de desarrollo (http://localhost:5173)
- `npm run build`: generar build de producción
- `npm run preview`: previsualizar build
- `npm run test`: ejecutar tests
- `npm run lint`: ejecutar ESLint
- `npm run format`: formatear con Prettier

## Convenciones de código
- Usa functional components y hooks exclusivamente.
- Nombra componentes en PascalCase.
- Archivos de componentes: .tsx
- Archivos de estilos: Tailwind en línea o clases utilitarias.
- Tipado estricto: evita `any`, usa tipos explícitos.
- Commits siguen Conventional Commits (feat:, fix:, chore:, etc.).

## Notas adicionales para Copilot
- Prioriza sugerencias accesibles (aria-labels, roles semánticos).
- Cuando generes componentes, incluye propTypes o interfaces TypeScript.
- Los tests deben usar `@testing-library/react` y seguir el patrón arrange-act-assert.
- Evita dependencias externas innecesarias; mantén el proyecto ligero.

¡Gracias por ayudar a mantener este código limpio, tipado y testeado!
