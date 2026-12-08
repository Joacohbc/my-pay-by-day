---
name: MyPayByDay
colors:
  bg: "#1B1E23"
  surface: "#2A2F38"
  surface-low: "#131619"
  primary: "#D0BCFF"
  secondary: "#CCC2DC"
  tertiary: "#EFB8C8"
  text-main: "#E6E1E5"
  text-muted: "#939094"
  success: "#BBDCC0"
  error: "#F2B8B5"
  info: "#7DD3FC"
typography:
  display:
    fontFamily: "'Work Sans', sans-serif"
  mono:
    fontFamily: "'JetBrains Mono', monospace"
rounded:
  input: 16px
  card: 28px
  pill: 9999px
breakpoints:
  xs: 23.4375rem
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.bg}"
    rounded: "{rounded.pill}"
  button-secondary:
    backgroundColor: "{colors.surface-low}"
    textColor: "{colors.text-main}"
    rounded: "{rounded.pill}"
  button-ghost:
    backgroundColor: transparent
    textColor: "{colors.text-main}"
    rounded: "{rounded.pill}"
  button-danger:
    backgroundColor: "{colors.error}"
    textColor: "{colors.bg}"
    rounded: "{rounded.pill}"
  textarea:
    backgroundColor: "{colors.surface-low}"
    textColor: "{colors.text-main}"
    rounded: "{rounded.input}"
  searchable-select:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text-main}"
    rounded: "{rounded.card}"
---

# Sistema de Diseño

## 1. Marca y estilo

Sistema de diseño en modo oscuro de alto contraste orientado a finanzas personales. La interfaz sigue un enfoque *deep-space*: fondo gris muy oscuro (`#1B1E23`) sobre el que flotan superficies ligeramente más claras (`#2A2F38`), con acentos pastel suaves que destacan acciones primarias sin fatiga visual.

## 2. Colores

- **Lienzo principal (`bg`)**: `#1B1E23` para minimizar deslumbramiento.
- **Superficies (`surface` / `surface-low`)**: `#2A2F38` para tarjetas y contenedores flotantes; `#131619` para entradas y superficies secundarias.
- **Acentos**: lavanda suave (`#D0BCFF`) como color primario para acciones principales y estados activos; secundario `#CCC2DC`, terciario `#EFB8C8`.
- **Texto**: blanco suave (`#E6E1E5`) para contenido principal y gris apagado (`#939094`) para información secundaria.
- **Estados semánticos**: éxito `#BBDCC0`, error `#F2B8B5`, información `#7DD3FC`.

## 3. Tipografía

- **Principal**: **Work Sans** para encabezados, títulos y texto de interfaz.
- **Monoespaciada**: **JetBrains Mono** para montos tabulares, códigos y datos técnicos.
- **Jerarquía**: diferenciada por peso y color (`text-main` para títulos y valores; `text-muted` para etiquetas y metadatos).

## 4. Layout, espaciado y profundidad

- **Modelo *mobile-first*** fluido con punto de quiebre `xs` (`23.4375rem`), tarjetas flotantes dentro de las áreas seguras y márgenes generosos para objetivos táctiles cómodos.
- **Profundidad por contraste y bordes (no sombras pesadas)**:
  - Nivel 1 (base): `bg` (`#1B1E23`).
  - Nivel 2 (entradas y secundarios): `surface-low` (`#131619`).
  - Nivel 3 (tarjetas y modales): `surface` (`#2A2F38`).
  - Bordes sutiles de `1px` (`border-white/5` o `border-white/10`) y escala de pulsación activa en elementos interactivos.

## 5. Formas e iconografía

- **Tarjetas y modales**: radio `28px` (`rounded.card`).
- **Botones y píldoras**: radio `9999px` (`rounded.pill`).
- **Entradas y áreas de texto**: radio `16px` (`rounded.input`).
- **Iconos**: exclusivamente **Material Symbols Outlined** mediante `<Icon name="..." />` o wrappers con nombre en `@/components/ui/Icon.tsx` ([code-conventions.md §3](./code-conventions.md#3-frontend-frontend--react-19--typescript--vite)).

## 6. Anatomía de componentes

- **Contenedores y selectores**: fondo `surface`, radio `card` y borde blanco sutil.
- **Botones**: píldoras completamente redondeadas — primario (`primary` + texto `bg`), secundario (`surface-low` + borde sutil), fantasma (transparente con `surface` en hover) y peligro (`error` + texto `bg`).
- **Formularios**: entradas sobre `surface-low` con radio `input` y transición de borde hacia `primary` al enfocar.
- **Textos de interfaz**: todo texto visible proviene de `t()` en `react-i18next` sin valores por defecto hardcodeados ([i18n.md §2](./i18n.md#2-frontend-frontend)).
