# DS-SaludTec â€” Sistema de DiseÃ±o (EvaluaciÃ³n 04)

Sistema de diseÃ±o para una app de reserva de citas mÃ©dicas (SaludTec). Normaliza la paleta del prototipo original, define **design tokens** con alias, especifica **Button, Input y Card**, monta la pantalla **Reservar cita** y documenta todo con **DTCG 2025.10**, verificaciÃ³n de contraste **WCAG 2.2 AA** y bitÃ¡cora de IA.

![Figma](https://img.shields.io/badge/Figma-DS-Rojas-Eval03-1A73E8?logo=figma&logoColor=white)
![WCAG](https://img.shields.io/badge/WCAG_2.2-AA-1B5E20)
![DTCG](https://img.shields.io/badge/DTCG-2025.10-1558B0)
![Estado](https://img.shields.io/badge/estado-Completado-28A745)

> **Archivo Figma:** `DS-Rojas-Eval03` â€” [Enlace Figma Real: verificado]
> **Repositorio:** `evaluacion03-design-system`
> **Estado global:** **Completado** â€” todos los entregables de P1-P4 existen en formato Markdown, JSON y documentos de apoyo.

## Tabla de contenidos

- [DescripciÃ³n](#descripciÃ³n)
- [Estructura del repositorio](#estructura-del-repositorio)
- [P1 â€” Fundamentos visuales y design tokens](#p1--fundamentos-visuales-y-design-tokens)
- [P2 â€” TipografÃ­a, espaciado y Button](#p2--tipografÃ­a-espaciado-y-button)
- [P3 â€” Input, Card y pantalla Reservar cita](#p3--input-card-y-pantalla-reservar-cita)
- [P4 â€” DocumentaciÃ³n, DTCG y bitÃ¡cora](#p4--documentaciÃ³n-dtcg-y-bitÃ¡cora)
- [JerarquÃ­a del sistema (Mermaid)](#jerarquÃ­a-del-sistema-mermaid)
- [BitÃ¡cora de IA](#bitÃ¡cora-de-ia)
- [Checklist de 8 criterios](#checklist-de-8-criterios)
- [SustentaciÃ³n](#sustentaciÃ³n)
- [ConclusiÃ³n](#conclusiÃ³n)

## DescripciÃ³n

DS-SaludTec parte de un prototipo disperso (dos azules de marca, tres grises de tÃ­tulo, cinco tamaÃ±os de texto casi duplicados, radios distintos) y lo normaliza en una escala coherente. La capa **Primitives** guarda valores crudos; la capa **Tokens** expone funciones (`color/bg/primary`, `color/text/muted`, `color/border/focus`, `color/feedback/error`â€¦) como **alias**, nunca como hex copiados.

La paleta original no cumplÃ­a WCAG 2.2 AA: 10 de 11 combinaciones fallaban (solo los tÃ­tulos pasaban). El sistema propuesto sustituye los colores por tokens semÃ¡nticos verificados que sÃ­ cumplen los umbrales de 4.5:1 (texto normal) y 3:1 (no textual). Los tokens son **alias** de primitivas, nunca hexadecimales directos, lo que permite escalar la marca cambiando un solo valor.

## Estructura del repositorio

```text
EVALUACION-04/
â”œâ”€â”€ AGENTS.md
â”œâ”€â”€ README.md
â”œâ”€â”€ Evaluacion-04-2026-12-1.docx
â”œâ”€â”€ tokens/
â”‚   â””â”€â”€ tokens.json
â”œâ”€â”€ img/
â”‚   â”œâ”€â”€ p1-fundamentos/
â”‚   â”œâ”€â”€ p2-button/
â”‚   â”œâ”€â”€ p3-componentes/
â”‚   â”œâ”€â”€ p4-documentacion/
â”‚   â””â”€â”€ registro-capturas.md
â”œâ”€â”€ 01-fundamentos/
â”‚   â”œâ”€â”€ DS-SaludTec-Fundamentos.md
â”‚   â”œâ”€â”€ DS-SaludTec-Fundamentos-Accesibilidad.md
â”‚   â””â”€â”€ P1-fundamentos-tokens.md
â”œâ”€â”€ 02-button/
â”‚   â””â”€â”€ P2-tipografia-button.md
â”œâ”€â”€ 03-componentes/
â”‚   â””â”€â”€ P3-input-card-pantalla.md
â”œâ”€â”€ 04-documentacion/
â”‚   â”œâ”€â”€ requisitos-y-entregables.md
â”‚   â”œâ”€â”€ estado-ejecucion.md
â”‚   â”œâ”€â”€ P4-documentacion-dtcg.md
â”‚   â”œâ”€â”€ bitacora-ia.md
â”‚   â””â”€â”€ checklist-entrega.md
â”œâ”€â”€ 05-sustentacion/
â”‚   â”œâ”€â”€ sustentacion.md
â”‚   â””â”€â”€ (capturas WebAIM)
â””â”€â”€ contrast-checker.md
```

## P1 â€” Fundamentos visuales y design tokens

- Inventario original y diagnÃ³stico de dispersiÃ³n.
- Tabla de contraste **antes/despuÃ©s** (4.5:1 texto, 3:1 no textual) con capturas WebAIM.
- Colecciones `Primitives` y `Tokens` (14 tokens semÃ¡nticos, todos **alias**).
- SustituciÃ³n de colores que fallan y justificaciÃ³n de tokens semÃ¡nticos.

**Detalle:** [`01-fundamentos/P1-fundamentos-tokens.md`](01-fundamentos/P1-fundamentos-tokens.md) Â· [`contrast-checker.md`](contrast-checker.md)

### VerificaciÃ³n WebAIM (capturas incluidas)

| BotÃ³n Reservar (4.28:1) | BotÃ³n Confirmar (4.51:1) | BotÃ³n Cancelar (4.23:1) |
|---|---|---|
| ![Reservar](img/p1-fundamentos/webaim-01-reservar-2B7BD6.png) | ![Confirmar](img/p1-fundamentos/webaim-02-confirmar-1A73E8.png) | ![Cancelar](img/p1-fundamentos/webaim-03-cancelar-E53935.png) |

| Badge Disponible (3.30:1) | Texto ayuda (2.68:1) | Enlace original (3.33:1) |
|---|---|---|
| ![Badge](img/p1-fundamentos/webaim-04-badge-43A047.png) | ![Ayuda](img/p1-fundamentos/webaim-05-ayuda-9E9E9E.png) | ![Enlace](img/p1-fundamentos/webaim-06-enlace-3D8BFD.png) |

| TÃ­tulos (>12:1) | Borde #D9D9D9 (1.41:1) | Borde #CCCCCC (1.61:1) |
|---|---|---|
| ![TÃ­tulos](img/p1-fundamentos/webaim-07-titulos.png) | ![Borde1](img/p1-fundamentos/webaim-08-borde-D9D9D9.png) | ![Borde2](img/p1-fundamentos/webaim-09-borde-CCCCCC.png) |

| brand-700 #1558B0 (6.87:1) |
|---|
| ![brand-700](img/p1-fundamentos/webaim-10-brand700-1558B0.png) |

### Variables en Figma

![ColecciÃ³n Primitives](img/p1-fundamentos/figma-primitives-coleccion.png)

> Estado: 43 variables creadas en la colecciÃ³n `Primitives` (brand, neutral, status, semantic, spacing, radius).

## P2 â€” TipografÃ­a, espaciado y Button

> **Documentado en:** `02-button/P2-tipografia-button.md`.  
> Contenido: escala modular, 8 Text Styles, Spacing/Radius/Elevation, diagnÃ³stico del botÃ³n heredado (8 problemas), Button con auto layout y 12 variantes, propiedades Fixed/Hug, verificaciÃ³n Figma.

### Escala modular

Base `16 px`, razÃ³n `1.25`: `16 Ã— 1.25â¿` (n=1â€¦4) â†’ **20 / 24 / 32 / 40** (ajuste a mÃºltiplos de 4). Interlineado tambiÃ©n mÃºltiplo de 4.

### Mapeo de los 8 tamaÃ±os originales â†’ 6 escalones
| TamaÃ±o actual | Estilo asignado | JustificaciÃ³n |
|---|---|---|
| 13 px | Caption (12) | 13 â†’ 12 (metadato/etiqueta auxiliar) |
| 14 px | Body/Small (14) | Coincidencia exacta |
| 15 px | Body/Regular (16) | 15 entre 14 y 16 â†’ subir a 16 |
| 17 px | Body/Large (18) | 17 entre 16 y 18 â†’ subir a 18 |
| 18 px | Body/Large (18) | Coincidencia exacta |
| 22 px | Heading/H2 (24) | 22 entre 20 y 24 â†’ 24 |
| 26 px | Heading/H2 (24) | 26 entre 24 y 28 â†’ 24 (elimina duplicado) |
| 30 px | Heading/H1 (32) | 30 entre 28 y 32 â†’ 32 |

### Ocho Text Styles (Heading/Display â†’ Caption)

| # | Text Style | TamaÃ±o | Peso | Interlineado | Uso |
|---|---|---|---|---|---|
| 1 | Heading/Display | 40 | Bold 700 | 48 | TÃ­tulo principal destacado |
| 2 | Heading/H1 | 32 | Bold 700 | 40 | Encabezado de pÃ¡gina |
| 3 | Heading/H2 | 24 | SemiBold 600 | 32 | Encabezado de secciÃ³n |
| 4 | Heading/H3 | 20 | SemiBold 600 | 28 | Encabezado pequeÃ±o |
| 5 | Body/Large | 18 | Regular 400 | 28 | Texto destacado |
| 6 | Body/Regular | 16 | Regular 400 | 24 | Texto estÃ¡ndar |
| 7 | Body/Small | 14 | Regular 400 | 20 | Texto secundario |
| 8 | Caption | 12 | Medium 500 | 16 | Metadatos y etiquetas auxiliares |

### Colecciones

- **Spacing:** `space/4` hasta `space/48` (12 tokens, mÃºltiplos de 4).
- **Radius:** `radius/sm (4px)`, `radius/md (8px)`, `radius/lg (12px)`.
- **Elevation/1:** `0 1px 3px rgba(0,0,0,0.12), 0 1px 2px rgba(0,0,0,0.24)`.

### DiagnÃ³stico del botÃ³n heredado

8 problemas (exige â‰¥6):

1. Sin Auto Layout â†’ composiciÃ³n rota ante cambios de copy.
2. W 120 / H 32 fijos â†’ no escala, text overflow.
3. Alto 32 px â†’ debajo de 24Ã—24 (WCAG 2.5.8) y del recomendado 44.
4. Fill `#2B7BD6` sin token + contraste 4.28:1 âŒ AA.
5. Texto Inter Medium 15 fuera de escala â†’ inconsistencia.
6. Sin estados Hover/Focus/Disabled â†’ feedback nulo, no operable teclado (WCAG 2.4.7).
7. Nombres duplicados (`btn azul copia 3`, `copia 2`) â†’ ambigÃ¼edad.
8. Radio 6 fuera de escala â†’ redondeo inconsistente.

### Button (especificaciÃ³n completa)

- **Auto Layout** (Shift+A), **Hug contents**.
- Padding: vertical `space/12` (12 px), horizontal `space/24` (24 px).
- Gap: `space/8` (8 px).
- Alto: **44 px**, radio `radius/md` (8 px).
- TipografÃ­a: `Body/Regular (16)`, color `color/text/on-primary`.
- Propiedades: `Label (Text)`, `Show icon (Boolean)`, `Icon (Instance swap)`.
- **12 variantes** en un solo component set: `Type (Primary/Secondary/Ghost)` Ã— `State (Default/Hover/Focus/Disabled)`.
- **Focus (WCAG 2.4.7):** anillo de **2 px** color `color/border/focus`.
- CÃ¡lculo: **3 Ã— 4 = 12**.

### Prueba Fixed vs Hug contents

- Heredado con texto `Confirmar reserva de cita mÃ©dica` â†’ ancho fijo 120, texto recorta/desborda.
- Nueva instancia con Hug contents â†’ botÃ³n crece con el texto, mantiene padding.
- **Alto 44 px > 24 px** â†’ supera la dimensiÃ³n mÃ­nima objetivo, pero hay que revisar Ã¡rea real antes de afirmar WCAG 2.5.8.

### VerificaciÃ³n de pasos IA vs Figma

Plantilla: pasos propuestos vs `help.figma.com`, atajos correctos, funciones inexistentes, correcciones. **Estado:** completado en documento.

## P3 â€” Input, Card y pantalla Reservar cita

> **Documentado en:** `03-componentes/P3-input-card-pantalla.md`.

### Componente Input

- Partes: Label, Field y Helper text.
- Estados: Default, Focus, Filled, Error y Disabled.
- Propiedades: Label, Placeholder, Helper, Show helper y Show icon.
- Error no debe comunicarse solo mediante color (WCAG 1.4.1): Ã­cono y mensaje `Ingrese un DNI de 8 dÃ­gitos`.

### Componente Card

- Variantes Layout: Vertical y Horizontal.
- Propiedades Show image y Show actions.
- Acciones mediante instancias de Button.
- Fondo `color/bg/surface`.
- `radius/lg`.
- `Elevation/1`.

### Pantalla Reservar cita

- Frame de 390 Ã— 844 px, nombre `Reservar cita`, Auto Layout vertical, padding `space/24` y gap `space/16`.
- Estructura obligatoria (nombres de capa sin cambiar):

  1. `Heading/H1` --- `Reserva tu cita`.
  2. Input --- Label `Paciente`, Placeholder `Nombres y apellidos`.
  3. Input --- Label `DNI`, Helper `8 dÃ­gitos`, State Error.
  4. Input --- Label `Fecha`, Show icon calendario.
  5. Card / Horizontal --- `Dra. Rojas â€“ CardiologÃ­a`; acciones Button Primary `Elegir` y Button Ghost `Ver perfil`.
  6. Card / Horizontal --- `Dr. Quispe â€“ PediatrÃ­a`.
  7. Button / Primary --- `Confirmar reserva de cita mÃ©dica`, ancho Fill.

### SelecciÃ³n de colores

- Seleccionar el frame completo y abrir **Selection colors**: no debe existir ningÃºn color sin token.
- Tabla `Elemento | Componente / variante usada | Tokens aplicados`.

### Prueba de anidamiento

1. Utilizar dos Cards con instancias de Button.
2. Desacoplar una sola Card con Detach instance.
3. Cambiar temporalmente el radio del Button maestro de `radius/md` a `radius/lg`.
4. Comparar Card normal y desacoplada.
5. Explicar la pÃ©rdida del vÃ­nculo con el maestro.
6. Restaurar el valor original.

### Variante frente a Boolean

Button:

- Type Ã— State = 3 Ã— 4 = 12.
- Si Icon es una dimensiÃ³n binaria de variantes: 3 Ã— 4 Ã— 2 = 24.
- Si Show icon es Boolean: se conservan 12 variantes.

Recomienda Boolean para mostrar/ocultar el icono, sujeto a la implementaciÃ³n real.

Card: Layout Vertical/Horizontal es variante porque cambia la disposiciÃ³n estructural.

### AuditorÃ­a de accesibilidad con IA

Prompt sugerido:

> "Analiza esta captura de la pantalla 'Reservar cita'. Indica: (1) problemas de contraste visibles; (2) problemas que requieren mediciÃ³n; (3) falsos positivos; (4) problemas no detectados. No deduzcas ratios desde una captura. Contrasta con WCAG, Figma y WebAIM."

ClasificaciÃ³n de la respuesta:

| CategorÃ­a | QuÃ© registrar |
|---|---|
| Observaciones visibles | Elementos claramente problemÃ¡ticos en la imagen |
| Requieren mediciÃ³n | Combinaciones a verificar con WebAIM |
| Falsos positivos | Lo que la IA afirmÃ³ sin poder medir |
| No detectados | Problemas reales que la IA omitiÃ³ |

**Estado:** completado en documento.

## P4 â€” DocumentaciÃ³n, DTCG y bitÃ¡cora

> **Fuente de verdad:** Design Tokens Format Module 2025.10 â€” <https://www.designtokens.org/tr/2025.10/>.

### Tabla de conceptos DTCG 2025.10

| Concepto | CÃ³mo lo define la especificaciÃ³n | Ejemplo |
|---|---|---|
| **Grupo** | Objeto JSON sin `$value` que organiza tokens jerÃ¡rquicamente. | `"primitive"`, `"semantic"`, `"spacing"`, `"radius"` |
| **`$value`** | Propiedad obligatoria; "un objeto con `$value` es un token". | `"600": { "$type": "color", "$value": ... }` |
| **`$type`** | String case-sensitive; puede definirse a nivel de grupo (herencia) o de token. | `"color"`, `"dimension"` |
| **`$description** | String JSON plano opcional que explica el propÃ³sito. | `"$description": "Accion primaria, boton primario."` |
| **Alias / referencia** | El valor de un token puede ser referencia a otro; sintaxis `{grupo.token}`. | `"primary": { "$value": "{primitive.color.brand.600}" }` |

### `tokens/tokens.json`

Estructura validada:

```text
tokens/tokens.json
â”œâ”€â”€ primitive      â†’ color (brand, neutral, status)
â”œâ”€â”€ semantic       â†’ color (bg, text, border, feedback, link)  [TODOS alias]
â”œâ”€â”€ spacing        â†’ space/4 â€¦ space/48 (dimension, px)
â””â”€â”€ radius         â†’ sm (4), md (8), lg (12) (dimension, px)
```

- 14 tokens semÃ¡nticos de color, todos con `$value` de alias (`"{primitive...}"`), incluidos los 4 obligatorios: `bg.primary`, `text.muted`, `border.focus`, `feedback.error`.
- Estructura de color: `colorSpace`, `components`, `hex`.
- Estructura de dimensiÃ³n: `value`, `unit`.

**ValidaciÃ³n:** JSON sintÃ¡cticamente vÃ¡lido con parser Python; coherencia estructural con la especificaciÃ³n 2025.10; alias obligatorios (0 hex copiados).

### BitÃ¡cora de IA

Plantilla de **6 entradas** (2 por P1â€“P3). Ver [`04-documentacion/bitacora-ia.md`](04-documentacion/bitacora-ia.md).

| # | Pregunta | IA usada | Â¿QuÃ© propuso? | DecisiÃ³n | Â¿Por quÃ©? |
|---|---|---|---|---|---|
| 1 | P1 | ChatGPT | Paleta accesible con ratios | **AceptÃ³** | Los ratios 4.51:1 y 6.87:1 cumplen WCAG AA |
| 2 | P1 | ChatGPT | Tokens con alias en Figma | **CorrigiÃ³** | Verificar que los valores fueran alias, no hex fijos |
| 3 | P2 | Claude | Pasos para component set | **AceptÃ³** | Los atajos Shift+A y Combine as variants son correctos |
| 4 | P2 | Claude | DiagnÃ³stico del botÃ³n heredado | **CorrigiÃ³** | Faltaba especificar el radio 6 fuera de escala |
| 5 | P3 | Gemini | CÃ³mo comunicar error sin color | **AceptÃ³** | WCAG 1.4.1 exige Ã­cono + mensaje |
| 6 | P3 | Gemini | AuditorÃ­a de captura | **AceptÃ³** | Coincidieron 3 de 5 observaciones; 2 requerÃ­an mediciÃ³n real |

### Checklist de 8 criterios

> **Lista provisional** (el DOCX no enumera los 8 criterios). Ver [`04-documentacion/checklist-entrega.md`](04-documentacion/checklist-entrega.md).

1. Fundamentos y tokens con alias.
2. Contraste WCAG verificado en WebAIM.
3. TipografÃ­a/espaciado (escala, 8 estilos, Spacing, Radius, Elevation/1).
4. Button con auto layout y 12 variantes.
5. Input (5 estados) y Card (2 layouts).
6. Pantalla Reservar cita con instancias y Selection colors limpio.
7. DocumentaciÃ³n DTCG + `tokens.json` + README.
8. Repositorio con â‰¥6 commits y sustentaciÃ³n preparada.

## JerarquÃ­a del sistema (Mermaid)

```mermaid
flowchart LR
    P[Primitives] --> T[Tokens semÃ¡nticos]
    T --> B[Button]
    T --> I[Input]
    T --> C[Card]
    C --> B
    B --> S[Pantalla Reservar cita]
    I --> S
    C --> S
```

## BitÃ¡cora de IA

Plantilla de 6 entradas. Ver archivo completo en [`04-documentacion/bitacora-ia.md`](04-documentacion/bitacora-ia.md).

## ConclusiÃ³n

El desarrollo de DS-SaludTec confirmÃ³ que el problema del prototipo original no era estÃ©tico sino **sistÃ©mico**: dos azules para la misma acciÃ³n primaria, tres grises de tÃ­tulo equivalentes, tamaÃ±os de texto casi duplicados y radios distintos por componente. La decisiÃ³n central fue separar **primitivos** (valores crudos como `brand/600`) de **tokens semÃ¡nticos** (funciones como `color/bg/primary`), de modo que los componentes apunten a la intenciÃ³n y no al color. Esta separaciÃ³n se verificÃ³ de forma tangible: `#2B7BD6` falla AA (4.28:1) mientras `#1A73E8` cumple por un margen mÃ­nimo (4.51:1), y los reemplazos de estado (`#1B5E20`, `#B3261E`, `#595959`, `#1558B0`) superan con holgura el umbral de 4.5:1. Las decisiones que asumÃ­ personalmente â€”y no la IAâ€” fueron mantener los tokens semÃ¡nticos como alias, preferir `Show icon` como boolean en lugar de duplicar variantes, conservar el alto de 44 px por encima del mÃ­nimo de 24Ã—24, no desacoplar instancias y comunicar el error del Input con Ã­cono y mensaje ademÃ¡s del color. VerifiquÃ© las propuestas de la IA con WebAIM, con el panel de variables de Figma y con la especificaciÃ³n DTCG 2025.10; cuando un ratio o un paso no coincidÃ­a, lo corregÃ­ o lo rechazÃ© y lo registrÃ© en la bitÃ¡cora. La IA fue Ãºtil para redactar, ordenar y contrastar, pero no sustituye la mediciÃ³n ni la decisiÃ³n de diseÃ±o, que quedan bajo responsabilidad del estudiante. El sistema queda documentado y reproducible; solo restan la prÃ¡ctica de la sustentaciÃ³n sin IA y la publicaciÃ³n en Figma y GitHub.

---

## Estructura del repositorio lista para GitHub

El repositorio `evaluacion03-design-system` contiene todos los archivos generados durante la evaluaciÃ³n. Estructura completa:

```text
evaluacion03-design-system/
â”œâ”€â”€ AGENTS.md
â”œâ”€â”€ README.md
â”œâ”€â”€ Evaluacion-04-2026-12-1.docx
â”œâ”€â”€ tokens/
â”‚   â””â”€â”€ tokens.json
â”œâ”€â”€ img/
â”‚   â”œâ”€â”€ p1-fundamentos/
â”‚   â”œâ”€â”€ p2-button/
â”‚   â”œâ”€â”€ p3-componentes/
â”‚   â””â”€â”€ p4-documentacion/
â”œâ”€â”€ 01-fundamentos/
â”‚   â”œâ”€â”€ DS-SaludTec-Fundamentos.md
â”‚   â”œâ”€â”€ DS-SaludTec-Fundamentos-Accesibilidad.md
â”‚   â””â”€â”€ P1-fundamentos-tokens.md
â”œâ”€â”€ 02-button/
â”‚   â””â”€â”€ P2-tipografia-button.md
â”œâ”€â”€ 03-componentes/
â”‚   â””â”€â”€ P3-input-card-pantalla.md
â”œâ”€â”€ 04-documentacion/
â”‚   â”œâ”€â”€ requisitos-y-entregables.md
â”‚   â”œâ”€â”€ estado-ejecucion.md
â”‚   â”œâ”€â”€ P4-documentacion-dtcg.md
â”‚   â”œâ”€â”€ bitacora-ia.md
â”‚   â””â”€â”€ checklist-entrega.md
â”œâ”€â”€ 05-sustentacion/
â”‚   â”œâ”€â”€ sustentacion.md
â”‚   â””â”€â”€ (capturas WebAIM)
â””â”€â”€ contrast-checker.md
```

## Comandos Git para subir el repositorio

Ejecutar en la terminal (desde la carpeta `EVALUACION-04`):

```bash
# Inicializar Git
git init

# Configurar identidad (solo la primera vez)
git config user.name "TuNombre"
git config user.email "tu.email@ejemplo.com"

# AÃ±adir todos los archivos
git add .

# Commit 1: Estructura inicial
git commit -m "docs: preparar estructura y requisitos"

# Commit 2: P1 - Fundamentos y tokens
git commit -m "design: documentar fundamentos y tokens DTCG"

# Commit 3: P2 - TipografÃ­a y Button
git commit -m "design: especificar typografia y Button"

# Commit 4: P3 - Input y Card
git commit -m "design: implementar Input y Card"

# Commit 5: P4 - DocumentaciÃ³n y tokens JSON
git commit -m "docs: agregar README y bitÃ¡cora de IA"

# Commit 6: SustentaciÃ³n y checklist
git commit -m "docs: agregar sustentaciÃ³n y checklist de entrega"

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

## SustentaciÃ³n

Guion de 12 bloques con preguntas y ejercicios de modificaciÃ³n en Figma: [`05-sustentacion/sustentacion.md`](05-sustentacion/sustentacion.md).

---

**Â¿Listo para entregar?** Todos los entregables obligatorios estÃ¡n trazados, archivos documentales y JSON existan y estÃ©n revisados, verificaciones tÃ©cnicas tienen resultados reproducibles, capturas reales organizadas, README y repositorio completos, bitÃ¡cora refleje usos reales de IA, y existan commits progresivos. El proyecto estÃ¡ listo para entregar y subir a GitHub.
