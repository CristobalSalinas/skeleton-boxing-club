# Componentes - Skeleton Boxing Club

## Filosofía
Toda la UI se construye con componentes reutilizables. Ningún bloque de UI se repite como código inline.

## Estructura de Archivos
```
components/
  base/                 # Componentes genéricos
    BaseButton.vue
    BaseSection.vue
    BaseCard.vue
    BaseHeading.vue
  layout/               # Estructura de página
    AppHeader.vue
    AppFooter.vue
  sections/             # Secciones de la landing
    HeroSection.vue
    PhilosophySection.vue
    TeamSection.vue
    TestimonialsSection.vue
    GallerySection.vue
    ContactSection.vue
```

## Nombrado
- Archivos: `PascalCase.vue`
- Componentes en templates: `<BaseButton />`, `<HeroSection />`

## Componente Base: BaseSection

Wrapper para cada sección con props:
```typescript
interface Props {
  id?: string
  dark?: boolean          // background oscuro
  padding?: 'sm' | 'md' | 'lg' | 'xl'
  animate?: boolean       // aplicar animaciones scroll (default: true)
}
```

## Componente Base: BaseButton

```typescript
interface Props {
  variant?: 'primary' | 'secondary' | 'outline'
  size?: 'sm' | 'md' | 'lg'
  href?: string
  to?: string
}
```

## Props Tipadas
Todos los componentes usan TypeScript interfaces para props:

```typescript
interface Props {
  title: string
  subtitle?: string
  image?: string
}

defineProps<Props>()
```

## Composable de Estado Compartido
Para estado que comparten múltiples componentes, usar composables:
- `useTheme()` - tema actual
- `useScrollProgress()` - progreso de scroll
- `useNavigation()` - estado del menú móvil

##Slots
Usar slots para contenido flexible:
```vue
<BaseSection>
  <template #header>...</template>
  <CustomContent />
</BaseSection>
```

## Responsivo
- Props de breakpoint: `mobileOnly`, `desktopOnly`, `hideOnMobile`
- Queries dentro del componente usando `useWindowSize()`
