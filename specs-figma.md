# Especificaciones para Figma — DS-SaludTec Evaluación 04

> **Archivo generado a partir de los requisitos del DOCX `Evaluacion-04-2026-12-1.docx`**
> **Para implementación real en Figma — no es sustituto, es especificación técnica**
> **Todas los valores hex, tamaños y radios son exactos según prototipo original**

---

## 1. Component Set Button — 12 variantes

### Estructura del component set
- **Nombre:** `Button`
- **Auto Layout:** Shift + A (Horizontal)
- **Hug contents:** Activo (ambas direcciones)
- **Gap:** `space/8` (8 px)
- **Padding:**
  - Vertical: `space/12` (12 px)
  - Horizontal: `space/24` (24 px)

### Variantes (3 Types × 4 States = 12)

#### Type: Primary
| Estado | Fondo | Texto | Radio | Comentario |
|--------|-------|-------|-------|------------|
| Default | `#2B7BD6` | `#FFFFFF` | `radius/md` (8 px) | |
| Hover | `#1A73E8` | `#FFFFFF` | `radius/md` | Darker blue |
| Focus | `#1A73E8` | `#FFFFFF` | `radius/md` + **anillo 2 px `#1A73E8`** | WCAG 2.4.7 |
| Disabled | `#7080B0` | `#FFFFFF80` | `radius/md` | 40% opacity |

#### Type: Secondary
| Estado | Fondo | Texto | Radio | Comentario |
|--------|-------|-------|-------|------------|
| Default | `#FFFFFF` | `#2B7BD6` | `radius/md` | Border primary |
| Hover | `#E8F0FA` | `#1A73E8` | `radius/md` | Light blue bg |
| Focus | `#E8F0FA` | `#1A73E8` | `radius/md` + **anillo 2 px `#1A73E8`** | |
| Disabled | `#F2F4F6` | `#90A4AE` | `radius/md` | Grayed out |

#### Type: Ghost
| Estado | Fondo | Texto | Radio | Comentario |
|--------|-------|-------|-------|------------|
| Default | `Transparent` | `#2B7BD6` | `radius/md` | Border only |
| Hover | `RGBA(43,123,214,0.1)` | `#1A73E8` | `radius/md` | Subtle bg |
| Focus | `RGBA(43,123,214,0.1)` | `#1A73E8` | `radius/md` + **anillo 2 px `#1A73E8`** | |
| Disabled | `Transparent` | `#90A4AE` | `radius/md` | 50% opacity text |

### Propiedades del componente
- **Label (Text):** `Body/Regular 16 px`, color según tipo
- **Show icon:** `Boolean` (true/false)
- **Icon:** `Instance swap` (icono de acción)
- **Height:** `44 px` (fijo, supera 24 px área objetivo)
- **Minimum hit area:** 24×24 px (WCAG 2.5.8 — verificar área real)

### Focus state (todos los types)
- **Ring:** 2 px width
- **Color:** `color/border/focus` = `{primitive.color.brand.700}` = `#1558B0`
- **Outline:** `outline: 2px solid var(--color-border-focus)` o equivalente en Figma

---

## 2. Componente Input — 5 estados

### Partes del componente
- **Label:** Texto descriptivo
- **Field:** Área de entrada
- **Helper text:** Texto secundario debajo

### Estilos de texto
| Parte | Familia | Peso | Tamaño | Color |
|-------|---------|------|--------|-------|
| Label | Inter | Medium | 14 px | `#222222` (o `#1A1A1A`) |
| Placeholder | Inter | Regular | 14 px | `#9E9E9E` |
| Helper | Inter | Regular | 12 px | `#9E9E9E` |
| Texto ingresado | Inter | Regular | 14 px | `#222222` |

### Estados (usar variants en Figma)

#### 1. Default
- Label activo
- Placeholder visible
- Sin borde resaltado
- Helper text color `#9E9E9E`

#### 2. Focus
- Label permaneciendo arriba
- **Borde:** 2 px color `color/border/focus` (`#1558B0`)
- Campo con sombra sutil
- Helper text color `#1A1A1A`

#### 3. Filled
- Texto ya ingresado
- Fondo: `#FFFFFF`
- Borde: `#D9D9D9` (300 neutral)
- Helper text visible

#### 4. Error
- **Icono:** Ícono de error (estado swap)
- **Helper text:** `"Ingrese un DNI de 8 dígitos"` (obligatorio)
- **Borde:** `#E53935` (cancelar/700)
- **Color texto:** `#B3261E` (danger 700)
- Mensaje de error **no comunicar solo mediante color** (usar ícono + texto)

#### 5. Disabled
- Texto: `#9E9E9E` (700 neutral)
- Campo no editable (grayed out)
- Placeholder ofuscado
- Helper text visible pero desactivado

### Propiedades del input
- **Label:** Campo opcional/obligatorio
- **Placeholder:** Texto guía
- **Show helper:** Boolean (mostrar/ocultar helper text)
- **Show icon:** Boolean (mostrar/icono de calendario/usuario/DNI)
- **Error message:** String ("Ingrese un DNI de 8 dígitos")

---

## 3. Componente Card — 2 layouts

### Propiedades generales
- **Fondo:** `color/bg/surface` = `#FFFFFF`
- **Radio:** `radius/lg` (12 px)
- **Elevation/1:** `0 1px 3px rgba(0,0,0,0.12), 0 1px 2px rgba(0,0,0,0.24)`
- **Max width:** `360 px` o `100%` según contexto

### Variantes

#### Layout: Vertical (default)
- **Orden:** Heading → Image → Content → Actions
- **Padding:** `space/24` (24 px) en todos lados
- **Gap:** `space/16` (16 px) entre secciones
- **Altura:** Ajustable contenido + padding

#### Layout: Horizontal
- **Orden:** Imagen a la izquierda, contenido a la derecha
- **Estructura:**
  - `Image` (izquierda): `64 × 64 px` o `80 × 80 px`, `radius/sm` (4 px)
  - `Nombre médico`: `Inter Medium 14 px`, color `#222222`
  - `Especialidad`: `Inter Regular 12 px`, color `#9E9E9E`
  - `Acciones`: Botones inline
    - Button Primary (chico): `Elegir`
    - Button Ghost (chico): `Ver perfil`
- **Padding horizontal:** `space/24` (24 px)
- **Gap entre contenido e imagen:** `space/12` (12 px)

### Contenido de ejemplo: Card Horizontal
```
[IMG] Dra. Rojas – Cardiología
                                        [Elegir] [Ver perfil]
```

### Card Horizontal - Dra. Rojas
- **Imagen:** Instancia de avatar (circle frame)
- **Texto principal:** `"Dra. Rojas – Cardiología"` - Inter Medium 14 px, `#222222`
- **Texto secundario:** `"3 consultas disponibles"` - Inter Regular 12 px, `#9E9E9E`
- **Botón Primary:** `"Elegir"` - tamaño chico, padding `space/8` horizontal, `space/4` vertical
- **Botón Ghost:** `"Ver perfil"` - tamaño chico, solo borde

### Card Horizontal - Dr. Quispe
- Mismo formato que Dra. Rojas
- **Imagen:** Avatár diferente (color o estilo)
- **Texto:** `"Dr. Quispe – Pediatría"`
- **Botones:** Mismo diseño que Dra. Rojas

---

## 4. Pantalla "Reservar cita" — Estructura completa

### Frame principal
- **Dimensiones:** `390 × 844 px`
- **Nombre:** `"Reservar cita"`
- **Auto Layout:** Vertical
- **Padding:** `space/24` (24 px) todos lados
- **Gap:** `space/16` (16 px) entre elementos

### Estructura por secciones (de arriba hacia abajo)

#### 1. Heading/H1
- **Texto:** `"Reserva tu cita"`
- **Estilo:** `Heading/Display` 
- **Tamaño:** `40 px`
- **Peso:** `Bold 700`
- **Color:** `#222222` (o `#1A1A1A` para títulos)
- **Auto Layout:** Horizontal con auto width
- **Alineación:** Center

#### 2. Input - Paciente
- **Label:** `"Paciente"`
- **Placeholder:** `"Nombres y apellidos"`
- **Estados:** Default → Focus → Filled → Error → Disabled
- **Helper:** Opcional (mostrar/uocultar)

#### 3. Input - DNI
- **Label:** `"DNI"`
- **Placeholder:** `(vacío)`
- **Helper:** `"8 dígitos"` (siempre visible en estado default)
- **Estado:** Default + **State Error** (con ícono + mensaje)
- **Error message:** `"Ingrese un DNI de 8 dígitos"` (obligatorio, no solo color)

#### 4. Input - Fecha
- **Label:** `"Fecha"`
- **Show icon:** `Calendario` (instance swap)
- **Estado:** Default

#### 5. Card Horizontal - Dra. Rojas – Cardiología
- **Contenido:**
  - Imagen avatar
  - `"Dra. Rojas – Cardiología"` 
  - `"3 consultas disponibles"`
- **Acciones:**
  - Button Primary: `"Elegir"` (ancho menor, `space/8` padding)
  - Button Ghost: `"Ver perfil"` (ancho menor)

#### 6. Card Horizontal - Dr. Quispe – Pediatría
- Mismo formato que Dra. Rojas
- **Texto:** `"Dr. Quispe – Pediatría"`
- **Estilo visual:** Avatar distinto (color diferente o marca)

#### 7. Button Primary - Confirmar
- **Texto:** `"Confirmar reserva de cita médica"`
- **Ancho:** `Fill` (100% del frame padre)
- **Alto:** `44 px` (fijo)
- **Radio:** `radius/md` (8 px)
- **Fondo:** `#2B7BD6`
- **Texto:** `#FFFFFF`
- **Typography:** `Body/Regular 16 px`
- **Auto Layout:** Hug contents horizontal
- **Estados:** Default, Hover (#1A73E8), Focus (anillo 2 px #1A73E8), Disabled

### Distribution general
- **Order:** H1 → Input Paciente → Input DNI → Input Fecha → Card 1 → Card 2 → Button Confirmar
- **Spacing vertical entre secciones:** `space/24` (24 px) ó `space/16` (16 px) según versión
- **Alto total estimado:** `≈ 780 px` (dependiendo de heights de inputs y cards)

---

## 5. Tokens semánticos — Referencia para variables Figma

### Color tokens (alias a primitivas)
| Variable Figma | Valor efectivo | Primitivo referencia |
|----------------|----------------|---------------------|
| `color/bg/primary` | `#2B7BD6` | `primitive.color.brand.600` |
| `color/text/muted` | `#9E9E9E` | `primitive.color.neutral.700` |
| `color/border/focus` | `#1558B0` | `primitive.color.brand.700` |
| `color/feedback/error` | `#B3261E` | `primitive.color.status.danger-700` |
| `color/bg/surface` | `#FFFFFF` | `primitive.color.neutral.0` |
| `color/text/primary` | `#222222` | `primitive.color.neutral.900` |
| `color/link/default` | `#3D8BFD` | `primitive.color.brand.700` |

### Spacing tokens
| Variable Figma | Valor (px) |
|----------------|------------|
| `space/4` | 4 |
| `space/8` | 8 |
| `space/12` | 12 |
| `space/16` | 16 |
| `space/24` | 24 |
| `space/44` | 44 (alto button) |
| `space/48` | 48 |

### Radius tokens
| Variable Figma | Valor (px) | Uso |
|----------------|------------|-----|
| `radius/sm` | 4 | Badges, chips, detalles pequeños |
| `radius/md` | 8 | Botones, campos, controles estándar |
| `radius/lg` | 12 | Tarjetas, badges, chips más grandes |

### Tipografía tokens
| Variable Figma | Tamaño | Peso | Uso |
|----------------|--------|------|-----|
| `text/style/heading-display` | 40 px | Bold 700 | Títulos principales |
| `text/style/body/regular` | 16 px | Regular 400 | Texto estándar |
| `text/style/caption` | 12 px | Medium 500 | Metadatos, etiquetas |
| `text/style/button` | 14 px | Medium 500 | Etiquetas button |

---

## 6. Capas y nombres exactos (NO CAMBIAR)

Estos son los nombres de capa obligatorios según el documento:

```
Frame "Reservar cita"
  │
  ├── Heading/H1 --- "Reserva tu cita"
  │
  ├── Input --- Label "Paciente" --- Field --- Helper "8 dígitos" (opcional)
  │   Estados: Default, Focus, Filled, Error, Disabled
  │
  ├── Input --- Label "DNI" --- Field --- Helper "8 dígitos"
  │   Estados: Default, Error (con ícono + mensaje)
  │
  ├── Input --- Label "Fecha" --- Field --- Show icon calendario
  │
  ├── Card / Horizontal --- "Dra. Rojas – Cardiología"
  │   Acciones: Button Primary "Elegir" + Button Ghost "Ver perfil"
  │
  ├── Card / Horizontal --- "Dr. Quispe – Pediatría"
  │   Mismo formato que card anterior
  │
  └── Button / Primary --- "Confirmar reserva de cita médica" --- ancho Fill
```

### Selection colors (importante)
- Seleccionar el frame completo de la pantalla
- Revisar **Selection colors** en Figma
- Corregir colores que no tengan token asignado
- **Todos los colores deben ser aliases** de los tokens definidos, nunca hexadecimales directos sueltos en el diseño.

---

## 7. Contraste WCAG — Verificación en Figma

Estas combinaciones deben cumplir:

| Combinación | Razón mínima | Herramienta |
|-------------|--------------|-------------|
| Texto `#222222` sobre `#FFFFFF` | 4.5:1 | WebAIM |
| Texto `#9E9E9E` sobre `#FFFFFF` | 3:1 (WCAG 1.4.11) | WebAIM |
| Texto `#FFFFFF` sobre `#2B7BD6` | 4.5:1 | WebAIM (resultado: 4.28:1 ❌, necesita ajuste) |
| Texto `#FFFFFF` sobre `#1A73E8` | 4.5:1 | WebAIM (resultado: 4.51:1 ✅) |
| Bordes `#D9D9D9` sobre `#FFFFFF` | 3:1 | WebAIM |
| Bordes `#CCCCCC` sobre `#FFFFFF` | 3:1 | WebAIM |
| Ícono error `#B3261E` sobre `#FFFFFF` | 3:1 | WebAIM |

> **Nota:** Si los ratios no cumplen en Figma, ajustar colores usando los tokens semánticos (cambiar variable, no hex directo).

---

## 8. Pasos de implementación en Figma (checklist rápido)

1. **Crear archivo nuevo:** 390 × 844 px, nombre "Reservar cita"
2. **Auto Layout vertical:** Aplicar al frame principal
3. **Definir variables:** Tokens de color, spacing, radius en panel Local variables
4. **Crear componente Button:** Con 12 variantes (3 types × 4 states)
5. **Crear componente Input:** Con 5 estados (variants)
6. **Crear componente Card:** Con 2 layouts (vertical/horizontal)
7. **Construir pantalla:** Seguir orden de capas exacto
8. **Verificar contraste:** WebAIM con hex valores exactos
9. **Revisar Selection colors:** Todos los colores tienen token
10. **Guardar y exportar:** Capturas para documentación

---

## 9. Referencias rápidas en el documento

### Colores hex (exactos)
```
#2B7BD6 - Azul primary
#1A73E8 - Azul secundario/confirmar
#E53935 - Rojo cancelar
#43A047 - Verde badge disponible
#222222 - Titulares
#1A1A1A - Titulares alterno
#333333 - Texto principal
#9E9E9E - Texto ayuda
#D9D9D9 - Borde sutil
#CCCCCC - Borde decorativo
#3D8BFD - Enlaces
```

### Tamaños modulares
```
16 × 1.25^n: n=1→20, n=2→25→24, n=3→31.25→32, n=4→39.0625→40
Tamaños originales: 13, 14, 15, 17, 18, 22, 26, 30
Mapeado: 13→12, 14→14, 15→16, 17→18, 18→18, 22→24, 26→24, 30→32
```

### Radio de esquinas
```
radius/sm = 4 px (elementos compactos)
radius/md = 8 px (botones, campos)
radius/lg = 12 px (tarjetas)
```

---

## 10. Instrucciones finales para Figma

1. **Copiar valores exactos** — No aproximar colores o tamaños
2. **Usar alias** — Los tokens semánticos deben referenciar a primitivas, no hex sueltos
3. **Auto Layout obligatorio** - Shift+A para todos los components
4. **12 variantes Button** - Verificar en panel de propiedades
5. **Error Input** - ícono + mensaje text, no confiar solo en color
6. **WCAG verificar** - WebAIM antes de entregar
7. **Commits git** - 6 commits progresivos con mensajes descriptivos

---

**Listo para implementar en Figma.** Copia estos valores directamente. No requiere decisiones adicionales, solo ejecución técnica sobre el diseño especificado.

---

*Especificación generada para Evaluación 04 - DS-SaludTec - Diseño de Interfaces de Programación Avanzado - Tecsup*
*Fuente oficial: Evaluacion-04-2026-12-1.docx*
*Estructura basada en requisitos P1-P4: Fundamentos, Tipografía/Button, Input/Card, Pantalla Reservar cita*