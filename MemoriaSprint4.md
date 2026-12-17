# SPRINT NÚMERO CUATRO – DESARROLLO INTERFACES
**Ciclo Formativo:** Desarrollo de Aplicaciones Multiplataforma (DAM) | **Módulo:** Desarrollo de Interfaces (0488)  
**Marco Normativo:** Real Decreto 405/2023, de 29 de mayo | **Resultado de Aprendizaje:** RA5 (Crea informes evaluando y utilizando herramientas gráficas)  
**Periodo de Ejecución:** 03/12/2026 – 18/12/2026 (Sprint Review: 18/12/2026) | **Temática:** Reporting, Analítica Visual, Generación de Informes y Migración a Maven  
**Equipo:** Grupo 6 | **Repositorio:** `alejandromoreno25/LazyTrip-Grupo6DesarrolloInterfaces` | **Tablero:** `ProyectoDI/InterfacesGraficas`

---

## 1. Planificación y Gestión del Proyecto

### 1.1. Metodología de desarrollo empleada
Para mantener la coherencia técnica y organizativa de **LazyTrip**, en este cuarto sprint se continúa aplicando el enfoque metodológico híbrido (**Agile-Waterfall Hybrid**), combinando la agilidad de **SCRUM** para la gestión del equipo y las entregas incrementales con el rigor secuencial de **Waterfall** para el diseño, compilación e integración de los informes y la migración de la arquitectura del proyecto.

#### 1.1.1. Trabajo (SCRUM) y Gobernanza del Equipo
La organización y seguimiento de las tareas del Sprint 4 se han gestionado mediante **GitHub Projects** (tablero Kanban `ProyectoDI/InterfacesGraficas` con columnas *Para Hacer*, *En Progreso*, *Revisión* y *Terminado / Done*), **GitHub Issues** y **Pull Requests**. La **Meta del Sprint (Sprint Goal)** definida en el SOW fue: *"Generar valor de negocio extrayendo los datos de la aplicación y presentándolos en informes y gráficos"*.

* **Roles y responsabilidades del equipo en el Sprint 4** (con rotación obligatoria del Scrum Master):
  * **Scrum Master / Lead Developer (Rotativo) & Backend:** Facilita las reuniones de sincronización (*Daily Scrum*), gestiona ramas y Pull Requests en GitHub, resuelve bloqueos técnicos (como conflictos de versiones JDK y dependencias de JasperReports) y coordina la integración incrustada de los informes en `LazyTripAplicacion`.
  * **Desarrollador de Lógica y Datos (Backend):** Configura fuentes de datos, parámetros y filtros, ejecuta la migración del proyecto de Ant a Maven y programa la lógica de compilación, relleno y exportación (`JasperCompileManager`, `JasperFillManager`, `JasperExportManager`).
  * **Frontend (UI/UX) y Diseño de Informes:** Define la estructura de bandas en Jaspersoft Studio (`.jrxml`) para cada pestaña de la aplicación, diseña el componente reutilizable `BotonDescargaInforme` y aplica la identidad visual corporativa.
  * **QA Tester / Release Manager:** Valida criterios de aceptación, exactitud de variables calculadas (`$V{}`), manejo de casos límite (`When No Data Type`), compilación limpia (`BUILD SUCCESS`) y pruebas de exportación PDF en distintos equipos.

* **Artefactos y Historias de Usuario (Sprint Backlog) abordadas:**
  Se estructuraron las Historias de Cliente siguiendo la plantilla de Mike Cohn (*Como... quiero... para...*) y el filtro INVEST, vinculándolas a los Criterios de Evaluación (CE a – CE h) del RA5:

| ID Issue | Historia de Usuario (HU) | Responsable(s) | Alcance y Criterio de Aceptación Principal |
| :--- | :--- | :--- | :--- |
| **#52** | **HU-4.1** Pantalla Inicio | `lucasmoreno25-bit` | Descarga de informe PDF con actividad reciente, contador de accesos a la app, historial de lugares visitados y estado de viajes pendientes. |
| **#53** | **HU-4.2** Login | `lucasmoreno25-bit` | Persistencia de sesión activa manteniendo el estado autenticado del usuario al entrar en la aplicación. |
| **#54** | **HU-4.3** Nuevo Viaje (`HU-4.3.1`) | `alejandromoreno25`, `lucasmoreno25-bit` | Opción en el Paso 1 para generar, visualizar incrustado en `JRViewer` y descargar en PDF un informe previo parametrizado (`$P{destino}`, `$P{fechaInicio}`, `$P{fechaFin}`) con precios medios, temporada y recomendaciones. |
| **#67** | **HU-4.4** Presupuesto y estilo (`HU-06`) | `victorperez25-ai`, `lucasmoreno25-bit` | Configuración del presupuesto máximo por persona (> 0,00 €) y estilo de viaje en el Paso 2, con validación de errores en español y guardado en borrador o Cloud Firestore. |
| **#55** | **HU-4.5** Alojamientos (`HU-4.5.1`) | `alejandromoreno25`, `lucasmoreno25-bit` | Opción para generar, visualizar en `JRViewer` y descargar en PDF el listado completo de alojamientos disponibles (precio/noche, puntuación y precio total estimado). |
| **#57** | **HU-4.6** Itinerario (`HU-4.6.1` únicamente) | `joaquintorrubia`, `lucasmoreno25-bit` | *Nota de alcance:* De las 4 sub-historias planteadas en el issue, **solo se realiza HU-4.6.1**: generar, visualizar en `JRViewer` y descargar en PDF el itinerario completo por días (actividades, horarios, ubicaciones y coste estimado). |
| **#56** | **HU-4.7** Mis viajes | `AntonioMH1501`, `lucasmoreno25-bit` | Vista de historial de viajes guardados junto con la generación y descarga de un PDF legible con el desglose completo de cada viaje. |
| **#58** | **HU-4.8 y 4.9** Resumen y fotos (`HU-14`, `HU-15`) | `victorperez25-ai`, `lucasmoreno25-bit` | **HU-4.8:** Informe económico en `JRViewer` y PDF con variables `$V{}` y gráfico comparativo (gasto acumulado vs. presupuesto máximo en formato `0,00 €`). **HU-4.9:** Botón `Descargar PDF` en el detalle del viaje cargando vía `getResourceAsStream()`, soporte UTF-8 (`€`, tildes) y control de días vacíos mediante `When No Data Type`. |

#### 1.1.2. Desarrollo (Waterfall)
Cada informe y módulo técnico ha seguido cinco fases secuenciales obligatorias:
1. **Análisis de Requisitos:** Identificación del tipo de informe necesario por cada pestaña de la aplicación y vinculación con los criterios de evaluación del RA5.
2. **Diseño de Plantilla y Esquema de Datos:** Maquetación de bandas en Jaspersoft Studio (`.jrxml`) y definición de parámetros (`$P{}`), campos (`$F{}`) y variables (`$V{}`).
3. **Compilación e Implementación Modular:** Integración en el proyecto migrado a Maven (`LazyTripAplicacion`), desarrollo del componente desacoplado `BotonDescargaInforme` y vinculación con JasperReports.
4. **Verificación y Pruebas:** Validación de compilación (`BUILD SUCCESS`), ausencia de errores de versión de bytecode, exportación PDF y manejo de conjuntos vacíos (`JREmptyDataSource` / `When No Data Type`).
5. **Integración y Despliegue:** Revisión y cierre de tarjetas en GitHub Projects (`Done`) mediante Pull Requests hacia la rama principal.

### 1.2. Roles de Usuario y Control de Acceso a Informes
Para regular el uso de la aplicación y la emisión de documentación en **LazyTrip**, se definen dos perfiles de usuario con distintos niveles de privilegio respecto a la generación de informes:

| Perfil de usuario | Descripción y alcance en la app | Acceso a informes |
| :--- | :--- | :--- |
| **Administrador (Admin)** | Perfil de gestión y soporte con todos los permisos del sistema. | Acceso completo para generar, visualizar en `JRViewer` y exportar todos los informes disponibles de la aplicación (Inicio, Nuevo Viaje, Alojamientos, Itinerario, Mis Viajes y Resumen). |
| **Invitado (Usuario estándar)** | Perfil habitual de los usuarios que utilizan la aplicación en su flujo normal. | **Descarga directa:** Únicamente el **informe de Resumen de viaje** (`resumen.jrxml`), disponible de forma inmediata mediante el botón `BotonDescargaInforme` en `VistaResumen`. <br>**Bajo solicitud:** El resto de informes de la aplicación deberán solicitarse previamente al equipo de soporte / administrador para su entrega. |
---

## 2. Arquitectura y Ciclo de Vida de la Generación de Informes

### 2.1. Taxonomía de informes aplicados a LazyTrip
Para cubrir todas las pestañas de la aplicación se han diseñado plantillas `.jrxml` en Jaspersoft Studio orientadas a distintos propósitos de negocio:
* **Informe de Resumen de Viaje (`resumen.jrxml` / HU-4.8 y HU-4.9):** Informe ejecutivo y económico que compara el gasto acumulado frente al presupuesto máximo mediante variables calculadas (`$V{}`) y gráficos comparativos, exportable a PDF mediante `BotonDescargaInforme`.
* **Informe de Itinerario Completo (HU-4.6.1):** Informe agrupado/detallado por días con las actividades, horarios, ubicaciones y coste estimado para consulta offline o impresión.
* **Informes de Listado y Comparativa (HU-4.5.1 Alojamientos / HU-4.7 Mis Viajes):** Informes tabulares que permiten comparar hoteles/apartamentos (precio por noche, puntuación, total) o consultar el historial completo de viajes guardados.
* **Informes Parametrizados y de Actividad (HU-4.1 Inicio / HU-4.3.1 Nuevo Viaje):** Informes informativos previos filtrados por parámetros (`$P{destino}`, `$P{fechaInicio}`, `$P{fechaFin}`) o recopilatorios de la actividad reciente y accesos del usuario.

### 2.2. Ciclo de vida documental (JasperReports)
El flujo de datos en `LazyTripAplicacion` atraviesa las cuatro fases estándar del motor `net.sf.jasperreports:jasperreports:6.21.5`:
1. **Diseño de la plantilla (`.jrxml`):** Plantillas creadas visualmente en **Jaspersoft Studio** para cada pestaña de la app y alojadas en la ruta estándar de recursos de Maven (`src/main/resources/reportes/`, ej. `src/main/resources/reportes/resumen.jrxml`).
2. **Compilación en tiempo de ejecución:** Se opta por cargar el `.jrxml` mediante flujo relativo portátil `getClass().getResourceAsStream("/reportes/resumen.jrxml")` y compilarlo dinámicamente con `JasperCompileManager.compileReport(plantilla)` para generar el objeto `JasperReport`, eliminando cualquier ruta absoluta local (`C:\...`).
3. **Relleno / Filling (`JasperPrint`):** Se invoca a `JasperFillManager.fillReport(reporte, parametros, dataSource)` pasando un `Map<String, Object>` de parámetros y el origen de datos (en la fase actual de pruebas de la vista de resumen, `new JREmptyDataSource()`).
4. **Visualización y Exportación:** Los informes detallados se previsualizan incrustados en la interfaz mediante `JRViewer`, y la exportación directa a PDF se realiza con `JasperExportManager.exportReportToPdf(print)`, devolviendo un array de bytes (`byte[]`) que se escribe en disco con `Files.write(...)`.

---

## 3. Diseño de Plantillas en Jaspersoft Studio

### 3.1. Estructura de Bandas (Bands) y Maquetación
Las plantillas `.jrxml` creadas para cada pestaña de LazyTrip organizan los elementos visuales respetando la jerarquía estándar de Jaspersoft Studio sin solapamientos ni advertencias de compilación:

| Banda | Uso en los informes de LazyTrip | Elementos incluidos |
| :--- | :--- | :--- |
| **Title** | Portada e identificación del informe (viaje, destino o resumen de usuario). | Logotipo corporativo, `Static Text` con título y `Text Field` de fecha. |
| **Page Header** | Encabezado abreviado en páginas interiores de itinerarios y listados largos. | Identificador de la vista/viaje y subtítulo informativo. |
| **Column Header** | Cabeceras de columnas en listados de alojamientos (HU-4.5.1) e itinerarios (HU-4.6.1). | `Static Text` estilizados con la paleta corporativa. |
| **Group Header / Footer** | Agrupación por día de itinerario o bloque de viaje y subtotales correspondientes. | `Text Field` con nombre del día y totales parciales (`$V{}`). |
| **Detail** | Filas iterativas con actividades, horas, lugares, costes o alojamientos disponibles. | `Text Field` vinculados a los campos `$F{}` del origen de datos. |
| **Page Footer** | Pie de página institucional y numeración dinámica. | `Text Field` (`"Página " + $V{PAGE_NUMBER}`). |
| **Summary** | Resumen económico final, comparativa presupuesto vs. gasto y analítica visual (HU-4.8). | Variables totales en formato `0,00 €` y gráfico comparativo (`Chart`). |
| **No Data** | Control de casos límite cuando no existen registros o fotografías asociadas (HU-4.9). | `When No Data Type` configurado para mostrar aviso informativo en lugar de hoja en blanco. |

### 3.2. Modelo de Datos: Parámetros, Campos y Variables
Contrato de datos definido entre la aplicación Java y las plantillas `.jrxml`:
* **Parámetros (`$P{...}`):**
  * `$P{destino}` (`java.lang.String`): Ciudad seleccionada en el Paso 1 del asistente de Nuevo Viaje (HU-4.3.1).
  * `$P{fechaInicio}` / `$P{fechaFin}` (`java.util.Date` / `String`): Rango temporal del viaje para filtrar precios medios, temporada y recomendaciones (HU-4.3.1).
  * `Map<String, Object> parametros`: Estructura empleada en `VistaResumen.java` para inyectar parámetros en tiempo de ejecución (inicializada como `HashMap` vacío en la plantilla de prueba).
* **Campos (`$F{...}`):**
  * Correspondencia con los atributos del modelo de datos de cada pestaña: datos de alojamientos (nombre, precio/noche, puntuación, total estancia), actividades del itinerario (día, hora, lugar, coste) e historial de viajes.
* **Variables (`$V{...}`):**
  * Variables calculadas para el gasto acumulado de actividades, presupuesto restante o déficit excedido formateado en `0,00 €` (HU-4.8), además de `$V{PAGE_NUMBER}` para paginación.

---

## 4. Implementación Técnica e Integración en la Aplicación

### 4.1. Migración del Proyecto de Ant a Maven y Gestión de Dependencias
Para garantizar la portabilidad del proyecto, facilitar la integración de `JasperReports` y cumplir con el *Definition of Done* de empaquetado limpio, se migró la aplicación desde Ant a Maven siguiendo cuatro fases:
1. **Creación del proyecto Maven:**
   * **Nombre:** `LazyTripAplicacion` | **groupId:** `com.lazytrip` | **Versión:** `1.0-SNAPSHOT`.
2. **Migración de librerías externas (`.jar`):**
   * Se creó manualmente la carpeta `lib/` en la raíz del proyecto y se copiaron todos los `.jar` heredados de Ant.
   * Por cada `.jar`, se declaró su dependencia en `pom.xml` con `<scope>system</scope>` y `<systemPath>${project.basedir}/lib/...</systemPath>` (por ejemplo, `swing-time-picker.jar`):
   ```xml
   <dependency>
       <groupId>local</groupId>
       <artifactId>swing-time-picker</artifactId>
       <version>1.0</version>
       <scope>system</scope>
       <systemPath>${project.basedir}/lib/swing-time-picker.jar</systemPath>
   </dependency>
   ```
   * Tras añadir las referencias, se ejecutó **Reload Project** y **Clean and Build**.
3. **Migración del código fuente:**
   * Todo el contenido de la carpeta `src/` del proyecto Ant se copió íntegramente dentro de `src/main/java/`.
4. **Recarga, creación de clase Main y ejecución:**
   * Se ejecutó **Reload Project** y **Clean and Build** verificando la salida `BUILD SUCCESS`.
   * Se añadió la dependencia oficial de JasperReports (`net.sf.jasperreports:jasperreports:6.21.5`) en `pom.xml` y se creó una clase `main` al no existir inicialmente una declarada en el proyecto Maven para permitir su ejecución directa con *Run*.

### 4.2. Componente Reutilizable Desacoplado (`BotonDescargaInforme`)
Para permitir la exportación directa de informes a PDF desde `VistaResumen` (y cualquier otra vista), se implementó el componente visual propio `BotonDescargaInforme.java` (`src/main/java/main/componentes/BotonDescargaInforme.java`), que hereda de `javax.swing.JButton`.

* **Justificación Arquitectónica (integración interna vs. librería externa):** Inicialmente se creó en una librería externa (`LibreriaComponentesDAM`), pero NetBeans arrojó un error `UnsupportedClassVersionError` (versión de bytecode `69.0` compilada en JDK 25 frente a `65.0` de JDK 21 en el proyecto principal). Para garantizar portabilidad entre equipos, eliminar dependencias del repositorio local `.m2` y asegurar compilación limpia en Maven, se integró el código fuente en `main.componentes` y se eliminó `LibreriaComponentesDAM` del `pom.xml`.
* **Diseño visual e integración en Palette:** Fondo turquesa (`RGB: 31, 191, 174`), texto blanco `Segoe UI Bold 13pt`, sin borde de foco y cursor `HAND_CURSOR`. Registrado en NetBeans mediante *Tools → Add to Palette* e instanciado en `VistaResumen.java` como `botonDescargaInforme1`.
* **Desacoplamiento mediante `Supplier<byte[]>`:** En vez de acoplar el botón a JasperReports o a una plantilla fija, recibe una función lambda (`setGeneradorPdf(Supplier<byte[]> generadorPdf)`). El método `descargar()`:
  1. Comprueba si hay un generador de PDF conectado; si no, avisa con `JOptionPane`.
  2. Abre un `JFileChooser` filtrado exclusivamente para `*.pdf` con nombre sugerido (`Resumen_Viaje.pdf`, configurable con `setNombreArchivoDefecto`).
  3. Añade automáticamente la extensión `.pdf` si el usuario no la escribe.
  4. Ejecuta `generadorPdf.get()`, escribe el archivo con `Files.write(...)` y notifica éxito o error.

* **Inyección de la lógica JasperReports en `VistaResumen.java`:**
```java
botonDescargaInforme1.setNombreArchivoDefecto("Resumen_Viaje_LazyTrip.pdf");
botonDescargaInforme1.setGeneradorPdf(() -> {
    try (java.io.InputStream plantilla = getClass().getResourceAsStream("/reportes/resumen.jrxml")) {
        if (plantilla == null) {
            throw new RuntimeException("No se encontró /reportes/resumen.jrxml en src/main/resources");
        }
        net.sf.jasperreports.engine.JasperReport reporte =
                net.sf.jasperreports.engine.JasperCompileManager.compileReport(plantilla);
        java.util.Map<String, Object> parametros = new java.util.HashMap<>();
        net.sf.jasperreports.engine.JasperPrint print =
                net.sf.jasperreports.engine.JasperFillManager.fillReport(
                        reporte, parametros, new net.sf.jasperreports.engine.JREmptyDataSource());
        return net.sf.jasperreports.engine.JasperExportManager.exportReportToPdf(print);
    } catch (Exception e) {
        throw new RuntimeException(e.getMessage(), e);
    }
});
```

### 4.3. Gestión de Concurrencia, Portabilidad y Cierre Seguro
* **Portabilidad absoluta:** Todas las plantillas se cargan mediante `getResourceAsStream("/reportes/...")` desde `src/main/resources/`, garantizando su funcionamiento al empaquetar o ejecutar el proyecto en cualquier ordenador del aula.
* **Gestión de errores y visor incrustado:** Las excepciones durante la compilación o escritura en disco se capturan de forma controlada y se notifican al usuario mediante `JOptionPane`. La previsualización dentro de la interfaz emplea `JRViewer` para evitar cerrar abruptamente la aplicación principal.

---

## 5. Evolución de la Persistencia e Integración de Datos Reales

En la primera parte de **LazyTrip** hicimos la interfaz en Java Swing con datos de prueba para comprobar las pantallas y cómo funcionaba el flujo de la aplicación. Ahora toca dar el paso a **guardar los datos de verdad en una base de datos SQL** y conectar **APIs reales** (Google Maps, Google Places y Booking.com), para que los viajes no se pierdan al cerrar la app y los destinos, hoteles y sitios que aparecen sean reales.

Para diseñarlo bien lo hemos dividido en tres partes: el **modelo entidad-relación (ERD)**, el **modelo relacional (MR)** con las claves y reglas que hay que cumplir, y la **tabla de dominio de valores**. También hemos dejado claro qué se guarda en la base de datos (usuarios registrados y admins), qué no se guarda (los invitados solo trabajan en memoria mientras tienen la app abierta), qué datos vienen de fuera por API y cuáles calcula nuestra propia app.

---

### 5.1. Modelo Entidad-Relación (ERD)

En el ERD definimos cómo es **LazyTrip** usando cinco entidades —en singular y sin claves foráneas— unidas por cuatro relaciones que cubren todo lo que necesita un viaje:


![Modelo Entidad-Relación de LazyTrip](assets/Modelo%20Entidad-Relación%20de%20LazyTrip.png)



* **`USUARIO` — `REALIZA` `(1:N)` — `VIAJE`:** un usuario registrado puede no tener ningún viaje o tener varios `(0,N)`, y cada viaje guardado es de un único usuario `(1,1)`.
* **`VIAJE` — `ELIGE` `(1:1)` — `ALOJAMIENTO`:** un viaje puede tener un único hotel elegido o ninguno todavía `(0,1)`, y cada alojamiento pertenece a un solo viaje `(1,1)`. Lo hemos separado en otra tabla para no dejar un montón de campos vacíos (`NULL`) en `VIAJE` mientras no se elija hotel.
* **`VIAJE` — `SE DIVIDE EN` `(1:N)` — `DIA_VIAJE`:** cada viaje se parte en uno o varios días `(1,N)` desde que llegas hasta que te vas, y cada día es de un único viaje `(1,1)`.
* **`DIA_VIAJE` — `INCLUYE` `(1:N)` — `ACTIVIDAD`:** un día puede tener cero o varias actividades `(0,N)`, y cada actividad va asociada a un único día `(1,1)`.

En el diagrama se han marcado con etiquetas los datos que salen de APIs externas: de **Google Maps API** (`destino_latitud`, `destino_longiitud`, `latitud`, `longitud`), de **Google Places API** (`googlePlace_id`) y de **Booking.com API** (`bookingHotel_id`). En cambio, `numRutaItinerario` no sale de Google Maps, sino de la posición en la que la persona va metiendo o moviendo cada actividad en ese día (`1, 2, 3...`); después nuestra app se lo manda a Maps para que pinte el número dentro de cada pin.

---

### 5.2. Modelo Relacional (MR)

Al pasar del ERD al **Modelo Relacional (MR)** ponemos los nombres de las tablas en plural, añadimos las claves foráneas (`FK`) con borrado y actualización en cascada, marcamos los campos obligatorios (`NOT NULL`) y únicos (`UNIQUE`), y dejamos escritas todas las reglas que tiene que cumplir la base de datos y la aplicación:

```sql
-- =====================================================================
-- MODELO RELACIONAL (MR) — LAZYTRIP
-- =====================================================================

USUARIOS (id_usuario, nombre_usuario, email, contrasenia, rol)
PK(id_usuario)
id_usuario      NOT NULL
nombre_usuario  NOT NULL
email           NOT NULL UNIQUE
contrasenia     NOT NULL
rol             NOT NULL

-- Garantizar que los usuarios invitados no se almacenen en la base de datos --
-- Garantizar que contrasenia se almacene siempre cifrada mediante hash seguro y nunca en texto plano --
-- Garantizar que exista al menos un usuario con rol 'ADMIN' en el sistema (no permitir eliminar ni degradar al último administrador) --
-- Garantizar que un usuario con rol 'REGISTRADO' no pueda cambiar su propio rol a 'ADMIN' ni consultar, modificar o eliminar viajes de otros usuarios --
-- Garantizar que un usuario pueda tener de 0 a N viajes asociados en VIAJES --
-- Garantizar que al eliminar o actualizar un usuario en USUARIOS se eliminen o actualicen en cascada todos sus viajes asociados --


VIAJES (id_viaje, id_usuario, destino_nombre, destino_latitud, destino_longiitud, fecha_llegada, hora_llegada, fecha_salida, hora_salida, num_viajeros, presupuesto_persona, estilo_viaje)
PK(id_viaje)
FK(id_usuario)/USUARIOS NOT NULL
id_viaje             NOT NULL
id_usuario           NOT NULL
destino_nombre       NOT NULL
destino_latitud      NOT NULL
destino_longiitud    NOT NULL
fecha_llegada        NOT NULL
hora_llegada         NOT NULL
fecha_salida         NOT NULL
hora_salida          NOT NULL
num_viajeros         NOT NULL
presupuesto_persona  NOT NULL
estilo_viaje         NOT NULL

-- Garantizar que todo viaje pertenezca a un único usuario existente en USUARIOS SI EL USUARIO NO ES INVITADO --
-- Garantizar que no se pueda transferir un viaje existente a otro usuario distinto (no permitir modificar id_usuario una vez creado el viaje) --
-- Garantizar que no se permitan cadenas vacías ni solo espacios en blanco en destino_nombre ni en estilo_viaje --
-- Garantizar que destino_nombre, destino_latitud y destino_longiitud correspondan a la misma ciudad devuelta por la API de Google Maps --
-- Garantizar que fecha_salida sea mayor o igual que fecha_llegada --
-- Garantizar que si fecha_salida es igual a fecha_llegada, hora_salida sea estrictamente mayor que hora_llegada --
-- Garantizar que al crear un viaje se generen automáticamente todos sus días en DIAS_VIAJE desde fecha_llegada hasta fecha_salida (ambas inclusive) --
-- Garantizar que todo viaje tenga siempre al menos un día registrado en DIAS_VIAJE y como máximo un alojamiento en ALOJAMIENTOS --
-- Garantizar que si se modifican fecha_llegada o fecha_salida de un viaje se ajusten los registros de DIAS_VIAJE para que no queden días ni actividades fuera del nuevo rango --
-- Garantizar que si se cambia el destino de un viaje existente (destino_nombre, destino_latitud o destino_longiitud) se eliminen o revaliden su alojamiento en ALOJAMIENTOS y sus actividades en ACTIVIDADES_DIA para no mezclar datos de otra ciudad --
-- Garantizar que si se modifican num_viajeros o las fechas de un viaje con alojamiento guardado se revalide su precio y disponibilidad mediante bookingHotel_id --
-- Garantizar que el gasto total estimado del viaje (ALOJAMIENTOS.precioTotal más el costeMedio de las actividades de ACTIVIDADES_DIA multiplicado por num_viajeros) no sobrepase el presupuesto total (presupuesto_persona * num_viajeros), o se avise al usuario antes de guardar si lo supera --
-- Garantizar que al eliminar o actualizar un viaje en VIAJES se eliminen o actualicen en cascada su alojamiento y sus días asociados --


ALOJAMIENTOS (id_alojamiento, id_viaje, bookingHotel_id, nombreHotel, precioTotal, url_booking)
PK(id_alojamiento)
FK(id_viaje)/VIAJES NOT NULL
UNIQUE(id_viaje)
id_alojamiento   NOT NULL
id_viaje         NOT NULL
bookingHotel_id  NOT NULL
nombreHotel      NOT NULL
precioTotal      NOT NULL
url_booking      NOT NULL

-- Garantizar que todo alojamiento pertenezca a un viaje existente en VIAJES --
-- Garantizar que solo exista un alojamiento como máximo por viaje (relación 1:1 mediante id_viaje UNIQUE) --
-- Garantizar que no se pueda reasignar un alojamiento existente a otro viaje distinto (no permitir modificar id_viaje una vez creado) --
-- Garantizar que si el usuario elige un nuevo hotel en un mismo viaje se actualice o elimine el registro anterior antes de insertar el nuevo --
-- Garantizar que no se permitan cadenas vacías ni solo espacios en blanco en bookingHotel_id, nombreHotel ni url_booking --
-- Garantizar que bookingHotel_id, nombreHotel y url_booking correspondan al mismo hotel real devuelto por la API de Booking.com --
-- Garantizar que url_booking utilice el protocolo http:// o https:// y apunte a un enlace válido de Booking.com --
-- Garantizar que precioTotal corresponda al importe total en euros para el rango de fechas y num_viajeros del viaje asociado --
-- Garantizar que al eliminar o actualizar un viaje en VIAJES se elimine o actualice en cascada su alojamiento --


DIAS_VIAJE (id_dia, id_viaje, numero_dia, fecha_concreta)
PK(id_dia)
FK(id_viaje)/VIAJES NOT NULL
UNIQUE(id_viaje, numero_dia)
UNIQUE(id_viaje, fecha_concreta)
id_dia          NOT NULL
id_viaje        NOT NULL
numero_dia      NOT NULL
fecha_concreta  NOT NULL

-- Garantizar que todo día pertenezca a un viaje existente en VIAJES --
-- Garantizar que no se pueda reasignar un día existente a otro viaje distinto (no permitir modificar id_viaje una vez creado) --
-- Garantizar que no se repita numero_dia ni fecha_concreta dentro de un mismo viaje --
-- Garantizar que fecha_concreta esté comprendida entre fecha_llegada y fecha_salida (ambas inclusive) del viaje correspondiente --
-- Garantizar que los valores de numero_dia sean consecutivos desde 1 sin huecos y que la diferencia en días entre fecha_concreta y fecha_llegada sea exactamente numero_dia - 1 --
-- Garantizar que no se pueda eliminar el último día restante de un viaje mientras el viaje exista --
-- Garantizar que un día pueda incluir de 0 a N actividades asociadas en ACTIVIDADES_DIA --
-- Garantizar que al eliminar o actualizar un día en DIAS_VIAJE se eliminen o actualicen en cascada sus actividades asociadas --


ACTIVIDADES_DIA (id_actividad, id_dia, googlePlace_id, nombreLugar, costeMedio, latitud, longitud, numRutaItinerario)
PK(id_actividad)
FK(id_dia)/DIAS_VIAJE NOT NULL
id_actividad       NOT NULL
id_dia             NOT NULL
googlePlace_id     NOT NULL
nombreLugar        NOT NULL
costeMedio         NOT NULL
latitud            NOT NULL
longitud           NOT NULL
numRutaItinerario  NOT NULL

-- Garantizar que toda actividad pertenezca a un día existente en DIAS_VIAJE --
-- Garantizar que no se permitan cadenas vacías ni solo espacios en blanco en googlePlace_id ni en nombreLugar --
-- Garantizar que googlePlace_id, nombreLugar, latitud y longitud correspondan al mismo lugar real devuelto por la API de Google Places --
-- Garantizar que no se repita la misma actividad (googlePlace_id) dentro de un mismo día --
-- Garantizar que latitud y longitud se encuentren dentro de la zona geográfica del destino del viaje asociado --
-- Garantizar que costeMedio sea la media aritmética (mínimo + máximo) / 2 del rango de precios en euros, o 0.00 si la actividad es gratuita o no tiene coste especificado --
-- Garantizar que no se repita numRutaItinerario dentro de un mismo día y que los valores sean consecutivos desde 1 (1, 2, 3...) sin huecos --
-- Garantizar que al eliminar o reordenar actividades en un día se renumere automáticamente numRutaItinerario (usando un entero positivo temporal > 0 dentro de una transacción si existe UNIQUE(id_dia, numRutaItinerario)) --
-- Garantizar que si se mueve una actividad a otro día (modificando id_dia) el nuevo día pertenezca al mismo viaje y se recalcule numRutaItinerario tanto en el día de origen como en el día de destino --
```

#### Cómo pasa del ERD al MR

| Relación en el ERD | Tipo | Cómo pasa la clave al MR | Qué pasa si se borra o cambia |
| :--- | :---: | :--- | :--- |
| `USUARIO` → `REALIZA` → `VIAJE` | `1:N` | `id_usuario` pasa como `FK NOT NULL` a `VIAJES` | `ON DELETE CASCADE` / `ON UPDATE CASCADE` |
| `VIAJE` → `ELIGE` → `ALOJAMIENTO` | `1:1` | `id_viaje` pasa como `FK NOT NULL UNIQUE` a `ALOJAMIENTOS` | `ON DELETE CASCADE` / `ON UPDATE CASCADE` |
| `VIAJE` → `SE DIVIDE EN` → `DIA_VIAJE` | `1:N` | `id_viaje` pasa como `FK NOT NULL` a `DIAS_VIAJE` | `ON DELETE CASCADE` / `ON UPDATE CASCADE` |
| `DIA_VIAJE` → `INCLUYE` → `ACTIVIDAD` | `1:N` | `id_dia` pasa como `FK NOT NULL` a `ACTIVIDADES_DIA` | `ON DELETE CASCADE` / `ON UPDATE CASCADE` |

En total el modelo relacional tiene **5 tablas y 35 columnas** (los 31 campos propios del ERD más las 4 `FK` que salen de las relaciones).

---

### 5.3. Dominio de Valores

#### DOMINIO DE VALORES ERD

| USUARIO | VIAJE | ALOJAMIENTO | DIA_VIAJE | ACTIVIDAD |
| :--- | :--- | :--- | :--- | :--- |
| **id_usuario**: 9(10) Obligatorio {Único}<br><br>**nombre_usuario**: X(50) Obligatorio<br><br>**email**: X(100) Obligatorio<br>*"Formato email"* {Único}<br><br>**contrasenia**: X(255) Obligatorio<br>*"Formato hash"*<br><br>**rol**: X(20) Obligatorio<br>{REGISTRADO \|\| ADMIN} | **id_viaje**: 9(10) Obligatorio {Único}<br><br>**destino_nombre**: X(100) Obligatorio<br><br>**destino_latitud**: 9(3,7) Obligatorio<br>*"Grados decimales con signo"* {-90..90}<br><br>**destino_longiitud**: 9(3,7) Obligatorio<br>*"Grados decimales con signo"* {-180..180}<br><br>**fecha_llegada**: Fecha Obligatorio<br><br>**hora_llegada**: Hora Obligatorio<br><br>**fecha_salida**: Fecha Obligatorio<br>{>= fecha_llegada}<br><br>**hora_salida**: Hora Obligatorio<br><br>**num_viajeros**: 9(10) Obligatorio {> 0}<br><br>**presupuesto_persona**: 9(8,2) Obligatorio<br>*"Formato decimal en euros"* {> 0}<br><br>**estilo_viaje**: X(50) Obligatorio | **id_alojamiento**: 9(10) Obligatorio {Único}<br><br>**bookingHotel_id**: X(100) Obligatorio<br><br>**nombreHotel**: X(150) Obligatorio<br><br>**precioTotal**: 9(8,2) Obligatorio<br>*"Formato decimal en euros"* {>= 0}<br><br>**url_booking**: X(500) Obligatorio<br>*"Formato URL"* | **id_dia**: 9(10) Obligatorio {Único}<br><br>**numero_dia**: 9(10) Obligatorio<br>{>= 1}<br><br>**fecha_concreta**: Fecha Obligatorio | **id_actividad**: 9(10) Obligatorio {Único}<br><br>**googlePlace_id**: X(255) Obligatorio<br><br>**nombreLugar**: X(150) Obligatorio<br><br>**costeMedio**: 9(8,2) Obligatorio<br>*"Formato decimal en euros"* {>= 0}<br><br>**latitud**: 9(3,7) Obligatorio<br>*"Grados decimales con signo"* {-90..90}<br><br>**longitud**: 9(3,7) Obligatorio<br>*"Grados decimales con signo"* {-180..180}<br><br>**numRutaItinerario**: 9(10) Obligatorio {>= 1} |

**Qué significa cada símbolo:** `9(n)` es un número entero de hasta `n` dígitos; `9(e,d)` es un decimal con `e` enteros y `d` decimales; `X(n)` es texto de hasta `n` caracteres; `Obligatorio` significa que no puede ir vacío (`NOT NULL`); y entre `{...}` van los rangos o valores permitidos (`||` significa «o»).

### 5.4. Integración de Datos Reales y Uso de las APIs

En la base de datos no guardamos fotos ni descripciones largas porque ocupan espacio y pueden cambiar o quedarse antiguas. Guardamos solo los IDs de las APIs y unos pocos datos básicos para poder enseñar las pantallas, pintar el mapa y sacar el PDF rápido:

* **Google Maps / Google Places API (`VIAJES` y `ACTIVIDADES_DIA`):**
  * `destino_latitud` y `destino_longiitud` guardan el centro de la ciudad (`DECIMAL(10,7)`). Sirven para centrar el mapa aunque el viaje todavía no tenga actividades, no liarnos si dos ciudades se llaman igual (por ejemplo, Córdoba en España y Córdoba en Argentina) y no tener que pedir las coordenadas a Google cada vez que se abre el viaje.
  * `googlePlace_id` identifica cada monumento, restaurante o mirador para poder volver a pedir su información real a Google cuando haga falta.
  * `latitud`, `longitud` y `nombreLugar` sirven para colocar cada pin en su sitio exacto y tener el nombre a mano para la pantalla y el PDF sin hacer llamadas extra cada vez.
* **Booking.com API (`ALOJAMIENTOS`):**
  * `bookingHotel_id` evita confundir hoteles con nombres parecidos o de la misma cadena en la misma ciudad, y nos deja volver a mirar el precio y la disponibilidad si se cambian las fechas o el número de viajeros.
  * `nombreHotel` y `precioTotal` se guardan para mostrarlos en la app y usarlos al calcular el gasto estimado en el PDF.
  * `url_booking` es el enlace que manda directo a Booking.com, porque LazyTrip no hace reservas ni pagos propios. Se usa en los botones de la app y como enlace en el PDF.
* **Lo que calcula nuestra propia app (Java):**
  * `numero_dia` y `fecha_concreta` se generan solos al crear el viaje, recorriendo desde `fecha_llegada` hasta `fecha_salida`.
  * `costeMedio` se saca haciendo la media `(mínimo + máximo) / 2` del rango de precios en euros, o poniendo `0.00` si el sitio es gratis o no indica precio.
  * `numRutaItinerario` sale del orden en el que la persona añade o mueve las actividades ese día (`1, 2, 3...`), y después se le manda a Google Maps para saber qué número poner en cada chincheta.

Respecto a los usuarios, el **invitado** funciona solo en memoria mientras tiene la app abierta: puede hacerse su itinerario y bajar el PDF, pero no se guarda nada en la base de datos. Los usuarios **registrados y admins** (`rol`: `'REGISTRADO'` o `'ADMIN'`) sí guardan sus viajes para volver a verlos, cambiarlos o mirar los precios más adelante.

---
## 6. Pruebas, Errores Frecuentes Resueltos y Conclusiones

En esta fase hemos puesto a prueba todo lo que tenemos montado de **LazyTrip** hasta el momento para comprobar que las pantallas, los cálculos, las validaciones y la generación del informe en PDF funcionan bien. Como todavía no tenemos la base de datos (BBDD) creada ni conectada y tampoco las APIs reales metidas, no podemos hacer pruebas de guardado permanente entre sesiones. Por eso, todo se ha probado metiendo nosotros los datos a mano directamente en la aplicación.

---

### 6.1. Pruebas Realizadas con Datos Manuales

Para comprobar que el flujo completo aguanta bien, hemos ido simulando distintos escenarios de uso como si fuéramos usuarios normales (tanto en modo invitado como probando los formularios con datos válidos y erróneos):

* **Datos de entrada inventados por nosotros:** nombres de ciudad (`destino_nombre`), fechas y horas de llegada y salida, número de viajeros, presupuesto por persona, estilos de viaje, hoteles ficticios con su `nombreHotel`, `precioTotal` y `url_booking`, y varias actividades de prueba con distintos precios (`costeMedio`) y orden.
* **Comprobación visual y funcional:** que al pasar de una pantalla a otra no se pierdan los datos durante la sesión, que el itinerario se ordene bien por días y que el PDF salga limpio y listo para leer.

#### Resumen de casos de prueba

| ID | Qué hemos probado | Datos metidos / Situación | Resultado esperado | Estado |
| :--- | :--- | :--- | :--- | :---: |
| `P01` | Acceso y modo invitado | Entrar sin registrarse y crear un viaje completo | Deja usar la app en memoria y bajar el PDF sin guardar nada | ✅ Correcto |
| `P02` | Creación de viaje válido | Destino, fechas correctas, 2 viajeros, presupuesto > 0 y estilo de viaje | Crea el viaje y reparte los días desde llegada hasta salida | ✅ Correcto |
| `P03` | Fechas y horas incorrectas | `fecha_salida` anterior a `fecha_llegada` o mismo día con hora de salida menor | No deja avanzar y saca aviso para corregirlo | ✅ Correcto |
| `P04` | Campos vacíos y números raros | Solo espacios en `destino_nombre`, `num_viajeros` = 0 o presupuesto negativo | Bloquea el formulario y pide datos válidos | ✅ Correcto |
| `P05` | Gestión de días y actividades | Añadir 4 actividades en un día, borrar la 2 y cambiar el orden | Se renumera `numRutaItinerario` (`1, 2, 3`) sin huecos | ✅ Correcto |
| `P06` | Hotel y cálculo de presupuesto | Dejar el viaje sin hotel, luego elegir uno y cambiarlo por otro | Suma `precioTotal` + `costeMedio` bien y avisa si se pasa del presupuesto | ✅ Correcto |
| `P07` | Generación del informe en PDF | Exportar un viaje de varios días con nombres largos, tildes, `€` y enlace | Se genera el PDF ordenado, legible y con todo el contenido en su sitio | ✅ Correcto |

*Nota:* en cuanto conectemos MySQL/MariaDB y las APIs de Google Maps, Google Places y Booking.com, volveremos a pasar estas mismas pruebas añadiendo comprobaciones de guardado real, inicio de sesión con `contrasenia` cifrada y borrado en cascada (`ON DELETE CASCADE`).

---

### 6.2. Errores Encontrados y Cómo los Hemos Resuelto

Al ir probando con nuestros propios datos salieron varios fallos típicos que hemos ido arreglando sobre la marcha:

1. **El informe en PDF no se veía bien (texto cortado y columnas descolocadas)**
   * **Qué pasaba:** al exportar el PDF con nombres largos en `nombreHotel` o `nombreLugar`, el texto se salía de la celda o empujaba el resto de columnas; el enlace de `url_booking` se salía del margen; los saltos de página cortaban un día por la mitad; y en algunas pruebas las tildes, las eñes o el símbolo `€` salían como caracteres raros.
   * **Cómo lo arreglamos:** fijamos los anchos de columna y activamos el salto de línea automático dentro de cada celda, pusimos un texto corto clicable para el enlace en vez de soltar la URL entera, añadimos control de salto de página por día y forzamos la codificación **UTF-8** con una fuente compatible. Ahora el informe sale limpio y bien cuadrado.

2. **Dejaba crear viajes con fechas u horas sin sentido**
   * **Qué pasaba:** si metíamos a mano una `fecha_salida` anterior a la `fecha_llegada` (o un viaje de un solo día con la `hora_salida` antes que la `hora_llegada`), la app tiraba hacia delante igualmente.
   * **Cómo lo arreglamos:** añadimos una comprobación previa antes de guardar los datos del formulario para asegurar que `fecha_salida >= fecha_llegada` y, si coinciden en el mismo día, que `hora_salida > hora_llegada`, mostrando un mensaje claro al usuario.

---

### 6.3. Conclusiones

A pesar de no tener todavía la base de datos conectada, las pruebas manuales nos han servido para dejar la aplicación bien afinada: **todo funciona perfecto**. La navegación entre pantallas es fluida, las validaciones frenan los datos mal metidos, el orden de las actividades y el cálculo estimado del presupuesto cuadran bien, y el error del informe en PDF (que era lo que peor quedaba visualmente) está completamente resuelto y ahora se exporta claro y ordenado.

Además, haber cerrado antes el **ERD**, el **Modelo Relacional** y el **dominio de valores** nos ahorra muchos dolores de cabeza para la siguiente fase. Con la estructura de tablas, claves y reglas ya clara, el próximo paso consiste simplemente en levantar la BBDD en MySQL/MariaDB y enchufar las APIs de Google Maps, Google Places y Booking.com para cambiar los datos que ahora metemos a mano por datos reales, sin tener que rehacer la lógica de la app.

---
### Informes

#### Resumen y Fotos:
<img width="586" height="734" alt="744760926-526c70c2-156c-4cda-b511-5dfa0e1131d1" src="https://github.com/user-attachments/assets/bd39a468-756c-4f64-8d07-6cac64f959ee" />
<img width="1164" height="980" alt="745155983-cc5e1d6a-b5f3-4613-95ae-ff50855f61fc" src="https://github.com/user-attachments/assets/86cd03cc-37d7-4d79-9e12-733d70febe0d" />

#### Inicio:
<img width="1186" height="1046" alt="743363587-833355f3-f814-452c-a86e-77410f23ded1" src="https://github.com/user-attachments/assets/5fdb47eb-2a97-4f1a-8c36-8e06df47fb22" />
<img width="1196" height="1164" alt="743364079-c7ad9797-23bc-496e-8b2f-c012470ba364" src="https://github.com/user-attachments/assets/b1d0e7f0-9864-457a-9f6b-d395227434e5" />

#### Itinerario:

#### Mis Viajes:
<img width="1180" height="660" alt="image" src="https://github.com/user-attachments/assets/b5097290-688c-4177-9cce-98bbb6b03f7e" />

#### Nuevo Viaje y Alojamientos:
---

## Referencias
- [1] M. Cohn, *User Stories Applied: For Agile Software Development*. Boston, MA, EE. UU.: Addison-Wesley Professional, 2004.
- [2] Atlassian, «Scrum: Qué es, cómo funciona y cómo empezar», *Atlassian Agile Coach*. Disponible en: https://www.atlassian.com/es/agile/scrum
- [3] W. Acosta Lugo, *Teoría de la Generación de Informes y su Aplicación Práctica con JasperReports, Jaspersoft Studio y Java Swing en NetBeans*, y *SOW Sprint 4: Reporting y Analítica Visual*, Centro FP Superior Campus Cámara Comercio Sevilla, 2026.
- [4] Jaspersoft Community, *JasperReports Library (6.21.5) & Jaspersoft Studio Documentation*. Disponible en: https://community.jaspersoft.com/
- [5] Oracle Corporation, *The Java Tutorials: Concurrency in Swing*. Disponible en: https://docs.oracle.com/javase/tutorial/uiswing/concurrency/
- [6] Apache Maven Project, *Maven POM Reference – System Dependencies*. Disponible en: https://maven.apache.org/pom.html
