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

### Design System - Iron & Marrow
**OBLIGATORIO:** Consultar `docs/design-system/` como fuente única de verdad para TODA la implementación visual de la página web.

Este design system contiene:
- **SPEC.md**: Especificación completa "Kinetic Noir" - filosofía y reglas de diseño
- **COLORS.md**: Paleta de 30+ colores con tokens CSS (fondo #131313, primario #D32F2F)
- **TYPOGRAPHY.md**: Sistema tipográfico (Space Grotesk headlines, Inter body)
- **COMPONENTS.md**: Especificación de componentes (botones, cards, inputs, navbar, footer)
- **ELEVATION.md**: Sistema de profundidad tonal
- **DOS_AND_DONTS.md**: Guías visuales de estilo

**Reglas clave del design system:**
- Bordes de 0px (nunca redondeados)
- Sin divisores horizontales
- Gradiente rojo para CTAs principales
- Sombras "Ambient Glow" (no Material Design)
- Ghost Border al 15% de opacidad

### Archivos de Referencia Adicionales
- Animaciones: `AGENTS/01-animaciones.md`
- Componentes: `AGENTS/02-componentes.md`
- Colores: `AGENTS/03-colores.md`

## Reglas de Desarrollo
1. Todo debe construirse con componentes reutilizables
2. Animaciones en scroll con Framer Motion
3. Paleta oscura con acentos en rojo
4. Respetar preferencias `prefers-reduced-motion`
