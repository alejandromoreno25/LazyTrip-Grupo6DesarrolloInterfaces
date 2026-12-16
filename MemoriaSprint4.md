# SPRINT NÚMERO CUATRO - PROYECTO INTERMODULAR (LAZYTRIP)

**Análisis de Requisitos, Diseño de la Solución y Desarrollo de Informes**

## Datos Identificativos y Metadatos del Proyecto

* **Nombre del Proyecto Software:** LazyTrip
* **Ciclo Formativo y Grupo:** 2.º DAM
* **Convocatoria / Año Académico:** 2026 / 2027
* **Periodo de Ejecución del Sprint 4:** 02/12/2026 al 18/12/2026
* **Fecha de Defensa:** 21/12/2026
* **Repositorio Central de Código:** `[URL del repositorio en GitHub]`
* **Tablero Ágil (Sprint Board):** `[URL de GitHub Projects]`
* **Tag de Entrega:** `v0.4.0`

---

## 0. Planificación y Gestión del Proyecto (Metodología Híbrida)

*(Nota: Resumir brevemente cómo aplicáis vuestra metodología híbrida Agile-Waterfall en este Sprint 4: cadencia de sesiones presenciales lunes y miércoles, flujo de trabajo mediante GitHub Projects, Issues y Pull Requests hacia `develop` antes de etiquetar `v0.4.0`, y reparto de responsabilidades según la Matriz RACI del SOW).*

### 0.1. Organización del Equipo y Matriz RACI

| Paquete de Trabajo / Entregable Técnico | Product Owner (PO) | Scrum Master (SM) | Backend & Data Lead | DevOps & QA |
| :--- | :---: | :---: | :---: | :---: |
| Perfiles, Requisitos (RF/RNF), Reglas de Negocio y Priorización MoSCoW | **A** *(Nombre)* | **C** *(Nombre)* | **C** *(Nombre)* | **I** *(Nombre)* |
| Historias de Usuario / Casos de Uso y Diagrama UML | **R** *(Nombre)* | **C** *(Nombre)* | **I** *(Nombre)* | **C** *(Nombre)* |
| Visión General, Arquitectura Software y Comunicación entre Componentes | **C** *(Nombre)* | **R** *(Nombre)* | **R** *(Nombre)* | **C** *(Nombre)* |
| Diseño de Base de Datos (E/R, Lógico, Físico DDL y Diccionario) | **I** *(Nombre)* | **C** *(Nombre)* | **R** *(Nombre)* | **C** *(Nombre)* |
| Diseño de Seguridad (RBAC, RGPD, Validaciones) e Integraciones/APIs | **I** *(Nombre)* | **C** *(Nombre)* | **R** *(Nombre)* | **A** *(Nombre)* |
| Matriz de Trazabilidad, Revisión de Calidad (DoD) y Cierre del SOW | **C** *(Nombre)* | **R** *(Nombre)* | **I** *(Nombre)* | **R** *(Nombre)* |

*(Leyenda: **R** = Responsible, **A** = Accountable, **C** = Consulted, **I** = Informed)*

---

## 1. Análisis de Requisitos

En este Sprint 4 damos el salto desde la planificación operativa y prototipado hacia la ingeniería formal de **LazyTrip**, fijando con precisión qué tiene que hacer el sistema y bajo qué restricciones antes de consolidar la lógica de negocio y la base de datos en producción.

### 1.1. Identificación de Usuarios y Perfiles

A continuación se mapean todos los actores humanos y sistemas externos que interactuarán con **LazyTrip**, definiendo su nivel de acceso y objetivos principales:

| ID Perfil | Nombre del Perfil / Actor | Tipo | Descripción y Objetivos Principales | Nivel de Privilegios / Alcance |
| :--- | :--- | :--- | :--- | :--- |
| **USR-01** | Usuario Invitado (Guest) | Humano | Consulta información pública de la aplicación y puede iniciar el proceso de registro de cuenta. | Solo lectura en recursos públicos y alta de registro. |
| **USR-02** | Viajero Registrado | Humano | Crea y gestiona sus viajes, define presupuestos, consulta alojamientos e itinerarios diarios, añade actividades y sube fotos de recuerdo. | Lectura y escritura limitada a sus propios viajes o viajes compartidos (`memberIds`). |
| **USR-03** | Administrador / Gestor | Humano | Administra el catálogo de destinos, modera contenidos y supervisa el funcionamiento general del sistema. | Control total (CRUD completo y configuración). |
| **SYS-01** | `[Servicio Externo / API Destinos-Alojamientos / Auth]` | Sistema | Intercambia datos de itinerarios, alojamientos o autenticación federada con la aplicación. | Acceso restringido mediante clave API o token autenticado. |

### 1.2. Requisitos Funcionales

Los requisitos funcionales describen de forma atómica y verificable los servicios y operaciones concretas que ofrecerá **LazyTrip**:

| ID | Módulo / Área | Descripción del Requisito Funcional | Perfil(es) | Criterio de Verificación |
| :--- | :--- | :--- | :--- | :--- |
| **RF-01** | Acceso | El sistema permitirá el registro de nuevos usuarios mediante nombre, correo electrónico único y contraseña válida. | USR-01 | Creación efectiva de la cuenta y acceso inmediato a la app. |
| **RF-02** | Acceso | El sistema permitirá iniciar sesión validando credenciales y mantener la sesión iniciada al reabrir la aplicación. | USR-02, USR-03 | Persistencia de token/sesión activa tras reiniciar la app. |
| **RF-03** | Acceso | El sistema permitirá cerrar sesión revocando las credenciales locales activas. | USR-02, USR-03 | Redirección a pantalla de login y limpieza de sesión. |
| **RF-04** | Gestión de Viajes | `[Definir requisito de selección de destino al crear viaje]` | USR-02 | `[Criterio de verificación]` |
| **RF-05** | Gestión de Viajes | `[Definir requisito de selección de fechas y horas de llegada/salida]` | USR-02 | `[Criterio de verificación]` |
| **RF-06** | Gestión de Viajes | `[Definir requisito de indicación del número de viajeros]` | USR-02 | `[Criterio de verificación]` |
| **RF-07** | Presupuesto | `[Definir requisito de configuración de presupuesto máximo por persona y estilo de viaje]` | USR-02 | `[Criterio de verificación]` |
| **RF-08** | Alojamientos | `[Definir requisito de filtrado y consulta de alojamientos por presupuesto y accesibilidad]` | USR-02 | `[Criterio de verificación]` |
| **RF-09** | Itinerarios | `[Definir requisito de consulta del plan diario con horas, precios y total del día]` | USR-02 | `[Criterio de verificación]` |
| **RF-10** | Itinerarios | `[Definir requisito de consulta de restaurantes cercanos por día]` | USR-02 | `[Criterio de verificación]` |
| **RF-11** | Actividades | `[Definir requisito de añadir sugerencias de actividades a un día del itinerario]` | USR-02 | `[Criterio de verificación]` |
| **RF-12** | Actividades | `[Definir requisito de cálculo automático de hora y prevención de duplicados al añadir actividad]` | USR-02 | `[Criterio de verificación]` |
| **RF-13** | Gestión de Viajes | `[Definir requisito de listado de viajes del usuario]` | USR-02 | `[Criterio de verificación]` |
| **RF-14** | Gestión de Viajes | `[Definir requisito de edición de viajes existentes]` | USR-02 | `[Criterio de verificación]` |
| **RF-15** | Gestión de Viajes | `[Definir requisito de borrado de viajes con confirmación previa]` | USR-02 | `[Criterio de verificación]` |
| **RF-16** | Galería / Recuerdos | `[Definir requisito de subida y visualización de fotos asociadas a cada día del viaje]` | USR-02 | `[Criterio de verificación]` |
| **RF-17** | Resiliencia / Red | `[Definir requisito de gestión controlada de fallos de API con opción de reintento]` | USR-02 | `[Criterio de verificación]` |

### 1.3. Requisitos No Funcionales

Atributos de calidad medibles exigidos para garantizar el rendimiento, seguridad y usabilidad de **LazyTrip**:

| ID | Categoría | Descripción del Requisito No Funcional | Métrica / Umbral Objetivo | Método de Comprobación |
| :--- | :--- | :--- | :--- | :--- |
| **RNF-01** | Rendimiento | Tiempo de respuesta en operaciones críticas de consulta y guardado bajo carga normal sin bloquear la interfaz. | $\le 300\text{ ms}$ (percentil 95); ejecución asíncrona. | DevTools / Perfilado de rendimiento y pruebas de carga. |
| **RNF-02** | Seguridad | Cifrado en tránsito de todas las comunicaciones y almacenamiento seguro de contraseñas (nunca en texto plano). | HTTPS/TLS 1.2+ obligatorio; hash seguro (`bcrypt` / `Argon2` / Auth gestionado). | Auditoría de cabeceras, reglas de seguridad y revisión de BD. |
| **RNF-03** | Usabilidad y Accesibilidad | Interfaz responsive adaptada a distintas resoluciones y conforme a pautas de accesibilidad. | Conformidad WCAG 2.1 nivel AA; Lighthouse $\ge 90$. | Auditoría WAVE / Chrome Lighthouse y pruebas visuales. |
| **RNF-04** | Compatibilidad | Funcionamiento consistente en las plataformas objetivo y navegadores principales. | `[Especificar versiones Android/iOS y navegadores soportados]` | Matriz de pruebas cross-platform y cross-browser. |
| **RNF-05** | Mantenibilidad | Código modular, documentado y sujeto a control de versiones con revisión por pares. | 100% de cambios integrados vía Pull Request aprobado. | Historial de GitHub, linters y ejecución de tests. |

### 1.4. Reglas de Negocio

Políticas, cálculos, límites y restricciones del dominio de **LazyTrip**:

| ID | Nombre de la Regla | Descripción Exacta de la Restricción / Política | Requisitos Asociados |
| :--- | :--- | :--- | :--- |
| **RN-01** | Unicidad de cuenta | No pueden existir dos cuentas activas con la misma dirección de correo electrónico. | RF-01 |
| **RN-02** | Formato de credenciales | `[Especificar longitud mínima de contraseña y formato válido de correo electrónico]` | RF-01 |
| **RN-03** | Destino obligatorio | Todo viaje debe tener un destino válido seleccionado antes de continuar. | RF-04 |
| **RN-04** | Coherencia temporal del viaje | La fecha/hora de llegada no puede ser anterior al día actual y la salida debe ser estrictamente posterior a la llegada. | RF-05 |
| **RN-05** | Número mínimo de viajeros | Todo viaje debe contar con al menos 1 viajero asignado. | RF-06 |
| **RN-06** | Presupuesto positivo | El presupuesto máximo por persona debe ser estrictamente mayor que $0\text{ €}$. | RF-07 |
| **RN-07** | Filtrado de alojamientos | Los resultados mostrados deben respetar simultáneamente el límite de presupuesto y el filtro de accesibilidad cuando esté activo. | RF-08 |
| **RN-08** | Cálculo de coste diario | El coste total de cada día del itinerario corresponde a la suma de los precios de todas sus actividades asignadas. | RF-09 |
| **RN-09** | Asignación horaria y no duplicidad | Al añadir una sugerencia a un día, se programa automáticamente 2 horas después de la última actividad existente y no se permite duplicar una misma actividad en el mismo día. | RF-11, RF-12 |
| **RN-10** | Confirmación de borrado | La eliminación de un viaje requiere confirmación explícita del usuario antes de ejecutarse. | RF-15 |
| **RN-11** | Propiedad de recursos | Cada usuario solo puede visualizar, editar o eliminar sus propios viajes (o aquellos en los que participe). | RF-13, RF-14, RF-15 |
| **RN-12** | Límite de fotos por día | Cada día del viaje admite un máximo de 20 fotografías subidas. | RF-16 |
| **RN-13** | Preservación de estado ante error | Si falla la validación de un formulario, el sistema conserva los datos introducidos por el usuario. | RF-04, RF-05, RF-06 |

### 1.5. Casos de uso o historias de usuario

Para modelar la interacción funcional de **LazyTrip**, se ha elaborado el Diagrama de Casos de Uso UML (versionado en `/docs/diagrams/`) junto con el catálogo detallado de Historias de Usuario (HU). Todas las historias han sido definidas siguiendo los criterios **INVEST** (*Independiente, Negociable, Valiosa, Estimable, Pequeña y Comprobable*) y especifican sus criterios de aceptación mediante el lenguaje estructurado **Gherkin** (*Dado / Cuando / Entonces*).

#### Diagrama de Casos de Uso UML

![Diagrama de Casos de Uso - LazyTrip](./docs/diagrams/casos_de_uso.png)
*(Nota: Asegúrate de guardar el diagrama exportado en SVG o PNG en `/docs/diagrams/` y actualizar el nombre del archivo si es necesario).*

---

#### Catálogo de Historias de Usuario

##### HU-01 — Registrarme
* **Descripción:** Como invitado, quiero crear una cuenta, para guardar mis viajes.
* **Criterios de Aceptación:**
  * **Escenario 1 (Camino feliz):** **Dado** que estoy en el registro, **cuando** pongo nombre, un correo nuevo y una contraseña válida, **entonces** se crea la cuenta y entro en la app.
  * **Escenario 2 (Error / Borde):** **Dado** que el correo ya está registrado, **cuando** intento usarlo, **entonces** veo «Ya existe una cuenta con este correo» y no se crea.
* **Requisitos vinculados:** `RF-01`, `RN-01`, `RN-02`.

##### HU-02 — Iniciar sesión
* **Descripción:** Como viajero, quiero iniciar sesión y que la app me recuerde, para no escribir la contraseña cada vez.
* **Criterios de Aceptación:**
  * **Escenario 1 (Camino feliz):** **Dado** que tengo cuenta, **cuando** pongo mis datos correctos, **entonces** entro y al reabrir la app sigo dentro.
  * **Escenario 2 (Error / Borde):** **Dado** que me equivoco de contraseña, **cuando** pulso «Entrar», **entonces** veo «Correo o contraseña incorrectos».
* **Requisitos vinculados:** `RF-02`, `RF-03`.

##### HU-03 — Crear un viaje
* **Descripción:** Como viajero, quiero indicar destino, fechas y viajeros, para que la app prepare mi viaje.
* **Criterios de Aceptación:**
  * **Escenario 1 (Camino feliz):** **Dado** que estoy en el Paso 1, **cuando** relleno todo bien y pulso «Continuar», **entonces** paso al Paso 2.
  * **Escenario 2 (Error / Borde):** **Dado** que la salida es anterior a la llegada, **cuando** pulso «Continuar», **entonces** veo el error y no avanzo, sin perder los datos.
* **Requisitos vinculados:** `RF-04`, `RF-05`, `RF-06`, `RN-03`, `RN-04`, `RN-05`, `RN-13`.

##### HU-04 — Indicar mi presupuesto
* **Descripción:** Como viajera con poco dinero, quiero poner un máximo por persona, para que todo se ajuste a lo que puedo pagar.
* **Criterios de Aceptación:**
  * **Escenario 1 (Camino feliz):** **Dado** que estoy en el Paso 2, **cuando** pongo 300 € y un estilo, **entonces** se guardan en el viaje.
  * **Escenario 2 (Error / Borde):** **Dado** que dejo el presupuesto en 0 €, **cuando** pulso «Continuar», **entonces** veo un error y no avanzo.
* **Requisitos vinculados:** `RF-07`, `RN-06`.

##### HU-05 — Ver alojamientos dentro de mi presupuesto
* **Descripción:** Como viajera con movilidad reducida, quiero ver alojamientos accesibles que pueda pagar, para no perder tiempo con los que no me sirven.
* **Criterios de Aceptación:**
  * **Escenario 1 (Camino feliz):** **Dado** que mi presupuesto es 400 €, **cuando** activo «Accesible», **entonces** solo veo alojamientos accesibles de 400 € o menos.
  * **Escenario 2 (Error / Borde):** **Dado** que no hay ninguno en mi presupuesto, **cuando** abro «Alojamientos», **entonces** veo un aviso para cambiar el presupuesto o las fechas.
* **Requisitos vinculados:** `RF-08`, `RN-07`.

##### HU-06 — Consultar mi itinerario
* **Descripción:** Como viajero con poco tiempo, quiero un plan para cada día con horas y precios, para no tener que organizarlo yo.
* **Criterios de Aceptación:**
  * **Escenario 1 (Camino feliz):** **Dado** que tengo un viaje de 3 días, **cuando** toco «DÍA 2», **entonces** veo sus actividades, el total del día y restaurantes cercanos.
  * **Escenario 2 (Error / Borde):** **Dado** que la API no responde, **cuando** abro el itinerario, **entonces** veo un error con «Reintentar» y la app no se cierra.
* **Requisitos vinculados:** `RF-09`, `RF-10`, `RF-17`, `RN-08`.

##### HU-07 — Añadir una actividad
* **Descripción:** Como viajero, quiero añadir sugerencias a un día, para adaptar el plan a mis gustos.
* **Criterios de Aceptación:**
  * **Escenario 1 (Camino feliz):** **Dado** que la última actividad es a las 16:00, **cuando** añado una sugerencia, **entonces** se coloca a las 18:00.
  * **Escenario 2 (Error / Borde):** **Dado** que ya la he añadido, **cuando** lo intento otra vez, **entonces** no se duplica.
* **Requisitos vinculados:** `RF-11`, `RF-12`, `RN-09`.

##### HU-08 — Gestionar mis viajes
* **Descripción:** Como viajero, quiero ver, editar y borrar mis viajes, para tenerlos al día.
* **Criterios de Aceptación:**
  * **Escenario 1 (Camino feliz):** **Dado** que tengo dos viajes, **cuando** borro uno y confirmo, **entonces** desaparece de la lista.
  * **Escenario 2 (Error / Borde):** **Dado** que voy a borrar un viaje, **cuando** pulso «Cancelar», **entonces** no se borra.
* **Requisitos vinculados:** `RF-13`, `RF-14`, `RF-15`, `RN-10`, `RN-11`.

##### HU-09 — Guardar fotos del viaje
* **Descripción:** Como viajero, quiero subir fotos a cada día, para tener mis recuerdos ordenados.
* **Criterios de Aceptación:**
  * **Escenario 1 (Camino feliz):** **Dado** que estoy en el día 2, **cuando** subo una foto, **entonces** aparece en ese día.
  * **Escenario 2 (Error / Borde):** **Dado** que el día ya tiene 20 fotos, **cuando** subo otra, **entonces** veo que he llegado al máximo.
* **Requisitos vinculados:** `RF-16`, `RN-12`.

### 1.6. Priorización de Requisitos (MoSCoW)

Clasificación estratégica del alcance para garantizar la entrega del MVP antes de la Formación Dual (22/02/2027):

| ID Requisito / HU | Prioridad MoSCoW | Valor de Negocio (1-5) | Esfuerzo / Complejidad (1-5) | Sprint Objetivo | Justificación |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **RF-01 / HU-01** | **Must** | 5 | 2 | Sprint 5 | Requisito habilitador para identificar al viajero y proteger sus datos. |
| **RF-02, RF-03 / HU-02** | **Must** | 5 | 2 | Sprint 5 | Indispensable para mantener la sesión y aislar viajes por usuario. |
| **RF-04 a RF-06 / HU-03** | **Must** | 5 | 3 | Sprint 5 | Núcleo funcional del flujo de creación de viajes. |
| **RF-07 / HU-04** | **Must** | 5 | 2 | Sprint 5 | Necesario para personalizar recomendaciones según presupuesto. |
| **RF-08 / HU-05** | **Should** | 4 | 3 | Sprint 5 / 6 | Aporta alto valor de filtrado y accesibilidad al viajero. |
| **RF-09, RF-10, RF-17 / HU-06** | **Must** | 5 | 4 | Sprint 5 | Entrega el valor principal de planificación automática del viaje. |
| **RF-11, RF-12 / HU-07** | **Should** | 4 | 3 | Sprint 6 | Permite personalizar el itinerario generado. |
| **RF-13 a RF-15 / HU-08** | **Must** | 5 | 2 | Sprint 5 | Gestión básica CRUD del historial de viajes del usuario. |
| **RF-16 / HU-09** | **Could** | 3 | 3 | Sprint 6 | Funcionalidad complementaria de galería de recuerdos. |
| `[RF-XX / HU-XX]` | **Won't** | `[1-5]` | `[1-5]` | Fuera de alcance | `[Justificación para evitar scope creep]` |

### 1.7. Matriz de Trazabilidad de Requisitos

| ID Req. | Tipo | ID HU/CU | Regla de Negocio | Componente / Módulo | Entidad BD / Endpoint | Caso de Prueba Previsto |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **RF-01** | Funcional | HU-01 | RN-01, RN-02 | `AuthModule / AuthRepository` | `users` / Registro | `CP-01` (Registro válido y correo duplicado) |
| **RF-02, RF-03** | Funcional | HU-02 | \- | `AuthModule / AuthProvider` | `users` / Login-Logout | `CP-02` (Login válido, erróneo y persistencia) |
| **RF-04 a RF-06** | Funcional | HU-03 | RN-03, RN-04, RN-05, RN-13 | `TripModule / ViajeProvider` | `trips` / Alta Viaje | `CP-03` (Validación fechas, destino y viajeros) |
| **RF-07** | Funcional | HU-04 | RN-06 | `BudgetModule / ViajeProvider` | `trips` / Presupuesto | `CP-04` (Presupuesto válido vs $0\text{ €}$) |
| **RF-08** | Funcional | HU-05 | RN-07 | `AccommodationModule` | `accommodations` / Filtro | `CP-05` (Filtro accesible y tope presupuesto) |
| **RF-09, RF-10, RF-17** | Funcional | HU-06 | RN-08 | `ItineraryModule / ItinerarioProvider` | `itinerary_days` / Consulta | `CP-06` (Total diario, restaurantes y fallback API) |
| **RF-11, RF-12** | Funcional | HU-07 | RN-09 | `ItineraryModule / ItinerarioProvider` | `activities` / Añadir | `CP-07` (Cálculo +2h y bloqueo duplicados) |
| **RF-13 a RF-15** | Funcional | HU-08 | RN-10, RN-11 | `TripModule / ViajeProvider` | `trips` / Listado-Edición-Borrado | `CP-08` (Confirmación y cancelación de borrado) |
| **RF-16** | Funcional | HU-09 | RN-12 | `GalleryModule / StorageRepo` | `day_photos` / Subida | `CP-09` (Subida válida y límite máximo 20 fotos) |
| **RNF-02** | No Funcional | HU-01, HU-02 | \- | `SecurityRules / Auth` | Reglas acceso y TLS | `CP-SEG-01` (Verificación permisos y cifrado) |

---

## 2. Diseño de la Solución

*(Nota: Todos los diagramas de este bloque deben estar en alta calidad SVG/PNG y versionados en `/docs/architecture/`).*

### 2.1. Visión General de la Arquitectura

* **Diagrama de Contexto y Contenedores (Modelo C4):**
  `![Diagrama de Arquitectura C4](./docs/architecture/arquitectura_c4.png)`

Desglose de las capas del ecosistema **LazyTrip**:

* **Capa de presentación (Cliente):** `[Describir cliente Flutter móvil/web y escritorio Java Swing, widgets reutilizables lazytrip_widgets y gestión de estado reactivo]`.
* **Capa de aplicación (Lógica / Servicios):** `[Describir capa de Providers, Validators, Services/Controllers o API intermedia]`.
* **Capa de persistencia:** `[Describir motor de base de datos elegido —SQL/NoSQL—, almacenamiento de imágenes y caché offline]`.
* **Entorno de ejecución y despliegue:** `[Describir contenedores Docker / Docker Compose, emuladores, servicios cloud o entorno destino]`.

### 2.2. Arquitectura Software

#### 2.2.1. Patrón Arquitectónico Utilizado

* **Patrón elegido:** `[Ej. Arquitectura en Capas desacoplada (UI -> Provider/Controller -> Service/Validator -> Repository -> Datasource) / Cliente-Servidor REST]`.
* **Justificación técnica:**
  * *Adecuación al equipo y plazos:* `[Explicar cómo permite trabajar en paralelo entre Frontend, Backend/Datos y QA sin bloqueos]`.
  * *Separación de responsabilidades:* `[Explicar cómo la interfaz no conoce el origen de los datos y cómo los repositorios aíslan la persistencia]`.

#### 2.2.2. Componentes y Módulos

Correspondencia entre los módulos lógicos y la estructura de carpetas del repositorio:

| Capa | Componente / Módulo | Ruta en Repositorio | Responsabilidad Principal | Dependencias Internas |
| :--- | :--- | :--- | :--- | :--- |
| **Presentación** | Screens & Widgets | `lib/screens/`, `lazytrip_widgets/` | Renderizado declarativo de vistas, captura de eventos de usuario y visualización de estados. | Providers |
| **Estado / Control** | Providers / Controllers | `lib/data/providers/` | Gestión del estado de pantalla, coordinación de flujos asíncronos y notificación reactiva a la UI. | Validators, Repositories |
| **Negocio** | Validators & Services | `lib/data/validators/` | Aplicación de reglas de negocio (`RN-XX`), saneamiento y validación previa a persistencia. | Models |
| **Datos** | Repositories & Models | `lib/data/repositories/`, `lib/data/models/` | Abstracción del acceso a datos, mapeo de entidades y comunicación con la base de datos/API. | SGBD / SDK Cliente |

#### 2.2.3. Comunicación entre Componentes

* **Protocolos y formatos:** `[Especificar protocolo HTTPS/REST o SDK sobre TLS, intercambio en JSON UTF-8, manejo de Futures/Streams]`.
* **Convenciones de rutas / operaciones y códigos de estado:** `[Detallar endpoints /api/v1/... y verbos GET, POST, PUT/PATCH, DELETE con códigos 200, 201, 204, 400, 401, 403, 404, 409, 500, o contratos de métodos del repositorio]`.
* **Flujos petición-respuesta (Diagramas de Secuencia UML):**
  1. *Flujo crítico 1 (Autenticación / Inicio de sesión):*
     `![Diagrama de Secuencia - Autenticación](./docs/architecture/secuencia_auth.png)`
  2. *Flujo crítico 2 (Operación transaccional principal - Creación/Guardado de Viaje):*
     `![Diagrama de Secuencia - Creación de Viaje](./docs/architecture/secuencia_viaje.png)`

### 2.3. Diseño de la Base de Datos

#### 2.3.1. Modelo Conceptual

*(Incluir el Diagrama Entidad-Relación (E/R) si es SQL o el Árbol Jerárquico de Documentos si es NoSQL, indicando entidades, atributos clave y cardinalidades `1:1`, `1:N`, `N:M`).*
`![Modelo Conceptual E/R](./docs/architecture/modelo_conceptual.png)`

#### 2.3.2. Modelo Lógico

*(Si es relacional: esquema normalizado hasta 3FN detallando PK, FK, tablas intermedias para `N:M` y reglas `ON DELETE RESTRICT / CASCADE / SET NULL`. Si incorpora NoSQL: diseño de colecciones/subcolecciones y justificación según patrón de lectura/escritura).*
`![Modelo Lógico](./docs/architecture/modelo_logico.png)`

* **Detalle de relaciones / colecciones:**
  * `[Tabla/Colección 1]`: `[Descripción de claves PK/FK o estructura anidada]`
  * `[Tabla/Colección 2]`: `[Descripción de claves PK/FK o estructura anidada]`

#### 2.3.3. Modelo Físico

* **SGBD seleccionado y versión:** `[Ej. PostgreSQL 16 / MySQL 8.x / Firebase Firestore + DDL SQL de respaldo en /database/schema.sql]`.
* **Script DDL Versionado:** Disponible y ejecutable sin errores en [`/database/schema.sql`](./database/schema.sql).
* **Decisiones físicas clave (índices, restricciones y tipos):**
  * `[Explicar índices creados en claves ajenas y campos de búsqueda frecuente, restricciones CHECK/UNIQUE/NOT NULL y codificación UTF-8]`.

#### 2.3.4. Diccionario de Datos

*(Asegurar coincidencia al 100% con `/database/schema.sql` y los modelos del proyecto).*

##### Entidad / Tabla: `users` (Usuarios)
* **Data Owner / Responsable:** Módulo de Acceso y Perfil (`USR-02` / `USR-03`).
* **Descripción de negocio:** Almacena los datos identificativos y preferencias de los usuarios registrados en LazyTrip.

| Campo / Columna | Tipo de Dato | Nulable | Valor por Defecto | Restricciones / Claves | Descripción de Negocio y Reglas de Uso |
| :--- | :--- | :---: | :---: | :--- | :--- |
| `id` / `uid` | `VARCHAR(36)` / `UUID` | NO | \- | **PK** | Identificador único e inmutable del usuario. |
| `email` | `VARCHAR(255)` | NO | \- | **UNIQUE**, `NOT NULL` | Correo electrónico de acceso (cumple `RN-01`). |
| `display_name` | `VARCHAR(100)` | NO | \- | `NOT NULL` | Nombre visible del viajero en la interfaz. |
| `password_hash` | `VARCHAR(255)` | NO | \- | `NOT NULL` | Hash criptográfico de la contraseña (nunca texto plano). |
| `role` | `VARCHAR(20)` | NO | `'USER'` | `CHECK (role IN ('USER', 'ADMIN'))` | Perfil de permisos RBAC asociado al usuario. |
| `created_at` | `TIMESTAMP` | NO | `CURRENT_TIMESTAMP` | `NOT NULL` | Marca temporal de creación de la cuenta. |

##### Entidad / Tabla: `trips` (Viajes)
*(Repetir la tabla anterior para `trips`, `itinerary_days`, `activities`, `expenses`, `day_photos`, etc., documentando cada campo, tipo, nulabilidad, claves y regla de negocio).*

### 2.4. Diseño de Seguridad

#### 2.4.1. Autenticación y Autorización

* **Mecanismo de autenticación:** `[Describir gestión de tokens JWT / sesiones seguras con expiración o Firebase Auth]`.
* **Almacenamiento de credenciales:** `[Especificar algoritmo de hashing adaptativo con salt —bcrypt / Argon2id— o delegación en proveedor seguro]`.
* **Control de acceso basado en roles (Matriz RBAC):**

| Recurso / Entidad | USR-01 (Invitado) | USR-02 (Viajero Registrado) | USR-03 (Administrador) |
| :--- | :---: | :---: | :---: |
| Catálogo público de destinos | `READ` | `READ` | `CRUD` |
| Perfil de usuario (`users`) | `CREATE` (Registro) | `READ / UPDATE` (Propio) | `CRUD` |
| Viajes (`trips`) | Sin acceso | `CRUD` (Propio) / `READ-UPDATE` (Miembro) | `CRUD` |
| Itinerarios, Actividades y Fotos | Sin acceso | `CRUD` (Si pertenece al viaje) | `CRUD` |

#### 2.4.2. Protección de Datos

* **Cumplimiento normativo (RGPD / LOPDGDD):** `[Explicar minimización de datos personales recogidos, derecho de supresión/borrado de cuenta y consentimiento explícito en el registro]`.
* **Cifrado y gestión de secretos:** Todo el tráfico viaja cifrado bajo `HTTPS/TLS`. Queda estrictamente prohibido subir claves API, certificados o ficheros `.env` al repositorio (se incluye únicamente `.env.example` con variables vacías).
* **Copias de seguridad:** `[Describir estrategia de respaldo automático / exportación periódica de la base de datos]`.

#### 2.4.3. Gestión de Errores y Validaciones

* **Validación en doble capa:** Validación inmediata en cliente mediante los `Validators` de la interfaz (UX) y validación estricta obligatoria en servidor/reglas de seguridad antes de persistir datos.
* **Mitigación de vulnerabilidades comunes (OWASP):** `[Describir uso de consultas parametrizadas/ORM contra SQL Injection, saneamiento de entradas contra XSS, rate limiting y control de acceso en servidor]`.
* **Formato homogéneo de errores:** Todas las excepciones controladas devuelven una estructura JSON estandarizada sin exponer *stack traces* ni detalles internos del servidor:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "La fecha de salida debe ser posterior a la fecha de llegada.",
    "timestamp": "2026-12-16T09:00:00Z"
  }
}
```

### 2.5. Diseño de Integraciones y APIs Externas

*(Si no se consumen APIs externas en esta fase, justificarlo explícitamente aquí. Si se consumen, rellenar la tabla).*

| Servicio / API Externa | Propósito en el Proyecto | Protocolo y Autenticación | Límites / Cuotas | Gestión de Fallos y Fallback |
| :--- | :--- | :--- | :--- | :--- |
| `[Ej. API Alojamientos / Mapas]` | `[Consulta de alojamientos accesibles y restaurantes]` | `REST HTTPS / API Key en cabecera (.env)` | `[Ej. 1.000 req/día]` | `Timeout de 5s, mensaje controlado y botón "Reintentar" sin cerrar la app (RF-17).` |

---

## 3. Desarrollo de Interfaces: Generación de Informes (JasperReports)

### 3.1. Fundamentación Teórica y Arquitectura

Para dotar a la aplicación de escritorio **LazyTrip** (módulo 0488 - Desarrollo de Interfaces) de capacidad de exportación documental, se ha implementado un módulo de generación de informes basado en **JasperReports**. Siguiendo el principio de separación de responsabilidades, el diseño visual de la plantilla permanece desacoplado tanto del origen de datos como de la interfaz gráfica en Java Swing.

* **Tipología de informe implementado:** `[Indicar si es tabular simple, agrupado maestro-detalle, resumido, transaccional o compuesto]`.
* **Herramientas y versiones alineadas:**
  * Diseñador visual: **Jaspersoft Studio** `[Indicar versión, ej. 6.21.x / 7.x]`.
  * Motor en proyecto Maven: `net.sf.jasperreports:jasperreports` versión `[Indicar versión exacta, ej. 6.21.3]`.

#### Ciclo de vida del informe
1. **Diseño de la plantilla (`.jrxml`):** Definición visual de bandas, estilos, campos (`$F{...}`), parámetros (`$P{...}`) y variables (`$V{...}`) en formato XML.
2. **Compilación (`.jasper`):** Validación y traducción de la plantilla XML a un objeto binario serializado `JasperReport`.
3. **Relleno / *Filling* (`JasperPrint`):** Combinación de la plantilla compilada con el origen de datos (`JRDataSource` o conexión JDBC) y el mapa de parámetros (`Map<String, Object>`) mediante `JasperFillManager`.
4. **Visualización y exportación:** Renderizado en ventana Swing (`JasperViewer` / `JRViewer`) o exportación directa a formatos estándar (`PDF`, `XLSX`, `HTML`, etc.).

### 3.2. Diseño Visual de la Plantilla (`.jrxml`)

El diseño se ha maquetado en **Jaspersoft Studio** bajo la paleta corporativa del proyecto, estructurando el documento mediante el modelo basado en bandas:

#### Estructura de Bandas Utilizadas

| Banda | Frecuencia de Renderizado | Contenido en nuestro informe |
| :--- | :--- | :--- |
| **Title** | Una sola vez al inicio | `[Ej. Logotipo de LazyTrip, título del informe y fecha de emisión]` |
| **Page Header** | Parte superior de cada página | `[Ej. Encabezado abreviado / No utilizada]` |
| **Column Header** | Encima de los datos en cada página | `[Ej. Etiquetas de columnas: Destino, Fecha, Viajeros, Presupuesto...]` |
| **Group Header / Footer** | Al inicio y fin de cada agrupación | `[Ej. Agrupación por destino/estado y subtotales / No utilizada]` |
| **Detail** | Una vez por cada registro iterado | `[Ej. Campos dinámicos $F{...} de cada viaje o actividad]` |
| **Page Footer** | Parte inferior de cada página | `[Ej. Numeración dinámica "Página X de Y" con $V{PAGE_NUMBER}]` |
| **Summary** | Una sola vez al final del informe | `[Ej. Totales generales $V{...}, gráficos resumen o cierre]` |
| **No Data** | Cuando el origen devuelve 0 registros | `[Ej. Mensaje informativo "No existen registros para los filtros seleccionados"]` |

#### Diccionario de Elementos de la Plantilla

* **Parámetros (`$P{...}`):**
  * `$P{TITULO_INFORME}` (`java.lang.String`): `[Descripción de su uso]`.
  * `$P{[NOMBRE_PARAMETRO]}` (`[Tipo Java]`): `[Descripción de su uso]`.
* **Campos (`$F{...}`):**
  * `$F{[campo1]}` (`[Tipo Java]`): `[Correspondencia con atributo del POJO o columna SQL]`.
  * `$F{[campo2]}` (`[Tipo Java]`): `[Correspondencia con atributo del POJO o columna SQL]`.
* **Variables calculadas (`$V{...}`):**
  * `$V{[NOMBRE_VARIABLE]}` (`[Tipo Java]`): `[Cálculo realizado: Sum, Count, Average... y Reset Type]`.

> **Evidencia visual del diseño:**
> ![Diseño de plantilla en Jaspersoft Studio](./docs/images/diseno_jrxml.png)
> *(Nota: Sustituir por captura del lienzo Design en Jaspersoft Studio).*

### 3.3. Integración en Apache NetBeans (Maven y Java Swing)

#### 1. Configuración de dependencias (`pom.xml`) y estructura de recursos
El proyecto utiliza **Apache Maven** para gestionar las dependencias transitivas de JasperReports. Las plantillas y activos gráficos se alojan dentro del *classpath* estándar (`src/main/resources/`) para asegurar la portabilidad al empaquetar el `.jar`:

```text
src/main/resources/
├── informes/
│   └── [nombre_plantilla].jrxml
└── imagenes/
    └── [logo_proyecto].png
```

```xml
<dependency>
    <groupId>net.sf.jasperreports</groupId>
    <artifactId>jasperreports</artifactId>
    <version>[6.21.3]</version>
</dependency>
```

#### 2. Capa de Servicio Desacoplada (`GeneradorInformes.java`)
Para evitar acoplar la lógica de compilación y relleno dentro de los `JFrame`, se ha encapsulado la generación en una clase de servicio dedicada dentro del paquete `[com.lazytrip.servicio]`:

* **Origen de datos utilizado:** `[Indicar si se emplea JRBeanCollectionDataSource con POJOs, java.sql.Connection vía JDBC o JRTableModelDataSource]`.
* **Carga portable de recursos:** Lectura de la plantilla mediante `getClass().getResourceAsStream("/informes/[nombre_plantilla].jrxml")`.

#### 3. Gestión de Concurrencia en el EDT (`SwingWorker`) y Visualización
Dado que compilar, consultar datos o exportar un PDF son operaciones bloqueantes, su ejecución se ha aislado fuera del **Event Dispatch Thread (EDT)** mediante `javax.swing.SwingWorker`:

1. **`doInBackground()`:** Construye el mapa de parámetros, invoca al servicio `GeneradorInformes` y obtiene el objeto `JasperPrint` en segundo plano sin congelar la interfaz.
2. **`done()`:** Restaura el cursor y el estado de los botones en el EDT, capturando de forma controlada cualquier `JRException` mediante cuadros de diálogo (`JOptionPane`).
3. **Componente de visualización elegido:** `[Indicar si se usa JasperViewer.viewReport(informe, false) —evitando el cierre de la app con isExitOnClose en false— o JRViewer incrustado en un JPanel/JDialog]`.

### 3.4. Validación y Evidencias del Módulo de Informes

* [ ] **Alineación de versiones:** Compatibilidad verificada entre Jaspersoft Studio y la dependencia Maven sin errores de parseo XML.
* [ ] **Gestión de conjuntos vacíos:** Configuración de `whenNoDataType="NoDataSection"` para mostrar la banda `<noData>` cuando no hay datos.
* [ ] **Ajuste dinámico de texto:** Uso de `textAdjust="StretchHeight"` en campos de texto largo para evitar recortes visuales.
* [ ] **Cierre seguro del visor:** Verificación de que cerrar la ventana del informe no finaliza la ejecución de la aplicación principal (`false` en `viewReport`).
* [ ] **Exportación a PDF:** Generación correcta del documento final con tipografías y formatos numéricos/fecha (`#,##0.00 €`, `dd/MM/yyyy`) intactos.

> **Evidencia de ejecución:**
> ![Informe generado en ejecución](./docs/images/resultado_informe_pdf.png)
> *(Nota: Sustituir por captura del visor de informes o del PDF generado).*

---

## 4. Gestión Operativa y Verificación de Calidad (DoD)

Checklist de verificación de la **Definition of Done (DoD)** del Sprint 4 antes del cierre y etiquetado `v0.4.0`:

* [ ] **Trazabilidad completa:** Cada requisito funcional (`RF-XX`) tiene al menos una Historia de Usuario asociada y reflejo en la Matriz de Trazabilidad.
* [ ] **Coherencia arquitectónica:** Todos los diagramas (Casos de Uso, Arquitectura C4, Secuencia, E/R y Modelo Lógico) son legibles, coherentes entre sí y están versionados en `/docs/`.
* [ ] **Modelo físico ejecutable:** El script DDL SQL (`/database/schema.sql`) se ejecuta sin errores en el SGBD elegido y coincide al 100% con el Diccionario de Datos.
* [ ] **Seguridad verificada por diseño:** Están definidas la matriz RBAC, las reglas de validación, `.env.example` y el formato estándar de errores.
* [ ] **Informes operativos:** Plantilla `.jrxml` integrada en NetBeans con Maven, ejecución fuera del EDT y exportación a PDF verificada.
* [ ] **Validación en equipo:** Todo el contenido ha sido revisado mediante Pull Request aprobado hacia `develop`, reflejado en el Sprint Board y etiquetado como `v0.4.0`.

---

## Referencias

* `[1]` Ministerio de Educación y Formación Profesional (España). *Real Decreto 405/2023, de 29 de mayo, por el que se actualizan los títulos de la formación profesional del sistema educativo de Técnico Superior en Desarrollo de Aplicaciones Multiplataforma (Módulo 0492 y 0488)*. BOE núm. 132, 3 de junio de 2023.
* `[2]` Jaspersoft Community. *JasperReports Library & Jaspersoft Studio Documentation*. Disponible en: https://community.jaspersoft.com/
* `[3]` Oracle Corporation. *The Java Tutorials: Concurrency in Swing*. Disponible en: https://docs.oracle.com/javase/tutorial/uiswing/concurrency/
* `[4]` `[Añadir otras referencias bibliográficas o documentación oficial utilizada en el Sprint 4]`.
---
| ID   | Historia de Usuario   | Criterio de aceptación   |
| :---------- | :---------- | :---------- |
| HU-4.1             | HU-4.1 Como usuario, quiero que al entrar en la pantalla principal pueda descargar un informe en PDF con mi actividad reciente, cuantas veces he entrado a la app, lugares a los que he viajado, si tengo o no algún viaje pendiente           | Pantalla principal implementada con opción directa para generar y descargar un informe de actividad en formato PDF que recopila los datos del usuario (actividad reciente, contador de accesos a la aplicación, historial de lugares visitados y estado de viajes pendientes)|
| HU-4.2             | Como usuario, quiero que al entrar en la app mi sesión siga iniciada automáticamente si ya accedí previamente. | Pantalla de login implementada con persistencia de sesión activa manteniendo el estado autenticado del usuario al entrar            |
| HU-4.3             |             |             |
| HU-4.4             |             |             |
| HU-4.5             |             |             |
| HU-4.6             |             |             |
| HU-4.7             |  Como usuario, me gustaría poder descargar un archivo en PDF con todos los detalles de los viajes que cree. También me gustaría poder consultar el historial de viajes que haya ido guardando.           |  Vista de historial de viajes implementada mostrando todos los viajes guardados, junto con la funcionalidad de generar y descargar un archivo PDF legible con el desglose completo de cada viaje.           |
