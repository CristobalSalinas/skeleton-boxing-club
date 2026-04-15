# Animaciones - Skeleton Boxing Club

## Librería
Usar `@vueuse/motion` para animaciones en Vue/Nuxt compatible con Framer Motion.

## Principio General
Animaciones basadas en scroll usando Intersection Observer. Los elementos aparecen con efectos suaves al entrar en viewport.

## Animaciones Base

### Fade In + Slide Up
```typescript
const variants = {
  initial: { opacity: 0, y: 30 },
  enter: { opacity: 1, y: 0 }
}
```

### Stagger (elementos hermanos)
```typescript
const stagger = {
  delayChildren: 0.1,
  staggerChildren: 0.08
}
```

## Directivas Personalizadas

Crear directivas `v-motion` para aplicar animaciones:

```typescript
// directives/useMotion.ts
export const motion = {
  mounted(el: HTMLElement, binding: any) {
    const { initial, enter, delay = 0 } = binding.value
    useMotion(el, {
      initial: initial || { opacity: 0, y: 30 },
      enter: enter || { opacity: 1, y: 0, transition: { delay } }
    })
  }
}
```

## Composable para Scroll Animation

```typescript
// composables/useScrollAnimation.ts
export function useScrollAnimation(options = {}) {
  const isVisible = ref(false)
  const el = ref<HTMLElement | null>(null)

  onMounted(() => {
    const observer = new IntersectionObserver(
      ([entry]) => { isVisible.value = entry.isIntersecting },
      { threshold: 0.1, ...options }
    )
    if (el.value) observer.observe(el.value)
  })

  return { el, isVisible }
}
```

## Reducir Animaciones
Si el usuario tiene `prefers-reduced-motion: reduce`, deshabilitar o reducir significativamente las animaciones.

```typescript
const prefersReducedMotion = useMediaQuery('(prefers-reduced-motion: reduce)')
```

## Props de Animación
Cada componente debe aceptar props opcionales:
- `animateOnce`: boolean (default: true)
- `delay`: number (default: 0)
- `duration`: number (default: 400)
