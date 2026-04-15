# Do's and Don'ts - Iron & Marrow

## Do's ✅

### Usar Asimetría

Coloca headlines `display-lg` descentrados, superpuestos sobre imágenes de alto contraste.

```html
<section class="hero asymmetric">
  <h1 class="hero-title">TÍTULO</h1>
  <div class="hero-image">
    <img src="boxing.jpg" alt="Boxeo" />
  </div>
</section>
```

```css
.hero.asymmetric .hero-title {
  position: relative;
  z-index: 1;
  margin-left: 10%;
}

.hero.asymmetric .hero-image {
  position: absolute;
  right: 0;
  top: 0;
  width: 60%;
}
```

---

### Abrazar la Oscuridad

Mantén el 90% de la UI en el rango `surface` y `surface_container`.

```css
.page {
  background: #131313;
}

.section {
  background: #1c1b1b;
}

.card {
  background: #2a2a2a;
}
```

---

### Usar Bordes Rectos

Cada componente debe tener `0px` radius. La redondez indica "suavidad", lo cual es antitético a esta marca.

```css
.btn {
  border-radius: 0px; /* Siempre */
}

.card {
  border-radius: 0px; /* Siempre */
}

.input {
  border-radius: 0px; /* Siempre */
}
```

---

### Usar Gradientes para CTAs

Los botones primarios deben usar gradiente, no color plano.

```css
.btn-primary {
  background: linear-gradient(135deg, #ffb3ac 0%, #d32f2f 100%);
}
```

---

### Usar Glass Effect para Overlays

Para navbars y modals flotantes.

```css
.navbar {
  background: rgba(32, 31, 31, 0.85);
  backdrop-filter: blur(20px);
}
```

---

## Don'ts ❌

### No Usar Divisores

Nunca uses líneas horizontales para separar contenido. Usa el spacing scale para crear separación basada en el vacío.

```css
/* ❌ MAL */
.card {
  border-bottom: 1px solid #464747;
}

/* ✅ BIEN */
.card {
  padding-bottom: 4rem;
}

/* ✅ BIEN - Cambio de fondo */
.card-header {
  background: #353534;
}
```

---

### No Usar Sombras Blandas

Evita el look "Material Design". Si se ve como una app estándar, ha fallado.

```css
/* ❌ MAL - Material Design */
box-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);

/* ✅ BIEN - Ambient Glow */
box-shadow: 0 24px 24px 0 rgba(70, 71, 71, 0.06);
```

---

### No Usar Color para Decoración

El rojo (#D32F2F) es un arma. Solo úsalo para cosas que requieren acción inmediata o representan el "alma" de la marca.

```css
/* ❌ MAL - Rojo decorativo */
.text-red {
  color: #d32f2f; /* Solo para decoration! */
}

/* ✅ BIEN - Rojo funcional */
.btn-primary {
  background: linear-gradient(...); /* CTA = acción */
}

.icon.active {
  stroke: #d32f2f; /* Estado activo = atención */
}
```

---

### No Usar Bordes de Alta Opacidad

Los bordes de alto contraste rompen la inmersión "Noir".

```css
/* ❌ MAL */
border: 1px solid #464747; /* 100% opacity */

/* ✅ BIEN - Ghost Border */
border: 1px solid rgba(91, 64, 61, 0.15); /* 15% opacity */
```

---

### No Usar Tipografía Suave

Evita fonts redondeadas o pesos ligeros para headlines.

```css
/* ❌ MAL */
h1 {
  font-family: 'Nunito', sans-serif;
  font-weight: 300;
}

/* ✅ BIEN */
h1 {
  font-family: 'Space Grotesk', sans-serif;
  font-weight: 700;
  letter-spacing: -0.05em;
}
```

---

## Checklist de Calidad

Antes de entregar, verifica:

- [ ] ¿Todos los bordes tienen `0px` radius?
- [ ] ¿Los colores de fondo siguen la jerarquía de capas?
- [ ] ¿Los botones primarios usan gradiente?
- [ ] ¿No hay divisores horizontales?
- [ ] ¿Las sombras son "Ambient Glow", no Material Design?
- [ ] ¿Los bordes son "Ghost Border" (15% opacity)?
- [ ] ¿El rojo (#D32F2F) solo se usa para CTAs y estados activos?
- [ ] ¿Los headlines usan Space Grotesk con letter-spacing negativo?
- [ ] ¿El body usa Inter con line-height generoso (1.5+)?

---

## Anti-Patrones Visuales

### ❌ UI Genérica

```
┌─────────────────────────────┐
│  ●●●●●●●●●●●●●●●●●●●●●●●●  │  ← Demasiados elementos
├─────────────────────────────┤
│  Título        [Botón]      │  ← Divisor horizontal
│  ─────────────────────────  │
│  Descripción               │
│                             │
│  [Card 1]  [Card 2]  [Card]│  ← Bordes redondeados suaves
└─────────────────────────────┘
```

### ✅ UI Brutalist Ring

```
┌─────────────────────────────┐
│                             │  ← Sin bordes, solo cambios de fondo
│  TÍTULO PRINCIPAL           │  ← Space Grotesk, off-center
│  Descripción clara          │  ← Inter, alto contraste
│                             │
│    ┌─────┐ ┌─────┐ ┌─────┐ │
│    │Card │ │Card │ │Card │ │  ← 0px radius, capas tonales
│    └─────┘ └─────┘ └─────┘ │
│                             │
│  [CTA PRINCIPAL]            │  ← Gradiente rojo
└─────────────────────────────┘
```
