# SPRINT NÚMERO CUATRO – PROYECTO INTERMODULAR (LazyTrip)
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
| **Invitado (Usuario estándar)** | Perfil habitual de los usuarios que utilizan la aplicación en su flujo normal. | **Descarga directa:** Únicamente el **informe de Resumen de viaje** (`resumen.jrxml`), disponible de forma inmediata mediante el botón `BotonDescargaInforme` en `VistaResumen`. <br>**Bajo solicitud:** El resto de informes de la aplicación deberán solicitarse previamente al equipo de soporte / administrador para su entrega[cite: 3]. |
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
* **Persistencia de sesión (HU-4.2):** Se ha definido e implementado el criterio de persistencia de sesión activa en la pantalla de Login para mantener autenticado al usuario al reabrir la aplicación.
* **Configuración económica y Cloud Firestore (HU-4.4 / HU-06):** La validación del presupuesto máximo (> 0,00 €) y el estilo de viaje en el Paso 2 guardan los valores en borrador o en **Cloud Firestore (`viajes`)**, preparando la estructura de datos real que alimentará los filtros e informes de alojamientos, itinerario y resumen.

---

## 6. Pruebas, Errores Frecuentes Resueltos y Conclusiones

### 6.1. Problemas encontrados y soluciones aplicadas
1. **Conflicto de versiones JDK (`UnsupportedClassVersionError: 69.0 vs 65.0`):**
   * *Causa:* La librería externa `LibreriaComponentesDAM` fue compilada con Java 25 mientras que `LazyTripAplicacion` ejecuta sobre Java 21 (release 17).
   * *Solución:* Integración directa de `BotonDescargaInforme.java` en `src/main/java/main/componentes/` y limpieza de `pom.xml`.
2. **Aviso de NetBeans en dependencias `<scope>system</scope>`:**
   * *Causa:* Durante la migración de Ant a Maven (Parte 2), el IDE mostró una advertencia al referenciar `.jar` locales dentro de `lib/`.
   * *Solución:* Se comprobó que no es un error de compilación y que el proyecto resuelve las clases y compila correctamente (`BUILD SUCCESS`).
3. **Ausencia de clase `main` tras la migración a Maven:**
   * *Causa:* Al copiar el código de Ant a `src/main/java`, el proyecto Maven carecía de un punto de entrada ejecutables configurado.
   * *Solución:* Creación de la clase `main` principal para ejecutar la aplicación desde NetBeans (*Run*).

### 6.2. Pruebas y Verificación Final
* **Compilación (`Clean and Build`):** Verificada sobre JDK 21 (release 17) con resultado `BUILD SUCCESS`, sin errores de bytecode ni dependencias faltantes.
* **Prueba funcional de `BotonDescargaInforme` en `VistaResumen`:** Al pulsar **Descargar PDF**, el selector `JFileChooser` propone `Resumen_Viaje_LazyTrip.pdf`, compila `/reportes/resumen.jrxml`, genera el archivo PDF en la ruta seleccionada por el usuario y muestra el mensaje de confirmación final.

### 6.3. Checklist DoD del Sprint 4
| Dimensión | Estado | Evidencia principal |
| :--- | :--- | :--- |
| **Diseño `.jrxml`** | Completado | Plantillas creadas en Jaspersoft Studio para cada pestaña de la app. |
| **Datos y Lógica** | Completado | Parámetros (`$P{}`), variables (`$V{}`) y gráficos en HU-4.3.1, HU-4.8 y HU-4.9. |
| **Portabilidad** | Completado | Carga mediante `getResourceAsStream()` en `src/main/resources/reportes/` sin rutas locales. |
| **Integración UI** | Completado | Visor `JRViewer` y componente `BotonDescargaInforme` operativo con exportación PDF. |
| **Casos Límite** | Completado | Controlado mediante `When No Data Type` y `JREmptyDataSource` en pruebas. |
| **Git & Docs** | Completado | Issues cerrados en `Done` en `ProyectoDI/InterfacesGraficas` y memoria documentada. |


### Informes

#### Resumen y Fotos:
<img width="586" height="734" alt="744760926-526c70c2-156c-4cda-b511-5dfa0e1131d1" src="https://github.com/user-attachments/assets/bd39a468-756c-4f64-8d07-6cac64f959ee" />
<img width="1164" height="980" alt="745155983-cc5e1d6a-b5f3-4613-95ae-ff50855f61fc" src="https://github.com/user-attachments/assets/86cd03cc-37d7-4d79-9e12-733d70febe0d" />

#### Inicio:
<img width="1186" height="1046" alt="743363587-833355f3-f814-452c-a86e-77410f23ded1" src="https://github.com/user-attachments/assets/5fdb47eb-2a97-4f1a-8c36-8e06df47fb22" />
<img width="1196" height="1164" alt="743364079-c7ad9797-23bc-496e-8b2f-c012470ba364" src="https://github.com/user-attachments/assets/b1d0e7f0-9864-457a-9f6b-d395227434e5" />

#### Itinerario:

#### Mis Viajes:

#### Nuevo Viaje y Alojamientos:
---

## Referencias
- [1] M. Cohn, *User Stories Applied: For Agile Software Development*. Boston, MA, EE. UU.: Addison-Wesley Professional, 2004.
- [2] Atlassian, «Scrum: Qué es, cómo funciona y cómo empezar», *Atlassian Agile Coach*. Disponible en: https://www.atlassian.com/es/agile/scrum
- [3] W. Acosta Lugo, *Teoría de la Generación de Informes y su Aplicación Práctica con JasperReports, Jaspersoft Studio y Java Swing en NetBeans*, y *SOW Sprint 4: Reporting y Analítica Visual*, Centro FP Superior Campus Cámara Comercio Sevilla, 2026.
- [4] Jaspersoft Community, *JasperReports Library (6.21.5) & Jaspersoft Studio Documentation*. Disponible en: https://community.jaspersoft.com/
- [5] Oracle Corporation, *The Java Tutorials: Concurrency in Swing*. Disponible en: https://docs.oracle.com/javase/tutorial/uiswing/concurrency/
- [6] Apache Maven Project, *Maven POM Reference – System Dependencies*. Disponible en: https://maven.apache.org/pom.html
