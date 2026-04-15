# Sistema Tipográfico - Iron & Marrow

## Filosofía

Usamos la tipografía como un elemento estructural, no solo para legibilidad. Space Grotesk para impacto, Inter para claridad.

## Fuentes

| Rol | Familia | Peso | Uso |
|-----|---------|------|-----|
| **Headlines** | Space Grotesk | 700 | Títulos, secciones hero |
| **Body** | Inter | 400, 500, 600 | Texto principal, descripciones |
| **Labels** | Inter | 500 | Botones, badges, metadata |

---

## Escala Tipográfica

### Display (Hero Sections)

| Token | Tamaño | Line Height | Letter Spacing | Weight | Uso |
|-------|--------|-------------|----------------|--------|-----|
| `display-lg` | 3.5rem (56px) | 1.1 | -0.05em | 700 | Hero principal |
| `display-md` | 3rem (48px) | 1.1 | -0.05em | 700 | Subtítulos hero |
| `display-sm` | 2.5rem (40px) | 1.2 | -0.04em | 700 | Secciones destacadas |

### Headlines

| Token | Tamaño | Line Height | Letter Spacing | Weight | Uso |
|-------|--------|-------------|----------------|--------|-----|
| `headline-lg` | 2rem (32px) | 1.25 | -0.03em | 700 | Títulos de sección |
| `headline-md` | 1.75rem (28px) | 1.3 | -0.02em | 600 | Subtítulos de sección |
| `headline-sm` | 1.5rem (24px) | 1.35 | -0.01em | 600 | Cards, componentes |

### Titles

| Token | Tamaño | Line Height | Letter Spacing | Weight | Uso |
|-------|--------|-------------|----------------|--------|-----|
| `title-lg` | 1.25rem (20px) | 1.4 | 0 | 600 | Títulos de cards |
| `title-md` | 1rem (16px) | 1.5 | 0.01em | 500 | Subtítulos de cards |
| `title-sm` | 0.875rem (14px) | 1.5 | 0.02em | 500 | Labels de componentes |

### Body

| Token | Tamaño | Line Height | Letter Spacing | Weight | Uso |
|-------|--------|-------------|----------------|--------|-----|
| `body-lg` | 1rem (16px) | 1.6 | 0.01em | 400 | Texto principal |
| `body-md` | 0.875rem (14px) | 1.5 | 0.02em | 400 | Texto secundario |
| `body-sm` | 0.75rem (12px) | 1.4 | 0.03em | 400 | Texto auxiliar |

### Labels

| Token | Tamaño | Line Height | Letter Spacing | Weight | Uso |
|-------|--------|-------------|----------------|--------|-----|
| `label-lg` | 0.875rem (14px) | 1.4 | 0.05em | 500 | Botones (uppercase) |
| `label-md` | 0.75rem (12px) | 1.4 | 0.05em | 500 | Badges, chips |
| `label-sm` | 0.6875rem (11px) | 1.3 | 0.06em | 500 | Metadata |

---

## Implementación CSS

```css
/* Google Fonts Import */
@import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=Inter:wght@400;500;600&display=swap');

/* CSS Custom Properties */
:root {
  /* Font Families */
  --font-headline: 'Space Grotesk', sans-serif;
  --font-body: 'Inter', sans-serif;

  /* Display */
  --text-display-lg: 3.5rem;
  --text-display-lg-line-height: 1.1;
  --text-display-lg-letter-spacing: -0.05em;
  --text-display-lg-weight: 700;

  --text-display-md: 3rem;
  --text-display-md-line-height: 1.1;
  --text-display-md-letter-spacing: -0.05em;
  --text-display-md-weight: 700;

  --text-display-sm: 2.5rem;
  --text-display-sm-line-height: 1.2;
  --text-display-sm-letter-spacing: -0.04em;
  --text-display-sm-weight: 700;

  /* Headlines */
  --text-headline-lg: 2rem;
  --text-headline-lg-line-height: 1.25;
  --text-headline-lg-letter-spacing: -0.03em;
  --text-headline-lg-weight: 700;

  --text-headline-md: 1.75rem;
  --text-headline-md-line-height: 1.3;
  --text-headline-md-letter-spacing: -0.02em;
  --text-headline-md-weight: 600;

  --text-headline-sm: 1.5rem;
  --text-headline-sm-line-height: 1.35;
  --text-headline-sm-letter-spacing: -0.01em;
  --text-headline-sm-weight: 600;

  /* Titles */
  --text-title-lg: 1.25rem;
  --text-title-lg-line-height: 1.4;
  --text-title-lg-letter-spacing: 0;
  --text-title-lg-weight: 600;

  --text-title-md: 1rem;
  --text-title-md-line-height: 1.5;
  --text-title-md-letter-spacing: 0.01em;
  --text-title-md-weight: 500;

  --text-title-sm: 0.875rem;
  --text-title-sm-line-height: 1.5;
  --text-title-sm-letter-spacing: 0.02em;
  --text-title-sm-weight: 500;

  /* Body */
  --text-body-lg: 1rem;
  --text-body-lg-line-height: 1.6;
  --text-body-lg-letter-spacing: 0.01em;
  --text-body-lg-weight: 400;

  --text-body-md: 0.875rem;
  --text-body-md-line-height: 1.5;
  --text-body-md-letter-spacing: 0.02em;
  --text-body-md-weight: 400;

  --text-body-sm: 0.75rem;
  --text-body-sm-line-height: 1.4;
  --text-body-sm-letter-spacing: 0.03em;
  --text-body-sm-weight: 400;

  /* Labels */
  --text-label-lg: 0.875rem;
  --text-label-lg-line-height: 1.4;
  --text-label-lg-letter-spacing: 0.05em;
  --text-label-lg-weight: 500;

  --text-label-md: 0.75rem;
  --text-label-md-line-height: 1.4;
  --text-label-lg-letter-spacing: 0.05em;
  --text-label-md-weight: 500;

  --text-label-sm: 0.6875rem;
  --text-label-sm-line-height: 1.3;
  --text-label-sm-letter-spacing: 0.06em;
  --text-label-sm-weight: 500;
}
```

---

## Uso por Contexto

### Hero Section

```html
<h1 class="headline display-lg">TÍTULO HERO</h1>
<p class="body body-lg">Descripción del hero con texto claro y directo.</p>
```

### Section Titles

```html
<h2 class="headline headline-lg">NOMBRE DE SECCIÓN</h2>
<p class="body body-md">Texto descriptivo de la sección.</p>
```

### Cards

```html
<h3 class="title title-lg">Título del Card</h3>
<p class="body body-sm">Contenido del card.</p>
```

### Buttons

```html
<button class="label label-lg">TEXTO DEL BOTÓN</button>
```

---

## Guía de Estilo

### Do's

- Usar Space Grotesk con **tight letter-spacing** (-0.05em) para headlines
- Usar Inter con **generous line-height** (1.5-1.6) para body
- Priorizar `on_surface` (#e5e2e1) o `primary_container` (#d32f2f) para headlines

### Don'ts

- No usar tipografía suave o redondeada
- No usar pesos ligeros (300) para headlines
- No usar más de 3 niveles de jerarquía tipográfica en una vista
