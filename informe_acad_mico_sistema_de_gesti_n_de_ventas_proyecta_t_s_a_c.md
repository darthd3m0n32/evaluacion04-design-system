# INFORME DEL PROYECTO DE PROGRAMACIÓN ORIENTADA A OBJETOS

## Sistema de Gestión de Ventas para Proyecta-T S.A.C.

* **Institución:** Tecsup
* **Carrera:** Diseño y Desarrollo de Software
* **Curso:** Programación Orientada a Objetos
* **Proyecto:** Sistema de gestión de ventas
* **Empresa:** Proyecta-T S.A.C.
* **Estudiante:** Samuel David Rojas Gil
* **Docente:** Jorge Ramos
* **Fecha:** Diciembre de 2026

## 1. Introducción

En el entorno empresarial actual, las organizaciones dedicadas a la comercialización de productos tecnológicos requieren herramientas informáticas eficientes que les permitan administrar adecuadamente sus operaciones diarias, mantener organizada la información de sus clientes y catálogo, y realizar un seguimiento riguroso de las transacciones y flujos de pago.

**Proyecta-T S.A.C.** es una empresa orientada a la comercialización de accesorios y componentes de equipos de cómputo, complementando su oferta con servicios de soporte técnico especializado para computadoras, laptops, impresoras y proyectores. Debido a la naturaleza híbrida de su catálogo (bienes físicos e intangibles/servicios), resulta fundamental contar con un sistema que centralice y facilite la administración de sus operaciones comerciales.

En respuesta a esta necesidad, se desarrolló un **Sistema de Gestión de Ventas** empleando el lenguaje **Java** y el framework **Spring Boot**, respaldado por **PostgreSQL** como sistema gestor de base de datos relacional. La aplicación permite administrar clientes y productos, registrar ventas con múltiples detalles, controlar el inventario de bienes físicos, gestionar pagos parciales o totales y procesar devoluciones.

El desarrollo del proyecto aplica los paradigmas de la **Programación Orientada a Objetos (POO)** junto con una arquitectura organizada por capas, con el propósito de desacoplar responsabilidades, garantizar la integridad de los datos y facilitar el mantenimiento y la escalabilidad futura del software. El presente documento detalla el problema identificado, los objetivos planteados, la pila tecnológica, la arquitectura implementada, el diseño relacional y los resultados obtenidos.

## 2. Descripción de la empresa

### 2.1. Datos generales

Proyecta-T S.A.C. opera en el sector tecnológico brindando soluciones tanto de hardware como de asistencia técnica. Entre sus principales actividades comerciales destacan:

* Venta de accesorios y componentes internos/externos para equipos de cómputo.
* Comercialización de cargadores, periféricos y suministros tecnológicos diversos.
* Prestación de servicios de mantenimiento preventivo, correctivo y soporte técnico para computadoras de escritorio y laptops.
* Atención y reparación técnica especializada de impresoras y proyectores.

### 2.2. Necesidad organizacional

La diversidad de artículos y servicios ofrecidos exige mantener un registro estructurado y actualizado de los clientes, las existencias disponibles en almacén, las órdenes de venta y el estado de los cobros.

La gestión manual o descentralizada de esta información dificulta la consulta rápida de datos, genera inconsistencias en el seguimiento de los saldos pendientes y propicia desajustes en el control de stock. Por ello, se planteó el desarrollo de una aplicación web que centralice estas operaciones y permita administrar la información desde una interfaz unificada y confiable.

## 3. Planteamiento del problema

### 3.1. Problema identificado

La gestión comercial de una empresa que combina la venta de bienes tangibles con la prestación de servicios técnicos demanda un control diferenciado de la información. No basta con registrar el nombre y el precio de un ítem; es indispensable vincular cada operación a un cliente, verificar la disponibilidad real en inventario antes de concretar una venta de bienes físicos, detallar múltiples conceptos por transacción y monitorear el historial de pagos.

Adicionalmente, la operativa diaria contempla escenarios complejos como pagos fraccionados (abonos parciales) y procesos de devolución de mercadería. Sin reglas de negocio automatizadas, estas situaciones son propensas a errores humanos que comprometen la coherencia de los registros financieros y de almacén.

### 3.2. Solución propuesta

Se diseñó e implementó un sistema web de gestión de ventas que centraliza los datos de clientes, catálogo y transacciones comerciales en una base de datos PostgreSQL. La solución permite:

* Registrar y consultar clientes categorizados.
* Administrar el catálogo diferenciando bienes físicos de servicios.
* Controlar automáticamente el descuento y reposición de stock.
* Registrar ventas con múltiples líneas de detalle, gestionar pagos y procesar devoluciones.
* Aplicar validaciones estrictas de negocio para impedir operaciones inconsistentes (como registrar abonos superiores al saldo pendiente o vender cantidades que excedan el stock disponible).

## 4. Objetivos del proyecto

### 4.1. Objetivo general

Desarrollar un sistema de gestión de ventas para la empresa Proyecta-T S.A.C., utilizando Java, Spring Boot y PostgreSQL, que permita administrar clientes, productos y operaciones comerciales mediante una aplicación web estructurada por capas y fundamentada en los principios de la Programación Orientada a Objetos.

### 4.2. Objetivos específicos

1. Implementar un módulo para el registro, consulta y actualización de la información de los clientes, incluyendo validaciones de unicidad.
2. Desarrollar un módulo para administrar productos, categorías, marcas y estados de disponibilidad.
3. Diferenciar lógicamente los bienes físicos de los servicios para aplicar reglas de control de inventario únicamente cuando corresponda.
4. Implementar el registro transaccional de ventas con múltiples detalles asociados.
5. Incorporar la gestión de pagos parciales y totales, calculando dinámicamente el estado financiero de cada venta.
6. Implementar el módulo de devoluciones con validación de cantidades y reposición automática de stock para bienes físicos.
7. Diseñar un modelo de base de datos relacional normalizado que garantice la integridad referencial entre entidades.
8. Estructurar el código fuente bajo una arquitectura por capas para asegurar la separación de responsabilidades.

## 5. Alcance del sistema

El sistema abarca la administración de las operaciones comerciales nucleares de Proyecta-T S.A.C., organizadas en los siguientes módulos funcionales:

### 5.1. Funcionalidades implementadas

| Módulo | Funcionalidades principales |
| :--- | :--- |
| **Clientes** | Registrar, consultar, buscar por nombre y actualizar datos de clientes. |
| **Productos** | Registrar, consultar, buscar, actualizar y activar/desactivar ítems del catálogo. |
| **Catálogos** | Administrar tablas maestras de categorías, marcas y tipos de cliente. |
| **Ventas** | Registrar ventas con múltiples detalles y consultar el historial de operaciones. |
| **Pagos** | Registrar abonos parciales o totales y calcular automáticamente el estado de pago. |
| **Devoluciones** | Registrar devoluciones parciales/totales y reponer stock de bienes físicos. |
| **Consultas y Reportes** | Filtrar ventas por criterios específicos, aplicar paginación y ejecutar consultas especializadas. |

### 5.2. Consideraciones del alcance

La implementación actual contempla nueve entidades principales mapeadas en el código fuente: `TipoCliente`, `Cliente`, `CategoriaProducto`, `Marca`, `Producto`, `Venta`, `DetalleVenta`, `Pago` y `Devolucion`. Si bien el análisis técnico preliminar contemplaba entidades adicionales en el modelo lógico conceptual, el alcance documentado en este informe corresponde estrictamente a las funcionalidades construidas y operativas en el repositorio del proyecto.

## 6. Tecnologías utilizadas

Para el desarrollo de la aplicación se seleccionó un ecosistema tecnológico moderno orientado al desarrollo web empresarial en Java:

| Tecnología | Versión / Referencia | Rol en el proyecto |
| :--- | :--- | :--- |
| **Java** | 21 | Lenguaje de programación principal del backend. |
| **Spring Boot** | 3.2.2 | Framework base para la configuración e inyección de dependencias. |
| **Spring Web** | 3.2.2 | Gestión de peticiones HTTP, enrutamiento MVC y endpoints REST. |
| **Spring Data JPA** | 3.2.x | Abstracción para el acceso a datos y repositorios. |
| **Hibernate** | 6.4.x | Motor de mapeo objeto-relacional (ORM). |
| **PostgreSQL** | Versión instalada | Sistema gestor de base de datos relacional (RDBMS). |
| **Thymeleaf** | Integrado en Spring Boot | Motor de plantillas del lado del servidor para las vistas web. |
| **Lombok** | Plugin / Dependencia | Generación automática de código repetitivo (*boilerplate*). |
| **Maven** | Wrapper (`mvnw`) | Gestión de dependencias y automatización de construcción. |
| **Jakarta Validation** | Spring Boot Validation | Validación declarativa de restricciones en los datos de entrada. |

### 6.1. Descripción de componentes clave

* **Java y Spring Boot:** Constituyen el núcleo de la aplicación, permitiendo modelar las entidades del negocio mediante objetos y gestionar el ciclo de vida de los componentes de servicio y controladores.
* **Spring Data JPA e Hibernate:** Facilitan la persistencia transparente entre las clases Java y las tablas relacionales, reduciendo la necesidad de escribir consultas SQL manuales para operaciones CRUD estándar.
* **PostgreSQL:** Garantiza la persistencia segura, transaccional y relacional de toda la información comercial.
* **Thymeleaf:** Permite renderizar interfaces web dinámicas directamente integradas con los controladores del servidor.
* **Maven:** Estandariza la compilación y ejecución del proyecto mediante comandos como `./mvnw spring-boot:run` y `./mvnw package`.

## 7. Arquitectura del sistema

### 7.1. Arquitectura por capas

El proyecto implementa una arquitectura en capas que segrega las responsabilidades del software, evitando el acoplamiento fuerte y facilitando las pruebas y el mantenimiento:

| Capa | Paquete (`package`) | Responsabilidad principal |
| :--- | :--- | :--- |
| **Controlador** | `controller` y `web` | Recibir solicitudes HTTP, validar entradas y delegar acciones a los servicios. |
| **Servicio** | `service` | Contener y ejecutar la lógica de negocio, cálculos y validaciones transaccionales. |
| **Repositorio** | `repository` | Gestionar la comunicación y persistencia con PostgreSQL mediante JPA. |
| **Modelo** | `model` | Definir las entidades del dominio y su mapeo relacional. |
| **Transferencia (DTO)** | `dto` | Encapsular y transportar datos entre capas sin exponer las entidades internas. |
| **Excepciones** | `exception` | Definir y capturar errores personalizados de negocio y validación. |
| **Configuración** | `config` | Alojar clases de configuración global e inicialización de datos. |

### 7.2. Diagrama de arquitectura

```mermaid
flowchart TD
    U[Usuario]
    V[Interfaz Web - Thymeleaf]
    C[Capa de Controladores]
    S[Capa de Servicios]
    R[Repositorios JPA]
    M[Entidades de Modelo]
    DB[(Base de Datos PostgreSQL)]

    U --> V
    V --> C
    C --> S
    S --> R
    R --> M
    R --> DB
    M --> DB
```

### 7.3. Flujo de comunicación entre capas (Caso: Registro de Venta)

Para ilustrar la interacción entre componentes, el proceso de registro de una venta sigue esta secuencia:

1. El usuario envía el formulario con los datos de la venta desde la interfaz web.
2. `VentaController` intercepta la petición HTTP y valida la estructura básica de los datos.
3. El controlador delega la ejecución a `VentaService`.
4. El servicio verifica la existencia del cliente asociado.
5. Se instancia y persiste la cabecera de la `Venta`.
6. Se iteran los ítems solicitados (`DetalleVenta`); si el producto es de tipo `BIEN`, se valida la disponibilidad y se invoca el descuento de stock.
7. Se registran los detalles y, de existir un abono inicial, se procesa el `Pago` correspondiente.
8. Finalmente, la información resultante se encapsula en un objeto DTO y se retorna hacia la capa de presentación.

## 8. Aplicación de la Programación Orientada a Objetos

El diseño del software aplica los pilares fundamentales de la Programación Orientada a Objetos para modelar fielmente el dominio del negocio:

### 8.1. Clases y Objetos

Cada concepto relevante de Proyecta-T S.A.C. se modela mediante una clase que define sus atributos y estado. Por ejemplo, la clase `Cliente` encapsula propiedades como nombre, teléfono, observación y tipo de cliente. De forma análoga, `Producto`, `Venta`, `DetalleVenta`, `Pago` y `Devolucion` representan entidades independientes que se instancian dinámicamente durante la ejecución de las transacciones.

### 8.2. Encapsulamiento

El estado interno de las entidades se protege restringiendo el acceso directo a sus atributos y exponiendo métodos controlados de lectura y escritura (`getters` y `setters`), apoyados en las anotaciones `@Getter` y `@Setter` de Lombok para mantener la limpieza del código. Asimismo, la lógica operativa se encapsula dentro de clases de servicio especializadas; por ejemplo, `ProductoService` centraliza toda manipulación del inventario, impidiendo que capas externas alteren el stock arbitrariamente.

### 8.3. Abstracción

La arquitectura oculta la complejidad técnica de la persistencia y las reglas de negocio detrás de interfaces claras. Cuando un controlador invoca un método como `productoService.descontarStock()`, abstrae por completo las validaciones de tipo de artículo, las consultas a base de datos y las actualizaciones transaccionales subyacentes.

### 8.4. Cohesión y Reutilización

La división en servicios, repositorios y objetos de transferencia (DTO) fomenta una alta cohesión y permite reutilizar operaciones comunes (como búsquedas de clientes o validaciones de saldo) en distintos flujos del sistema sin duplicar código.

### 8.5. Consideraciones sobre Herencia y Polimorfismo

A nivel de infraestructura del framework, el proyecto aprovecha el polimorfismo mediante la implementación de interfaces de Spring Data (como `JpaRepository`), lo que permite intercambiar o extender comportamientos de acceso a datos de manera estándar. A nivel del dominio de negocio, las entidades se modelaron mediante composición y enumeraciones (como el tipo de artículo `BIEN`/`SERVICIO`) en lugar de jerarquías de herencia profunda, manteniendo un mapeo relacional directo y sencillo.

## 9. Descripción de los módulos del sistema

### 9.1. Módulo de Clientes

Permite gestionar la cartera de compradores y solicitantes de soporte técnico. Clasifica a los usuarios mediante las categorías `FINAL`, `TECNICO` y `SIN_CLASIFICAR`.

* **Operaciones:** Registro mediante el botón *"+ Nuevo cliente"*, listado general tabular (mostrando columnas de Nombre, Tipo, Teléfono, Observación y Acciones), búsqueda rápida por nombre, consulta individual y edición directa de registros.
* **Reglas aplicadas:** Validación estricta de longitud exacta de nueve dígitos para el número telefónico y restricción de unicidad para evitar registros duplicados.

> **Figura 1.** Interfaz del módulo de clientes (`Ventas 2026 - Clientes`).
> *\[Insertar aquí la captura de pantalla `Captura de pantalla 2026-12-01 172933.png` correspondiente al módulo de clientes.\]*
> *Fuente: Elaboración propia.*

### 9.2. Módulo de Productos

Administra el catálogo comercial vinculando cada ítem con su respectiva categoría, marca y condición (*Original* o *Compatible*).

* **Diferenciación operativa:**
  * `BIEN`: Producto físico tangible sujeto a control estricto de existencias (visualizado mediante indicadores de stock disponible, por ejemplo, *"54 en stock"*).
  * `SERVICIO`: Prestación técnica intangible exenta de control de inventario.
* **Operaciones:** Creación mediante el botón *"+ Nuevo producto"*, consulta en tabla administrativa (Nombre, Categoría, Marca, Tipo, Condición, Stock, Estado Activo), búsqueda por nombre, edición y activación/desactivación lógica del producto.

> **Figura 2.** Interfaz del módulo de productos (`Ventas 2026 - Productos`).
> *\[Insertar aquí la captura de pantalla `Captura de pantalla 2026-12-01 172915.png` correspondiente al módulo de productos.\]*
> *Fuente: Elaboración propia.*

### 9.3. Módulo de Ventas

Gestiona el núcleo transaccional del negocio. Cada cabecera de venta se vincula a un cliente y agrupa una colección de detalles (`DetalleVenta`), donde cada línea especifica el producto o servicio, la cantidad y el precio unitario aplicado. Al confirmar la operación, `VentaService` coordina el cálculo de subtotales y el descuento inmediato de stock para los bienes físicos.

### 9.4. Módulo de Pagos

Permite registrar los ingresos monetarios asociados a una venta, soportando tanto cancelaciones totales en un solo acto como pagos fraccionados en distintas fechas. El sistema evalúa el monto acumulado frente al total de la venta para asignar automáticamente uno de tres estados:

| Estado de Pago | Condición lógica |
| :--- | :--- |
| **PAGADA** | El importe acumulado pagado es igual o superior al monto total de la venta. |
| **PARCIAL** | Existen abonos registrados mayores a cero, pero persiste un saldo pendiente. |
| **PENDIENTE** | No se ha registrado ningún pago asociado a la venta. |

### 9.5. Módulo de Devoluciones

Gestiona el retorno de ítems asociados a un detalle de venta específico, registrando la fecha, cantidad devuelta, monto reembolsado y motivo (observación). Si el ítem devuelto corresponde a un `BIEN`, el sistema reingresa automáticamente las unidades al stock disponible.

### 9.6. Módulo de Consultas y Reportes

Provee herramientas de filtrado avanzado para auditar las operaciones comerciales, permitiendo segmentar ventas por rango de fechas, cliente específico, estado de pago o palabras clave, incorporando paginación para optimizar el rendimiento de visualización.

## 10. Diseño de la base de datos

### 10.1. Descripción general

La persistencia se soporta en un esquema relacional en PostgreSQL compuesto por nueve tablas normalizadas, vinculadas mediante claves primarias (`PK`) y claves foráneas (`FK`) que garantizan la integridad referencial.

### 10.2. Diccionario de entidades principales

| Tabla / Entidad | Descripción funcional |
| :--- | :--- |
| `tipo_cliente` | Catálogo de clasificación de clientes (`FINAL`, `TECNICO`, `SIN_CLASIFICAR`). |
| `clientes` | Almacena los datos personales, contacto y clasificación de cada cliente. |
| `marca` | Catálogo de fabricantes o marcas comerciales de los productos. |
| `categoria_producto` | Agrupación lógica para clasificar los ítems del catálogo. |
| `producto` | Registra bienes físicos y servicios, precios, tipo de artículo y stock actual. |
| `venta` | Almacena la cabecera de cada transacción comercial, fecha, cliente y totales. |
| `detalle_venta` | Desglosa las líneas individuales (ítems, cantidades y precios) de cada venta. |
| `pago` | Registra cada abono o pago efectuado contra una venta específica. |
| `devolucion` | Documenta las devoluciones vinculadas a una línea de detalle de venta. |

### 10.3. Relaciones entre entidades

* Un `tipo_cliente` clasifica a uno o muchos `clientes` ($1:N$).
* Un `cliente` puede realizar múltiples `ventas` ($1:N$).
* Una `categoria_producto` y una `marca` pueden asociarse a múltiples `productos` ($1:N$, siendo la marca opcional).
* Una `venta` se compone de uno o varios `detalle_venta` ($1:N$).
* Un `producto` puede estar referenciado en múltiples `detalle_venta` ($1:N$).
* Una `venta` puede recibir múltiples `pagos` ($1:N$).
* Un `detalle_venta` puede registrar una o varias `devoluciones` ($1:N$).

### 10.4. Diagrama Entidad-Relación (DER)

> **Figura 3.** Diagrama entidad-relación del sistema de ventas.
> *\[Insertar aquí la imagen del diagrama entidad-relación proporcionada para el proyecto.\]*
> *Fuente: Elaboración propia.*

### 10.5. Integridad referencial y restricciones de validación

Las relaciones se aseguran mediante restricciones de clave foránea (`clientes.id_tipo_cliente`, `venta.id_cliente`, `producto.id_categoria`, `producto.id_marca`, `detalle_venta.id_venta`, `detalle_venta.id_producto`, `pago.id_venta` y `devolucion.id_detalle`). Asimismo, se aplican las siguientes validaciones de dominio:

| Atributo / Entidad | Regla de validación aplicada |
| :--- | :--- |
| **Teléfono (Cliente)** | Cadena numérica exacta de 9 dígitos y valor único en el sistema. |
| **Nombre (Producto)** | Campo obligatorio (no vacío) y único en el catálogo. |
| **Nombre (Marca)** | Valor único para evitar duplicidad de fabricantes. |
| **Cantidad (DetalleVenta)** | Valor entero mayor o igual a $1$. |
| **Precio unitario** | Valor numérico mayor o igual a $0$. |
| **Importe (Pago)** | Valor estrictamente mayor a $0$ y menor o igual al saldo pendiente. |
| **Cantidad (Devolución)** | Mayor o igual a $1$ y no superior a la cantidad neta disponible por devolver. |
| **Stock (Producto)** | No permite descuentos que resulten en valores negativos. |

## 11. Reglas de negocio principales

1. **Control diferenciado de inventario:** Durante el registro de una venta, el sistema evalúa el atributo `tipoArticulo`. Si es `BIEN`, verifica que $\text{stockActual} \ge \text{cantidadSolicitada}$ y procede al descuento; si es `SERVICIO`, omite la validación y modificación de inventario.
2. **Integridad financiera en pagos:** El saldo pendiente se calcula dinámicamente como $\text{Saldo} = \text{TotalVenta} - \sum \text{PagosRegistrados}$. Todo nuevo pago que exceda dicho saldo es rechazado mediante una excepción de negocio.
3. **Control de devoluciones y reposición:** La cantidad máxima devolvible de un detalle equivale a la cantidad vendida menos las devoluciones previas registradas sobre ese mismo detalle. Al confirmarse la devolución de un `BIEN`, el stock se incrementa automáticamente en la misma proporción.
4. **Unicidad de contacto:** No se permite el registro ni la actualización de un cliente con un número telefónico previamente asignado a otro registro activo.

## 12. Pruebas y verificación del sistema

### 12.1. Pruebas automatizadas identificadas

La inspección estructural del proyecto evidencia la implementación de una suite de pruebas unitarias y de componentes orientada a verificar la lógica de negocio y la capa web:

* **Pruebas de Servicios:** `ClienteServiceTest`, `ProductoServiceTest`, `VentaServiceTest`, `VentaQueryServiceTest`, `CatalogoServiceTest` y `ReporteServiceTest`.
* **Pruebas de Controladores:** `ClienteControllerTest`, `ProductoViewControllerTest`, `VentaViewControllerTest` y `HomeControllerTest`.

*Nota metodológica:* Si bien las clases de prueba se encuentran codificadas dentro de la estructura del proyecto, la documentación de los reportes de ejecución exitosa y pruebas de integración de extremo a extremo (*end-to-end*) queda pendiente de adjuntarse tras la ejecución formal del ciclo de QA.

### 12.2. Evidencias visuales de interfaz

Las capturas de pantalla recopiladas de la aplicación web (*Ventas 2026*, ejecutándose bajo el perfil de Administrador) confirman la correcta renderización e integración de las vistas Thymeleaf con los controladores:

* **Módulo de Clientes:** Muestra la barra lateral de navegación, buscador por nombre en tiempo real, botón de creación (`+ Nuevo cliente`) y la tabla con registros diferenciados por etiquetas visuales de tipo (`Final`, `Técnico`), número de teléfono de 9 dígitos, observaciones y acción de edición.
* **Módulo de Productos:** Presenta el listado del catálogo de bienes y servicios (como cargadores Lenovo, Asus y Dell de 65W), detallando categoría (`CARGADORES`), marca, tipo (`Bien`), condición (`Compatible` u `Original`), indicadores visuales de existencias disponibles (`54 en stock`, `34 en stock`, etc.), estado (`Activo`) y controles para editar o desactivar cada ítem.

## 13. Resultados obtenidos

Como resultado del proceso de desarrollo, se obtuvo una aplicación web funcional y modular capaz de dar soporte a las operaciones comerciales diarias de Proyecta-T S.A.C. Los principales logros técnicos incluyen:

1. Modelado e implementación de nueve entidades relacionales persistidas en PostgreSQL.
2. Implementación de una arquitectura limpia en capas (Controladores, Servicios, Repositorios, Modelo y DTOs).
3. Integración fluida entre Spring Boot, Spring Data JPA e Hibernate.
4. Automatización del control de stock diferenciando bienes tangibles de servicios técnicos.
5. Gestión precisa de pagos fraccionados y cálculo automático de estados financieros de venta.
6. Implementación de mecanismos de validación de datos y manejo centralizado de excepciones de negocio.
7. Desarrollo de interfaces administrativas funcionales mediante el motor de plantillas Thymeleaf.

## 14. Conclusiones

1. El desarrollo del Sistema de Gestión de Ventas permitió materializar una solución tecnológica ajustada a la realidad operativa de Proyecta-T S.A.C., centralizando la información de clientes, catálogo y transacciones en un único entorno confiable.
2. La adopción de Java y Spring Boot facilitó la construcción de una arquitectura desacoplada por capas, mejorando la legibilidad, el orden y la mantenibilidad del código fuente.
3. El diseño relacional en PostgreSQL, gestionado a través de Spring Data JPA, garantizó la integridad referencial entre ventas, detalles, pagos y devoluciones.
4. La incorporación de reglas de negocio estrictas en la capa de servicios previene inconsistencias críticas, tales como ventas sin respaldo de inventario o cobros superiores a la deuda real del cliente.
5. La aplicación de los principios de la Programación Orientada a Objetos permitió abstraer y encapsular eficazmente los conceptos del negocio, sentando una base sólida para la evolución futura del software.

## 15. Recomendaciones

1. **Ejecución y documentación de pruebas:** Ejecutar la suite completa de pruebas unitarias e incorporar pruebas de integración de flujo completo, adjuntando los reportes de cobertura como evidencia formal.
2. **Control de versiones de base de datos:** Implementar herramientas de migración de esquemas como *Flyway* o *Liquibase* para gestionar de forma controlada y auditada los cambios futuros en la base de datos.
3. **Seguridad y control de acceso:** Integrar *Spring Security* para gestionar roles de usuario (administrador, vendedor, técnico), autenticación y auditoría de operaciones.
4. **Expansión de reportes:** Incorporar exportación de comprobantes y reportes gerenciales en formatos PDF y Excel para facilitar el análisis contable de la empresa.

## 16. Referencias y fuentes de información

* Código fuente del proyecto *Sistema de Gestión de Ventas - Proyecta-T S.A.C.* (Repositorio local).
* Documentación técnica interna: `ANALISIS_TECNICO_PROYECTO.md`.
* Archivo de configuración de dependencias y construcción: `pom.xml`.
* Archivo de propiedades y conexión a base de datos: `application.properties`.
* Diagrama Entidad-Relación (DER) y evidencias gráficas de interfaz de usuario del sistema (`Ventas 2026`).

## 17. Anexos

* **Anexo A. Diagrama Entidad-Relación:** *\[Insertar imagen completa del esquema relacional de la base de datos.\]*
* **Anexo B. Interfaz del Módulo de Productos:** *\[Insertar imagen `Captura de pantalla 2026-12-01 172915.png` mostrando el catálogo, stock y acciones de productos.\]*
* **Anexo C. Interfaz del Módulo de Clientes:** *\[Insertar imagen `Captura de pantalla 2026-12-01 172933.png` mostrando el listado, clasificación y búsqueda de clientes.\]*
* **Anexo D. Evidencias adicionales:** *\[Incorporar capturas del flujo de registro de ventas, pagos, devoluciones y consola de ejecución de pruebas.\]*