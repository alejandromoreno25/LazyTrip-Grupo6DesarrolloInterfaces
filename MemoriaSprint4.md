# SPRINT NÚMERO CUATRO – PROYECTO INTERMODULAR (LazyTrip)
**Módulo:** Desarrollo de Interfaces (0488) | **Temática:** Generación de Informes y Persistencia

---

## 1. Planificación y Gestión del Proyecto

### 1.1. Metodología de desarrollo empleada
Para mantener la coherencia técnica y organizativa de **LazyTrip**, en este cuarto sprint se continúa aplicando el enfoque metodológico híbrido (**Agile-Waterfall Hybrid**) [1], combinando la agilidad de **SCRUM** para la gestión del equipo y las entregas incrementales con el rigor secuencial de **Waterfall** para el diseño, compilación e integración de los informes y la base de datos [1], [2].

#### 1.1.1. Trabajo (SCRUM)
La organización y seguimiento de las tareas del Sprint 4 se gestionan mediante **GitHub Projects** (tablero Kanban), **GitHub Issues** y **Pull Requests** [2], [3]:
- **Roles y responsabilidades del equipo:**
  - **Product Owner (PO) & Diseñador UI/UX:** Define los requisitos funcionales de los informes (ej. resumen de itinerario, desglose de presupuesto), maqueta el diseño visual de las plantillas y valida los criterios de aceptación.
  - **Scrum Master:** Facilita el flujo de trabajo, elimina bloqueos técnicos (como desalineaciones de versiones en dependencias) y coordina la integración de los informes y la persistencia en la rama principal.
  - **Equipo de Desarrollo (Developers):**
    - *Frontend / UI & Report Design:* Diseño de plantillas `.jrxml` en Jaspersoft Studio y vistas/botones de exportación en la aplicación.
    - *Backend & Data Layer:* Implementación de la capa de servicio de generación de informes, orígenes de datos (`JRDataSource` / conexión) y conexión real con Firebase Firestore.
    - *DevOps & QA:* Gestión de dependencias (Maven / `pubspec.yaml`), pruebas unitarias y de integración, control de concurrencia y redacción de la documentación técnica.
- **Artefactos y eventos del Sprint:**
  - *Sprint Backlog:* Desglose de historias de usuario relativas a la generación de informes (itinerarios, gastos, listados) y migración de datos reales.
  - *Ceremonias:* Sprint Planning, Daily Scrums de sincronización entre diseño de informes y capa de datos, Sprint Review con demo en vivo y Sprint Retrospective.

#### 1.1.2. Desarrollo (Waterfall)
Cada informe y módulo de persistencia sigue cinco fases secuenciales obligatorias [4], [5]:
1. **Análisis de Requisitos:** Identificación del tipo de informe necesario (tabular, agrupado, transaccional o ejecutivo) y los datos requeridos.
2. **Diseño de Plantilla y Esquema de Datos:** Maquetación de bandas en Jaspersoft Studio (`.jrxml`) y definición de parámetros (`$P{}`), campos (`$F{}`) y variables (`$V{}`).
3. **Compilación e Implementación Modular:** Generación del binario `.jasper` (si aplica) y codificación de la capa de servicio desacoplada de la interfaz gráfica.
4. **Verificación y Pruebas de Concurrencia:** Validación de paginación, manejo de conjuntos vacíos (`No Data`), exportación a PDF/XLSX y ejecución asíncrona fuera del hilo principal de UI.
5. **Integración y Despliegue:** Fusión mediante Pull Request tras superar la *Definition of Done*.

---

## 2. Arquitectura y Ciclo de Vida de la Generación de Informes

*(Nota: Completar esta sección adaptando los fundamentos teóricos del documento guía del Sprint 4 al contexto de LazyTrip).*

### 2.1. Taxonomía de informes aplicados a LazyTrip
Describir qué tipos de informes se han implementado en la aplicación según su estructura:
- **Informe seleccionado 1 (ej. Itinerario detallado de viaje):** *(Indicar si es agrupado maestro-detalle por días, tabular, etc. y qué problema resuelve al usuario).*
- **Informe seleccionado 2 (ej. Resumen de presupuesto y gastos):** *(Indicar tipología, cálculos agregados y utilidad).*

### 2.2. Ciclo de vida documental (JasperReports)
Explicar cómo fluyen los datos en el proyecto a través de las cuatro fases estándar:
1. **Diseño de la plantilla (`.jrxml`):** Herramienta utilizada (Jaspersoft Studio versión `[X.XX.X]`) y ubicación en el proyecto (`[ruta/de/recursos/]`).
2. **Compilación (`.jasper`):** Estrategia seguida (compilación en tiempo de ejecución vs. archivo `.jasper` precompilado).
3. **Relleno / Filling (`JasperPrint`):** Qué origen de datos (`JRBeanCollectionDataSource`, conexión JDBC, JSON, etc.) y qué `Map<String, Object>` de parámetros se inyectan.
4. **Visualización y Exportación:** Formatos soportados (PDF, XLSX, etc.) y componente de previsualización empleado (`JasperViewer` / `JRViewer` / visor nativo).

---

## 3. Diseño de Plantillas en Jaspersoft Studio

### 3.1. Estructura de Bandas (Bands) y Maquetación
Detallar cómo se han distribuido los elementos visuales en las bandas del informe diseñado:

| Banda | Uso en el informe de LazyTrip | Elementos incluidos (`Static Text`, `Text Field`, gráficos, etc.) |
| :--- | :--- | :--- |
| **Title** | *(Ej. Portada con logotipo de LazyTrip, título del viaje y fecha de emisión)* | `[Completar]` |
| **Page Header** | *(Ej. Encabezado abreviado en páginas interiores)* | `[Completar]` |
| **Column Header** | *(Ej. Cabeceras de las columnas de actividades/gastos)* | `[Completar]` |
| **Group Header / Footer** | *(Ej. Agrupación por día de itinerario o categoría de gasto y subtotales)* | `[Completar]` |
| **Detail** | *(Ej. Filas iterativas con cada actividad, hora y coste)* | `[Completar]` |
| **Page Footer** | *(Ej. Numeración dinámica "Página X de Y")* | `[Completar]` |
| **Summary** | *(Ej. Coste total acumulado del viaje y resumen ejecutivo)* | `[Completar]` |
| **No Data** | *(Ej. Mensaje informativo cuando el viaje aún no tiene actividades/gastos)* | `[Completar]` |

### 3.2. Modelo de Datos: Parámetros, Campos y Variables
Documentar el contrato de datos entre la aplicación y el archivo `.jrxml`:

- **Parámetros (`$P{...}`):**
  - `$P{TITULO_INFORME}` (`java.lang.String`): `[Descripción]`
  - `$P{...}` (`[Tipo]`): `[Descripción]`
- **Campos (`$F{...}`):**
  - `$F{...}` (`[Tipo]`): `[Correspondencia con atributo del modelo / consulta]`
  - `$F{...}` (`[Tipo]`): `[Correspondencia con atributo del modelo / consulta]`
- **Variables (`$V{...}`):**
  - `$V{...}` (`[Tipo]`, Reset Type: `[Group/Report]`): `[Cálculo realizado, ej. suma de gastos]`

---

## 4. Implementación Técnica e Integración en la Aplicación

### 4.1. Configuración del Proyecto y Gestión de Recursos
- **Gestión de dependencias:** Especificar cómo se han configurado las librerías (`pom.xml` en Maven / `pubspec.yaml` / gestión de versiones alineadas).
- **Organización de carpetas:** Ruta exacta donde se alojan las plantillas `.jrxml`/`.jasper` y los recursos gráficos (logotipos) para asegurar su empaquetado portable.

### 4.2. Capa de Servicio Desacoplada
Explicar la arquitectura empleada para separar el diseño del informe de la interfaz de usuario (patrón MVC / Servicio):
- **Clase/Módulo responsable:** `[NombreDeLaClase, ej. GeneradorInformes.java]`
- **Métodos principales:**
  - `[metodo1(...)]`: `[Breve explicación de qué recibe y qué devuelve]`
  - `[metodo2(...)]`: `[Breve explicación de la exportación a PDF/Excel]`

### 4.3. Gestión de Concurrencia y Rendimiento (Prevención de Bloqueos de UI)
Justificar cómo se ha evitado el bloqueo del hilo principal de la interfaz gráfica (EDT en Java Swing / hilo principal en Flutter) durante la compilación, relleno y exportación del informe:
- **Mecanismo utilizado:** *(Ej. `SwingWorker` con `doInBackground()` y `done()`, o `async`/`await` con indicadores de carga)*.
- **Gestión de errores y cierre seguro:** *(Ej. Uso de `JasperViewer.viewReport(informe, false)` para evitar el cierre abrupto de la app con `System.exit(0)`, captura de excepciones y mensajes al usuario)*.

---

## 5. Evolución de la Persistencia e Integración de Datos Reales

*(Nota: Completar según el avance realizado en este sprint respecto a la conexión con Firebase Firestore o la base de datos utilizada para alimentar la app y los informes).*

### 5.1. Conexión con Base de Datos / Servicios
- **Estado de la integración:** `[Describir qué datos dejan de ser mock/JSON para ser persistentes en Firebase Firestore o BD relacional]`.
- **Adaptadores / Repositorios actualizados:** `[Listar repositorios implementados o modificados]`.

### 5.2. Reglas de Seguridad y Persistencia Offline
- `[Detallar ajustes en firestore.rules, manejo de sesiones reales o caché offline si aplica]`.

---

## 6. Pruebas, Errores Frecuentes Resueltos y Conclusiones

### 6.1. Batería de Pruebas y Validación QA
| Caso de Prueba / Fichero | Qué comprueba | Estado |
| :--- | :--- | :--- |
| `[Ej. Prueba carga plantilla]` | `[Verifica que getResourceAsStream encuentra el .jrxml sin NullPointerException]` | `[OK / Pendiente]` |
| `[Ej. Prueba conjunto vacío]` | `[Verifica que se renderiza la banda No Data si no hay registros]` | `[OK / Pendiente]` |
| `[Ej. Prueba concurrencia UI]` | `[Verifica que la ventana no se congela durante la exportación a PDF]` | `[OK / Pendiente]` |
| `[Añadir más pruebas...]` | `[...]` | `[...]` |

### 6.2. Dificultades Encontradas y Soluciones Aplicadas
- **Incidencia 1:** *(Ej. Desalineación de versiones entre Jaspersoft Studio y la dependencia en el proyecto / fuentes en PDF).*
  - **Solución:** `[Explicar cómo se resolvió]`.
- **Incidencia 2:** `[Describir otra dificultad técnica del sprint]`.
  - **Solución:** `[Explicar cómo se resolvió]`.

### 6.3. Próximos Pasos
- `[Tarea pendiente o mejora planificada para el siguiente sprint]`
- `[Tarea pendiente o mejora planificada para el siguiente sprint]`

---

## Referencias
- [1] Atlassian, «Scrum: Qué es, cómo funciona y cómo empezar», *Atlassian Agile Coach*. [En línea]. Disponible en: https://www.atlassian.com/es/agile/scrum
- [2] W. Acosta Lugo, *Teoría de la Generación de Informes y su Aplicación Práctica con JasperReports, Jaspersoft Studio y Java Swing en NetBeans*, Centro FP Superior Campus Cámara Comercio Sevilla, 2026.
- [3] Jaspersoft Community, *JasperReports Library & Jaspersoft Studio Documentation*. [En línea]. Disponible en: https://community.jaspersoft.com/
- [4] Oracle Corporation, *The Java Tutorials: Concurrency in Swing*. [En línea]. Disponible en: https://docs.oracle.com/javase/tutorial/uiswing/concurrency/
- `[Añadir aquí las referencias adicionales utilizadas durante el Sprint 4 (Firebase, Flutter, etc.)]`
