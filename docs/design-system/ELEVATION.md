# Sistema de Elevación y Profundidad - Iron & Marrow

## Filosofía

En este sistema, "Elevación" no significa "Drop Shadow". Significa **Tonal Layering** (capas tonales).

La profundidad se logra apilando tokens de superficie, no agregando sombras complejas. Tratamos la UI como una serie de placas físicas apiladas.

---

## Sistema de Capas

### Jerarquía Visual

```
┌─────────────────────────────────────────────┐
│  Level 4: surface_container_highest (#353534)  │  ← El Atleta (máximo contraste)
├─────────────────────────────────────────────┤
│  Level 3: surface_container_high (#2a2a2a)      │  ← Cards elevados
├─────────────────────────────────────────────┤
│  Level 2: surface_container (#201f1f)           │  ← Contenedor base
├─────────────────────────────────────────────┤
│  Level 1: surface_container_low (#1c1b1b)      │  ← Colchoneta del ring
├─────────────────────────────────────────────┤
│  Level 0: surface / surface_dim (#131313)       │  ← Piso del gimnasio (base)
└─────────────────────────────────────────────┘
```

---

## Tabla de Tokens de Profundidad

| Nivel | Token | Hex | Uso |
|-------|-------|-----|-----|
| 4 (Alto) | `surface_container_highest` | #353534 | Elementos que requieren máximo contraste, headers de cards |
| 3 | `surface_container_high` | #2a2a2a | Cards, componentes elevados, modals |
| 2 | `surface_container` | #201f1f | Contenedores de sección, navbars con glass |
| 1 | `surface_container_low` | #1c1b1b | Secciones alternas, backgrounds de página |
| 0 (Base) | `surface` / `surface_dim` | #131313 | Fondo principal, base de la UI |

---

## Shadow "Ambient Glow"

**Regla:** Las sombras estándar están prohibidas. Si un elemento debe flotar, usa esta fórmula:

```css
/* Ambient Glow - Light hitting a dark object */
box-shadow: 0 24px 24px 0 rgba(70, 71, 71, 0.06);
```

**Fórmula:**
- **Blur:** 24px
- **Spread:** 0%
- **Color:** `on_secondary_fixed_variant` (#464747) al 6% de opacidad

**Ejemplo de uso:**
```css
.floating-element {
  background: #2a2a2a;
  box-shadow: 0 24px 24px 0 rgba(70, 71, 71, 0.06);
}
```

---

## Ghost Border (Frontera Fantasma)

Cuando un layout requiere un límite por accesibilidad, usa:

```css
/* Ghost Border - 15% opacity */
border: 1px solid rgba(91, 64, 61, 0.15);
```

**Regla:** Nunca usar bordes de alta opacidad. Esto rompe la inmersión "Noir".

---

## Ejemplos de Implementación

### Card Apilado

```html
<article class="card">
  <header class="card-header">
    <!-- Header usa surface_container_highest para contraste -->
  </header>
  <div class="card-body">
    <!-- Body usa surface_container_high -->
  </div>
</article>
```

```css
.card-header {
  background: #353534; /* Level 4 */
  padding: 1.5rem;
}

.card-body {
  background: #2a2a2a; /* Level 3 */
  padding: 1.5rem;
}
```

---

### Navbar Flotante

```html
<nav class="navbar glass">
  <!-- Contenido -->
</nav>
```

```css
.navbar.glass {
  position: fixed;
  top: 0;
  background: rgba(32, 31, 31, 0.85);
  backdrop-filter: blur(20px);
}
```

---

### Sección Alterna

```html
<section class="section section-alt">
  <!-- Contenido -->
</section>
```

```css
.section {
  background: #131313; /* Nivel base */
  padding: 6rem 2rem;
}

.section-alt {
  background: #1c1b1b; /* Nivel 1 - Colchoneta */
  padding: 6rem 2rem;
}
```

---

### Elemento Flotante (FAB, Toast)

```html
<button class="fab">
  <icon>+</icon>
</button>
```

```css
.fab {
  position: fixed;
  bottom: 2rem;
  right: 2rem;
  width: 56px;
  height: 56px;
  background: linear-gradient(135deg, #ffb3ac 0%, #d32f2f 100%);
  border: none;
  border-radius: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 24px 24px 0 rgba(70, 71, 71, 0.06);
  cursor: pointer;
}
```

---

## Anti-Patrones (No Hacer)

### ❌ Drop Shadow Estándar (Prohibido)

```css
/* MAL - Material Design look */
box-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
```

### ❌ Bordes Sólidos (Prohibido)

```css
/* MAL - Crea ruido visual */
border: 1px solid #464747;
```

### ❌ Múltiples Sombras (Prohibido)

```css
/* MAL - Demasiado efecto 3D */
box-shadow: 0 2px 4px rgba(0,0,0,0.2), 0 4px 8px rgba(0,0,0,0.1);
```

---

## Resumen Visual

```
┌────────────────────────────────────────────────────────────┐
│                     SUPERFICIE PRINCIPAL                    │
│  Background: #131313                                        │
│  Uso: Fondo de página, secciones base                       │
└────────────────────────────────────────────────────────────┘
                           ↓ (shift to #1c1b1b)
┌────────────────────────────────────────────────────────────┐
│                     COLCHONETA DEL RING                    │
│  Background: #1c1b1b                                        │
│  Uso: Secciones alternas, contenedores de página           │
└────────────────────────────────────────────────────────────┘
                           ↓ (shift to #2a2a2a)
┌────────────────────────────────────────────────────────────┐
│                     CARDS ELEVADOS                          │
│  Background: #2a2a2a                                        │
│  Uso: Cards de contenido, componentes elevados              │
└────────────────────────────────────────────────────────────┘
                           ↓ (shift to #353534)
┌────────────────────────────────────────────────────────────┐
│                     EL ATLETA                               │
│  Background: #353534                                        │
│  Uso: Headers de cards, elementos de máximo contraste       │
└────────────────────────────────────────────────────────────┘
```

---

## CSS Custom Properties

```css
:root {
  /* Depth Tokens */
  --elevation-0: #131313; /* Base */
  --elevation-1: #1c1b1b; /* Ring Mat */
  --elevation-2: #201f1f; /* Container */
  --elevation-3: #2a2a2a; /* Elevated */
  --elevation-4: #353534; /* Athlete */

  /* Ambient Glow */
  --shadow-ambient: 0 24px 24px 0 rgba(70, 71, 71, 0.06);

  /* Ghost Border */
  --border-ghost: 1px solid rgba(91, 64, 61, 0.15);
}
```
