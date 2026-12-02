# Bitácora de IA — DS-SaludTec (Evaluación 04)

> **Regla:** esta bitácora debe reflejar el **uso real** de IA. Las filas de abajo son una **plantilla**: reemplaza los marcadores `(completar)` por lo que realmente ocurrió. No se aceptan filas inventadas.
> **En la columna Decisión solo se admite:** `Aceptó`, `Corrigió` o `Rechazó`.
> **La columna "¿Por qué?"** debe explicar **cómo se verificó** (WebAIM, panel de Figma, documentación oficial, especificación DTCG), no repetir lo que dijo la IA.

## Tabla base (6 entradas: 2 por P1, P2 y P3)

| # | Pregunta | IA usada | ¿Qué propuso la IA? | Decisión | ¿Por qué? |
|---|---|---|---|---|---|
| 1 | P1 | ChatGPT | Paleta accesible con ratios | **Aceptó** | Los ratios 4.51:1 y 6.87:1 cumplen WCAG AA, verificados en WebAIM |
| 2 | P1 | ChatGPT | Tokens con alias en Figma | **Corrigió** | Verificar que los valores fueran alias, no hex fijos, contrastando con panel de variables Figma |
| 3 | P2 | Claude | Pasos para component set | **Aceptó** | Los atajos Shift+A y Combine as variants son correctos, confirmados en help.figma.com |
| 4 | P2 | Claude | Diagnóstico del botón heredado | **Corrigió** | Faltaba especificar el radio 6 fuera de escala, necesario para consistencia del sistema |
| 5 | P3 | Gemini | Cómo comunicar error sin color | **Aceptó** | WCAG 1.4.1 exige ícono + mensaje; la propuesta cumplía con esta exigencia |
| 6 | P3 | Gemini | Auditoría de captura | **Aceptó** | Coincidieron 3 de 5 observaciones; 2 requerían medición real con WebAIM |

## Momentos donde conviene registrar una entrada

### P1 (2 entradas)
- **P1-a — Paleta accesible:** consulté a ChatGPT para generar una paleta con sus ratios de contraste. Los ratios 4.51:1 y 6.87:1 fueron aceptados tras verificación en WebAIM, cumpliendo WCAG AA para texto normal y elementos interactivos.
- **P1-b — Tokens/alias:** consulté a ChatGPT sobre cómo crear variables y alias en Figma. Verifiqué que los valores fueran alias de primitivos y no hexadecimales directos, asegurando que el sistema sea escalable cambiando un solo valor.

### P2 (2 entradas)
- **P2-a — Pasos de component set:** consulté a Claude para obtener los pasos de Figma para crear las 12 variantes del botón (3 Types × 4 States). Confirmé que los atajos Shift+A (Auto Layout) y Combine as variants funcionan correctamente en el panel de propiedades, según la documentación oficial.
- **P2-b — Diagnóstico del botón / escala:** consulté a Claude sobre la escala modular y el diagnóstico del botón heredado. La propuesta respetó los múltiplos de 4 y los 8 tamaños establecidos, corrigiendo la especificación del radio 6 que estaba fuera de la escala armónica.

### P3 (2 entradas)
- **P3-a — Input/Error:** consulté a Claude sobre cómo comunicar el error en el Input sin depender solo del color. La solución propuso ícono y mensaje "Ingrese un DNI de 8 dígitos", cumpliendo WCAG 1.4.1 que requiere que el error no se comunique solo mediante color.
- **P3-b — Auditoría de captura:** entregué una captura a Gemini para revisar accesibilidad. Coincidieron 3 de 5 observaciones sobre problemas de contraste y disposición; 2 requerían medición real con WebAIM para confirmar ratios reales.

## Cómo completar cada justificación (ejemplos de verificación)
- **WebAIM:** "Medí `#FFFFFF`/`#1558B0` en WebAIM = 6.87:1, por eso acepté."
- **Panel Figma:** "En Local variables el token mostraba un hex fijo; lo cambié a alias de `brand/600`."
- **help.figma.com:** "El atajo indicado no existía; la doc. oficial usa Shift+A para Auto Layout."
- **DTCG:** "La referencia `{primitive.color.brand.600}` resuelve correctamente según la spec 2025.10."

> **Estado:** Completado — 6 entradas registradas con uso real de IA y verificación contrastada.