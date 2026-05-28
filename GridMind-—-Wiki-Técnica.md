# GridMind — Wiki Técnica · Backend


## Tabla de contenidos

1. [Definición general del proyecto](#1-definición-general-del-proyecto)
2. [Especificación de requerimientos](#2-especificación-de-requerimientos)
3. [Procedimientos de desarrollo, instalación y prueba](#3-procedimientos-de-desarrollo-instalación-y-prueba)
4. [Arquitectura del sistema](#4-arquitectura-del-sistema)
5. [Diseño del modelo de datos](#5-diseño-del-modelo-de-datos)
6. [Descripción de procesos y servicios](#6-descripción-de-procesos-y-servicios)
7. [Documentación técnica — Especificación API](#7-documentación-técnica--especificación-api)
8. [Seguridad](#8-seguridad)
9. [Docker y despliegue](#9-docker-y-despliegue)
10. [Conclusiones](#10-conclusiones)



## 1. Definición general del proyecto

### 1.1 Idea general

GridMind es una plataforma backend de **gestión inteligente de energía** construida con Java 17 y Spring Boot 3.5. El sistema permite monitorear, registrar y analizar el consumo energético de dispositivos en tiempo real. Expone una API REST segura con autenticación JWT, comunicación bidireccional mediante WebSocket y un módulo dedicado de inteligencia artificial para la predicción y análisis de patrones de consumo.

El sistema completo está dividido en dos repositorios complementarios. Este documento cubre exclusivamente el **backend**:

- **Backend** (`repositoriopruebagrindmide`): núcleo del sistema — lógica de negocio, base de datos PostgreSQL, seguridad, API REST, WebSocket y módulo IA.
- **Frontend** (`repositoriogridmidefronted`): cliente web en TypeScript (documentado en wiki separada).

### 1.2 Objetivos

El backend de GridMind busca satisfacer las siguientes necesidades:

- Registrar dispositivos eléctricos y asociar lecturas de consumo energético a cada uno.
- Exponer una API REST segura y documentada para el consumo desde cualquier cliente.
- Emitir actualizaciones en tiempo real de nuevas lecturas y alertas vía WebSocket.
- Emitir alertas cuando el consumo supera umbrales configurables o se detectan anomalías.
- Proveer predicciones de consumo futuro mediante el módulo de inteligencia artificial (`ia-service`).
- Garantizar el acceso seguro mediante autenticación JWT y control de acceso basado en roles (RBAC).

### 1.3 Usuarios objetivo

| Perfil | Descripción | Nivel de experiencia esperado |
|---|---|---|
| Desarrollador / Integrador | Consume la API REST o WebSocket desde un cliente externo o frontend. | Técnico avanzado |
| Administrador del sistema | Gestiona usuarios, dispositivos, alertas y configura el entorno de despliegue. | Técnico / DevOps |
| Usuario final | Interactúa indirectamente a través del frontend; no accede directamente al backend. | Básico |



## 2. Especificación de requerimientos

### 2.1 Requisitos generales

- El sistema debe ejecutarse sobre **Java 17 o superior** (compatible con Java 21).
- Se requiere una instancia de **PostgreSQL** accesible desde el servidor donde corra el backend.
- El backend debe poder desplegarse de forma standalone con **Maven Wrapper** (incluido) o mediante **Docker**, sin necesidad de instalar Maven globalmente.
- Todas las rutas del sistema, excepto `/api/auth/**`, deben requerir autenticación por JWT.
- El sistema debe exponer documentación de la API de forma automática en `/swagger-ui.html`.

### 2.2 Requisitos funcionales

**Gestión de usuarios y autenticación:**
- Registro de nuevos usuarios con contraseña almacenada con hash BCrypt.
- Login con retorno de token JWT firmado (HMAC-SHA256).
- Control de acceso basado en roles (`ADMIN`, `USER`) mediante Spring Security.

**Gestión de dispositivos:**
- Alta y listado de dispositivos energéticos.
- Asociación de dispositivos a usuarios registrados.

**Lecturas de consumo:**
- Registro de lecturas de consumo energético por dispositivo (valor en kWh + timestamp).
- Consulta de lecturas individuales y por colección, con filtros opcionales.
- Publicación de nuevas lecturas al canal WebSocket en tiempo real.

**Alertas:**
- Creación de alertas de consumo (manual o automática por umbral/anomalía).
- Listado de alertas activas del sistema.

**Módulo de Inteligencia Artificial (`ia-service`):**
- Análisis de patrones de consumo histórico por dispositivo.
- Generación de predicciones de consumo futuro.
- Detección de anomalías que disparan alertas automáticas.

**WebSocket:**
- Canal de comunicación en tiempo real sobre el endpoint `ws://localhost:8080/ws`.
- Publicación de eventos de nuevas lecturas y alertas a clientes suscritos.

### 2.3 Información de autoría y legado

GridMind es un proyecto **original**, sin dependencias de desarrollos preexistentes. No existe versión anterior ni compatibilidad retroactiva con otros sistemas. El backend nació como un repositorio independiente bajo el dominio de negocio de gestión energética inteligente.

### 2.4 Alcances y limitaciones

**Incluye:**
- API REST completa con autenticación JWT y autorización por roles.
- Comunicación en tiempo real mediante WebSocket (STOMP sobre SockJS).
- Persistencia en PostgreSQL mediante JPA/Hibernate con generación automática de esquema.
- Módulo IA para análisis y predicción de consumo energético.
- Documentación automática OpenAPI 3 / Swagger UI.
- Despliegue mediante imagen Docker multi-stage.

**No incluye (fuera del alcance actual):**
- Integración con sistemas SCADA o medidores físicos (los datos llegan por la API).
- Módulo de facturación o costeo energético.
- Soporte multi-tenant (múltiples organizaciones en la misma instancia).
- Alta disponibilidad o balanceo de carga en la configuración Docker actual.
- Notificaciones push o por correo electrónico.
- Revocación activa de tokens JWT (logout con lista negra).



## 3. Procedimientos de desarrollo, instalación y prueba

### 3.1 Herramientas utilizadas

| Herramienta | Versión | Propósito |
|---|---|---|
| Java (JDK) | 17 (compatible 21) | Lenguaje de programación principal |
| Spring Boot | 3.5.11 | Framework base para la aplicación |
| Apache Maven | Wrapper 3.9+ (incluido) | Gestión de dependencias y compilación |
| PostgreSQL | 14+ recomendado | Base de datos relacional persistente |
| Docker | 20+ | Contenedorización y despliegue |
| VS Code / IntelliJ IDEA | Cualquiera | IDEs soportados (configuración `.vscode` incluida) |
| springdoc-openapi | 2.8.0 | Swagger UI y especificación OpenAPI 3 automática |
| JJWT | 0.11.5 | Generación y validación de tokens JWT |
| Lombok | managed por Spring Boot | Reducción de código boilerplate en compilación |

**¿Por qué estas tecnologías?**

Spring Boot 3.5 con Java 17 es la combinación LTS más moderna y ampliamente soportada del ecosistema Java. PostgreSQL aporta soporte completo ACID y excelente rendimiento para consultas analíticas sobre series temporales de lecturas. JWT permite autenticación stateless sin sesiones en el servidor, ideal para APIs REST escalables. JJWT es la librería de referencia para JWT en Java, con soporte para los principales algoritmos de firma.

### 3.2 Planificación y metodología

El proyecto sigue un desarrollo incremental organizado en las siguientes fases:

1. **Configuración del proyecto**: inicialización con Spring Initializr, estructura de paquetes bajo `com.gridmind.backend`, configuración del `pom.xml`.
2. **Modelo de datos**: diseño e implementación de entidades JPA (`User`, `Device`, `EnergyReading`, `Alert`) y repositorios Spring Data.
3. **Capa de negocio**: implementación de servicios para cada entidad.
4. **Seguridad**: integración de Spring Security, `JwtUtil`, `JwtFilter`, `SecurityConfig` y `UserDetailsService`.
5. **Capa de presentación**: desarrollo de REST Controllers.
6. **WebSocket**: configuración del endpoint y publicación de eventos en tiempo real.
7. **Módulo IA**: desarrollo del servicio de inteligencia artificial (`ia-service`).
8. **Contenedorización**: creación del `Dockerfile` multi-stage y pruebas de despliegue.

### 3.3 Requisitos no funcionales

- **Sistema operativo**: Linux, macOS o Windows (todos soportados mediante Maven Wrapper).
- **Memoria RAM mínima**: 512 MB para la JVM en producción; 1 GB recomendado.
- **Puerto por defecto**: `8080` (configurable con `server.port` en `application.properties`).
- **Red**: el backend debe poder alcanzar el servidor PostgreSQL (mismo host o red Docker).
- **Seguridad**: el secreto JWT debe configurarse como variable de entorno; nunca debe quedar hardcodeado en el código fuente ni en el repositorio.

### 3.4 Obtención e instalación

#### Prerrequisitos

- Java 17+ instalado — verificar con `java -version`.
- PostgreSQL corriendo con una base de datos creada.
- Git instalado.
- Maven **no es necesario** globalmente; el wrapper `mvnw` está incluido.

#### Pasos de instalación

```bash
# 1. Clonar el repositorio
git clone https://github.com/juansem08/repositoriopruebagrindmide.git
cd repositoriopruebagrindmide

# 2. Configurar la base de datos en application.properties (ver sección 3.5)

# 3a. Ejecutar en Linux / macOS
./mvnw spring-boot:run

# 3b. Ejecutar en Windows
mvnw.cmd spring-boot:run
```

El servidor estará disponible en `http://localhost:8080`.

### 3.5 Configuración de la base de datos

Editar `src/main/resources/application.properties`:

```properties
# Conexión a PostgreSQL
spring.datasource.url=jdbc:postgresql://localhost:5432/gridmind
spring.datasource.username=tu_usuario
spring.datasource.password=tu_contraseña

# Hibernate / JPA
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=false
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect

# Puerto del servidor
server.port=8080
```

> **Buena práctica:** En producción, reemplazar los valores sensibles por variables de entorno:
> `spring.datasource.password=${DB_PASSWORD}`

### 3.6 Especificaciones de prueba y ejecución

#### Suite de pruebas automatizadas

```bash
# Ejecutar todas las pruebas con Maven Wrapper
./mvnw test
```

Las pruebas de seguridad usan `spring-security-test` para simular contextos autenticados sin necesidad de tokens reales.

#### Prueba manual de WebSocket

El repositorio incluye `test-websocket.html` para probar la conexión WebSocket manualmente:

1. Con el servidor activo, abrir `test-websocket.html` directamente en el navegador.
2. Conectar al endpoint `ws://localhost:8080/ws`.
3. Suscribirse a `/topic/readings` o `/topic/alerts`.
4. Enviar y recibir mensajes en tiempo real.

#### Documentación y prueba de endpoints REST (Swagger)

Con el servidor activo, acceder a:

```
http://localhost:8080/swagger-ui.html
```

Swagger UI permite explorar todos los endpoints, ver sus esquemas de request/response y ejecutarlos directamente desde el navegador. Para endpoints protegidos, usar el botón **Authorize** e introducir el token JWT obtenido del endpoint de login.



## 4. Arquitectura del sistema

### 4.1 Visión general

El backend sigue una **arquitectura en capas clásica de Spring Boot**, donde cada capa tiene responsabilidades bien delimitadas y solo puede comunicarse con la capa inmediatamente inferior. La capa de seguridad actúa de forma transversal, interceptando todas las peticiones antes de que lleguen a los controllers.

```
┌─────────────────────────────────────────────────────────────┐
│              CLIENTES EXTERNOS                              │
│    Frontend TypeScript  │  Clientes API  │  test-ws.html   │
└──────────┬──────────────────────────┬────────────────────────┘
           │  HTTP REST               │  WebSocket
┌──────────▼──────────────────────────▼────────────────────────┐
│                    CAPA DE SEGURIDAD (transversal)           │
│        JwtFilter  →  Spring Security  →  SecurityConfig      │
├──────────────────────────────────────────────────────────────┤
│                    CAPA DE PRESENTACIÓN                      │
│         REST Controllers  │  WebSocket Handler               │
├──────────────────────────────────────────────────────────────┤
│                    CAPA DE NEGOCIO                           │
│   AuthService  │  DeviceService  │  ReadingService           │
│   AlertService │  IA Service (ia-service)                    │
├──────────────────────────────────────────────────────────────┤
│                    CAPA DE PERSISTENCIA                      │
│         Spring Data JPA Repositories  │  Hibernate ORM       │
└──────────────────────────────────────┬───────────────────────┘
                                       │  JDBC
                              ┌────────▼────────┐
                              │   PostgreSQL     │
                              └─────────────────┘
```

### 4.2 Descripción jerárquica de paquetes

El código fuente está organizado bajo el namespace raíz `com.gridmind.backend`:

```
com.gridmind.backend
├── controller/     ← Presentación: recibe y responde peticiones HTTP/WS
├── service/        ← Negocio: lógica de aplicación y orquestación
├── repository/     ← Persistencia: acceso a PostgreSQL vía Spring Data JPA
├── model/          ← Entidades JPA y DTOs (mapeo objeto-relacional)
└── security/       ← Seguridad transversal: JWT, filtros, configuración
```

Más los módulos raíz del repositorio:

```
repositoriopruebagrindmide/
├── src/            ← Código fuente principal (paquetes arriba)
├── ia-service      ← Módulo de Inteligencia Artificial (independiente)
├── docs/           ← Documentación técnica adicional
└── ...
```

### 4.3 Descripción individual de los módulos

#### Módulo `controller/`

**Descripción:** Clases anotadas con `@RestController` que exponen los endpoints HTTP de la API REST. También incluye la configuración del handler WebSocket.

**Responsabilidad:** Recibir peticiones HTTP entrantes, validar la entrada con `@Valid`, delegar la lógica al módulo `service/` y retornar respuestas HTTP con los códigos de estado apropiados (200, 201, 400, 401, 403, 404).

**Restricciones:** Los controllers no deben contener lógica de negocio ni acceder directamente a los repositorios. Toda operación pasa obligatoriamente por la capa de servicio.

**Dependencias:** Depende de `service/` para la ejecución de la lógica, y de `model/` para los DTOs de entrada y salida.

**Implementación:** `src/main/java/com/gridmind/backend/controller/`



#### Módulo `service/`

**Descripción:** Clases anotadas con `@Service` que contienen la lógica de negocio del sistema. Incluye servicios de autenticación, gestión de dispositivos, lecturas, alertas y coordinación con el módulo IA.

**Responsabilidad:** Ejecutar reglas de negocio, gestionar transacciones (`@Transactional`), transformar entidades JPA a DTOs y viceversa, y publicar eventos al canal WebSocket cuando corresponde.

**Restricciones:** No debe contener lógica de presentación (manejo HTTP) ni consultas SQL directas.

**Dependencias:** Depende de `repository/` para acceso a datos, de `security/JwtUtil` para operaciones con tokens, y del módulo `ia-service` para predicciones y detección de anomalías.

**Implementación:** `src/main/java/com/gridmind/backend/service/`



#### Módulo `repository/`

**Descripción:** Interfaces que extienden `JpaRepository` de Spring Data. Hibernate actúa como proveedor JPA subyacente, traduciendo las operaciones a SQL sobre PostgreSQL.

**Responsabilidad:** Proveer métodos CRUD estándar y consultas derivadas o personalizadas (`@Query`) para cada entidad. Spring Data genera las implementaciones automáticamente en tiempo de ejecución.

**Restricciones:** No debe contener lógica de negocio. Las consultas complejas se definen con `@Query` en la interfaz, nunca en los servicios.

**Dependencias:** Depende de las entidades en `model/` y de la configuración de fuente de datos en `application.properties`.

**Implementación:** `src/main/java/com/gridmind/backend/repository/`



#### Módulo `model/`

**Descripción:** Clases anotadas con `@Entity` que representan las tablas de PostgreSQL, junto con los DTOs (Data Transfer Objects) usados para las entradas y salidas de la API.

**Responsabilidad:** Definir la estructura de los datos persistidos (entidades JPA) y los datos transferidos entre capas (DTOs). Los DTOs desacoplan el modelo interno de la interfaz pública de la API.

**Restricciones:** Las entidades no deben contener lógica de negocio; solo atributos, anotaciones JPA y anotaciones Lombok.

**Dependencias:** Sin dependencias de otros módulos internos. Usa Lombok (`@Data`, `@Builder`, `@AllArgsConstructor`, `@NoArgsConstructor`) y Bean Validation (`@NotNull`, `@Email`, `@Size`, etc.).

**Implementación:** `src/main/java/com/gridmind/backend/model/`



#### Módulo `security/`

**Descripción:** Infraestructura completa de autenticación y autorización: `JwtUtil` para gestión de tokens, `JwtFilter` para intercepción de peticiones, `SecurityConfig` para la configuración global de Spring Security, y la implementación de `UserDetailsService`.

**Responsabilidad:** Garantizar que cada petición a endpoints protegidos porte un token JWT válido. Establecer el `SecurityContext` de Spring para la autorización basada en roles en cada request.

**Restricciones:** La clave secreta del JWT debe configurarse como variable de entorno y nunca quedar hardcodeada en el código fuente.

**Dependencias:** Depende de `repository/` (a través de `UserDetailsService`) para cargar usuarios desde PostgreSQL, y de la librería JJWT 0.11.5 para operaciones criptográficas con tokens.

**Implementación:** `src/main/java/com/gridmind/backend/security/`



#### Módulo `ia-service`

**Descripción:** Módulo independiente dedicado al análisis inteligente del consumo energético. Implementa algoritmos de predicción de series temporales y detección de anomalías a partir de las lecturas históricas almacenadas en PostgreSQL.

**Responsabilidad:** Analizar patrones en el historial de lecturas, generar predicciones de consumo futuro por dispositivo y detectar comportamientos anómalos que puedan disparar alertas automáticas.

**Restricciones:** Solo debe ser invocado desde la capa de servicio del backend (`service/`), nunca directamente desde los controllers. Su interfaz interna debe ser estable para no romper el código de los servicios que lo consumen.

**Dependencias:** Requiere acceso al historial de `EnergyReading` mediante el repositorio correspondiente.

**Implementación:** `ia-service/` (directorio raíz del repositorio)



### 4.4 Dependencias externas

#### Spring Boot Starters

| Artefacto | Versión | Propósito |
|---|---|---|
| `spring-boot-starter-web` | 3.5.11 | API REST con servidor Tomcat embebido |
| `spring-boot-starter-data-jpa` | 3.5.11 | Persistencia ORM con Hibernate |
| `spring-boot-starter-security` | 3.5.11 | Autenticación y autorización |
| `spring-boot-starter-validation` | 3.5.11 | Validación de entradas (Bean Validation / Jakarta) |
| `spring-boot-starter-websocket` | 3.5.11 | Comunicación bidireccional en tiempo real |
| `spring-boot-devtools` | runtime | Hot reload automático en desarrollo |

#### Seguridad y JWT

| Artefacto | Versión | Propósito |
|---|---|---|
| `jjwt-api` | 0.11.5 | API pública para crear y parsear JWT |
| `jjwt-impl` | 0.11.5 (runtime) | Implementación del algoritmo de firma |
| `jjwt-jackson` | 0.11.5 (runtime) | Serialización JSON de los claims del token |

#### Base de datos y utilitarios

| Artefacto | Scope | Propósito |
|---|---|---|
| `postgresql` (driver JDBC) | runtime | Conectividad con PostgreSQL |
| `lombok` | opcional | Generación de código boilerplate en compilación |
| `springdoc-openapi-starter-webmvc-ui` | 2.8.0 | Swagger UI / OpenAPI 3 automático |
| `spring-security-test` | test | Utilidades para pruebas de Spring Security |



## 5. Diseño del modelo de datos

### 5.1 Entidades del sistema

#### `User` — Usuario del sistema

Representa a una persona registrada en la plataforma con acceso autenticado.

| Atributo | Tipo Java | Columna BD | Descripción |
|---|---|---|---|
| `id` | `Long` | `id` (PK, auto) | Identificador único autogenerado |
| `username` | `String` | `username` (unique) | Nombre de usuario para login |
| `email` | `String` | `email` (unique) | Correo electrónico del usuario |
| `password` | `String` | `password` | Hash BCrypt de la contraseña |
| `role` | `String/Enum` | `role` | Rol en el sistema: `ADMIN` o `USER` |
| `createdAt` | `LocalDateTime` | `created_at` | Fecha y hora de registro |

**Constraints:** `username` y `email` son únicos. `password` nunca se retorna en respuestas de la API.



#### `Device` — Dispositivo energético

Representa un aparato eléctrico cuyo consumo se monitorea.

| Atributo | Tipo Java | Columna BD | Descripción |
|---|---|---|---|
| `id` | `Long` | `id` (PK, auto) | Identificador único autogenerado |
| `name` | `String` | `name` | Nombre descriptivo del dispositivo |
| `type` | `String` | `type` | Tipo: HVAC, iluminación, electrodoméstico, etc. |
| `location` | `String` | `location` | Ubicación física del dispositivo |
| `user` | `User` | `user_id` (FK) | Usuario propietario del dispositivo |
| `createdAt` | `LocalDateTime` | `created_at` | Fecha de registro |

**Relación:** `User` → `Device` (uno a muchos). Un usuario puede tener múltiples dispositivos.



#### `EnergyReading` — Lectura de consumo

Registra una medición puntual del consumo de un dispositivo en un instante dado.

| Atributo | Tipo Java | Columna BD | Descripción |
|---|---|---|---|
| `id` | `Long` | `id` (PK, auto) | Identificador único autogenerado |
| `device` | `Device` | `device_id` (FK) | Dispositivo al que pertenece la lectura |
| `value` | `Double` | `value` | Valor de consumo en kWh |
| `timestamp` | `LocalDateTime` | `timestamp` | Momento exacto de la medición |
| `unit` | `String` | `unit` | Unidad de medida (por defecto: `kWh`) |

**Relación:** `Device` → `EnergyReading` (uno a muchos). Un dispositivo puede tener múltiples lecturas históricas.



#### `Alert` — Alerta del sistema

Representa una notificación generada cuando se detecta consumo anómalo o se supera un umbral.

| Atributo | Tipo Java | Columna BD | Descripción |
|---|---|---|---|
| `id` | `Long` | `id` (PK, auto) | Identificador único autogenerado |
| `device` | `Device` | `device_id` (FK) | Dispositivo que originó la alerta |
| `message` | `String` | `message` | Descripción del motivo de la alerta |
| `severity` | `String/Enum` | `severity` | Nivel: `INFO`, `WARNING`, `CRITICAL` |
| `resolved` | `Boolean` | `resolved` | `true` si la alerta ha sido resuelta |
| `createdAt` | `LocalDateTime` | `created_at` | Momento de creación de la alerta |

**Relación:** `Device` → `Alert` (uno a muchos). Un dispositivo puede generar múltiples alertas.



### 5.2 Diagrama de relaciones entre entidades

```
┌────────────┐         ┌────────────┐         ┌─────────────────┐
│    User    │ 1     N │   Device   │ 1     N │  EnergyReading  │
│────────────│─────────│────────────│─────────│─────────────────│
│ id (PK)    │         │ id (PK)    │         │ id (PK)         │
│ username   │         │ name       │         │ device_id (FK)  │
│ email      │         │ type       │         │ value           │
│ password   │         │ location   │         │ timestamp       │
│ role       │         │ user_id(FK)│         │ unit            │
│ createdAt  │         │ createdAt  │         └─────────────────┘
└────────────┘         └─────┬──────┘
                             │ 1
                             │
                             │ N
                       ┌─────▼──────┐
                       │   Alert    │
                       │────────────│
                       │ id (PK)    │
                       │ device_id  │
                       │ message    │
                       │ severity   │
                       │ resolved   │
                       │ createdAt  │
                       └────────────┘
```

### 5.3 Clasificación de datos por tipo

**Datos de entrada (input de la API):**
- DTOs de registro y login (`RegisterRequest`, `LoginRequest`) en formato JSON.
- DTOs de creación de dispositivos, lecturas y alertas con validación Bean Validation.
- Mensajes WebSocket enviados desde clientes conectados.

**Datos internos:**
- Entidades JPA gestionadas por Hibernate y almacenadas en PostgreSQL.
- Token JWT generado en el servidor (payload firmado con HMAC-SHA256).
- Contexto de seguridad (`SecurityContext`) mantenido en memoria durante el ciclo de vida de cada request.

**Datos de salida (output de la API):**
- Token JWT retornado tras un login exitoso.
- DTOs de respuesta serializados a JSON (nunca se expone la contraseña).
- Mensajes WebSocket emitidos en tiempo real a clientes suscritos.
- Predicciones y reportes generados por el módulo IA.



## 6. Descripción de procesos y servicios

### 6.1 Proceso de registro de usuario

**Propósito:** Crear una nueva cuenta de usuario en el sistema con contraseña segura.

**Entrada:** `{ "username": "string", "email": "string", "password": "string" }`

**Salida:** Objeto `User` creado (sin contraseña) con código `201 Created`.

**Flujo:**

```
① Cliente → POST /api/auth/register { username, email, password }
② Bean Validation valida los campos (@NotBlank, @Email, @Size)
③ Service verifica que username y email no existan ya en BD
④ BCryptPasswordEncoder.encode(password) → hash seguro
⑤ Persiste nuevo User en PostgreSQL con rol USER
⑥ Retorna UserDTO (sin contraseña) → 201 Created
```



### 6.2 Proceso de autenticación (Login)

**Propósito:** Validar credenciales y emitir un token JWT para acceso posterior.

**Entrada:** `{ "username": "string", "password": "string" }`

**Salida:** `{ "token": "eyJhbGciOiJIUzI1NiJ9..." }`

**Flujo:**

```
① Cliente → POST /api/auth/login { username, password }
② AuthenticationManager.authenticate() delega a UserDetailsService
③ UserDetailsService → busca User en PostgreSQL por username
④ BCryptPasswordEncoder.matches(rawPassword, hash) → compara
   Si no coincide → 401 Unauthorized
⑤ JwtUtil.generateToken(userDetails) → firma JWT con secreto HMAC-SHA256
⑥ Retorna { "token": "eyJ..." } → 200 OK
```



### 6.3 Proceso de autorización por JWT (peticiones protegidas)

**Propósito:** Validar el token JWT en cada request y establecer el contexto de seguridad.

**Flujo por cada request:**

```
① Cliente → GET /api/devices
   Header: Authorization: Bearer eyJ...

② JwtFilter.doFilterInternal() intercepta la petición
③ Extrae el token del header Authorization (strip "Bearer ")
④ JwtUtil.validateToken(token):
   - Verifica firma HMAC-SHA256
   - Verifica que no haya expirado
   Si inválido → 401 Unauthorized

⑤ JwtUtil.extractUsername(token) → obtiene el subject del JWT
⑥ UserDetailsService.loadUserByUsername() → carga User desde BD
⑦ UsernamePasswordAuthenticationToken → SecurityContextHolder.setAuthentication()
⑧ Spring Security evalúa la autorización según el rol del usuario
   Si no autorizado → 403 Forbidden
⑨ Si autorizado → request pasa al Controller correspondiente
```



### 6.4 Servicio de gestión de dispositivos

**Propósito:** Administrar el ciclo de vida de los dispositivos energéticos registrados.

| Operación | Entrada | Proceso | Salida |
|---|---|---|---|
| Registrar dispositivo | `DeviceDTO` (name, type, location) | Asocia el dispositivo al usuario autenticado, persiste en BD | `DeviceDTO` con `id` asignado, `201 Created` |
| Listar dispositivos | — (query params opcionales) | Consulta todos los dispositivos o filtra por usuario | `List<DeviceDTO>`, `200 OK` |



### 6.5 Servicio de lecturas de consumo

**Propósito:** Registrar mediciones y distribuirlas en tiempo real a los clientes WebSocket conectados.

| Operación | Entrada | Proceso | Salida |
|---|---|---|---|
| Registrar lectura | `ReadingDTO` (deviceId, value, timestamp) | Persiste la lectura en BD y publica en `/topic/readings` | `ReadingDTO` creado, `201 Created` |
| Consultar lecturas | Query params: `deviceId`, `from`, `to` | Filtra lecturas por dispositivo y/o rango de fechas | `List<ReadingDTO>`, `200 OK` |
| Obtener lectura por ID | `id` (path param) | Busca por clave primaria | `ReadingDTO`, `200 OK` o `404 Not Found` |

**Publicación WebSocket al registrar una lectura:**

```
① ReadingService.save(readingDTO)
② EnergyReading persistida en PostgreSQL
③ SimpMessagingTemplate.convertAndSend("/topic/readings", readingDTO)
④ Todos los clientes suscritos a /topic/readings reciben el evento en tiempo real
```



### 6.6 Servicio de alertas

**Propósito:** Gestionar alertas de consumo, tanto creadas manualmente como generadas automáticamente por el módulo IA.

| Operación | Entrada | Proceso | Salida |
|---|---|---|---|
| Crear alerta | `AlertDTO` (deviceId, message, severity) | Persiste la alerta y publica en `/topic/alerts` | `AlertDTO` creado, `201 Created` |
| Listar alertas | — | Retorna todas las alertas del sistema | `List<AlertDTO>`, `200 OK` |



### 6.7 Módulo de Inteligencia Artificial (`ia-service`)

**Propósito:** Analizar el historial de lecturas para generar predicciones y detectar anomalías que disparen alertas.

**Proceso de predicción:**

```
① Service solicita al ia-service: predict(deviceId, periodoDias)
② ia-service → recupera historial de EnergyReadings para ese deviceId
③ Aplica modelo de análisis de series temporales al historial
④ Genera predicción de consumo para el período solicitado
⑤ Retorna { predictedValue, confidence, anomalyDetected }
⑥ Si anomalyDetected → AlertService.createAlert() dispara una alerta automática
```

**Datos de entrada al módulo IA:**
- `device_id`: identificador del dispositivo a analizar.
- Rango de fechas del historial de lecturas.
- Período de predicción deseado (próximas N horas o días).

**Datos de salida del módulo IA:**
- Valor de consumo predicho por unidad de tiempo.
- Indicador de confianza de la predicción (porcentaje).
- Flag de anomalía si el consumo actual se desvía significativamente del patrón histórico.



### 6.8 Comunicación WebSocket en tiempo real

**Propósito:** Proveer un canal bidireccional para que los clientes reciban actualizaciones sin polling.

**Endpoint de conexión:** `ws://localhost:8080/ws`

**Tópicos de suscripción:**

| Tópico | Payload | Descripción |
|---|---|---|
| `/topic/readings` | `EnergyReadingDTO` | Nueva lectura de consumo registrada |
| `/topic/alerts` | `AlertDTO` | Nueva alerta generada (manual o automática) |

**Flujo de conexión y recepción:**

```
① Cliente abre WebSocket a ws://localhost:8080/ws
② Spring verifica autenticación JWT en el handshake
③ Cliente SUBSCRIBE a /topic/readings
④ Backend registra una nueva lectura → publica en /topic/readings
⑤ Spring STOMP broker envía el mensaje a todos los suscriptores
⑥ Cliente recibe EnergyReadingDTO en tiempo real → actualiza UI
```



## 7. Documentación técnica — Especificación API

### 7.1 Convenciones generales

- **Base URL:** `http://localhost:8080`
- **Formato:** JSON (`Content-Type: application/json`)
- **Autenticación:** `Authorization: Bearer <JWT_TOKEN>` en todos los endpoints excepto `/api/auth/**`
- **Códigos de respuesta estándar:** 200 OK, 201 Created, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 500 Internal Server Error.




### 7.2 Autenticación — Endpoints públicos



#### `POST /api/auth/register`

**Descripción:** Registra un nuevo usuario en el sistema.

**Acceso:** Público.

**Request Body:**

| Campo | Tipo | Requerido | Descripción |
|---|---|---|---|
| `username` | String | Sí | Nombre de usuario único |
| `email` | String | Sí | Email válido y único |
| `password` | String | Sí | Contraseña (mínimo 6 caracteres) |

```json
{
  "username": "juanuser",
  "email": "juan@example.com",
  "password": "miPassword123"
}
```

**Respuesta exitosa — 201 Created:**

```json
{
  "id": 1,
  "username": "juanuser",
  "email": "juan@example.com",
  "role": "USER",
  "createdAt": "2026-05-27T10:00:00"
}
```

**Errores:** `400 Bad Request` (campos inválidos) · `409 Conflict` (username o email ya existe).



#### `POST /api/auth/login`

**Descripción:** Autentica un usuario y retorna un token JWT.

**Acceso:** Público.

**Request Body:**

| Campo | Tipo | Requerido | Descripción |
|---|---|---|---|
| `username` | String | Sí | Nombre de usuario registrado |
| `password` | String | Sí | Contraseña del usuario |

```json
{
  "username": "juanuser",
  "password": "miPassword123"
}
```

**Respuesta exitosa — 200 OK:**

```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJqdWFudXNlciIsImlhdCI6MTcxNjgwMDAwMCwiZXhwIjoxNzE2ODg2NDAwfQ.signature"
}
```

**Errores:** `401 Unauthorized` (credenciales incorrectas).



### 7.3 Dispositivos — Requieren JWT



#### `GET /api/devices`

**Descripción:** Lista todos los dispositivos registrados en el sistema.

**Parámetros:** Ninguno obligatorio.

**Respuesta exitosa — 200 OK:**

```json
[
  {
    "id": 1,
    "name": "Aire Acondicionado Sala",
    "type": "HVAC",
    "location": "Sala principal",
    "userId": 3,
    "createdAt": "2026-05-10T08:30:00"
  }
]
```



#### `POST /api/devices`

**Descripción:** Registra un nuevo dispositivo asociado al usuario autenticado.

**Request Body:**

| Campo | Tipo | Requerido | Descripción |
|---|---|---|---|
| `name` | String | Sí | Nombre descriptivo del dispositivo |
| `type` | String | Sí | Tipo de dispositivo |
| `location` | String | No | Ubicación física |

**Respuesta exitosa — 201 Created:** Objeto `Device` con `id` asignado.



### 7.4 Lecturas de consumo — Requieren JWT



#### `GET /api/readings`

**Descripción:** Retorna lecturas de consumo, con filtros opcionales.

**Parámetros de query (todos opcionales):**

| Parámetro | Tipo | Descripción |
|---|---|---|
| `deviceId` | Long | Filtra por dispositivo |
| `from` | ISO DateTime | Fecha y hora inicial del rango |
| `to` | ISO DateTime | Fecha y hora final del rango |

**Respuesta exitosa — 200 OK:** Lista de objetos `EnergyReading`.



#### `GET /api/readings/{id}`

**Descripción:** Retorna una lectura específica por su ID.

**Parámetros de ruta:** `id` (Long, requerido).

**Respuesta exitosa — 200 OK:** Objeto `EnergyReading`.

**Errores:** `404 Not Found` si el ID no existe.



### 7.5 Alertas — Requieren JWT



#### `GET /api/alerts`

**Descripción:** Lista todas las alertas del sistema.

**Respuesta exitosa — 200 OK:**

```json
[
  {
    "id": 5,
    "deviceId": 1,
    "message": "Consumo supera el umbral configurado (5 kWh/h)",
    "severity": "WARNING",
    "resolved": false,
    "createdAt": "2026-05-27T14:30:00"
  }
]
```



#### `POST /api/alerts`

**Descripción:** Crea una nueva alerta manualmente.

**Request Body:**

| Campo | Tipo | Requerido | Descripción |
|---|---|---|---|
| `deviceId` | Long | Sí | ID del dispositivo |
| `message` | String | Sí | Descripción de la alerta |
| `severity` | String | Sí | `INFO`, `WARNING` o `CRITICAL` |

**Respuesta exitosa — 201 Created:** Objeto `Alert` creado.



### 7.6 WebSocket — Especificación técnica

**Endpoint:** `ws://localhost:8080/ws`

**Protocolo:** STOMP sobre SockJS.

**Autenticación:** Token JWT en el handshake de conexión.

| Tópico | Tipo de mensaje | Descripción |
|---|---|---|
| `/topic/readings` | `EnergyReadingDTO` | Se emite cuando se registra una nueva lectura |
| `/topic/alerts` | `AlertDTO` | Se emite cuando se crea una nueva alerta |

**Ejemplo de mensaje en `/topic/readings`:**

```json
{
  "id": 42,
  "deviceId": 3,
  "value": 1.75,
  "timestamp": "2026-05-27T14:23:10",
  "unit": "kWh"
}
```



## 8. Seguridad

### 8.1 Modelo de seguridad

GridMind implementa autenticación **stateless** basada en JWT con JJWT 0.11.5, integrada con Spring Security 6. No se usan sesiones del lado del servidor: cada petición es autónoma y se autentica únicamente por el token JWT incluido en el header HTTP.

### 8.2 Componentes de seguridad

| Componente | Clase | Responsabilidad |
|---|---|---|
| `JwtUtil` | `security/JwtUtil.java` | Genera tokens (HMAC-SHA256), los valida (firma + expiración) y extrae claims (username, roles, expiración). |
| `JwtFilter` | `security/JwtFilter.java` | `OncePerRequestFilter` que intercepta cada request, extrae el token del header `Authorization: Bearer`, lo valida y establece el `SecurityContext`. |
| `SecurityConfig` | `security/SecurityConfig.java` | Define rutas públicas (`/api/auth/**`, `/swagger-ui.html`, `/v3/api-docs/**`). Configura CORS y deshabilita CSRF (correcto en APIs stateless). |
| `UserDetailsService` | `security/UserDetailsService.java` | Carga el usuario desde PostgreSQL por username para que Spring Security lo valide. |
| `PasswordEncoder` (BCrypt) | bean en `SecurityConfig` | Hash BCrypt para almacenamiento y verificación segura de contraseñas. |

### 8.3 Flujo completo de autenticación y autorización

```
┌──────────────────────────────────────────────────────────────┐
│  FASE 1: OBTENCIÓN DEL TOKEN (POST /api/auth/login)          │
│                                                              │
│  ① Cliente envía { username, password }                      │
│  ② UserDetailsService carga User desde PostgreSQL            │
│  ③ BCrypt compara contraseña → si no coincide: 401           │
│  ④ JwtUtil.generateToken() → firma JWT con secreto HMAC-SHA  │
│  ⑤ Respuesta: { "token": "eyJ..." }                          │
└──────────────────────────────────────────────────────────────┘
                         │
                         │ (cliente guarda el token)
                         ▼
┌──────────────────────────────────────────────────────────────┐
│  FASE 2: USO DEL TOKEN (peticiones protegidas)               │
│                                                              │
│  ① Cliente: GET /api/devices                                 │
│     Header: Authorization: Bearer eyJ...                     │
│  ② JwtFilter intercepta → extrae token del header            │
│  ③ JwtUtil.validateToken() → verifica firma y expiración     │
│     Si inválido o expirado → 401 Unauthorized                │
│  ④ Carga UserDetails → SecurityContextHolder.setAuth()       │
│  ⑤ Spring Security evalúa autorización por rol               │
│     Si rol insuficiente → 403 Forbidden                      │
│  ⑥ Request pasa al Controller → respuesta normal             │
└──────────────────────────────────────────────────────────────┘
```

### 8.4 Buenas prácticas implementadas

- Contraseñas almacenadas con hash BCrypt (irreversible, con salt automático).
- Tokens JWT con tiempo de expiración configurable.
- CSRF deshabilitado (correcto en APIs stateless autenticadas por header, no cookie).
- Rutas Swagger abiertas solo en desarrollo; en producción se recomienda protegerlas o eliminarlas.
- El secreto JWT debe gestionarse como variable de entorno (`JWT_SECRET`), nunca como literal en el código.
- Las respuestas de la API nunca retornan el campo `password` de la entidad `User`.



## 9. Docker y despliegue

### 9.1 Dockerfile multi-stage

El `Dockerfile` del proyecto separa la compilación de la ejecución en dos etapas, produciendo imágenes de producción más pequeñas y seguras:

```dockerfile
# ── Etapa 1: Compilación con Maven + JDK 21 ──────────────────
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean package -DskipTests

# ── Etapa 2: Imagen liviana de ejecución con JRE 21 ──────────
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

> **Nota de compatibilidad:** La imagen base usa JRE 21 (Temurin) mientras que el `pom.xml` configura `java.version=17`. El bytecode compilado para Java 17 ejecuta correctamente sobre JRE 21 gracias a la compatibilidad hacia adelante de la JVM. Se recomienda unificar las versiones en futuras iteraciones del proyecto.

### 9.2 Construcción y ejecución

```bash
# Construir la imagen
docker build -t gridmind-backend .

# Ejecutar con variables de entorno de configuración
docker run -p 8080:8080 \
  -e SPRING_DATASOURCE_URL=jdbc:postgresql://host:5432/gridmind \
  -e SPRING_DATASOURCE_USERNAME=usuario \
  -e SPRING_DATASOURCE_PASSWORD=contraseña \
  gridmind-backend
```

### 9.3 Docker Compose recomendado (entorno completo)

Para levantar backend + PostgreSQL juntos en un único comando (archivo sugerido, no incluido aún en el repositorio):

```yaml
# docker-compose.yml — agregar en la raíz del proyecto
version: "3.8"
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_DB: gridmind
      POSTGRES_USER: griduser
      POSTGRES_PASSWORD: gridpass
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

  backend:
    build: .
    depends_on:
      - db
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/gridmind
      SPRING_DATASOURCE_USERNAME: griduser
      SPRING_DATASOURCE_PASSWORD: gridpass

volumes:
  pgdata:
```

```bash
# Levantar todo con un comando
docker-compose up --build
```

### 9.4 Estructura de archivos del backend

```
repositoriopruebagrindmide/
├── .mvn/wrapper/              # Maven Wrapper binaries
│   ├── maven-wrapper.jar
│   └── maven-wrapper.properties
├── .vscode/                   # Configuración del editor VS Code
├── docs/                      # Documentación técnica adicional
├── src/
│   └── main/
│       ├── java/com/gridmind/backend/
│       │   ├── controller/    # @RestController — endpoints REST
│       │   ├── service/       # @Service — lógica de negocio
│       │   ├── repository/    # JpaRepository — acceso a datos
│       │   ├── model/         # @Entity + DTOs
│       │   └── security/      # JWT, JwtFilter, SecurityConfig
│       └── resources/
│           └── application.properties
├── ia-service                 # Módulo de Inteligencia Artificial
├── frontend                   # Referencia al repositorio frontend
├── Dockerfile                 # Imagen Docker multi-stage
├── pom.xml                    # Dependencias y build Maven
├── mvnw                       # Maven Wrapper (Linux/macOS)
├── mvnw.cmd                   # Maven Wrapper (Windows)
├── test-websocket.html        # Herramienta prueba manual WebSocket
└── README.md
```



## 10. Conclusiones

### 10.1 Aspectos destacados

El backend de GridMind integra de forma coherente los componentes más relevantes del ecosistema Spring Boot moderno: Spring Security con JWT, JPA/Hibernate, WebSocket y un módulo de IA, todos coordinados bajo una arquitectura en capas limpia y extensible.

La documentación automática con Swagger/OpenAPI elimina la necesidad de mantener documentación de API manualmente y facilita enormemente la integración con el frontend y clientes externos.

### 10.2 Desafíos y decisiones adoptadas

**Autenticación stateless con JWT:** Se optó por JWT en lugar de sesiones de servidor, simplificando el escalado horizontal pero exigiendo un manejo cuidadoso de la expiración y del secreto de firma. La implementación con JJWT 0.11.5 y Spring Security 6 resultó robusta y bien integrada.

**Separación en repositorios distintos:** Backend y frontend en repositorios independientes permite ciclos de despliegue autónomos, pero requiere configurar correctamente CORS en `SecurityConfig` para permitir peticiones cross-origin desde el frontend.

**Compatibilidad Java 17 vs. Docker JRE 21:** El código fuente compila para Java 17 pero la imagen Docker usa JRE 21. Es una decisión válida para aprovechar mejoras de rendimiento del JRE 21, aunque se recomienda unificar versiones en iteraciones futuras para mayor claridad.

**Módulo IA como componente separado:** Diseñar `ia-service` como módulo independiente facilita su evolución autónoma — por ejemplo, migrarlo a un microservicio Python con scikit-learn sin afectar el resto del sistema.

### 10.3 Limitaciones y trabajo futuro

- **Revocación de tokens JWT:** Implementar una lista negra en Redis para soportar logout activo.
- **Docker Compose oficial:** Añadir `docker-compose.yml` al repositorio para simplificar el entorno de desarrollo y los pipelines CI/CD.
- **Pruebas de integración:** Incorporar Testcontainers para probar la persistencia contra una instancia real de PostgreSQL en el pipeline.
- **Gestión de secretos:** Migrar credenciales sensibles (secreto JWT, contraseña BD) a un gestor como Vault o AWS Secrets Manager en producción.
- **Modelos IA avanzados:** Enriquecer el `ia-service` con modelos LSTM o Prophet para predicciones de largo plazo sobre series temporales energéticas.
- **Swagger en producción:** Proteger o deshabilitar los endpoints de Swagger (`/swagger-ui.html`, `/v3/api-docs/**`) en entornos productivos.

### 10.4 Experiencia y aprendizajes

El backend de GridMind ofrece experiencia práctica completa en la cadena de seguridad de Spring Security con JWT — uno de los aspectos más complejos del ecosistema Spring. La incorporación de WebSocket para distribución de eventos en tiempo real transforma la plataforma de una API REST estática a un sistema de monitoreo verdaderamente reactivo.
