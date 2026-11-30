# DESIGN.md — Quebrada a tu ritmo

> Documento generado automáticamente desde la implementación existente. Este archivo describe el sistema visual actual para que futuros cambios sean consistentes. Si el proyecto evoluciona hacia un rediseño, este archivo se reemplaza por uno nuevo en `new-work`.

---

## 1. Stack visual

| Capa | Tecnología | Versión | Notas |
|------|------------|---------|-------|
| CSS | Tailwind CSS | 4.x | `@import "tailwindcss"` + `@theme inline` |
| Componentes | daisyUI | 5.7.50 | Plugin de Tailwind v4, temas declarados en `globals.css` |
| Fuentes | Geist Sans / Geist Mono | Google Fonts | Variable CSS `--font-geist-sans`, `--font-geist-mono` |
| Iconos | lucide-react | 1.72.0 | Instalado, pendiente de uso en componentes |

---

## 2. Paleta de colores (tema `corporate`)

El tema `corporate` de daisyUI se declara en `app/globals.css` y usa OKLCH. Es el tema oscuro por defecto (`prefersdark: true`).

| Token | Valor OKLCH | Uso principal |
|-------|-------------|---------------|
| `--color-base-100` | `oklch(100% 0 0)` | Fondos de tarjetas, formularios |
| `--color-base-200` | `oklch(93% 0 0)` | Fondos secundarios, bloques de itinerario |
| `--color-base-300` | `oklch(86% 0 0)` | Bordes sutiles, divisores |
| `--color-base-content` | `oklch(22.389% 0.031 278.072)` | Texto principal |
| `--color-primary` | `oklch(70% 0.213 47.604)` | Botones primarios, estados activos, focus rings |
| `--color-primary-content` | `oklch(100% 0 0)` | Texto sobre primary |
| `--color-secondary` | `oklch(40% 0.123 38.172)` | Elementos secundarios |
| `--color-accent` | `oklch(54% 0.245 262.881)` | Acentos |
| `--color-success` | `oklch(62% 0.194 149.214)` | Validaciones, badges "verificado" |
| `--color-warning` | `oklch(85% 0.199 91.936)` | Advertencias, badges "estimado/por confirmar" |
| `--color-error` | `oklch(70% 0.191 22.216)` | Errores, badges "error", validaciones fallidas |
| `--color-info` | `oklch(60% 0.126 221.723)` | Badges "estimado" (info) |

**Variables de radio y tamaño (daisyUI):**

| Token | Valor |
|-------|-------|
| `--radius-selector` | `1rem` |
| `--radius-field` | `0.5rem` |
| `--radius-box` | `1rem` |
| `--size-selector` | `0.25rem` |
| `--size-field` | `0.25rem` |
| `--border` | `1px` |
| `--depth` | `0` |
| `--noise` | `0` |

**Fondos globales (Tailwind `@theme inline`):**

```css
:root {
  --background: #ffffff;
  --foreground: #171717;
}

body {
  background: var(--background);
  color: var(--foreground);
  font-family: Arial, Helvetica, sans-serif; /* fallback antes de cargar Geist */
}
```

---

## 3. Tipografía

| Rol | Fuente | CSS Variable | Tamaños observados |
|-----|--------|--------------|-------------------|
| Sans (UI) | Geist Sans | `--font-geist-sans` | `text-sm` (0.875rem), `text-base` (1rem), `text-lg` (1.125rem), `text-xl` (1.25rem), `text-2xl` (1.5rem), `text-3xl` (1.875rem), `text-4xl` (2.25rem), `text-5xl` (3rem) |
| Mono (código) | Geist Mono | `--font-geist-mono` | No usado en UI visible todavía |

**Pesos:** `font-semibold` (600) para headings, `font-medium` (500) para labels 강조, `font-normal` (400) para cuerpo.

**Tracking:** `tracking-tight` en headings, `tracking-wide` + `uppercase` en labels de resumen (`dt`).

**Jerarquía observada:**

- `h1` (home): `text-4xl sm:text-5xl font-semibold tracking-tight`
- `h2` (secciones): `text-2xl font-semibold tracking-tight`
- `h3` (día de itinerario): `text-lg font-semibold tracking-tight`
- `legend` (fieldsets): `text-sm font-semibold`
- `dt` (definition lists): `text-xs font-semibold tracking-wide uppercase text-base-content/60`

---

## 4. Espaciado y ritmo

Tailwind spacing scale (rem-based) usado consistentemente:

| Contexto | Clases observadas |
|----------|-------------------|
| Container principal | `mx-auto max-w-4xl px-6 py-16` (home), `max-w-2xl` (planner) |
| Gap vertical entre secciones | `gap-16` (home), `gap-8` (planner), `gap-6` (itinerary) |
| Gap interno de tarjetas | `gap-4`, `gap-3`, `gap-2`, `gap-1.5` |
| Padding tarjetas | `p-4`, `p-5`, `sm:p-5` |
| Padding formularios | `gap-6` entre campos, `gap-2` label-input |
| Grid responsive | `sm:grid-cols-2`, `md:grid-cols-3`, `xl:grid-cols-2` |

**Breakpoints usados:** `sm` (640px), `md` (768px), `xl` (1280px). No hay `lg` ni `2xl` en el código actual.

---

## 5. Componentes base (patrones daisyUI + Tailwind)

### 5.1 Botones

```tsx
// Primario
<button className="btn btn-primary">          // base
<button className="btn btn-primary btn-sm">   // small
<button className="btn btn-primary w-fit">    // width fit-content

// Ghost / secondary
<button className="btn btn-ghost btn-sm">
<button className="btn btn-ghost btn-sm self-start">

// Link style
<a className="link link-hover text-sm">
<a className="link link-hover self-start text-sm">
```

**Estados:** `disabled` prop nativo, `hover:border-primary/60`, `has-[:focus-visible]:ring-2 has-[:focus-visible]:ring-primary/40` en radio cards.

### 5.2 Inputs y selects

```tsx
// Input texto/número
<input className="input w-full sm:max-w-40" />

// Select
<select className="select w-full" />

// Checkbox
<input className="checkbox checkbox-primary checkbox-sm" />

// Radio (opción individual en ChoiceField)
<input className="radio radio-primary radio-sm" />
```

**Validación visual:** `aria-invalid={Boolean(error)}` + `border-error` implícito por daisyUI + `FieldError` con `text-sm text-error`.

### 5.3 Badges (confianza y metadatos)

Definidos en `features/itinerary/domain/presentation.ts` y `features/planner/components/StrategyCard.tsx` (duplicados intencionalmente por independencia de presentación).

| Estado | Clase daisyUI | Texto | Dónde se usa |
|--------|---------------|-------|--------------|
| `verified` | `badge-success` | "Dato verificado" | Itinerary blocks, optional list, strategy card |
| `estimated` | `badge-info` | "Dato estimado" | Itinerary blocks, optional list, strategy card |
| `needs_verification` | `badge-warning` | "Datos por confirmar" | Itinerary blocks, optional list, strategy card, home page |

**Variantes de badge observadas:**
- `badge` (base)
- `badge badge-sm` (pequeño)
- `badge badge-ghost badge-sm` (kind labels, transport modes)
- `badge badge-primary badge-sm` (estado "Elegida" en StrategyCard)
- `badge badge-outline` (home page header tag)

### 5.4 Tarjetas (cards)

**StrategyCard** (`features/planner/components/StrategyCard.tsx`):
```tsx
<div className="
  group relative flex flex-col gap-4
  rounded-2xl border border-base-300 bg-base-100 p-4
  transition-colors
  hover:border-primary/60
  has-:checked:border-primary has-:checked:bg-primary/5
  has-:focus-visible:ring-2 has-:focus-visible:ring-primary
  has-:focus-visible:ring-offset-2 has-:focus-visible:ring-offset-base-100
  sm:p-5
">
  <input type="radio" className="sr-only" ... />
  <label htmlFor={inputId} className="absolute inset-0 cursor-pointer rounded-2xl" aria-hidden="true" />
  ...
</div>
```

**ItineraryDaySummary** (`features/itinerary/components/ItineraryDaySummary.tsx`):
```tsx
<section className="flex flex-col gap-3 rounded-2xl border border-base-300 bg-base-100 p-4">
```

**Patrón común:** `rounded-2xl border border-base-300 bg-base-100 p-4` + `gap-3`/`gap-4` interno.

### 5.5 Formularios (ChoiceField, fieldsets)

```tsx
<fieldset className="flex flex-col gap-2" role="radiogroup" aria-invalid={Boolean(error)}>
  <legend className="text-sm font-semibold">{legend}</legend>
  {hint && <p id={hintId} className="text-sm text-base-content/70">{hint}</p>}
  <div className="grid gap-2 sm:grid-cols-2">
    {options.map(option => (
      <label className="
        flex cursor-pointer items-center gap-2
        rounded-xl border border-base-300 px-3 py-2 text-sm
        transition-colors
        hover:border-primary/60
        has-:checked:border-primary has-:checked:bg-primary/5
        has-:focus-visible:ring-2 has-:focus-visible:ring-primary/40
      ">
        <input type="radio" className="radio radio-primary radio-sm" ... />
        {labels[option]}
      </label>
    ))}
  </div>
  <FieldError ... />
</fieldset>
```

### 5.6 Listas y definiciones

```tsx
// Definition list (resumen preferencias validadas)
<dl className="grid gap-3 text-sm sm:grid-cols-2">
  <SummaryItem label="Días" value={...} />
  ...
</dl>

// SummaryItem
<div className="flex flex-col">
  <dt className="text-xs font-semibold tracking-wide text-base-content/60 uppercase">{label}</dt>
  <dd>{value}</dd>
</div>

// Listas con disc
<ul className="list-disc space-y-1 pl-5 text-sm text-base-content/80">
  {items.map(item => <li key={item}>{item}</li>)}
</ul>
```

### 5.7 Estados de carga y error

```tsx
// Loading spinner
<span className="loading loading-spinner loading-sm" aria-hidden="true" />

// Error section
<section className="flex flex-col gap-3 rounded-2xl border border-error/40 bg-error/5 p-4">
  <h2 className="text-lg font-semibold">Título error</h2>
  <p role="alert" className="text-sm text-error">{message}</p>
  <div className="flex flex-wrap gap-2">
    <button className="btn btn-primary btn-sm">Reintentar</button>
    <button className="btn btn-ghost btn-sm">Volver</button>
  </div>
</section>

// Warning banner (itinerario con datos no verificados)
<p className="rounded-box border border-warning/40 bg-warning/10 px-3 py-2 text-sm">
  {UNVERIFIED_DATA_NOTICE}
</p>
```

### 5.8 Live region (accesibilidad)

```tsx
// Un solo live region persistente para todos los cambios de estado
<p role="status" className="sr-only">
  {statusMessage(state, itinerary)}
</p>
```

---

## 6. Patrones de composición de página

### 6.1 Home (`app/page.tsx`)
- `main` centrado `max-w-4xl` con `flex-1 flex-col gap-16 px-6 py-16`
- Secciones con `gap-6` interno
- Hero: badge outline + h1 + p + CTA group (btn primary + link) + nota
- Grid `sm:grid-cols-2` para decisiones y perfiles
- Steps numerados en `md:grid-cols-3`
- Badges de confianza en `flex flex-wrap gap-2`

### 6.2 Planner (`app/planner/page.tsx`)
- `main` centrado `max-w-2xl` con `flex-1 flex-col gap-8 px-6 py-16`
- Header con h1 + p
- `PlannerForm` (client component) ocupa el resto
- Link "Volver al inicio" `self-start`

### 6.3 Itinerary (renderizado dentro de PlannerForm vía StrategyComparison)
- `ItinerarySummary` con `flex flex-col gap-6`
- Copy button (client leaf) + warning banner opcional
- Días en `flex flex-col gap-4` con `ItineraryDaySummary`
- Actividades opcionales en `flex flex-col gap-3`
- Advertencias y rationale en `list-disc space-y-1 pl-5`

---

## 7. Accesibilidad (a11y)

| Práctica | Implementación |
|----------|----------------|
| Labels asociados | `htmlFor` + `id` en inputs, `legend` en fieldsets |
| Radio groups | `role="radiogroup"` + `aria-invalid` + `aria-describedby` |
| Live region | Un solo `role="status"` `sr-only` persistente |
| Focus visible | `has-[:focus-visible]:ring-2 has-[:focus-visible]:ring-primary/40` |
| Error announcements | `role="alert"` en mensajes de error |
| ARIA landmarks | `section` con `aria-labelledby`/`aria-label` |
| Focus management | `focusFirstIssue` mueve foco al primer campo inválido |
| Contraste | Badges usan color + texto (no solo color) per NFR-02 |
| Idioma | `<html lang="es">` en layout |

---

## 8. Convenciones de código visual

### 8.1 Clases Tailwind - orden preferido
1. Layout: `flex`, `grid`, `gap-*`, `max-w-*`, `mx-auto`
2. Spacing: `p-*`, `m-*`, `px-*`, `py-*`
3. Sizing: `w-*`, `h-*`, `min-h-*`, `max-w-*`
4. Typography: `text-*`, `font-*`, `tracking-*`, `uppercase`
5. Color: `bg-*`, `border-*`, `text-*`, `ring-*`
6. Effects: `rounded-*`, `shadow`, `transition-*`, `hover:*`, `focus:*`
7. Responsive: `sm:*`, `md:*`, `xl:*`
8. State variants: `has-[:checked]:*`, `has-[:focus-visible]:*`, `group-has-[:checked]:*`

### 8.2 Componentes cliente vs servidor
- **Server Components por defecto**: `ItinerarySummary`, `ItineraryDaySummary`, `ItineraryOptionalList`, `ItineraryBlockItem`, `ItineraryCopyButton`
- **Client Components**: `PlannerForm`, `StrategyCard`, `StrategyComparison`, `ChoiceField`, `FieldError`, `SummaryItem`
- Regla: `"use client"` solo para interactividad o APIs de navegador.

### 8.3 Estado de validación
- Validación compartida cliente/servidor vía `validatePreferences` en `features/planner/domain/validate-preferences.ts`
- Errores agrupados por campo visible (`FIELD_ALIASES`, `FOCUS_ORDER`)
- `aria-describedby` combina hint + error cuando hay error.

### 8.4 Datos con confianza (FR-19, NFR-02)
- Cada dato logístico muestra badge de confianza (`verified`/`estimated`/`needs_verification`)
- `describeSource()` renderiza proveniencia en cada bloque
- `UNVERIFIED_DATA_NOTICE` una sola vez en summary si hay `needs_verification`
- Duraciones desconocidas → "Duración por confirmar" (nunca `0`)

---

## 9. Tokens duplicados intencionalmente (NFR-02)

`CONFIDENCE_BADGES` existe en dos lugares:
1. `features/planner/components/StrategyCard.tsx` (línea 38-47)
2. `features/itinerary/domain/presentation.ts` (línea 126-133)

**Regla:** Mantener sincronizados manualmente. La presentación del itinerario no importa componentes del planner.

---

## 10. Qué NO hay (por decisión de alcance MVP)

- Animaciones/transiciones complejas (solo `transition-colors` en hover/focus)
- Modo oscuro forzado (usa `prefers-color-scheme` + tema `corporate` con `prefersdark: true`)
- Componentes de layout complejos (sidebar, navbar, footer)
- Toasts/notificaciones (solo live region + inline errors)
- Tablas de datos
- Modales/dialogs
- Carruseles/sliders

*Nota: `lucide-react` está instalado pero aún no se usa en ningún componente. Cuando se integre, documentar aquí los iconos adoptados y su convención de tamaño/color.*

---

## 11. Referencias de implementación

| Archivo | Qué define |
|---------|------------|
| `app/globals.css` | Tailwind v4 import, daisyUI plugin, tema `corporate`, fuentes, fondos globales |
| `app/layout.tsx` | HTML lang, fuentes Geist, metadata base |
| `app/page.tsx` | Home page: hero, decisions, steps, confidence badges, profiles, CTA |
| `app/planner/page.tsx` | Planner page wrapper |
| `features/planner/components/PlannerForm.tsx` | Formulario completo con validación, estados, resumen |
| `features/planner/components/StrategyCard.tsx` | Tarjeta de estrategia (radio card) |
| `features/planner/components/StrategyComparison.tsx` | Panel de comparación + itinerario |
| `features/itinerary/components/ItinerarySummary.tsx` | Resumen de itinerario (server) |
| `features/itinerary/components/ItineraryDaySummary.tsx` | Un día del itinerario (server) |
| `features/itinerary/components/ItineraryBlockItem.tsx` | Un bloque de actividad (server) |
| `features/itinerary/components/ItineraryOptionalList.tsx` | Actividades no agendadas (server) |
| `features/itinerary/domain/presentation.ts` | Helpers de formato, badges, source description |
| `features/catalog/domain/confidence.ts` | Tipos `ConfidenceStatus`, `SourceReference` |
| `features/planner/domain/validate-preferences.ts` | Validación compartida cliente/servidor |

---

## 12. Cómo extender manteniendo consistencia

1. **Nuevos colores**: Añadir al tema `corporate` en `globals.css` usando OKLCH; no inventar valores hex arbitrarios.
2. **Nuevos componentes**: Seguir patrones de `StrategyCard` o `ItineraryDaySummary` según sea card interactiva o display.
3. **Nuevos badges**: Extender `CONFIDENCE_BADGES` en ambos archivos (planner + itinerary) si es confianza; si es otro metadato, usar `badge badge-ghost badge-sm` o `badge badge-primary badge-sm`.
4. **Nuevos formularios**: Usar `ChoiceField` para radios, `fieldset` + `legend` para grupos, `FieldError` para mensajes.
5. **Nuevas páginas**: Respetar container `mx-auto max-w-* px-6 py-16` y `gap-8`/`gap-16` entre secciones.
6. **Accesibilidad**: Siempre `htmlFor`/`id`, `aria-invalid` en campos con error, `role="alert"` en errores, live region para cambios de estado.

---

*Fin de DESIGN.md generado. Para rediseño, ejecutar `/impeccable new-work` que reemplazará este archivo.*