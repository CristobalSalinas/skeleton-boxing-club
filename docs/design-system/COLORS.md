# Sistema de Colores - Iron & Marrow

## Filosofía

Nuestra paleta está enraizada en el "vacío". Usamos negros profundos y grises desaturados para permitir que el **Rojo Boxing** (#D32F2F) tenga máximo impacto.

## Regla "No-Line"

Para mantener una sensación premium y editorial, **se prohíben estrictamente los bordes sólidos de 1px para seccionar contenido.** La separación debe lograrse a través de cambios de fondo.

---

## Paleta de Colores Base

### Backgrounds (Fondos)

| Token | Hex | Uso |
|-------|-----|-----|
| `background` | #131313 | Fondo principal |
| `surface` | #131313 | Superficie base |
| `surface_dim` | #131313 | Superficie atenuada (piso del gimnasio) |
| `surface_bright` | #393939 | Superficie brillante |

### Surface Containers (Sistema de Profundidad)

| Token | Hex | Nivel | Uso |
|-------|-----|-------|-----|
| `surface_container_lowest` | #0e0e0e | 0 | Capa más profunda |
| `surface_container_low` | #1c1b1b | 1 | Colchoneta del ring |
| `surface_container` | #201f1f | 2 | Contenedor base |
| `surface_container_high` | #2a2a2a | 3 | Cards elevados |
| `surface_container_highest` | #353534 | 4 | El atleta (máximo contraste) |
| `surface_variant` | #353534 | - | Variante de superficie |

---

## Colores Primarios

| Token | Hex | Uso |
|-------|-----|-----|
| `primary` | #ffb3ac | Rojo claro (CTA hover, texto importante) |
| `primary_container` | #d32f2f | **Rojo Boxing** (color de marca, CTAs activos) |
| `primary_fixed` | #ffdada6 | Rojo fijo claro |
| `primary_fixed_dim` | #ffb3ac | Rojo fijo atenuado |
| `on_primary` | #680008 | Texto sobre primary |
| `on_primary_container` | #fff2f0 | Texto sobre primary_container |
| `on_primary_fixed` | #410003 | Texto sobre primary_fixed |
| `on_primary_fixed_variant` | #930010 | Variante de texto sobre primary_fixed |
| `surface_tint` | #ffb3ac | Tint de superficie |

---

## Colores Secundarios

| Token | Hex | Uso |
|-------|-----|-----|
| `secondary` | #c7c6c6 | Gris claro |
| `secondary_container` | #464747 | Gris oscuro para contenedores |
| `secondary_fixed` | #e3e2e2 | Gris fijo |
| `secondary_fixed_dim` | #c7c6c6 | Gris fijo atenuado |
| `on_secondary` | #2f3031 | Texto sobre secondary |
| `on_secondary_container` | #b5b5b5 | Texto sobre secondary_container |
| `on_secondary_fixed` | #1b1c1c | Texto sobre secondary_fixed |
| `on_secondary_fixed_variant` | #464747 | Variante de texto sobre secondary_fixed |

---

## Colores Terciarios

| Token | Hex | Uso |
|-------|-----|-----|
| `tertiary` | #c6c6c7 | Gris neutro |
| `tertiary_container` | #6f7070 | Gris para contenedores |
| `tertiary_fixed` | #e2e2e2 | Gris fijo |
| `tertiary_fixed_dim` | #c6c6c7 | Gris fijo atenuado |
| `on_tertiary` | #2f3131 | Texto sobre tertiary |
| `on_tertiary_container` | #f5f5f5 | Texto sobre tertiary_container |
| `on_tertiary_fixed` | #1a1c1c | Texto sobre tertiary_fixed |
| `on_tertiary_fixed_variant` | #454747 | Variante de texto sobre tertiary_fixed |

---

## Colores de Error

| Token | Hex | Uso |
|-------|-----|-----|
| `error` | #ffb4ab | Rojo error |
| `error_container` | #93000a | Contenedor de error |
| `on_error` | #690005 | Texto sobre error |
| `on_error_container` | #ffdad6 | Texto sobre error_container |

---

## Colores de Superficie (On)

| Token | Hex | Uso |
|-------|-----|-----|
| `on_background` | #e5e2e1 | Texto sobre background |
| `on_surface` | #e5e2e1 | Texto principal sobre superficie |
| `on_surface_variant` | #e4beba | Texto variante sobre superficie |
| `inverse_on_surface` | #313030 | Texto sobre superficie inversa |
| `inverse_surface` | #e5e2e1 | Superficie inversa |

---

## Bordes y Outlines

| Token | Hex | Uso |
|-------|-----|-----|
| `outline` | #ab8985 | Borde visible |
| `outline_variant` | #5b403d | Borde sutil (Ghost Border: 15% opacity) |

---

## Colores Inversos

| Token | Hex | Uso |
|-------|-----|-----|
| `inverse_primary` | #ba1a20 | Primary en contexto inverso |

---

## Implementación CSS (Tailwind)

```css
/* Backgrounds */
--color-background: #131313;
--color-surface: #131313;
--color-surface-dim: #131313;
--color-surface-bright: #393939;

/* Surface Containers */
--color-surface-container-lowest: #0e0e0e;
--color-surface-container-low: #1c1b1b;
--color-surface-container: #201f1f;
--color-surface-container-high: #2a2a2a;
--color-surface-container-highest: #353534;
--color-surface-variant: #353534;

/* Primary */
--color-primary: #ffb3ac;
--color-primary-container: #d32f2f;
--color-on-primary: #680008;
--color-on-primary-container: #fff2f0;

/* Secondary */
--color-secondary: #c7c6c6;
--color-secondary-container: #464747;
--color-on-secondary: #2f3031;
--color-on-secondary-container: #b5b5b5;

/* Tertiary */
--color-tertiary: #c6c6c7;
--color-tertiary-container: #6f7070;
--color-on-tertiary: #2f3131;
--color-on-tertiary-container: #f5f5f5;

/* Error */
--color-error: #ffb4ab;
--color-error-container: #93000a;
--color-on-error: #690005;
--color-on-error-container: #ffdad6;

/* On Colors */
--color-on-background: #e5e2e1;
--color-on-surface: #e5e2e1;
--color-on-surface-variant: #e4beba;

/* Outlines */
--color-outline: #ab8985;
--color-outline-variant: #5b403d;
```

---

## Gradientes

### Primary CTA Gradient (135deg)

```css
background: linear-gradient(135deg, #ffb3ac 0%, #d32f2f 100%);
```

### Glass Overlay

```css
background: rgba(32, 31, 31, 0.85);
backdrop-filter: blur(20px);
```
