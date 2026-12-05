<div align="center">
  <img src="app/src/main/assets/images/cookpilot_logo.png" alt="CookPilot" width="144" />
  <h1>CookPilot · Android</h1>
  <p><strong>Planifica lo que comes. Organiza tus compras. Cocina paso a paso.</strong></p>
  <p>Aplicación móvil nativa para la gestión integral de la alimentación doméstica.</p>
  <p>
    <img src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android 8.0 o superior" />
    <img src="https://img.shields.io/badge/Java-11-E76F00?style=flat-square&logo=openjdk&logoColor=white" alt="Java 11" />
    <img src="https://img.shields.io/badge/Backend-Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase" />
    <img src="https://img.shields.io/badge/API-REST-2563EB?style=flat-square" alt="API REST propia" />
    <img src="https://img.shields.io/badge/Proyecto-Acad%C3%A9mico-64748B?style=flat-square" alt="Proyecto académico" />
  </p>
  <p><a href="#-funcionalidades">Funcionalidades</a> · <a href="#-arquitectura">Arquitectura</a> · <a href="#-webservice--api-rest-propia"><strong>WebService REST</strong></a> · <a href="#-desarrollo-local">Desarrollo local</a></p>
</div>

---

## ✨ Qué es CookPilot

Organizar la alimentación del hogar implica decidir qué cocinar, calcular porciones, reunir ingredientes y seguir las instrucciones de cada preparación. Cuando estas actividades se gestionan por separado, el usuario debe trasladar información manualmente entre recetarios, calendarios y listas.

**CookPilot conecta todo el recorrido alimentario en una misma aplicación Android.** El catálogo proporciona los datos de las recetas; CookPlan los organiza por fecha y porciones; CookList transforma la planificación en necesidades de compra; CookMode acompaña al usuario durante la preparación.

Esta edición corresponde al proyecto universitario de **Desarrollo de Aplicaciones Móviles · 2026-II**, independiente de la implementación comercial de CookPilot.

| Plataforma | Arquitectura | Operaciones REST | Temporizadores |
| :---: | :---: | :---: | :---: |
| Android nativo | MVVM + Repository | 6 | Hasta 4 |

## 🍳 Funcionalidades

<table>
<tr>
<td width="50%" valign="top"><h3>🔐 Autenticación</h3>Registro e inicio de sesión mediante correo electrónico y contraseña con Firebase Authentication. Datos asociados al usuario autenticado.</td>
<td width="50%" valign="top"><h3>📖 Catálogo de recetas</h3>Búsqueda, filtros por dificultad y tiempo, favoritos, detalle nutricional, ingredientes, pasos y ajuste proporcional de porciones.</td>
</tr>
<tr>
<td valign="top"><h3>📅 CookPlan</h3>Planificación semanal de desayunos, almuerzos y cenas. Creación, consulta, edición y eliminación de recetas planificadas mediante un servicio REST propio.</td>
<td valign="top"><h3>🛒 CookList</h3>Lista de compras generada a partir de las recetas planificadas. Consolida cantidades, conserva sus recetas de origen y admite gestión manual de productos.</td>
</tr>
<tr>
<td valign="top"><h3>📍 Dónde comprar</h3>Mapa interactivo centrado en la ubicación del dispositivo, con marcadores y fichas de establecimientos simulados alrededor del usuario.</td>
<td valign="top"><h3>⏱️ CookMode</h3>Preparación guiada, navegación entre instrucciones, consulta de ingredientes, hasta cuatro temporizadores independientes y pantalla activa durante la sesión.</td>
</tr>
</table>

### 🔄 Recorrido de extremo a extremo

~~~mermaid
flowchart LR
    A["Autenticación"] --> B["Catálogo"]
    B --> C["CookPlan"]
    C --> D["CookList"]
    D --> E["Dónde comprar"]
    D --> F["CookMode"]
    E -. Regreso a compras .-> D
    B --> F
    C --> F
~~~

La planificación y los ingredientes no son módulos independientes: la lista de compras se genera a partir de las recetas y porciones seleccionadas.

## 🏗️ Arquitectura

La aplicación utiliza **MVVM (Model–View–ViewModel)**, organizado por funcionalidades y complementado por repositorios que coordinan el acceso a datos locales y remotos.

~~~mermaid
flowchart TD
    U["Usuario"] --> V["View · Activities / Fragments / XML"]
    V <-->|Estado y eventos| VM["ViewModel · LiveData"]
    VM --> R["Repositorios"]
    R <-->|DAO| L["Room"]
    L <--> DB[("SQLite")]
    R <-->|Retrofit / OkHttp / JSON| API["WebService REST · Cloud Functions"]
    API --> AUTH["Firebase Authentication · verificación de token"]
    API <--> FS[("Cloud Firestore")]
    R <-->|SDK de Firebase| AUTH
    R <-->|Perfil / compras / favoritos| FS
    W["WorkManager · UserSyncWorker"] --> R
    V --> M["Google Maps SDK + Location"]
~~~

La comunicación HTTP se reserva, en particular, para la consulta del catálogo y el CRUD de CookPlan. La autenticación, el perfil, las compras y los favoritos también utilizan los SDK de Firebase según su responsabilidad.

### 🧰 Stack tecnológico

| Capa | Tecnologías |
|---|---|
| Cliente móvil | ![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white) ![Java](https://img.shields.io/badge/Java-E76F00?style=flat-square&logo=openjdk&logoColor=white) · XML · View Binding |
| Presentación | Android Jetpack · ViewModel · LiveData · RecyclerView · Material Components · Glide |
| Persistencia local | ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) · Room · DataStore |
| Comunicación | Retrofit 2.11 · OkHttp · Gson · HTTPS / JSON |
| WebService | ![Node.js](https://img.shields.io/badge/Node.js%2022-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) · Cloud Functions v2 · Firebase Admin SDK |
| Identidad y datos remotos | Firebase Authentication · Cloud Firestore |
| Sincronización | WorkManager |
| Geolocalización | Google Maps SDK · Fused Location Provider |
| Construcción | Android Studio · Gradle Wrapper · Android Gradle Plugin |

[Configuración del módulo Android](app/build.gradle.kts) · [Catálogo de dependencias](gradle/libs.versions.toml)

## 🌐 WebService — API REST propia

> [!IMPORTANT]
> El servicio web forma parte del código fuente de este repositorio. No se limita al consumo de una API externa ni a llamadas directas al SDK de Firestore: se implementan rutas HTTP, validaciones, autorización, operaciones de persistencia y respuestas JSON en el servidor.

**Implementación principal:** [`functions/index.js`](functions/index.js).

El backend está desarrollado en JavaScript sobre Node.js 22 y exporta la función HTTP `api` mediante `onRequest()` de Firebase Cloud Functions v2, en la región `southamerica-west1`.

### Contrato HTTP

Todas las operaciones requieren un Firebase ID Token en la cabecera `Authorization: Bearer <token>`.

| Método | Ruta | Operación | Éxito |
|---|---|---|---|
| `GET` | `/recipes` | Consultar el catálogo de recetas | 200 |
| `GET` | `/recipes/{recipeId}` | Consultar una receta por identificador | 200 |
| `GET` | `/plan-entries` | Consultar planificaciones; admite filtros `from` y `to` | 200 |
| `POST` | `/plan-entries` | Crear una entrada de planificación | 201 |
| `PUT` | `/plan-entries/{entryId}` | Actualizar una entrada de planificación | 200 |
| `DELETE` | `/plan-entries/{entryId}` | Eliminar una entrada de planificación | 204 |

Las cuatro últimas operaciones constituyen el **CRUD completo de CookPlan**. El servidor también responde con códigos 400, 401, 404, 405 y 500 según las condiciones de la solicitud.

La URL base se construye en Android a partir del identificador del proyecto Firebase:

~~~text
https://southamerica-west1-<PROJECT_ID>.cloudfunctions.net/api/
~~~

### Ejemplo de creación de una planificación

~~~http
POST /api/plan-entries
Authorization: Bearer <FIREBASE_ID_TOKEN>
Content-Type: application/json
~~~

~~~json
{
  "id": "entrada-ejemplo-001",
  "date": "2026-12-07",
  "mealMoment": "lunch",
  "recipeId": "<ID_DE_RECETA>",
  "servings": 4
}
~~~

El ejemplo utiliza identificadores ilustrativos. Para ejecutarlo contra un entorno propio, se requiere una sesión válida y un catálogo previamente configurado.

El backend obtiene el UID desde el token verificado, valida la estructura de la entrada y escribe en `users/{uid}/planEntries/{entryId}`. Los momentos de comida admitidos son `breakfast`, `lunch` y `dinner`; el número de porciones debe ser numérico, finito y al menos uno.

### Del cliente Android al servidor

~~~mermaid
sequenceDiagram
    participant A as Android / Repository
    participant L as Room
    participant W as WorkManager
    participant R as Retrofit
    participant API as Cloud Functions
    participant F as Firebase Auth
    participant DB as Firestore

    A->>L: Guardar modificación local
    W->>A: Procesar operaciones pendientes
    A->>R: Solicitud con ID Token
    R->>API: POST /plan-entries
    API->>F: verifyIdToken
    F-->>API: UID autenticado
    API->>API: Validar entrada
    API->>DB: Guardar documento del usuario
    DB-->>API: Documento creado
    API-->>R: HTTP 201 + JSON
    R-->>A: PlanEntryDto
    A->>L: Actualizar estado local
~~~

### Localización de la lógica en el repositorio

| Componente | Código fuente |
|---|---|
| Servidor HTTP, rutas, validaciones y acceso a Firestore | [functions/index.js](functions/index.js) |
| Entorno Node.js y dependencias del servidor | [functions/package.json](functions/package.json) |
| Configuración de Firebase | [firebase.json](firebase.json) |
| URL base y cliente Retrofit | [ApiClient.java](app/src/main/java/com/cookpilot/university/core/network/ApiClient.java) |
| Contrato REST de CookPlan | [CookPlanApiService.java](app/src/main/java/com/cookpilot/university/features/cookplan/data/remote/CookPlanApiService.java) |
| Solicitudes de planificación autenticadas | [CookPlanRemoteDataSource.java](app/src/main/java/com/cookpilot/university/features/cookplan/data/remote/CookPlanRemoteDataSource.java) |
| Modelo de intercambio de planificación | [PlanEntryDto.java](app/src/main/java/com/cookpilot/university/features/cookplan/data/remote/PlanEntryDto.java) |
| Contrato REST del catálogo | [RecipeApiService.java](app/src/main/java/com/cookpilot/university/features/recipes/data/remote/RecipeApiService.java) |
| Consumo remoto de recetas | [RecipeRemoteDataSource.java](app/src/main/java/com/cookpilot/university/features/recipes/data/remote/RecipeRemoteDataSource.java) |
| Autorización de acceso directo desde clientes Firebase | [firestore.rules](firestore.rules) |

## 🗃️ Persistencia y sincronización

CookPilot combina almacenamiento relacional local con documentos remotos. La arquitectura permite trabajar con datos disponibles en el dispositivo sin depender de una consulta de red por cada interacción.

| Componente | Responsabilidad |
|---|---|
| Room / SQLite | Recetas, ingredientes, pasos, planificación, favoritos y compras locales |
| Cloud Firestore | Catálogo remoto y datos asociados a las cuentas |
| WorkManager | Procesamiento de cambios pendientes y actualización de datos remotos |
| Repositorios | Coordinación de operaciones locales y remotas |

~~~mermaid
flowchart LR
    A["Operación del usuario"] --> B[("Room / SQLite")]
    B --> C["Cambios pendientes"]
    C --> D["UserSyncWorker"]
    D --> E{"Sesión y conexión"}
    E -->|Disponibles| F["API REST / Firebase SDK"]
    F --> G[("Firestore")]
    G --> H["Actualizar datos locales"]
    H --> B
    E -->|No disponibles| C
~~~

La sincronización procesa los cambios pendientes de CookPlan, CookList y favoritos mediante sus repositorios. Cuando la ejecución falla, el worker solicita un reintento. El acceso inicial a la cuenta y la obtención de información que todavía no está almacenada requieren conectividad.

**Código:** [CookPilotDatabase.java](app/src/main/java/com/cookpilot/university/core/database/CookPilotDatabase.java) · [SyncScheduler.java](app/src/main/java/com/cookpilot/university/core/sync/SyncScheduler.java) · [UserSyncWorker.java](app/src/main/java/com/cookpilot/university/core/sync/UserSyncWorker.java)

### Lógica de negocio: de las porciones a las compras

El ajuste de cantidades sigue la relación:

~~~text
cantidad ajustada = cantidad original × porciones seleccionadas / porciones base
~~~

CookList recorre las recetas planificadas, aplica el cálculo y agrupa los ingredientes por **identificador y unidad de medida**. Conserva las referencias a las recetas de origen. No realiza conversiones automáticas entre unidades diferentes.

| Lógica | Implementación |
|---|---|
| Escalado proporcional | [ScaleRecipeServings.java](app/src/main/java/com/cookpilot/university/features/recipes/domain/usecase/ScaleRecipeServings.java) |
| Generación y consolidación | [GenerateShoppingList.java](app/src/main/java/com/cookpilot/university/features/cooklist/domain/usecase/GenerateShoppingList.java) |
| Planificación local y remota | [CookPlanRepository.java](app/src/main/java/com/cookpilot/university/features/cookplan/data/repository/CookPlanRepository.java) |
| Gestión de compras | [ShoppingRepository.java](app/src/main/java/com/cookpilot/university/features/cooklist/data/repository/ShoppingRepository.java) |

## 🛡️ Seguridad y alcance de la geolocalización

- Firebase Authentication gestiona la identidad. La API verifica el token en el servidor y utiliza el UID autenticado para delimitar las planificaciones.
- Las reglas de Firestore restringen el acceso directo a los datos personales al propietario de la cuenta. El catálogo es de solo lectura para clientes autenticados.
- La comunicación con el WebService se realiza mediante HTTPS.
- La ubicación se solicita en el contexto de «Dónde comprar», mediante los permisos de Android.
- El mapa y el posicionamiento utilizan servicios reales de Google. Los cinco establecimientos son **simulados** para demostrar la experiencia geográfica; no se integró Google Places API ni un inventario comercial en tiempo real.

[Reglas de seguridad](firestore.rules) · [Permisos y componentes Android](app/src/main/AndroidManifest.xml) · [Generación de establecimientos](app/src/main/java/com/cookpilot/university/features/cooklist/domain/model/ShoppingPlace.java) · [Implementación del mapa](app/src/main/java/com/cookpilot/university/features/cooklist/presentation/fragment/CookMapFragment.java)

## 📦 Organización del repositorio

~~~text
cookpilot-u/
├── app/
│   ├── build.gradle.kts
│   ├── release/
│   │   └── app-release.aab
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── assets/images/
│       ├── res/                       # Interfaces XML y recursos
│       └── java/com/cookpilot/university/
│           ├── CookPilotApplication.java
│           ├── MainActivity.java
│           ├── core/
│           │   ├── database/          # Room
│           │   ├── design/            # Componentes y sistema visual
│           │   ├── network/           # Cliente HTTP
│           │   └── sync/              # WorkManager
│           └── features/
│               ├── auth/
│               ├── home/
│               ├── recipes/
│               ├── cookplan/
│               ├── cooklist/
│               └── cookmode/
├── functions/
│   ├── index.js                      # Implementación del WebService REST
│   ├── package.json
│   └── package-lock.json
├── firebase.json
├── firestore.rules
├── firestore.indexes.json
├── gradle/
└── README.md
~~~

Cada funcionalidad organiza sus responsabilidades de datos, dominio y presentación según su complejidad. Los componentes compartidos se concentran en `core/`.

## 💻 Desarrollo local

### 1. Requisitos

| Componente | Configuración del proyecto |
|---|---|
| Android | API mínima 26 (Android 8.0) |
| SDK de compilación / objetivo | API 37 |
| Lenguaje del cliente | Java 11 |
| JVM de Gradle | Toolchain 24, según la configuración del repositorio |
| Backend | Node.js 22 y npm |
| Servicios | Proyecto Firebase propio, Authentication, Firestore, Cloud Functions y Maps SDK for Android |

### 2. Clonar y configurar

~~~bash
git clone https://github.com/Paz1CP/cookpilot-u.git
cd cookpilot-u
~~~

Abre el repositorio en Android Studio y sincroniza Gradle. Para un entorno independiente:

1. Registra una aplicación Android con el identificador `com.cookpilot.university` en tu proyecto Firebase.
2. Coloca la configuración de ese entorno en `app/google-services.json`.
3. Habilita la autenticación por correo electrónico y contraseña y configura Firestore.
4. Prepara las colecciones `recipes` e `ingredients` con documentos compatibles con el contrato del servidor. El repositorio no incluye un importador completo del catálogo.
5. Habilita Maps SDK for Android y crea una clave restringida al paquete y certificado de tu aplicación.

Crea el archivo `secrets.properties` en la raíz del proyecto (excluido de Git):

~~~properties
MAPS_API_KEY=TU_CLAVE_DE_MAPS
~~~

### 3. Compilar la aplicación

Desde la raíz del repositorio:

~~~bash
./gradlew assembleDebug
~~~

En Windows:

~~~powershell
.\gradlew.bat assembleDebug
~~~

También puedes ejecutar la variante de depuración directamente desde Android Studio utilizando un dispositivo o emulador compatible con Google Play Services.

### 4. Preparar y desplegar el WebService

Instala Firebase CLI e inicia sesión con una cuenta autorizada para tu propio proyecto. Desde la raíz del repositorio:

~~~bash
cd functions
npm ci
cd ..
firebase login
firebase deploy --only functions:api,firestore:rules --project TU_PROYECTO_FIREBASE
~~~

El despliegue requiere un proyecto con los servicios y la facturación de Cloud Functions configurados. Revisa las reglas antes de aplicarlas a un entorno existente. No utilices el proyecto Firebase de otra persona ni credenciales de producción para pruebas locales.

El identificador del proyecto configurado en Android determina automáticamente la URL base de la API. El servidor no necesita estar embebido en la aplicación.

## 📲 Distribución Android

El repositorio contiene un [Android App Bundle de la versión release](app/release/app-release.aab), correspondiente a la versión 1.0 configurada en Gradle.

El AAB es un artefacto de distribución, no un APK instalable directamente. La generación de paquetes para dispositivos puede realizarse mediante las herramientas de Android o Google Play. La presencia del archivo no implica que esta edición académica esté publicada en una tienda.

## 🎓 Propósito académico

El proyecto desarrolla competencias de ingeniería de software aplicadas a Android: análisis de requisitos, desarrollo iterativo, diseño de interfaces, arquitectura MVVM, persistencia local, construcción y consumo de servicios REST, autenticación, geolocalización y preparación para distribución.

Se relaciona con el **ODS 12 — Producción y consumo responsables**, al facilitar la planificación de alimentos y el cálculo de cantidades necesarias antes de comprar. Los beneficios sobre el ahorro y el desperdicio son objetivos del diseño; no representan resultados de un estudio de impacto cuantitativo.

La publicación de este repositorio permite examinar la implementación con fines académicos. No implica por sí sola una licencia de código abierto.

---

<div align="center">
  <img src="app/src/main/assets/images/cookpilot_logo.png" alt="" width="40" />
  <p><strong>CookPilot · Edición universitaria</strong></p>
  <p>Planificar · Comprar · Cocinar</p>
  <p>Desarrollo de Aplicaciones Móviles · 2026-II</p>
</div>
