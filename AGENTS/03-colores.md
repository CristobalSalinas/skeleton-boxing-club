# Colores - Skeleton Boxing Club

## Paleta Principal

### Fondos Oscuros
```
--color-bg-primary: #0a0a0a       // Negro profundo
--color-bg-secondary: #141414     // Gris muy oscuro
--color-bg-card: #1a1a1a          // Gris oscuro para cards
--color-bg-elevated: #242424      // Elementos elevados
```

### Rojo (Acento Boxing)
```
--color-accent: #dc2626           // Rojo primario
--color-accent-light: #ef4444     // Rojo hover
--color-accent-dark: #b91c1c      // Rojo pressed
--color-accent-muted: #7f1d1d     // Rojo apagado ( backgrounds )
```

### Texto
```
--color-text-primary: #f5f5f5     // Blanco suave
--color-text-secondary: #a3a3a3   // Gris claro
--color-text-muted: #737373       // Gris para texto secundario
```

### Bordes
```
--color-border: #262626           // Borde sutil
--color-border-hover: #404040     // Borde hover
```

## Tailwind Config

```typescript
// tailwind.config.ts
export default {
  theme: {
    extend: {
      colors: {
        bg: {
          primary: '#0a0a0a',
          secondary: '#141414',
          card: '#1a1a1a',
          elevated: '#242424'
        },
        accent: {
          DEFAULT: '#dc2626',
          light: '#ef4444',
          dark: '#b91c1c',
          muted: '#7f1d1d'
        },
        content: {
          primary: '#f5f5f5',
          secondary: '#a3a3a3',
          muted: '#737373'
        }
      }
    }
  }
}
```

## Nuxt UI Theme
Extender el tema de Nuxt UI para matching:

```typescript
// app.config.ts
export default defineAppConfig({
  ui: {
    theme: {
      colors: {
        primary: '#dc2626',
        // ... resto de overrides
      }
    }
  }
})
```

## Uso en Componentes

```vue
<template>
  <section class="bg-bg-primary text-content-primary">
    <h1 class="text-accent">Boxeo</h1>
    <p class="text-content-secondary">Filosofía del club</p>
  </section>
</template>
```

## Contraste Accesibilidad
- Texto claro sobre fondo oscuro: ratio mínimo 4.5:1
- Rojo acento sobre negro: usar solo para elementos interactivos o highlights
- NO usar rojo para texto largo (problemas de lectura)
