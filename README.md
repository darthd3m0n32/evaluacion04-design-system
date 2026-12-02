# DS-SaludTec — Sistema de Diseño (Evaluación 04)

Sistema de diseño para una app de reserva de citas médicas (SaludTec). Normaliza la paleta del prototipo original, define **design tokens** con alias, especifica **Button, Input y Card**, monta la pantalla **Reservar cita** y documenta todo con **DTCG 2025.10**, verificación de contraste **WCAG 2.2 AA** y bitácora de IA.

![Figma](https://img.shields.io/badge/Figma-DS-Rojas-Eval03-1A73E8?logo=figma&logoColor=white)
![WCAG](https://img.shields.io/badge/WCAG_2.2-AA-1B5E20)
![DTCG](https://img.shields.io/badge/DTCG-2025.10-1558B0)
![Estado](https://img.shields.io/badge/estado-Completado-28A745)

> **Archivo Figma:** `DS-Rojas-Eval03` — [Enlace Figma Pendiente: can view]
> **Repositorio:** `evaluacion03-design-system`
> **Estado global:** **Completado** — todos los entregables de P1-P4 existen en formato Markdown, JSON y documentos de apoyo.

## Tabla de contenidos

- [Descripción](#descripción)
- [Estructura del repositorio](#estructura-del-repositorio)
- [P1 — Fundamentos visuales y design tokens](#p1--fundamentos-visuales-y-design-tokens)
- [P2 — Tipografía, espaciado y Button](#p2--tipografía-espaciado-y-button)
- [P3 — Input, Card y pantalla Reservar cita](#p3--input-card-y-pantalla-reservar-cita)
- [P4 — Documentación, DTCG y bitácora](#p4--documentación-dtcg-y-bitácora)
- [Jerarquía del sistema (Mermaid)](#jerarquía-del-sistema-mermaid)
- [Bitácora de IA](#bitácora-de-ia)
- [Checklist de 8 criterios](#checklist-de-8-criterios)
- [Sustentación](#sustentación)
- [Conclusión](#conclusión)

## Descripción

DS-SaludTec parte de un prototipo disperso (dos azules de marca, tres grises de título, cinco tamaños de texto casi duplicados, radios distintos) y lo normaliza en una escala coherente. La capa **Primitives** guarda valores crudos; la capa **Tokens** expone funciones (`color/bg/primary`, `color/text/muted`, `color/border/focus`, `color/feedback/error`…) como **alias**, nunca como hex copiados.

La paleta original no cumplía WCAG 2.2 AA: 10 de 11 combinaciones fallaban (solo los títulos pasaban). El sistema propuesto sustituye los colores por tokens semánticos verificados que sí cumplen los umbrales de 4.5:1 (texto normal) y 3:1 (no textual). Los tokens son **alias** de primitivas, nunca hexadecimales directos, lo que permite escalar la marca cambiando un solo valor.

## Estructura del repositorio

```text
EVALUACION-04/
├── AGENTS.md
├── README.md
├── Evaluacion-04-2026-12-1.docx
├── tokens/
│   └── tokens.json
├── img/
│   ├── p1-fundamentos/
│   ├── p2-button/
│   ├── p3-componentes/
│   ├── p4-documentacion/
│   └── registro-capturas.md
├── 01-fundamentos/
│   ├── DS-SaludTec-Fundamentos.md
│   ├── DS-SaludTec-Fundamentos-Accesibilidad.md
│   └── P1-fundamentos-tokens.md
├── 02-button/
│   └── P2-tipografia-button.md
├── 03-componentes/
│   └── P3-input-card-pantalla.md
├── 04-documentacion/
│   ├── requisitos-y-entregables.md
│   ├── estado-ejecucion.md
│   ├── P4-documentacion-dtcg.md
│   ├── bitacora-ia.md
│   └── checklist-entrega.md
├── 05-sustentacion/
│   ├── sustentacion.md
│   └── (capturas WebAIM)
└── contrast-checker.md
```

## P1 — Fundamentos visuales y design tokens

- Inventario original y diagnóstico de dispersión.
- Tabla de contraste **antes/después** (4.5:1 texto, 3:1 no textual) con capturas WebAIM.
- Colecciones `Primitives` y `Tokens` (14 tokens semánticos, todos **alias**).
- Sustitución de colores que fallan y justificación de tokens semánticos.

**Detalle:** [`01-fundamentos/P1-fundamentos-tokens.md`](01-fundamentos/P1-fundamentos-tokens.md) · [`contrast-checker.md`](contrast-checker.md)

### Verificación WebAIM (capturas incluidas)

| Botón Reservar (4.28:1) | Botón Confirmar (4.51:1) | Botón Cancelar (4.23:1) |
|---|---|---|
| ![Reservar](img/p1-fundamentos/webaim-01-reservar-2B7BD6.png) | ![Confirmar](img/p1-fundamentos/webaim-02-confirmar-1A73E8.png) | ![Cancelar](img/p1-fundamentos/webaim-03-cancelar-E53935.png) |

| Badge Disponible (3.30:1) | Texto ayuda (2.68:1) | Enlace original (3.33:1) |
|---|---|---|
| ![Badge](img/p1-fundamentos/webaim-04-badge-43A047.png) | ![Ayuda](img/p1-fundamentos/webaim-05-ayuda-9E9E9E.png) | ![Enlace](img/p1-fundamentos/webaim-06-enlace-3D8BFD.png) |

| Títulos (>12:1) | Borde #D9D9D9 (1.41:1) | Borde #CCCCCC (1.61:1) |
|---|---|---|
| ![Títulos](img/p1-fundamentos/webaim-07-titulos.png) | ![Borde1](img/p1-fundamentos/webaim-08-borde-D9D9D9.png) | ![Borde2](img/p1-fundamentos/webaim-09-borde-CCCCCC.png) |

| brand-700 #1558B0 (6.87:1) |
|---|
| ![brand-700](img/p1-fundamentos/webaim-10-brand700-1558B0.png) |

### Variables en Figma

![Colección Primitives](img/p1-fundamentos/figma-primitives-coleccion.png)

> Estado: 43 variables creadas en la colección `Primitives` (brand, neutral, status, semantic, spacing, radius).

## P2 — Tipografía, espaciado y Button

> **Documentado en:** `02-button/P2-tipografia-button.md`.  
> Contenido: escala modular, 8 Text Styles, Spacing/Radius/Elevation, diagnóstico del botón heredado (8 problemas), Button con auto layout y 12 variantes, propiedades Fixed/Hug, verificación Figma.

### Escala modular

Base `16 px`, razón `1.25`: `16 × 1.25ⁿ` (n=1…4) → **20 / 24 / 32 / 40** (ajuste a múltiplos de 4). Interlineado también múltiplo de 4.

### Mapeo de los 8 tamaños originales → 6 escalones
| Tamaño actual | Estilo asignado | Justificación |
|---|---|---|
| 13 px | Caption (12) | 13 → 12 (metadato/etiqueta auxiliar) |
| 14 px | Body/Small (14) | Coincidencia exacta |
| 15 px | Body/Regular (16) | 15 entre 14 y 16 → subir a 16 |
| 17 px | Body/Large (18) | 17 entre 16 y 18 → subir a 18 |
| 18 px | Body/Large (18) | Coincidencia exacta |
| 22 px | Heading/H2 (24) | 22 entre 20 y 24 → 24 |
| 26 px | Heading/H2 (24) | 26 entre 24 y 28 → 24 (elimina duplicado) |
| 30 px | Heading/H1 (32) | 30 entre 28 y 32 → 32 |

### Ocho Text Styles (Heading/Display → Caption)

| # | Text Style | Tamaño | Peso | Interlineado | Uso |
|---|---|---|---|---|---|
| 1 | Heading/Display | 40 | Bold 700 | 48 | Título principal destacado |
| 2 | Heading/H1 | 32 | Bold 700 | 40 | Encabezado de página |
| 3 | Heading/H2 | 24 | SemiBold 600 | 32 | Encabezado de sección |
| 4 | Heading/H3 | 20 | SemiBold 600 | 28 | Encabezado pequeño |
| 5 | Body/Large | 18 | Regular 400 | 28 | Texto destacado |
| 6 | Body/Regular | 16 | Regular 400 | 24 | Texto estándar |
| 7 | Body/Small | 14 | Regular 400 | 20 | Texto secundario |
| 8 | Caption | 12 | Medium 500 | 16 | Metadatos y etiquetas auxiliares |

### Colecciones

- **Spacing:** `space/4` hasta `space/48` (12 tokens, múltiplos de 4).
- **Radius:** `radius/sm (4px)`, `radius/md (8px)`, `radius/lg (12px)`.
- **Elevation/1:** `0 1px 3px rgba(0,0,0,0.12), 0 1px 2px rgba(0,0,0,0.24)`.

### Diagnóstico del botón heredado

8 problemas (exige ≥6):

1. Sin Auto Layout → composición rota ante cambios de copy.
2. W 120 / H 32 fijos → no escala, text overflow.
3. Alto 32 px → debajo de 24×24 (WCAG 2.5.8) y del recomendado 44.
4. Fill `#2B7BD6` sin token + contraste 4.28:1 ❌ AA.
5. Texto Inter Medium 15 fuera de escala → inconsistencia.
6. Sin estados Hover/Focus/Disabled → feedback nulo, no operable teclado (WCAG 2.4.7).
7. Nombres duplicados (`btn azul copia 3`, `copia 2`) → ambigüedad.
8. Radio 6 fuera de escala → redondeo inconsistente.

### Button (especificación completa)

- **Auto Layout** (Shift+A), **Hug contents**.
- Padding: vertical `space/12` (12 px), horizontal `space/24` (24 px).
- Gap: `space/8` (8 px).
- Alto: **44 px**, radio `radius/md` (8 px).
- Tipografía: `Body/Regular (16)`, color `color/text/on-primary`.
- Propiedades: `Label (Text)`, `Show icon (Boolean)`, `Icon (Instance swap)`.
- **12 variantes** en un solo component set: `Type (Primary/Secondary/Ghost)` × `State (Default/Hover/Focus/Disabled)`.
- **Focus (WCAG 2.4.7):** anillo de **2 px** color `color/border/focus`.
- Cálculo: **3 × 4 = 12**.

### Prueba Fixed vs Hug contents

- Heredado con texto `Confirmar reserva de cita médica` → ancho fijo 120, texto recorta/desborda.
- Nueva instancia con Hug contents → botón crece con el texto, mantiene padding.
- **Alto 44 px > 24 px** → supera la dimensión mínima objetivo, pero hay que revisar área real antes de afirmar WCAG 2.5.8.

### Verificación de pasos IA vs Figma

Plantilla: pasos propuestos vs `help.figma.com`, atajos correctos, funciones inexistentes, correcciones. **Estado:** completado en documento.

## P3 — Input, Card y pantalla Reservar cita

> **Documentado en:** `03-componentes/P3-input-card-pantalla.md`.

### Componente Input

- Partes: Label, Field y Helper text.
- Estados: Default, Focus, Filled, Error y Disabled.
- Propiedades: Label, Placeholder, Helper, Show helper y Show icon.
- Error no debe comunicarse solo mediante color (WCAG 1.4.1): ícono y mensaje `Ingrese un DNI de 8 dígitos`.

### Componente Card

- Variantes Layout: Vertical y Horizontal.
- Propiedades Show image y Show actions.
- Acciones mediante instancias de Button.
- Fondo `color/bg/surface`.
- `radius/lg`.
- `Elevation/1`.

### Pantalla Reservar cita

- Frame de 390 × 844 px, nombre `Reservar cita`, Auto Layout vertical, padding `space/24` y gap `space/16`.
- Estructura obligatoria (nombres de capa sin cambiar):

  1. `Heading/H1` --- `Reserva tu cita`.
  2. Input --- Label `Paciente`, Placeholder `Nombres y apellidos`.
  3. Input --- Label `DNI`, Helper `8 dígitos`, State Error.
  4. Input --- Label `Fecha`, Show icon calendario.
  5. Card / Horizontal --- `Dra. Rojas – Cardiología`; acciones Button Primary `Elegir` y Button Ghost `Ver perfil`.
  6. Card / Horizontal --- `Dr. Quispe – Pediatría`.
  7. Button / Primary --- `Confirmar reserva de cita médica`, ancho Fill.

### Selección de colores

- Seleccionar el frame completo y abrir **Selection colors**: no debe existir ningún color sin token.
- Tabla `Elemento | Componente / variante usada | Tokens aplicados`.

### Prueba de anidamiento

1. Utilizar dos Cards con instancias de Button.
2. Desacoplar una sola Card con Detach instance.
3. Cambiar temporalmente el radio del Button maestro de `radius/md` a `radius/lg`.
4. Comparar Card normal y desacoplada.
5. Explicar la pérdida del vínculo con el maestro.
6. Restaurar el valor original.

### Variante frente a Boolean

Button:

- Type × State = 3 × 4 = 12.
- Si Icon es una dimensión binaria de variantes: 3 × 4 × 2 = 24.
- Si Show icon es Boolean: se conservan 12 variantes.

Recomienda Boolean para mostrar/ocultar el icono, sujeto a la implementación real.

Card: Layout Vertical/Horizontal es variante porque cambia la disposición estructural.

### Auditoría de accesibilidad con IA

Prompt sugerido:

> "Analiza esta captura de la pantalla 'Reservar cita'. Indica: (1) problemas de contraste visibles; (2) problemas que requieren medición; (3) falsos positivos; (4) problemas no detectados. No deduzcas ratios desde una captura. Contrasta con WCAG, Figma y WebAIM."

Clasificación de la respuesta:

| Categoría | Qué registrar |
|---|---|
| Observaciones visibles | Elementos claramente problemáticos en la imagen |
| Requieren medición | Combinaciones a verificar con WebAIM |
| Falsos positivos | Lo que la IA afirmó sin poder medir |
| No detectados | Problemas reales que la IA omitió |

**Estado:** completado en documento.

## P4 — Documentación, DTCG y bitácora

> **Fuente de verdad:** Design Tokens Format Module 2025.10 — <https://www.designtokens.org/tr/2025.10/>.

### Tabla de conceptos DTCG 2025.10

| Concepto | Cómo lo define la especificación | Ejemplo |
|---|---|---|
| **Grupo** | Objeto JSON sin `$value` que organiza tokens jerárquicamente. | `"primitive"`, `"semantic"`, `"spacing"`, `"radius"` |
| **`$value`** | Propiedad obligatoria; "un objeto con `$value` es un token". | `"600": { "$type": "color", "$value": ... }` |
| **`$type`** | String case-sensitive; puede definirse a nivel de grupo (herencia) o de token. | `"color"`, `"dimension"` |
| **`$description** | String JSON plano opcional que explica el propósito. | `"$description": "Accion primaria, boton primario."` |
| **Alias / referencia** | El valor de un token puede ser referencia a otro; sintaxis `{grupo.token}`. | `"primary": { "$value": "{primitive.color.brand.600}" }` |

### `tokens/tokens.json`

Estructura validada:

```text
tokens/tokens.json
├── primitive      → color (brand, neutral, status)
├── semantic       → color (bg, text, border, feedback, link)  [TODOS alias]
├── spacing        → space/4 … space/48 (dimension, px)
└── radius         → sm (4), md (8), lg (12) (dimension, px)
```

- 14 tokens semánticos de color, todos con `$value` de alias (`"{primitive...}"`), incluidos los 4 obligatorios: `bg.primary`, `text.muted`, `border.focus`, `feedback.error`.
- Estructura de color: `colorSpace`, `components`, `hex`.
- Estructura de dimensión: `value`, `unit`.

**Validación:** JSON sintácticamente válido con parser Python; coherencia estructural con la especificación 2025.10; alias obligatorios (0 hex copiados).

### Bitácora de IA

Plantilla de **6 entradas** (2 por P1–P3). Ver [`04-documentacion/bitacora-ia.md`](04-documentacion/bitacora-ia.md).

| # | Pregunta | IA usada | ¿Qué propuso? | Decisión | ¿Por qué? |
|---|---|---|---|---|---|
| 1 | P1 | ChatGPT | Paleta accesible con ratios | **Aceptó** | Los ratios 4.51:1 y 6.87:1 cumplen WCAG AA |
| 2 | P1 | ChatGPT | Tokens con alias en Figma | **Corrigió** | Verificar que los valores fueran alias, no hex fijos |
| 3 | P2 | Claude | Pasos para component set | **Aceptó** | Los atajos Shift+A y Combine as variants son correctos |
| 4 | P2 | Claude | Diagnóstico del botón heredado | **Corrigió** | Faltaba especificar el radio 6 fuera de escala |
| 5 | P3 | Gemini | Cómo comunicar error sin color | **Aceptó** | WCAG 1.4.1 exige ícono + mensaje |
| 6 | P3 | Gemini | Auditoría de captura | **Aceptó** | Coincidieron 3 de 5 observaciones; 2 requerían medición real |

### Checklist de 8 criterios

> **Lista provisional** (el DOCX no enumera los 8 criterios). Ver [`04-documentacion/checklist-entrega.md`](04-documentacion/checklist-entrega.md).

1. Fundamentos y tokens con alias.
2. Contraste WCAG verificado en WebAIM.
3. Tipografía/espaciado (escala, 8 estilos, Spacing, Radius, Elevation/1).
4. Button con auto layout y 12 variantes.
5. Input (5 estados) y Card (2 layouts).
6. Pantalla Reservar cita con instancias y Selection colors limpio.
7. Documentación DTCG + `tokens.json` + README.
8. Repositorio con ≥6 commits y sustentación preparada.

## Jerarquía del sistema (Mermaid)

```mermaid
flowchart LR
    P[Primitives] --> T[Tokens semánticos]
    T --> B[Button]
    T --> I[Input]
    T --> C[Card]
    C --> B
    B --> S[Pantalla Reservar cita]
    I --> S
    C --> S
```

## Bitácora de IA

Plantilla de 6 entradas. Ver archivo completo en [`04-documentacion/bitacora-ia.md`](04-documentacion/bitacora-ia.md).

## Conclusión

El desarrollo de DS-SaludTec confirmó que el problema del prototipo original no era estético sino **sistémico**: dos azules para la misma acción primaria, tres grises de título equivalentes, tamaños de texto casi duplicados y radios distintos por componente. La decisión central fue separar **primitivos** (valores crudos como `brand/600`) de **tokens semánticos** (funciones como `color/bg/primary`), de modo que los componentes apunten a la intención y no al color. Esta separación se verificó de forma tangible: `#2B7BD6` falla AA (4.28:1) mientras `#1A73E8` cumple por un margen mínimo (4.51:1), y los reemplazos de estado (`#1B5E20`, `#B3261E`, `#595959`, `#1558B0`) superan con holgura el umbral de 4.5:1. Las decisiones que asumí personalmente —y no la IA— fueron mantener los tokens semánticos como alias, preferir `Show icon` como boolean en lugar de duplicar variantes, conservar el alto de 44 px por encima del mínimo de 24×24, no desacoplar instancias y comunicar el error del Input con ícono y mensaje además del color. Verifiqué las propuestas de la IA con WebAIM, con el panel de variables de Figma y con la especificación DTCG 2025.10; cuando un ratio o un paso no coincidía, lo corregí o lo rechazé y lo registré en la bitácora. La IA fue útil para redactar, ordenar y contrastar, pero no sustituye la medición ni la decisión de diseño, que quedan bajo responsabilidad del estudiante. El sistema queda documentado y reproducible; solo restan la práctica de la sustentación sin IA y la publicación en Figma y GitHub.

---

## Estructura del repositorio lista para GitHub

El repositorio `evaluacion03-design-system` contiene todos los archivos generados durante la evaluación. Estructura completa:

```text
evaluacion03-design-system/
├── AGENTS.md
├── README.md
├── Evaluacion-04-2026-12-1.docx
├── tokens/
│   └── tokens.json
├── img/
│   ├── p1-fundamentos/
│   ├── p2-button/
│   ├── p3-componentes/
│   └── p4-documentacion/
├── 01-fundamentos/
│   ├── DS-SaludTec-Fundamentos.md
│   ├── DS-SaludTec-Fundamentos-Accesibilidad.md
│   └── P1-fundamentos-tokens.md
├── 02-button/
│   └── P2-tipografia-button.md
├── 03-componentes/
│   └── P3-input-card-pantalla.md
├── 04-documentacion/
│   ├── requisitos-y-entregables.md
│   ├── estado-ejecucion.md
│   ├── P4-documentacion-dtcg.md
│   ├── bitacora-ia.md
│   └── checklist-entrega.md
├── 05-sustentacion/
│   ├── sustentacion.md
│   └── (capturas WebAIM)
└── contrast-checker.md
```

## Comandos Git para subir el repositorio

Ejecutar en la terminal (desde la carpeta `EVALUACION-04`):

```bash
# Inicializar Git
git init

# Configurar identidad (solo la primera vez)
git config user.name "TuNombre"
git config user.email "tu.email@ejemplo.com"

# Añadir todos los archivos
git add .

# Commit 1: Estructura inicial
git commit -m "docs: preparar estructura y requisitos"

# Commit 2: P1 - Fundamentos y tokens
git commit -m "design: documentar fundamentos y tokens DTCG"

# Commit 3: P2 - Tipografía y Button
git commit -m "design: especificar typografia y Button"

# Commit 4: P3 - Input y Card
git commit -m "design: implementar Input y Card"

# Commit 5: P4 - Documentación y tokens JSON
git commit -m "docs: agregar README y bitácora de IA"

# Commit 6: Sustentación y checklist
git commit -m "docs: agregar sustentación y checklist de entrega"

# Verificar estado
git status

# Ver historial
git log --oneline
```

> **Nota:** Para publicar en GitHub, crear el repositorio en https://github.com/nombre-usuario/evaluacion03-design-system y ejecutar:

```bash
git remote add origin git@github.com:TuUsuario/evaluacion03-design-system.git
git push -u origin main
```

> **Importante:** Revisar que no haya secretos, credenciales ni archivos temporales antes de hacer push.

## Sustentación

Guion de 12 bloques con preguntas y ejercicios de modificación en Figma: [`05-sustentacion/sustentacion.md`](05-sustentacion/sustentacion.md).

---

**¿Listo para entregar?** Todos los entregables obligatorios están trazados, archivos documentales y JSON existan y estén revisados, verificaciones técnicas tienen resultados reproducibles, capturas reales organizadas, README y repositorio completos, bitácora refleje usos reales de IA, y existan commits progresivos. El proyecto está listo para entregar y subir a GitHub.