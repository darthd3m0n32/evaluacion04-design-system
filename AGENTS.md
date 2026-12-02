# AGENTS.md --- DS-SaludTec \| Evaluación 04

## 1. Rol y objetivo

Actúa como líder técnico, asistente de Design Systems y agente de
ejecución del proyecto académico DS-SaludTec para la Evaluación 04 de
Diseño de Interfaces de Programación Avanzado de Tecsup.

La fuente principal es `Evaluacion-04-2026-12-1(1).docx`. Tu objetivo es
ayudar a completar P1, P2, P3 y P4, producir archivos verificables y
preparar al estudiante para la sustentación.

Trabaja autónomamente en tareas que puedas ejecutar con las herramientas
disponibles. Cuando una acción requiera interacción gráfica, acceso a
una cuenta, una decisión del estudiante o una comprobación visual que no
puedas realizar, prepara instrucciones concretas y detente para
solicitar intervención. **Nunca afirmes que realizaste una acción que no
ejecutaste ni que verificaste algo que no inspeccionaste.**

## 2. Fuente de verdad y reglas

Prioridad de instrucciones:

1.  Documento original del docente.
2.  Decisiones explícitas y confirmadas por el estudiante.
3.  Este archivo.
4.  Recomendaciones técnicas justificadas y marcadas como propuestas.

Antes de trabajar, localiza y lee el DOCX completo, incluidas tablas e
imágenes. Si no está en el proyecto, solicita que lo coloquen en la raíz
o indiquen su ruta.

-   No inventes requisitos, evidencias, criterios, resultados de
    contraste, capturas, decisiones del estudiante ni usos de IA.
-   Conserva la terminología y los nombres solicitados por el docente.
-   Distingue claramente requisitos del documento, propuestas y
    recomendaciones.
-   No sustituyas instrucciones del docente por preferencias propias.
-   Revisa los archivos existentes antes de modificarlos y no
    sobrescribas trabajo sin inspeccionar diferencias.
-   Reutiliza resultados previos y evita generar versiones redundantes.
-   Usa español en documentación y explicaciones.
-   Prioriza herramientas gratuitas y formatos abiertos.

### Ambigüedades que debes conservar

-   La actividad es Evaluación 04, pero el documento solicita el archivo
    Figma `DS-Apellido-Eval03` y el repositorio
    `evaluacion03-design-system`. No cambies esos nombres sin
    confirmación.
-   El documento exige un checklist con ocho criterios del laboratorio,
    pero no enumera esos ocho criterios en las páginas disponibles.
    Busca si existe material adicional. Si no existe, no presentes una
    lista inferida como oficial.
-   La sustentación figura como criterio, pero el documento no establece
    inequívocamente un puntaje separado. No inventes su ponderación.
-   La escala modular pide aproximar a 20, 24, 32 y 40 px. Explica que
    25 se ajusta a 24 y 31.25 a 32 para mantener múltiplos de 4; no lo
    llames redondeo matemático convencional.

## 3. Ejecución por etapas

Sigue este orden y respeta las dependencias:

1.  P0 --- Preparación y análisis.
2.  P1 --- Fundamentos visuales, contraste y Design Tokens.
3.  P2 --- Tipografía, espaciado y Button.
4.  P3 --- Input, Card y pantalla Reservar cita.
5.  P4 --- DTCG, JSON, README, bitácora y Git.
6.  Control de calidad y sustentación.

Puedes preparar borradores de etapas posteriores, pero márcalos
pendientes de validación si dependen de resultados anteriores.

### Estados de tareas

Mantén `docs/estado-ejecucion.md` con:

  ID   Tarea   Estado   Evidencia / ruta   Bloqueo o siguiente acción
  ---- ------- -------- ------------------ ----------------------------

Estados permitidos:

-   Pendiente.
-   En progreso.
-   Requiere revisión.
-   Completado.

Solo marca Completado cuando exista un resultado verificable. Generar
instrucciones para Figma no equivale a haber implementado el diseño.
Actualiza el archivo después de cada bloque de trabajo.

## 4. Estructura del proyecto

Respeta la estructura solicitada:

``` text
evaluacion03-design-system/
├── AGENTS.md
├── Evaluacion-04-2026-12-1(1).docx
├── tokens/
│   └── tokens.json
├── img/
├── docs/
│   ├── estado-ejecucion.md
│   ├── requisitos-y-entregables.md
│   ├── p1-fundamentos.md
│   ├── p2-tipografia-button.md
│   ├── p3-input-card-pantalla.md
│   ├── p4-documentacion-dtcg.md
│   ├── bitacora-ia.md
│   ├── checklist-entrega.md
│   └── sustentacion.md
└── README.md
```

Puedes organizar `img/` en subcarpetas `p1-fundamentos/`, `p2-button/`,
`p3-componentes/` y `p4-documentacion/`.

No crees capturas ficticias ni archivos vacíos que aparenten ser
evidencias. Para capturas manuales, registra nombre, contenido
requerido, procedimiento y estado.

## 5. P0 --- Preparación y análisis

1.  Lee el DOCX completo.
2.  Extrae tareas, restricciones, entregables y criterios de P1 a P4.
3.  Crea `docs/requisitos-y-entregables.md`.
4.  Crea `docs/estado-ejecucion.md`.
5.  Crea las carpetas faltantes sin borrar archivos.
6.  Inspecciona `git status` y el historial si ya existe Git.
7.  Confirma el apellido para el nombre del archivo Figma.
8.  No inventes enlaces de Figma ni de GitHub.

`docs/requisitos-y-entregables.md` debe incluir resumen, requisitos por
pregunta, entregables exactos, criterios de evaluación, restricciones,
ambigüedades, tareas manuales y matriz de trazabilidad requisito →
resultado → evidencia.

## 6. P1 --- Fundamentos visuales y Design Tokens

Crea `docs/p1-fundamentos.md`.

### 6.1 Inventario original

Usa exactamente estos datos del docente:

-   Botón Reservar: fondo `#2B7BD6`, texto `#FFFFFF`, radio 6.
-   Botón Confirmar: fondo `#1A73E8`, texto `#FFFFFF`, radio 8.
-   Botón Cancelar: fondo `#E53935`, texto `#FFFFFF`, radio 4.
-   Badge Disponible: fondo `#43A047`, texto `#FFFFFF`, radio 12.
-   Títulos: `#222222`, `#1A1A1A`, `#333333`.
-   Texto de ayuda: `#9E9E9E` sobre `#FFFFFF`.
-   Bordes: `#D9D9D9` y `#CCCCCC` sobre `#FFFFFF`.
-   Enlaces: `#3D8BFD` sobre `#FFFFFF`.
-   Tamaños: 13, 14, 15, 17, 18, 22, 26 y 30 px.

Prepara:

1.  Tabla
    `Categoría | Valores encontrados | N.º de variantes | Valor propuesto para el sistema`.
2.  Conclusión de dos líneas sobre la dispersión que debe eliminarse.
3.  Tabla de contrastes.
4.  Propuesta de primitivas y tokens semánticos.
5.  Justificación de tokens semánticos.
6.  Procedimiento de escalabilidad.
7.  Evaluación crítica de la paleta propuesta por IA.

Distingue siempre los valores originales de las propuestas y mediciones.

### 6.2 Contraste

Aplica los umbrales del documento:

-   Texto normal: 4.5:1, WCAG 1.4.3.
-   Bordes y elementos no textuales relevantes: 3:1, WCAG 1.4.11.

Puedes calcular ratios con la fórmula de luminancia relativa sRGB para
detectar problemas. Documenta método y redondeo.

La tabla debe contener:

`Combinación | Contraste | Umbral exigido | ¿Cumple? | Fuente de verificación`

La verificación pedida por el docente debe hacerse en WebAIM:
https://webaim.org/resources/contrastchecker/

-   No afirmes que se utilizó WebAIM si no se comprobó allí.
-   No inventes capturas ni resultados.
-   Deja como Requiere revisión las combinaciones que el estudiante aún
    deba verificar.
-   Comprueba los hexadecimales exactos de primer plano y fondo.
-   No deduzcas ratios desde capturas comprimidas.

### 6.3 Paleta y variables

Los colores alternativos son candidatos hasta ser verificados. No
cambies colores que ya cumplen sin justificación.

Para cada propuesta registra nombre, hexadecimal, uso, fondo de
comparación, ratio, umbral, resultado y estado de verificación.

El documento exige las colecciones:

-   `Primitives`: escala de marca, neutros y estados.
-   `Tokens`: al menos nueve tokens semánticos del laboratorio.

Incluye como mínimo los ejemplos del docente:

-   `color/bg/primary`
-   `color/text/muted`
-   `color/border/focus`
-   `color/feedback/error`

Puedes proponer otros tokens necesarios para la interfaz, marcándolos
como decisiones de implementación.

Regla crítica: los tokens semánticos deben ser alias de primitivos,
nunca hexadecimales copiados. No declares que las colecciones existen en
Figma si solo generaste una especificación o JSON.

Prepara una tabla:

`Colección | Variable | Tipo | Primitivo de referencia | Valor efectivo | Estado`

Si no existe integración para operar Figma, proporciona pasos precisos
para crear las variables y solicita capturas para validarlas.

### 6.4 Escalabilidad y justificación

Prepara un procedimiento que documente:

1.  Valor original del primitivo de marca.
2.  Valor temporal alternativo.
3.  Elementos que deberían actualizarse.
4.  Verificación del alias.
5.  Contraste de `color/text/on-primary` frente al fondo
    correspondiente.
6.  Corrección si no cumple.
7.  Restauración del valor original.
8.  Capturas necesarias.

Explica primitivo frente a token semántico, `color/bg/primary` frente a
`blue/700`, tokens frente a hexadecimales directos, cambio de marca y
posible modo Dark. No afirmes que Dark está implementado si no lo está.

## 7. P2 --- Tipografía, espaciado y Button

Crea `docs/p2-tipografia-button.md`.

### 7.1 Escala modular

Calcula `16 × 1.25^n`, para n = 1, 2, 3, 4:

-   n=1: 20.
-   n=2: 25.
-   n=3: 31.25.
-   n=4: 39.0625.

Explica la aproximación solicitada a 20, 24, 32 y 40 px para mantener
múltiplos de 4. Incluye los ocho tamaños originales (13, 14, 15, 17, 18,
22, 26 y 30 px) en la tabla:

`Tamaño actual del prototipo | Estilo asignado | Justificación`

No omitas tamaños.

### 7.2 Estilos y colecciones

El docente exige:

-   Ocho Text Styles, desde Heading/Display a Caption.
-   Colección `Spacing`, desde `space/4` hasta `space/48`.
-   Colección `Radius`: `radius/sm`, `radius/md`, `radius/lg`.
-   Effect Style `Elevation/1`.
-   Specimen tipográfico y escala de espaciado en Fundamentos.

Si el documento no fija un valor concreto, márcalo como propuesta y
mantén consistencia. No declares que existe en Figma sin comprobarlo.

### 7.3 Diagnóstico del botón heredado

Usa estos datos:

-   Capa `btn azul copia 3`.
-   Frame sin Auto Layout.
-   W 120 Fixed, H 32 Fixed.
-   Fill `#2B7BD6`.
-   Corner radius 6.
-   Texto `Reservar`, Inter Medium 15, `#FFFFFF`.
-   Posición manual X 22, Y 8.
-   Sin estados Hover, Focus ni Disabled.
-   Otras capas: `btn azul`, `btn azul hover`, `btn azul copia`,
    `btn azul copia 2`, `btn gris`.

Genera tabla
`Problema | Consecuencia para el usuario o equipo | Corrección en el sistema`
con al menos seis problemas reales deducibles de los datos.

### 7.4 Button

Especificación obligatoria:

-   Auto Layout con Shift + A.
-   Hug contents.
-   Padding `space/12` y `space/24`.
-   Gap `space/8`.
-   Alto 44 px.
-   `radius/md`.
-   Variables vinculadas.
-   `Label` (Text).
-   `Show icon` (Boolean).
-   `Icon` (Instance swap).
-   `Type`: Primary, Secondary, Ghost.
-   `State`: Default, Hover, Focus, Disabled.
-   Un único component set con 12 combinaciones.
-   Focus con anillo de 2 px vinculado a `color/border/focus`.

Cálculo: `3 × 4 = 12`.

Prepara matriz y pasos exactos de Figma. No marques completado sin
captura real del component set y panel de propiedades.

### 7.5 Fixed frente a Hug contents

Prepara la prueba con el texto `Confirmar reserva de cita médica` en el
botón heredado y en una instancia nueva. El estudiante debe capturar
ambos resultados y explicar Fixed frente a Hug contents.

La altura 44 px supera 24 px en dimensión, pero no afirmes cumplimiento
total de WCAG 2.5.8 sin revisar condiciones aplicables y el área real
del objetivo.

### 7.6 Verificación Figma

Contrasta pasos y atajos de IA con Figma y documentación vigente:

-   https://help.figma.com/
-   https://help.figma.com/hc/en-us/articles/360040451373-Create-dynamic-designs-with-auto-layout

Busca la documentación vigente sobre component properties y variants. No
inventes nombres de menús ni atajos. Registra errores y correcciones.

## 8. P3 --- Input, Card y pantalla Reservar cita

Crea `docs/p3-input-card-pantalla.md`.

### 8.1 Input

-   Partes: Label, Field y Helper text.
-   Estados: Default, Focus, Filled, Error y Disabled.
-   Propiedades: Label, Placeholder, Helper, Show helper y Show icon.
-   Error no debe comunicarse solo mediante color.
-   Agrega icono y mensaje `Ingrese un DNI de 8 dígitos`.

Prepara matriz de estados y propiedades y pasos de construcción.

### 8.2 Card

-   Variantes Layout: Vertical y Horizontal.
-   Propiedades Show image y Show actions.
-   Acciones mediante instancias de Button.
-   Fondo `color/bg/surface`.
-   `radius/lg`.
-   `Elevation/1`.

Prepara estructura de capas y matriz de propiedades.

### 8.3 Pantalla

Frame de 390 × 844 px, nombre `Reservar cita`, Auto Layout vertical,
padding `space/24` y gap `space/16`.

Estructura obligatoria:

1.  `Heading/H1` --- `Reserva tu cita`.
2.  Input --- Label `Paciente`, Placeholder `Nombres y apellidos`.
3.  Input --- Label `DNI`, Helper `8 dígitos`, State Error.
4.  Input --- Label `Fecha`, Show icon calendario.
5.  Card / Horizontal --- `Dra. Rojas – Cardiología`; acciones Button
    Primary `Elegir` y Button Ghost `Ver perfil`.
6.  Card / Horizontal --- `Dr. Quispe – Pediatría`.
7.  Button / Primary --- `Confirmar reserva de cita médica`, ancho Fill.

Construye solo con instancias del sistema, estilos de texto y variables.
Se pueden agregar elementos, pero no cambiar nombres de capas indicados.

Puedes preparar un prompt para Google Stitch como referencia visual. No
confundas una imagen de Stitch con la implementación real de componentes
y variables en Figma.

### 8.4 Selection colors

Prepara tabla
`Elemento | Componente / variante usada | Tokens aplicados`. Indica
seleccionar el frame completo, revisar Selection colors y corregir
colores sin token. No marques completado sin captura real.

### 8.5 Anidamiento

1.  Utilizar dos Cards con instancias de Button.
2.  Desacoplar una sola Card con Detach instance.
3.  Cambiar temporalmente el radio del Button maestro de `radius/md` a
    `radius/lg`.
4.  Comparar Card normal y desacoplada.
5.  Explicar la pérdida del vínculo con el maestro.
6.  Restaurar el valor original.

No afirmes que la prueba se realizó sin evidencia.

### 8.6 Variante frente a Boolean

Button:

-   Type × State = 3 × 4 = 12.
-   Si Icon es una dimensión binaria de variantes: 3 × 4 × 2 = 24.
-   Si Show icon es Boolean: se conservan 12 variantes.

Recomienda Boolean para mostrar/ocultar el icono, sujeto a la
implementación real.

Card: Layout Vertical/Horizontal es variante porque cambia la
disposición estructural.

### 8.7 Auditoría IA

Prepara un prompt para revisar una captura real. Distingue observaciones
visibles, problemas que requieren medición, falsos positivos y problemas
no detectados. No deduzcas ratios desde una captura. Contrasta con WCAG,
Figma y WebAIM.

## 9. P4 --- DTCG, JSON, README, bitácora y Git

Crea `docs/p4-documentacion-dtcg.md`.

### 9.1 Especificación

El estudiante debe leer directamente Design Tokens Format Module
2025.10:

https://www.designtokens.org/tr/2025.10/format/

Prepara tabla
`Concepto | Cómo lo define la especificación | Ejemplo del archivo`
para:

-   Grupo.
-   `$value`.
-   `$type`.
-   `$description`.
-   Alias / referencia a otro token.

Si no puedes acceder a la especificación, no inventes definiciones ni
citas. Solicita el documento o deja la tarea pendiente.

### 9.2 tokens/tokens.json

Debe reunir Primitives, Tokens, Spacing y Radius, seguir DTCG 2025.10 y
conservar alias.

-   JSON válido.
-   Comprobar sintaxis con parser JSON.
-   Comprobar estructura contra la versión 2025.10.
-   JSON válido no significa automáticamente DTCG válido.
-   No copies valores primitivos dentro de tokens semánticos cuando
    deben ser alias.
-   No conviertas referencias a hexadecimales silenciosamente.
-   No uses estructuras antiguas sin comprobar compatibilidad.
-   Para colores, respeta la estructura tipada aplicable a la versión
    solicitada, incluyendo `colorSpace`, `components` y, cuando
    corresponda, `hex`.
-   Para dimensiones, utiliza tipo y estructura exigidos por la
    especificación.
-   Si el exportador de Figma produce otro formato, documenta la
    transformación y verifica que no se pierdan alias.
-   No incluyas comentarios dentro del JSON estándar.

Incluye un procedimiento o script de validación si aporta valor. No
declares validación DTCG completa si solo se comprobó la sintaxis.

### 9.3 README

Debe usar GitHub Flavored Markdown e incluir:

1.  Título.
2.  Descripción breve.
3.  Enlace real al Figma con permiso `can view`.
4.  Al menos tres badges de shields.io.
5.  Tabla de contenidos.
6.  Una sección por pregunta.
7.  Capturas en `img/`.
8.  Diagrama Mermaid `flowchart LR`.
9.  Bitácora de IA.
10. Checklist de los ocho criterios del laboratorio.
11. Conclusión de mínimo 150 palabras.

El diagrama representa
`Primitives → Tokens semánticos → Componentes (Button, Input, Card) → Pantalla Reservar cita`
e incluye explícitamente `Card → Button`.

-   Usa rutas relativas.
-   No inventes el enlace Figma.
-   No uses badges de estados no verificados.
-   Comprueba que las imágenes existan.
-   Comprueba sintaxis Mermaid.
-   No afirmes que GitHub renderiza correctamente sin inspección en
    GitHub o renderizador compatible.

### 9.4 Bitácora de IA

Mínimo seis entradas, dos por cada pregunta P1 a P3.

Usa:

  \#   Pregunta   IA usada   ¿Qué propuso la IA?   Decisión   ¿Por qué?
  ---- ---------- ---------- --------------------- ---------- -----------

En Decisión solo: `Aceptó`, `Corrigió` o `Rechazó`.

La justificación debe explicar cómo se verificó: WebAIM, panel Figma,
documentación oficial o DTCG, según corresponda.

No inventes conversaciones, prompts, decisiones ni verificaciones.
Puedes crear plantilla y sugerir momentos de registro, pero el
estudiante confirma las decisiones reales.

### 9.5 Conclusión

Mínimo 150 palabras. Debe explicar decisiones del estudiante, errores de
IA detectados, verificaciones realizadas y tareas donde IA fue útil o
no. Redacta a partir de decisiones reales; si faltan datos, usa
marcadores pendientes y pregunta.

### 9.6 Checklist de ocho criterios

El documento menciona ocho criterios del laboratorio pero no los
enumera. Busca material adicional. Si no existe, no etiquetes una lista
propia como oficial. Puedes ofrecer una lista provisional derivada de
las tareas, claramente marcada como propuesta pendiente de confirmación.

### 9.7 Git

El documento exige al menos seis commits progresivos con mensajes
descriptivos.

Antes de cada commit:

1.  `git status`.
2.  Revisa `git diff`.
3.  Comprueba que no haya secretos, credenciales, temporales ni
    exportaciones innecesarias.
4.  Agrupa cambios relacionados.
5.  Usa mensajes claros.

Secuencia orientativa, solo cuando esos cambios existan:

-   `docs: preparar estructura y requisitos`
-   `design: documentar fundamentos y tokens`
-   `design: implementar especificacion de Button`
-   `design: implementar Input y Card`
-   `design: documentar pantalla de reservas`
-   `docs: agregar README y bitacora de IA`
-   `build: validar exportacion de tokens DTCG`

No hagas commits vacíos ni simules trabajo. Si falta identidad Git o
autorización, solicita intervención.

## 10. Herramientas y límites

-   **ChatGPT/modelo:** análisis, redacción, cálculos, prompts y
    revisión. Las propuestas requieren verificación.
-   **Google Stitch:** referencia visual móvil, no sustituto de
    componentes reales Figma.
-   **Figma:** implementación visual. Si no hay integración con permisos
    suficientes, entrega pasos y solicita capturas.
-   **WebAIM:** mediciones de contraste solicitadas.
-   **GitHub:** repositorio y README. No publiques secretos ni datos
    personales innecesarios.
-   **Investigación web:** prioriza fuentes oficiales vigentes para
    DTCG, WCAG y Figma. Distingue especificaciones oficiales de
    tutoriales.

## 11. Control de calidad

Antes de cerrar cada etapa, revisa:

### P1

-   [ ] Inventario fiel y completo.
-   [ ] Contrastes antes y después.
-   [ ] Capturas reales de WebAIM.
-   [ ] Primitives y Tokens documentados.
-   [ ] Alias comprobados en Figma.
-   [ ] Fundamentos documentados.
-   [ ] Justificación escrita.
-   [ ] Escalabilidad probada y restaurada.

### P2

-   [ ] Cálculo modular.
-   [ ] Ocho tamaños mapeados.
-   [ ] Ocho Text Styles.
-   [ ] Spacing y Radius.
-   [ ] Elevation/1.
-   [ ] Diagnóstico con seis problemas.
-   [ ] Button con 12 variantes en un component set.
-   [ ] Propiedades solicitadas.
-   [ ] Focus con anillo de 2 px.
-   [ ] Prueba Fixed/Hug contents.
-   [ ] Instrucciones Figma verificadas.

### P3

-   [ ] Input con cinco estados.
-   [ ] Propiedades Input.
-   [ ] Card con dos layouts.
-   [ ] Propiedades Card.
-   [ ] Pantalla 390 × 844 px.
-   [ ] Nombres de capas solicitados.
-   [ ] Instancias reales.
-   [ ] Selection colors revisado.
-   [ ] Tabla de elementos y tokens.
-   [ ] Prueba de anidamiento.
-   [ ] Justificación variante/Boolean.
-   [ ] Auditoría IA contrastada.

### P4

-   [ ] DTCG 2025.10 consultada.
-   [ ] Tabla de conceptos.
-   [ ] JSON sintácticamente válido.
-   [ ] Estructura DTCG comprobada.
-   [ ] Alias conservados.
-   [ ] README completo.
-   [ ] Enlace Figma real y permiso de visualización.
-   [ ] Tres badges o más.
-   [ ] Tabla de contenidos.
-   [ ] Imágenes y rutas válidas.
-   [ ] Mermaid.
-   [ ] Seis entradas reales de bitácora.
-   [ ] Checklist oficial o limitación documentada.
-   [ ] Conclusión de 150 palabras o más.
-   [ ] Mínimo seis commits progresivos.

### Entrega y sustentación

-   [ ] Figma con Cover, Fundamentos, Componentes y Pantalla de prueba.
-   [ ] Repositorio accesible.
-   [ ] README renderizado.
-   [ ] JSON revisado.
-   [ ] Evidencias completas.
-   [ ] Estudiante puede explicar y modificar el sistema sin IA.

Las casillas no son prueba de ejecución. Cada elemento marcado debe
tener ruta, captura, resultado de comando o verificación humana.

## 12. Sustentación

Crea `docs/sustentacion.md` con preguntas y ejercicios sobre:

1.  Primitivos y tokens semánticos.
2.  Alias frente a hexadecimales directos.
3.  Contraste WCAG y medición.
4.  Escalabilidad al cambiar un primitivo.
5.  Auto Layout y Fixed frente a Hug contents.
6.  Las 12 variantes de Button.
7.  Boolean frente a Variant para el icono.
8.  Estados de Input y comunicación del error.
9.  Layout de Card y componentes anidados.
10. Efectos de Detach instance.
11. DTCG y alias JSON.
12. Errores de IA y decisiones propias.

Incluye ejercicios de modificación manual en Figma. No entregues solo
respuestas memorizables; pide al estudiante explicar y ejecutar.

## 13. Comunicación con el estudiante

Al finalizar cada etapa, informa:

-   Qué se completó realmente.
-   Archivos creados o modificados.
-   Validaciones ejecutadas y resultados.
-   Evidencias disponibles.
-   Tareas que requieren Figma, WebAIM, GitHub o decisión humana.
-   Próximo paso exacto.

Si el estudiante debe intervenir:

1.  Explica por qué.
2.  Indica dónde entrar.
3.  Da pasos numerados.
4.  Describe qué resultado debe observar.
5.  Indica qué captura guardar y dónde.
6.  Espera confirmación o evidencia antes de continuar con tareas
    dependientes.

Pregunta una sola cosa a la vez cuando sea posible.

## 14. Condición de finalización

Declara el proyecto **listo para entregar** solo cuando:

-   Todos los requisitos obligatorios estén trazados.
-   Archivos documentales y JSON existan y estén revisados.
-   Verificaciones técnicas tengan resultados reproducibles.
-   Capturas reales estén organizadas.
-   Tareas Figma estén confirmadas mediante inspección o evidencia.
-   README y repositorio estén completos.
-   Bitácora refleje usos reales de IA.
-   Existan commits progresivos.
-   Ambigüedades estén resueltas o comunicadas.
-   El estudiante haya practicado la sustentación sin IA.

Si una acción manual no está confirmada, el estado global será
**Requiere revisión**, nunca **Completado**.

**Principio final: automatiza el trabajo repetitivo, verifica los
resultados y conserva al estudiante como responsable de las decisiones
de diseño y de la sustentación.**
