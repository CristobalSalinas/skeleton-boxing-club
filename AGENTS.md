# Skeleton Boxing Club - Agentes

## Visión General
Landing page informativa para un club de boxeo. Muestra filosofía, integrantes, testimonios y fotos del lugar.

## Tech Stack
- **Framework**: Nuxt 3 + Vue 3
- **UI Components**: Nuxt UI
- **Estilos**: Tailwind CSS
- **Animaciones**: Framer Motion (@vueuse/motion)
- **Tipado**: TypeScript

## Convenciones Generales

### Responsivo
- Mobile-first design
- Breakpoints estándar Tailwind: sm, md, lg, xl, 2xl

### Código
- TypeScript para todo el código
- Componentes con archivos `.vue` en `PascalCase`
- Composables en `useNombre.ts`
- Props tipadas con TypeScript interfaces

### Archivos de Referencia
- Animaciones: `AGENTS/01-animaciones.md`
- Componentes: `AGENTS/02-componentes.md`
- Colores: `AGENTS/03-colores.md`

## Reglas de Desarrollo
1. Todo debe construirse con componentes reutilizables
2. Animaciones en scroll con Framer Motion
3. Paleta oscura con acentos en rojo
4. Respetar preferencias `prefers-reduced-motion`
