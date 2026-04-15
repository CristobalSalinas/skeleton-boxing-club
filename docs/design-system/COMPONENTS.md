# Componentes - Iron & Marrow

## Filosofía

Cada componente debe sentirse como equipamiento de boxeo: robusto, funcional, sin adornos innecesarios. Bordes rectos (0px), colores de alto contraste, interacciones táctiles.

---

## Botones (Buttons)

### Primary Button

**Uso:** Acciones principales que requieren atención inmediata.

```html
<button class="btn btn-primary">
  LLAMADA A LA ACCIÓN
</button>
```

**Estados:**

| Estado | Background | Text | Transform |
|---------|------------|------|-----------|
| Default | Gradient red (135deg) | on_primary_fixed | uppercase |
| Hover | Gradient red intensificado | on_primary_fixed | uppercase |
| Active | scale(0.98) | on_primary_fixed | uppercase |
| Disabled | surface_container (50% opacity) | on_surface (30% opacity) | uppercase |

**CSS:**
```css
.btn-primary {
  background: linear-gradient(135deg, #ffb3ac 0%, #d32f2f 100%);
  color: #410003;
  font-family: 'Inter', sans-serif;
  font-weight: 500;
  font-size: 0.875rem;
  letter-spacing: 0.05em;
  text-transform: uppercase;
  border-radius: 0px;
  padding: 1rem 2rem;
  border: none;
  cursor: pointer;
  transition: transform 0.15s ease;
}

.btn-primary:hover {
  filter: brightness(1.1);
}

.btn-primary:active {
  transform: scale(0.98);
}
```

---

### Secondary Button (Ghost)

**Uso:** Acciones secundarias, navegación.

```html
<button class="btn btn-secondary">
  ACCIÓN SECUNDARIA
</button>
```

**Estados:**

| Estado | Background | Border | Text |
|---------|------------|--------|------|
| Default | transparent | outline at 20% | on_surface |
| Hover | surface_bright | outline at 20% | on_surface |
| Active | scale(0.98) | outline at 20% | on_surface |
| Disabled | transparent (50% opacity) | outline at 10% | on_surface (30%) |

**CSS:**
```css
.btn-secondary {
  background: transparent;
  color: #e5e2e1;
  font-family: 'Inter', sans-serif;
  font-weight: 500;
  font-size: 0.875rem;
  letter-spacing: 0.05em;
  text-transform: uppercase;
  border-radius: 0px;
  padding: 1rem 2rem;
  border: 1px solid rgba(171, 137, 133, 0.2);
  cursor: pointer;
  transition: background 0.15s ease, transform 0.15s ease;
}

.btn-secondary:hover {
  background: #393939;
}

.btn-secondary:active {
  transform: scale(0.98);
}
```

---

### Ghost Border (Fallback)

Cuando se necesita un borde sutil para accesibilidad:

```css
border: 1px solid rgba(91, 64, 61, 0.15);
```

---

## Cards (Narrative Cards)

### Card Base

**Uso:** Contenido narrativo, testimonios, perfiles.

```html
<article class="card">
  <header class="card-header">
    <h3>Título del Card</h3>
  </header>
  <div class="card-body">
    <p>Contenido del card sin divisores.</p>
  </div>
</article>
```

**Regla:** No usar divisores. Usar spacing (4rem) o cambio de fondo para separar header de body.

**CSS:**
```css
.card {
  background: #2a2a2a;
  border-radius: 0px;
  overflow: hidden;
}

.card-header {
  background: #353534;
  padding: 1.5rem;
}

.card-header h3 {
  color: #e5e2e1;
  font-family: 'Space Grotesk', sans-serif;
  font-weight: 600;
  font-size: 1.5rem;
  letter-spacing: -0.01em;
  margin: 0;
}

.card-body {
  padding: 1.5rem;
}

.card-body p {
  color: #e5e2e1;
  font-family: 'Inter', sans-serif;
  font-weight: 400;
  font-size: 0.875rem;
  line-height: 1.5;
  margin: 0;
}
```

---

### Card con Imagen

```html
<article class="card card-with-image">
  <div class="card-image">
    <img src="..." alt="..." style="mix-blend-mode: multiply; filter: grayscale(100%);" />
  </div>
  <div class="card-content">
    <h3>Nombre</h3>
    <p>Descripción</p>
  </div>
</article>
```

**Regla:** Imágenes en B&W con `mix-blend-mode: multiply` para dejar sangrar la textura del fondo.

---

## Inputs

### Input Underline

**Uso:** Formularios, campos de contacto.

```html
<div class="input-group">
  <label for="name" class="input-label">Nombre</label>
  <input type="text" id="name" class="input-underline" />
</div>
```

**Estados:**

| Estado | Border Bottom | Color |
|--------|--------------|-------|
| Default | 1px solid outline_variant | on_surface |
| Focus | 2px solid primary_container | on_surface |
| Error | 2px solid error | error |
| Disabled | 1px solid outline (20%) | on_surface (30%) |

**CSS:**
```css
.input-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.input-label {
  color: #e4beba;
  font-family: 'Inter', sans-serif;
  font-size: 0.75rem;
  font-weight: 500;
  letter-spacing: 0.05em;
}

.input-underline {
  background: transparent;
  border: none;
  border-bottom: 1px solid #5b403d;
  color: #e5e2e1;
  font-family: 'Inter', sans-serif;
  font-size: 1rem;
  padding: 0.75rem 0;
  outline: none;
  transition: border-color 0.2s ease, border-width 0.2s ease;
}

.input-underline:focus {
  border-bottom: 2px solid #d32f2f;
}

.input-underline.error {
  border-bottom: 2px solid #ffb4ab;
}

.input-underline::placeholder {
  color: rgba(229, 226, 225, 0.5);
}
```

---

### Input Error State

```html
<div class="input-group input-error">
  <label for="email" class="input-label">Email</label>
  <input type="email" id="email" class="input-underline error" value="invalid" />
  <span class="error-message">Email inválido</span>
</div>
```

**CSS:**
```css
.input-error .error-message {
  color: #ffb4ab;
  font-family: 'Inter', sans-serif;
  font-size: 0.75rem;
  background: #0e0e0e;
  padding: 0.5rem;
}
```

---

## Iconografía

### Reglas de Iconografía Cinética

- **Stroke-based:** Solo trazos, no filled
- **Peso:** 2px stroke
- **Joins:** 90 grados sharp (no rounded)
- **Caps:** Square o butt (no round)
- **Color activo:** primary_container (#d32f2f)

```html
<svg
  class="icon"
  width="24"
  height="24"
  viewBox="0 0 24 24"
  fill="none"
  stroke="currentColor"
  stroke-width="2"
  stroke-linecap="butt"
  stroke-linejoin="miter"
>
  <path d="..." />
</svg>
```

**CSS para iconos activos:**
```css
.icon.active {
  stroke: #d32f2f;
}
```

---

## Badges / Chips

```html
<span class="badge">ETIQUETA</span>
```

**CSS:**
```css
.badge {
  background: #464747;
  color: #e5e2e1;
  font-family: 'Inter', sans-serif;
  font-size: 0.75rem;
  font-weight: 500;
  letter-spacing: 0.05em;
  text-transform: uppercase;
  padding: 0.25rem 0.75rem;
  border-radius: 0px;
}
```

---

## Navegación

### Navbar con Glass Effect

```html
<nav class="navbar">
  <div class="navbar-content">
    <logo />
    <ul class="nav-links">
      <li><a href="#">Inicio</a></li>
      <li><a href="#">Nosotros</a></li>
      <li><a href="#">Clases</a></li>
    </ul>
  </div>
</nav>
```

**CSS:**
```css
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  background: rgba(32, 31, 31, 0.85);
  backdrop-filter: blur(20px);
  z-index: 100;
}

.navbar-content {
  max-width: 1280px;
  margin: 0 auto;
  padding: 1rem 2rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.nav-links {
  display: flex;
  gap: 2rem;
  list-style: none;
  margin: 0;
  padding: 0;
}

.nav-links a {
  color: #e5e2e1;
  font-family: 'Inter', sans-serif;
  font-size: 0.875rem;
  font-weight: 500;
  letter-spacing: 0.05em;
  text-transform: uppercase;
  text-decoration: none;
  transition: color 0.2s ease;
}

.nav-links a:hover {
  color: #ffb3ac;
}
```

---

## Hero Section

```html
<section class="hero">
  <div class="hero-content">
    <h1 class="hero-title">TÍTULO PRINCIPAL</h1>
    <p class="hero-subtitle">Subtítulo que complementa el mensaje.</p>
    <div class="hero-cta">
      <button class="btn btn-primary">ÚNETE AHORA</button>
      <button class="btn btn-secondary">VER HORARIOS</button>
    </div>
  </div>
  <div class="hero-image">
    <img src="hero-image.jpg" alt="Boxing" />
  </div>
</section>
```

**CSS:**
```css
.hero {
  min-height: 100vh;
  display: grid;
  grid-template-columns: 1fr 1fr;
  align-items: center;
  background: #131313;
  padding: 0 2rem;
}

.hero-title {
  font-family: 'Space Grotesk', sans-serif;
  font-size: 3.5rem;
  font-weight: 700;
  letter-spacing: -0.05em;
  line-height: 1.1;
  color: #e5e2e1;
}

.hero-subtitle {
  font-family: 'Inter', sans-serif;
  font-size: 1rem;
  line-height: 1.6;
  color: #e4beba;
  margin: 1.5rem 0 2rem;
}

.hero-cta {
  display: flex;
  gap: 1rem;
}
```

---

## Footer

```html
<footer class="footer">
  <div class="footer-content">
    <div class="footer-brand">
      <logo />
      <p>Tu descripción del club.</p>
    </div>
    <div class="footer-links">
      <h4>Enlaces</h4>
      <ul>
        <li><a href="#">Inicio</a></li>
        <li><a href="#">Nosotros</a></li>
      </ul>
    </div>
    <div class="footer-contact">
      <h4>Contacto</h4>
      <p>info@skeletonboxing.com</p>
      <p>+123 456 7890</p>
    </div>
  </div>
  <div class="footer-bottom">
    <p>© 2024 Skeleton Boxing Club. Todos los derechos reservados.</p>
  </div>
</footer>
```

**CSS:**
```css
.footer {
  background: #0e0e0e;
  padding: 4rem 2rem 2rem;
}

.footer-content {
  max-width: 1280px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 2fr 1fr 1fr;
  gap: 4rem;
  padding-bottom: 3rem;
}

.footer-bottom {
  max-width: 1280px;
  margin: 0 auto;
  padding-top: 2rem;
  border-top: 1px solid rgba(91, 64, 61, 0.15);
}

.footer-bottom p {
  color: #ab8985;
  font-size: 0.75rem;
}
```
