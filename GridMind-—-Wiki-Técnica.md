# GridMind — Wiki Técnica Completa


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

GridMind es una plataforma backend de **gestión inteligente de energía** construida con Java 17 y Spring Boot 3.5. El sistema permite monitorear, registrar y analizar el consumo energético de dispositivos en tiempo real, y cuenta con un módulo de inteligencia artificial dedicado a la predicción y análisis de patrones de consumo. Todo esto se expone a través de una API REST segura, comunicación bidireccional en tiempo real mediante WebSocket y una interfaz frontend desarrollada con TypeScript y CSS.

El proyecto está dividido en dos repositorios complementarios:

- **Backend** (`repositoriopruebagrindmide`): núcleo del sistema, lógica de negocio, base de datos, seguridad y API REST.
- **Frontend** (`repositoriogridmidefronted`): cliente web desarrollado en TypeScript que consume la API REST y recibe eventos en tiempo real vía WebSocket.

### 1.2 Objetivos

El objetivo principal de GridMind es ofrecer una herramienta centralizada para la **supervisión inteligente del consumo energético**, cubriendo las siguientes necesidades:

- Registrar dispositivos eléctricos y asociar lecturas de consumo energético a cada uno.
- Visualizar el consumo en tiempo real mediante una interfaz web actualizada por WebSocket.
- Emitir alertas automáticas cuando el consumo supera umbrales configurables.
- Proveer predicciones de consumo futuro mediante un módulo de inteligencia artificial.
- Garantizar el acceso seguro al sistema mediante autenticación por JWT y roles de usuario.

### 1.3 Usuarios objetivo

La plataforma está orientada a dos perfiles principales:

| Perfil | Descripción | Nivel de experiencia esperado |
|---|---|---|
| Administrador del sistema | Gestiona usuarios, dispositivos y alertas. Configura umbrales y accede a reportes de IA. | Técnico / Desarrollador |
| Usuario final | Consulta el consumo de sus dispositivos, recibe alertas y visualiza predicciones. | Básico / No técnico |

Este documento está dirigido principalmente al **perfil técnico**: desarrolladores y administradores que necesiten instalar, mantener, integrar o extender el sistema.



## 2. Especificación de requerimientos

### 2.1 Requisitos generales

- El sistema debe ejecutarse sobre Java 17 o superior (compatible con Java 21).
- Se requiere una instancia de PostgreSQL accesible desde el servidor donde corra el backend.
- El backend debe poder desplegarse de forma standalone con Maven Wrapper o mediante Docker, sin necesidad de instalar Maven globalmente.
- Todas las rutas del sistema, excepto `/api/auth/**`, deben requerir autenticación por JWT.
- El sistema debe exponer documentación de la API de forma automática en `/swagger-ui.html`.

### 2.2 Requisitos funcionales

Los servicios funcionales que el sistema provee son:

**Gestión de usuarios y autenticación:**
- Registro de nuevos usuarios con contraseña almacenada con BCrypt.
- Login con retorno de token JWT firmado.
- Control de acceso basado en roles (RBAC) mediante Spring Security.

**Gestión de dispositivos:**
- Alta, consulta y listado de dispositivos energéticos registrados en el sistema.
- Asociación de dispositivos a usuarios.

**Lecturas de consumo:**
- Registro de lecturas de consumo energético por dispositivo.
- Consulta de lecturas individuales y por colección.
- Actualizaciones en tiempo real de lecturas nuevas vía WebSocket.

**Alertas:**
- Creación de alertas de consumo (por umbral, anomalía, etc.).
- Listado de alertas activas del sistema.

**Módulo de Inteligencia Artificial (`ia-service`):**
- Análisis de patrones de consumo histórico.
- Predicción de consumo futuro por dispositivo o usuario.

**Frontend:**
- Interfaz web en TypeScript que consume la API REST.
- Conexión WebSocket para actualizaciones en tiempo real.
- Visualización de dispositivos, lecturas, alertas y predicciones de IA.

### 2.3 Información de autoría y legado

GridMind es un proyecto **original**, sin dependencias de desarrollos preexistentes. No existe versión anterior ni compatibilidad retroactiva con otros sistemas. El backend y el frontend nacen como repositorios independientes pero complementarios bajo el mismo dominio de negocio.

### 2.4 Alcances y limitaciones

**Incluye:**
- API REST completa con autenticación JWT y autorización por roles.
- Comunicación en tiempo real mediante WebSocket.
- Persistencia en PostgreSQL mediante JPA/Hibernate.
- Módulo de IA para análisis y predicción energética.
- Documentación automática OpenAPI 3 / Swagger.
- Despliegue mediante Docker multi-stage.

**No incluye (fuera del alcance actual):**
- Integración con sistemas SCADA o medidores físicos de energía (la plataforma recibe datos a través de la API).
- Módulo de facturación o costeo energético.
- Soporte multi-tenant (múltiples organizaciones en la misma instancia).
- Alta disponibilidad o balanceo de carga en la configuración de Docker actual.
- Notificaciones push o por correo electrónico.



## 3. Procedimientos de desarrollo, instalación y prueba

### 3.1 Herramientas utilizadas

#### Backend

| Herramienta | Versión | Propósito |
|---|---|---|
| Java (JDK) | 17 (compatible 21) | Lenguaje de programación principal |
| Spring Boot | 3.5.11 | Framework base para la aplicación |
| Apache Maven | Wrapper incluido (3.9+) | Gestión de dependencias y compilación |
| PostgreSQL | 14+ recomendado | Base de datos relacional |
| Docker | 20+ | Contenedorización y despliegue |
| VS Code / IntelliJ IDEA | Cualquiera | IDEs soportados (configuración `.vscode` incluida) |
| Swagger / OpenAPI 3 | `springdoc-openapi` 2.8.0 | Documentación automática de la API |
| JJWT | 0.11.5 | Generación y validación de tokens JWT |
| Lombok | (managed por Spring Boot) | Reducción de código boilerplate |

#### Frontend

| Herramienta | Versión | Propósito |
|---|---|---|
| TypeScript | (según `package.json`) | Lenguaje principal del cliente |
| Node.js / npm | 18+ recomendado | Entorno de ejecución y gestor de paquetes |
| CSS | — | Estilos de la interfaz de usuario |

### 3.2 Planificación y metodología

El proyecto sigue un enfoque de desarrollo incremental organizado en las siguientes fases:

1. **Configuración del proyecto**: Inicialización del proyecto Spring Boot con Spring Initializr, configuración del `pom.xml` con todas las dependencias, estructura de paquetes bajo `com.gridmind.backend`.
2. **Modelo de datos**: Diseño e implementación de las entidades JPA (`User`, `Device`, `EnergyReading`, `Alert`) y sus repositorios Spring Data.
3. **Capa de negocio**: Implementación de los servicios de negocio para cada entidad.
4. **Seguridad**: Integración de Spring Security, implementación de `JwtUtil`, `JwtFilter`, `SecurityConfig` y `UserDetailsService`.
5. **Capa de presentación**: Desarrollo de los REST Controllers para cada dominio.
6. **WebSocket**: Configuración del endpoint WebSocket para comunicación en tiempo real.
7. **Módulo IA**: Desarrollo del servicio de inteligencia artificial (`ia-service`).
8. **Frontend**: Desarrollo de la interfaz web en TypeScript.
9. **Contenedorización**: Creación del `Dockerfile` multi-stage y pruebas de despliegue en Docker.

### 3.3 Requisitos no funcionales

- **Sistema operativo**: Linux, macOS o Windows (todos soportados mediante Maven Wrapper).
- **Memoria RAM mínima**: 512 MB para la JVM en producción; 1 GB recomendado.
- **Puerto**: El servidor arranca por defecto en el puerto `8080` (configurable vía `server.port` en `application.properties`).
- **Red**: El backend debe poder alcanzar el servidor PostgreSQL (mismo host o red Docker).
- **Seguridad de la clave JWT**: El secreto JWT debe configurarse como variable de entorno y no debe estar expuesto en el repositorio.

### 3.4 Obtención e instalación del backend

#### Prerrequisitos

- Java 17+ instalado (verificar con `java -version`).
- PostgreSQL corriendo con una base de datos creada.
- Git instalado.
- Maven **no es necesario** globalmente — el wrapper `mvnw` está incluido en el repositorio.

#### Pasos

```bash
# 1. Clonar el repositorio
git clone https://github.com/juansem08/repositoriopruebagrindmide.git
cd repositoriopruebagrindmide

# 2. Configurar base de datos
# Editar src/main/resources/application.properties (ver sección 3.5)

# 3. Ejecutar en Linux/macOS
./mvnw spring-boot:run

# 3. Ejecutar en Windows
mvnw.cmd spring-boot:run
```

El servidor estará disponible en `http://localhost:8080`.

### 3.5 Configuración de la base de datos

Editar el archivo `src/main/resources/application.properties`:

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

> **Nota de seguridad:** En entornos de producción, las credenciales deben inyectarse como variables de entorno y no estar escritas en texto plano en el archivo de propiedades.

### 3.6 Obtención e instalación del frontend

```bash
# 1. Clonar el repositorio frontend
git clone https://github.com/juansem08/repositoriogridmidefronted.git
cd repositoriogridmidefronted/gridmind-frontend-main

# 2. Instalar dependencias
npm install

# 3. Iniciar el servidor de desarrollo
npm run dev
```

### 3.7 Especificaciones de prueba y ejecución

#### Pruebas del backend

```bash
# Ejecutar la suite de pruebas Maven
./mvnw test
```

Las pruebas de seguridad usan `spring-security-test` para simular contextos autenticados.

#### Prueba manual de WebSocket

El repositorio incluye el archivo `test-websocket.html` para probar la conexión WebSocket manualmente. Con el servidor en ejecución:

1. Abrir `test-websocket.html` directamente en el navegador.
2. Conectar al endpoint `ws://localhost:8080/ws`.
3. Enviar y recibir mensajes en tiempo real.

#### Documentación Swagger (prueba de endpoints)

Con el servidor activo:

```
http://localhost:8080/swagger-ui.html
```

Swagger UI permite ejecutar cualquier endpoint directamente desde el navegador, incluyendo la obtención del token JWT y su uso en endpoints protegidos mediante el botón "Authorize".



## 4. Arquitectura del sistema

### 4.1 Visión general

GridMind sigue una **arquitectura cliente-servidor en capas**, donde el backend expone una API REST y un canal WebSocket, y el frontend los consume. El backend está organizado según el patrón clásico de capas de Spring Boot (presentación → negocio → persistencia), enriquecido con una capa transversal de seguridad y un módulo de IA independiente.

```
┌────────────────────────────────────────────────────────┐
│                  FRONTEND (TypeScript)                  │
│         HTTP REST  ◄───────────►  WebSocket             │
└──────────────────────┬─────────────────────────────────┘
                       │
┌──────────────────────▼─────────────────────────────────┐
│                  BACKEND (Spring Boot)                  │
│  ┌──────────────────────────────────────────────────┐  │
│  │        Capa de Presentación (Controllers)         │  │
│  │   REST Controllers  │  WebSocket Handler          │  │
│  ├──────────────────────────────────────────────────┤  │
│  │        Capa de Negocio (Services)                 │  │
│  │   AuthService  │  DeviceService  │  AlertService  │  │
│  │   ReadingService  │  IA Service (ia-service)      │  │
│  ├──────────────────────────────────────────────────┤  │
│  │        Capa de Persistencia (Repositories)        │  │
│  │   Spring Data JPA  │  Hibernate ORM               │  │
│  ├──────────────────────────────────────────────────┤  │
│  │        Capa de Seguridad (transversal)             │  │
│  │   Spring Security  │  JwtFilter  │  SecurityConfig │  │
│  └──────────────────────────────────────────────────┘  │
└──────────────────────┬─────────────────────────────────┘
                       │
┌──────────────────────▼─────────────────────────────────┐
│             BASE DE DATOS (PostgreSQL)                   │
└────────────────────────────────────────────────────────┘
```

### 4.2 Descripción jerárquica

El código fuente del backend está organizado en paquetes Java bajo el namespace raíz `com.gridmind.backend`, cada uno con una responsabilidad bien delimitada:

```
com.gridmind.backend
├── controller/     ← Capa de presentación: recibe y responde peticiones HTTP/WS
├── service/        ← Capa de negocio: lógica de aplicación y orquestación
├── repository/     ← Capa de persistencia: acceso a PostgreSQL vía Spring Data JPA
├── model/          ← Entidades JPA: mapeo objeto-relacional de las tablas
└── security/       ← Seguridad transversal: JWT, filtros y configuración de Spring Security
```

El frontend se estructura dentro del directorio `gridmind-frontend-main/` con una organización típica de aplicación TypeScript (componentes, servicios, vistas).

### 4.3 Descripción individual de los módulos

#### Módulo `controller/`

**Descripción:** Contiene las clases anotadas con `@RestController` que exponen los endpoints HTTP de la API REST. También incluye la configuración del endpoint WebSocket.

**Responsabilidad:** Recibir peticiones HTTP entrantes, delegar la lógica de negocio al módulo `service/`, y retornar respuestas HTTP con los códigos de estado apropiados.

**Restricciones:** Los controllers no deben contener lógica de negocio ni acceder directamente a los repositorios; toda operación debe pasar por la capa de servicio.

**Dependencias:** Depende de `service/` para ejecutar la lógica, y de los DTOs definidos en `model/` para mapear entradas y salidas.

**Implementación:** `src/main/java/com/gridmind/backend/controller/`



#### Módulo `service/`

**Descripción:** Contiene las clases anotadas con `@Service` que implementan la lógica de negocio del sistema. Incluye servicios para autenticación, gestión de dispositivos, lecturas, alertas y la orquestación de las llamadas al módulo IA.

**Responsabilidad:** Ejecutar las reglas de negocio, coordinar transacciones, transformar datos entre entidades JPA y DTOs, y delegar el acceso a datos al módulo `repository/`.

**Restricciones:** No debe contener lógica de presentación (manejo de HTTP) ni consultas SQL directas.

**Dependencias:** Depende de `repository/` para acceso a datos, de `security/JwtUtil` para operaciones con tokens, y del módulo externo `ia-service` para predicciones.

**Implementación:** `src/main/java/com/gridmind/backend/service/`



#### Módulo `repository/`

**Descripción:** Contiene interfaces que extienden `JpaRepository` o `CrudRepository` de Spring Data. Hibernate actúa como el proveedor JPA subyacente.

**Responsabilidad:** Proveer métodos CRUD estándar y consultas derivadas o personalizadas (`@Query`) para cada entidad del sistema.

**Restricciones:** No debe contener lógica de negocio. Las consultas complejas deben anotarse con `@Query` en lugar de implementarse en los servicios.

**Dependencias:** Depende de las entidades definidas en `model/` y de la configuración de la fuente de datos (PostgreSQL) en `application.properties`.

**Implementación:** `src/main/java/com/gridmind/backend/repository/`



#### Módulo `model/`

**Descripción:** Contiene las clases Java anotadas con `@Entity` que representan las tablas de la base de datos, junto con los DTOs (Data Transfer Objects) usados para las entradas y salidas de la API.

**Responsabilidad:** Definir la estructura de los datos persistidos y de los datos transferidos entre capas. Las entidades JPA se mapean directamente a tablas PostgreSQL; los DTOs desacoplan el modelo interno de la API pública.

**Restricciones:** Las entidades no deben contener lógica de negocio; solo atributos, anotaciones JPA y anotaciones Lombok.

**Dependencias:** Sin dependencias de otros módulos internos. Usa Lombok (`@Data`, `@Builder`, `@AllArgsConstructor`, `@NoArgsConstructor`) y Bean Validation (`@NotNull`, `@Email`, etc.).

**Implementación:** `src/main/java/com/gridmind/backend/model/`



#### Módulo `security/`

**Descripción:** Contiene toda la infraestructura de autenticación y autorización del sistema: la clase `JwtUtil` para la gestión de tokens, el filtro `JwtFilter` para interceptar peticiones, la configuración `SecurityConfig` y la implementación de `UserDetailsService`.

**Responsabilidad:** Garantizar que cada petición a endpoints protegidos tenga un token JWT válido. Establecer el contexto de seguridad de Spring para la autorización basada en roles.

**Restricciones:** La clave secreta del JWT debe configurarse de forma segura y no estar hardcodeada en el código fuente.

**Dependencias:** Depende de `repository/` (a través de `UserDetailsService`) para cargar usuarios desde la base de datos, y de la librería JJWT 0.11.5.

**Implementación:** `src/main/java/com/gridmind/backend/security/`



#### Módulo `ia-service`

**Descripción:** Módulo dedicado al análisis inteligente del consumo energético. Implementa algoritmos de predicción y detección de anomalías a partir de las lecturas históricas almacenadas.

**Responsabilidad:** Analizar patrones en las lecturas de consumo, generar predicciones de consumo futuro y detectar comportamientos anómalos que puedan desencadenar alertas.

**Restricciones:** El módulo solo debe ser invocado desde la capa de servicio del backend, nunca directamente desde los controllers.

**Dependencias:** Requiere acceso al historial de lecturas de consumo mediante los repositorios correspondientes.

**Implementación:** `ia-service/` (módulo raíz del repositorio)



#### Módulo `frontend` (`repositoriogridmidefronted`)

**Descripción:** Aplicación web cliente desarrollada en TypeScript que consume la API REST del backend y se suscribe al canal WebSocket para recibir actualizaciones en tiempo real.

**Responsabilidad:** Ofrecer una interfaz de usuario para autenticación, visualización de dispositivos, lecturas de consumo, alertas y predicciones de IA.

**Restricciones:** Toda comunicación con el backend debe hacerse a través de la API REST o WebSocket; no debe existir acceso directo a la base de datos desde el frontend.

**Dependencias:** Depende del backend corriendo en `http://localhost:8080` (o la URL configurada en el cliente).

**Implementación:** `gridmind-frontend-main/` (repositorio `repositoriogridmidefronted`)



### 4.4 Dependencias externas

#### Backend

| Artefacto | Versión | Propósito |
|---|---|---|
| `spring-boot-starter-web` | 3.5.11 | API REST con servidor Tomcat embebido |
| `spring-boot-starter-data-jpa` | 3.5.11 | Persistencia ORM con Hibernate |
| `spring-boot-starter-security` | 3.5.11 | Autenticación y autorización |
| `spring-boot-starter-validation` | 3.5.11 | Validación de entradas (Bean Validation) |
| `spring-boot-starter-websocket` | 3.5.11 | Comunicación bidireccional en tiempo real |
| `spring-boot-devtools` | runtime | Recarga automática en desarrollo (hot reload) |
| `postgresql` (driver JDBC) | runtime | Conectividad con PostgreSQL |
| `jjwt-api` | 0.11.5 | API pública para crear y parsear JWT |
| `jjwt-impl` | 0.11.5 | Implementación del algoritmo de firma JWT |
| `jjwt-jackson` | 0.11.5 | Serialización JSON de los claims del token |
| `lombok` | opcional | Generación de código boilerplate en compilación |
| `springdoc-openapi-starter-webmvc-ui` | 2.8.0 | Interfaz Swagger UI y especificación OpenAPI 3 |
| `spring-security-test` | test | Utilidades para pruebas de Spring Security |

#### Frontend

| Tecnología | Propósito |
|---|---|
| TypeScript | Lenguaje principal, tipado estático sobre JavaScript |
| CSS | Estilos y diseño visual de la interfaz |
| npm | Gestión de dependencias del proyecto frontend |

#### Decisiones de diseño tecnológico

**¿Por qué Spring Boot 3.5 con Java 17?**
Spring Boot 3.x requiere Java 17 como mínimo y ofrece mejoras significativas en rendimiento, seguridad y soporte a largo plazo (LTS) comparado con versiones anteriores. Java 17 es una versión LTS estable y ampliamente soportada por proveedores cloud.

**¿Por qué PostgreSQL?**
PostgreSQL es un SGBD relacional de código abierto, con soporte completo de ACID, extenso soporte de tipos de datos y excelente rendimiento para consultas analíticas — esencial para el módulo de IA que analiza series temporales de lecturas de consumo.

**¿Por qué JWT para autenticación?**
La autenticación stateless mediante JWT elimina la necesidad de sesiones del lado del servidor, lo que simplifica el escalado horizontal y es compatible con los patrones de arquitectura REST.

**¿Por qué JJWT 0.11.5?**
Es la librería de referencia para JWT en ecosistemas Java, con soporte para los principales algoritmos de firma (HS256, RS256) y una API clara para generación y validación de tokens.

**¿Por qué TypeScript en el frontend?**
TypeScript aporta tipado estático sobre JavaScript, lo que mejora la mantenibilidad del código frontend y reduce errores en tiempo de ejecución, especialmente relevante al modelar los DTOs de la API.



## 5. Diseño del modelo de datos

### 5.1 Entidades principales

El sistema gestiona las siguientes entidades de dominio:

#### `User` — Usuario del sistema

Representa a una persona registrada en la plataforma.

| Atributo | Tipo | Descripción |
|---|---|---|
| `id` | Long (PK) | Identificador único autogenerado |
| `username` | String | Nombre de usuario único para login |
| `email` | String | Correo electrónico único del usuario |
| `password` | String | Contraseña almacenada con hash BCrypt |
| `role` | Enum/String | Rol en el sistema (`ADMIN`, `USER`) |
| `createdAt` | LocalDateTime | Fecha y hora de registro |



#### `Device` — Dispositivo energético

Representa un equipo o aparato eléctrico cuyo consumo se monitorea.

| Atributo | Tipo | Descripción |
|---|---|---|
| `id` | Long (PK) | Identificador único autogenerado |
| `name` | String | Nombre descriptivo del dispositivo |
| `type` | String | Tipo de dispositivo (climatizador, iluminación, etc.) |
| `location` | String | Ubicación física del dispositivo |
| `user` | User (FK) | Usuario propietario del dispositivo |
| `createdAt` | LocalDateTime | Fecha de registro del dispositivo |



#### `EnergyReading` — Lectura de consumo energético

Registra una medición puntual del consumo de un dispositivo.

| Atributo | Tipo | Descripción |
|---|---|---|
| `id` | Long (PK) | Identificador único autogenerado |
| `device` | Device (FK) | Dispositivo al que pertenece la lectura |
| `value` | Double | Valor de consumo en kWh |
| `timestamp` | LocalDateTime | Momento exacto de la lectura |
| `unit` | String | Unidad de medida (por defecto: kWh) |



#### `Alert` — Alerta del sistema

Representa una notificación generada cuando el consumo supera un umbral o se detecta una anomalía.

| Atributo | Tipo | Descripción |
|---|---|---|
| `id` | Long (PK) | Identificador único autogenerado |
| `device` | Device (FK) | Dispositivo que generó la alerta |
| `message` | String | Descripción del motivo de la alerta |
| `severity` | Enum/String | Nivel de severidad (`INFO`, `WARNING`, `CRITICAL`) |
| `resolved` | Boolean | Indica si la alerta ha sido resuelta |
| `createdAt` | LocalDateTime | Momento de creación de la alerta |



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

### 5.3 Datos de entrada, internos y de salida

**Datos de entrada (input):**
- DTOs de registro y login (`RegisterRequest`, `LoginRequest`) enviados por el cliente en formato JSON.
- DTOs de creación de dispositivos, lecturas y alertas.
- Mensajes WebSocket enviados desde el cliente.

**Datos internos:**
- Entidades JPA almacenadas en PostgreSQL.
- Token JWT generado en el servidor (secreto firmado con HMAC-SHA).
- Caché de seguridad (`SecurityContext`) mantenido por el filtro JWT durante el ciclo de vida de cada petición.

**Datos de salida (output):**
- Token JWT retornado tras un login exitoso.
- DTOs de respuesta serializados a JSON para cada endpoint.
- Mensajes WebSocket emitidos en tiempo real a clientes suscritos.
- Predicciones generadas por el módulo IA.



## 6. Descripción de procesos y servicios

### 6.1 Proceso de autenticación (Login)

**Propósito:** Validar las credenciales de un usuario y emitir un token JWT para acceso posterior.

**Entrada:** `{ "username": "string", "password": "string" }`

**Salida:** `{ "token": "eyJhbGciOiJIUzI1NiJ9..." }`

**Flujo:**

```
Cliente                       Backend
  │                              │
  │── POST /api/auth/login ──────►│
  │                              │
  │                    ① Recibe credenciales
  │                    ② Busca usuario en BD (UserDetailsService)
  │                    ③ Compara contraseña con BCrypt
  │                    ④ Si válida → JwtUtil.generateToken()
  │                    ⑤ Retorna token JWT firmado
  │                              │
  │◄── 200 OK { token: "..." } ──│
```

Si las credenciales son incorrectas, el servidor retorna `401 Unauthorized`.



### 6.2 Proceso de autorización por JWT (peticiones protegidas)

**Propósito:** Validar el token JWT en cada petición a rutas protegidas y establecer el contexto de seguridad.

**Flujo por cada request:**

```
  ① Cliente envía: GET /api/devices
     Header: Authorization: Bearer <token>
  
  ② JwtFilter intercepta la petición
  ③ Extrae el token del header Authorization
  ④ JwtUtil.validateToken() verifica firma y expiración
  ⑤ Si válido → carga UserDetails y establece SecurityContext
  ⑥ Spring Security aplica reglas de autorización por rol
  ⑦ Si autorizado → request pasa al Controller
  ⑧ Si no autorizado → retorna 403 Forbidden
```



### 6.3 Servicio de gestión de dispositivos

**Propósito:** Permitir registrar y consultar dispositivos energéticos asociados a usuarios.

**Operaciones:**

| Operación | Descripción | Entrada | Salida |
|---|---|---|---|
| Crear dispositivo | Registra un nuevo dispositivo para el usuario autenticado | `DeviceDTO` (name, type, location) | `DeviceDTO` creado con ID |
| Listar dispositivos | Retorna todos los dispositivos del sistema (admin) o del usuario | — | `List<DeviceDTO>` |



### 6.4 Servicio de lecturas de consumo

**Propósito:** Registrar mediciones de consumo energético y consultarlas.

**Operaciones:**

| Operación | Descripción | Entrada | Salida |
|---|---|---|---|
| Registrar lectura | Guarda una nueva lectura y emite evento WebSocket | `ReadingDTO` (deviceId, value, timestamp) | `ReadingDTO` creado |
| Consultar lecturas | Lista todas las lecturas o filtra por dispositivo | Query params opcionales | `List<ReadingDTO>` |
| Obtener lectura por ID | Retorna una lectura específica | `id` (path param) | `ReadingDTO` |

Cuando se registra una nueva lectura, el servicio **emite un mensaje al canal WebSocket** para que los clientes conectados reciban la actualización en tiempo real:

```
Lectura guardada en BD
        │
        ▼
SimpMessagingTemplate.convertAndSend("/topic/readings", readingDTO)
        │
        ▼
Todos los clientes WebSocket suscritos a /topic/readings reciben el evento
```



### 6.5 Servicio de alertas

**Propósito:** Gestionar alertas de consumo generadas manual o automáticamente.

**Operaciones:**

| Operación | Descripción | Entrada | Salida |
|---|---|---|---|
| Crear alerta | Registra una nueva alerta sobre un dispositivo | `AlertDTO` (deviceId, message, severity) | `AlertDTO` creado |
| Listar alertas | Retorna todas las alertas activas del sistema | — | `List<AlertDTO>` |



### 6.6 Servicio de Inteligencia Artificial (`ia-service`)

**Propósito:** Analizar el historial de lecturas de consumo para generar predicciones y detectar anomalías.

**Proceso de predicción:**

```
① Backend solicita al ia-service predicción para un device_id
② ia-service recupera historial de EnergyReadings para ese dispositivo
③ Aplica modelo de análisis de series temporales
④ Retorna predicción de consumo para el período solicitado
⑤ Backend incluye la predicción en la respuesta al cliente
```

**Datos de entrada al módulo IA:**
- Identificador del dispositivo (`device_id`).
- Rango de fechas del historial de lecturas.
- Período de predicción deseado (próximas N horas/días).

**Datos de salida del módulo IA:**
- Valor de consumo predicho por unidad de tiempo.
- Indicador de confianza de la predicción.
- Alertas de anomalía si el consumo actual se desvía significativamente del patrón histórico.



### 6.7 Comunicación WebSocket en tiempo real

**Propósito:** Proveer un canal bidireccional de comunicación para que el frontend reciba actualizaciones de lecturas sin necesidad de polling.

**Endpoint:** `ws://localhost:8080/ws`

**Topicos de suscripción:**

| Tópico | Descripción |
|---|---|
| `/topic/readings` | Nuevas lecturas de consumo registradas |
| `/topic/alerts` | Nuevas alertas generadas |

**Flujo de conexión:**

```
① Cliente abre conexión WebSocket a ws://localhost:8080/ws
② Spring verifica autenticación (token JWT en handshake)
③ Cliente se suscribe a /topic/readings
④ Cuando el servicio registra una lectura, publica en /topic/readings
⑤ Spring envía el mensaje a todos los clientes suscritos
⑥ Frontend actualiza la UI en tiempo real
```



## 7. Documentación técnica — Especificación API

### 7.1 Convenciones generales

- **Base URL:** `http://localhost:8080`
- **Formato de datos:** JSON (`Content-Type: application/json`)
- **Autenticación:** Header `Authorization: Bearer <JWT_TOKEN>` (requerido en todos los endpoints excepto `/api/auth/**`)
- **Códigos de respuesta:** 200 OK, 201 Created, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 500 Internal Server Error.

### 7.2 Autenticación — Endpoints públicos



#### `POST /api/auth/register`

**Descripción:** Registra un nuevo usuario en el sistema.

**Acceso:** Público (no requiere token).

**Request Body:**

```json
{
  "username": "string",      // Nombre de usuario. Requerido, único.
  "email": "string",         // Email válido. Requerido, único.
  "password": "string"       // Contraseña en texto plano. Requerido, mínimo 6 caracteres.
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

**Errores posibles:**
- `400 Bad Request` — Campos inválidos o incompletos.
- `409 Conflict` — Username o email ya registrado.



#### `POST /api/auth/login`

**Descripción:** Autentica un usuario y retorna un token JWT.

**Acceso:** Público.

**Request Body:**

```json
{
  "username": "string",   // Nombre de usuario registrado. Requerido.
  "password": "string"    // Contraseña. Requerido.
}
```

**Respuesta exitosa — 200 OK:**

```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1c2VybmFtZSIsImlhdCI6MTY..."
}
```

**Errores posibles:**
- `401 Unauthorized` — Credenciales incorrectas.



### 7.3 Dispositivos — Endpoints protegidos

> Todos los endpoints siguientes requieren: `Authorization: Bearer <token>`



#### `GET /api/devices`

**Descripción:** Lista todos los dispositivos registrados en el sistema.

**Parámetros:** Ninguno.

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

**Descripción:** Registra un nuevo dispositivo.

**Request Body:**

```json
{
  "name": "string",       // Nombre descriptivo. Requerido.
  "type": "string",       // Tipo de dispositivo. Requerido.
  "location": "string"    // Ubicación física. Opcional.
}
```

**Respuesta exitosa — 201 Created:** Objeto `Device` creado con su `id`.



### 7.4 Lecturas de consumo — Endpoints protegidos



#### `GET /api/readings`

**Descripción:** Retorna todas las lecturas de consumo energético del sistema.

**Parámetros de query (opcionales):**

| Parámetro | Tipo | Descripción |
|---|---|---|
| `deviceId` | Long | Filtra lecturas por dispositivo |
| `from` | ISO DateTime | Fecha inicial del rango |
| `to` | ISO DateTime | Fecha final del rango |

**Respuesta exitosa — 200 OK:** Lista de objetos `EnergyReading`.



#### `GET /api/readings/{id}`

**Descripción:** Retorna una lectura específica por su identificador.

**Parámetros de ruta:**
- `id` (Long, requerido): Identificador de la lectura.

**Respuesta exitosa — 200 OK:** Objeto `EnergyReading`.

**Errores:** `404 Not Found` si el ID no existe.



### 7.5 Alertas — Endpoints protegidos



#### `GET /api/alerts`

**Descripción:** Lista todas las alertas activas del sistema.

**Respuesta exitosa — 200 OK:** Lista de objetos `Alert`.



#### `POST /api/alerts`

**Descripción:** Crea una nueva alerta manualmente.

**Request Body:**

```json
{
  "deviceId": 1,            // ID del dispositivo. Requerido.
  "message": "string",      // Descripción de la alerta. Requerido.
  "severity": "WARNING"     // Nivel: INFO | WARNING | CRITICAL. Requerido.
}
```

**Respuesta exitosa — 201 Created:** Objeto `Alert` creado.



### 7.6 WebSocket



#### Endpoint de conexión: `ws://localhost:8080/ws`

**Descripción:** Canal WebSocket principal para comunicación en tiempo real.

**Autenticación:** Token JWT enviado en el handshake de conexión.

**Tópicos de suscripción disponibles:**

| Tópico | Tipo de mensaje | Descripción |
|---|---|---|
| `/topic/readings` | `EnergyReadingDTO` | Nueva lectura registrada en el sistema |
| `/topic/alerts` | `AlertDTO` | Nueva alerta generada |

**Ejemplo de mensaje recibido en `/topic/readings`:**

```json
{
  "id": 42,
  "deviceId": 3,
  "value": 1.75,
  "timestamp": "2026-05-27T14:23:10",
  "unit": "kWh"
}
```

**Documentación interactiva completa:** Acceder a `http://localhost:8080/swagger-ui.html` con el servidor activo para explorar y probar todos los endpoints.



## 8. Seguridad

### 8.1 Modelo de seguridad

GridMind implementa autenticación **stateless** basada en JWT con la librería JJWT 0.11.5, integrada con Spring Security 6. No se usan sesiones del lado del servidor: cada petición es autónoma y se autentica por el token incluido en el header HTTP.

### 8.2 Componentes de seguridad

| Componente | Clase / Archivo | Responsabilidad |
|---|---|---|
| `JwtUtil` | `security/JwtUtil.java` | Genera, firma (HMAC-SHA256) y valida tokens. Extrae claims: usuario, expiración, roles. |
| `JwtFilter` | `security/JwtFilter.java` | Interceptor `OncePerRequestFilter`. Procesa el header `Authorization: Bearer` en cada request. |
| `SecurityConfig` | `security/SecurityConfig.java` | Define rutas públicas (`/api/auth/**`, `/swagger-ui.html`, `/v3/api-docs/**`). Configura CORS y deshabilita CSRF (stateless). |
| `UserDetailsService` | `security/UserDetailsService.java` | Implementación que carga el usuario desde PostgreSQL para validación por Spring Security. |
| `PasswordEncoder` | (bean en `SecurityConfig`) | BCrypt para almacenamiento y verificación segura de contraseñas. |

### 8.3 Flujo completo de autenticación y autorización

```
┌─────────────────────────────────────────────────────────────┐
│ 1. POST /api/auth/login { username, password }              │
│                                                             │
│    UserDetailsService → carga user de PostgreSQL            │
│    BCryptPasswordEncoder → compara contraseñas              │
│    JwtUtil.generateToken() → firma JWT con secreto          │
│                                                             │
│    Respuesta: { "token": "eyJ..." }                         │
└─────────────────────────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│ 2. GET /api/devices                                         │
│    Header: Authorization: Bearer eyJ...                     │
│                                                             │
│    JwtFilter intercepta la petición                         │
│    → Extrae token del header                                │
│    → JwtUtil.validateToken() → verifica firma y expiración  │
│    → Carga UserDetails → SecurityContextHolder.setAuth()    │
│                                                             │
│    Spring Security → verifica rol del usuario               │
│    → Si autorizado: pasa al Controller                      │
│    → Si no: retorna 403 Forbidden                           │
└─────────────────────────────────────────────────────────────┘
```

### 8.4 Buenas prácticas implementadas

- Las contraseñas se almacenan con hash BCrypt (factor de costo por defecto de Spring).
- Los tokens JWT tienen tiempo de expiración configurable.
- CSRF está deshabilitado (correcto en APIs stateless, donde las peticiones se autentican por header, no por cookie).
- Las rutas de Swagger (`/swagger-ui.html`, `/v3/api-docs/**`) deben abrirse explícitamente en `SecurityConfig`; en producción se recomienda protegerlas o eliminarlas.
- El secreto JWT debe gestionarse como variable de entorno, nunca en el código fuente.



## 9. Docker y despliegue

### 9.1 Dockerfile multi-stage

El `Dockerfile` del proyecto usa una estrategia de dos etapas que separa la construcción del artefacto de la imagen de ejecución, resultando en imágenes de producción más pequeñas y seguras:

```dockerfile
# ── Etapa 1: Compilación ──────────────────────────────────
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean package -DskipTests

# ── Etapa 2: Imagen liviana de ejecución ─────────────────
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

> **Nota de compatibilidad:** La imagen base usa JRE 21 (Temurin), mientras que el `pom.xml` configura `java.version=17`. El bytecode compilado para Java 17 ejecuta correctamente sobre JRE 21 (compatibilidad hacia adelante garantizada por la JVM).

### 9.2 Construcción y ejecución con Docker

```bash
# Construir la imagen Docker
docker build -t gridmind-backend .

# Ejecutar el contenedor con variables de entorno
docker run -p 8080:8080 \
  -e SPRING_DATASOURCE_URL=jdbc:postgresql://host:5432/gridmind \
  -e SPRING_DATASOURCE_USERNAME=usuario \
  -e SPRING_DATASOURCE_PASSWORD=contraseña \
  gridmind-backend
```

### 9.3 Recomendación: Docker Compose para entorno completo

Para levantar el backend junto con PostgreSQL en un solo comando, se recomienda usar Docker Compose (archivo no incluido en el repositorio actual, pero sugerido para entornos de desarrollo):

```yaml
# docker-compose.yml (recomendado crear en la raíz del proyecto)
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
```

```bash
docker-compose up --build
```

### 9.4 Estructura de archivos del proyecto (completa)

#### Backend

```
repositoriopruebagrindmide/
├── .mvn/wrapper/              # Maven Wrapper binaries (mvn-wrapper.jar, .properties)
├── .vscode/                   # Configuración del editor VS Code
├── docs/                      # Documentación técnica adicional
├── src/
│   └── main/
│       ├── java/com/gridmind/backend/
│       │   ├── controller/    # REST Controllers (@RestController)
│       │   ├── service/       # Lógica de negocio (@Service)
│       │   ├── repository/    # Spring Data JPA (JpaRepository)
│       │   ├── model/         # Entidades JPA (@Entity) y DTOs
│       │   └── security/      # JWT, filtros, SecurityConfig
│       └── resources/
│           └── application.properties
├── frontend                   # Referencia al repositorio frontend
├── ia-service                 # Módulo de Inteligencia Artificial
├── Dockerfile                 # Imagen Docker multi-stage
├── pom.xml                    # Dependencias y configuración Maven
├── mvnw / mvnw.cmd            # Maven Wrapper (Linux/Windows)
├── test-websocket.html        # Herramienta de prueba manual WebSocket
└── README.md
```

#### Frontend

```
repositoriogridmidefronted/
└── gridmind-frontend-main/
    ├── src/                   # Código fuente TypeScript
    │   ├── components/        # Componentes de UI reutilizables
    │   ├── services/          # Llamadas a la API REST y WebSocket
    │   └── views/             # Páginas/vistas de la aplicación
    ├── package.json           # Dependencias npm
    └── tsconfig.json          # Configuración TypeScript
```



## 10. Conclusiones

### 10.1 Aspectos destacados del proyecto

GridMind es un sistema backend completo y funcional que integra de forma coherente múltiples tecnologías modernas del ecosistema Java: Spring Boot, Spring Security, JPA/Hibernate, WebSocket y JWT, junto con un módulo de IA y una interfaz web en TypeScript.

La decisión de usar Spring Boot 3.5 con Java 17 garantiza soporte a largo plazo y compatibilidad con las mejores prácticas actuales del ecosistema. La arquitectura en capas facilita el mantenimiento y la extensión del sistema, y el uso de Docker permite un despliegue reproducible en cualquier entorno.

### 10.2 Desafíos y decisiones adoptadas

**Autenticación stateless vs. sesiones:** Se optó por JWT en lugar de sesiones de servidor, lo que simplifica el escalado pero requiere gestionar correctamente la expiración y revocación de tokens. La decisión fue correcta para una API REST moderna.

**Separación backend/frontend en repositorios distintos:** Esta decisión permite desarrollar y desplegar ambas partes de forma independiente, aunque requiere configurar correctamente CORS en el backend (`SecurityConfig`) para permitir las peticiones cross-origin desde el frontend.

**Compatibilidad Java 17 vs. imagen Docker Java 21:** El `pom.xml` compila para Java 17 pero el Dockerfile usa JRE 21. Esto es intencional: permite aprovechar mejoras de rendimiento del JRE 21 manteniendo el código fuente compatible con Java 17. Sin embargo, se recomienda unificar ambas versiones en futuras iteraciones para evitar confusiones.

**Módulo IA como componente separado:** El diseño del `ia-service` como módulo independiente es una decisión arquitectónica que facilita su evolución autónoma (por ejemplo, reemplazarlo por un servicio externo en Python/scikit-learn si el proyecto crece) sin afectar el resto del sistema.

### 10.3 Limitaciones conocidas y trabajo futuro

- El sistema carece actualmente de un mecanismo de **revocación de tokens JWT** (logout activo); una mejora sería implementar una lista negra de tokens en Redis.
- La configuración actual de Docker no incluye un `docker-compose.yml` oficial; se recomienda añadirlo para simplificar el despliegue en entornos de desarrollo y CI/CD.
- El módulo de IA puede enriquecerse con modelos de machine learning más sofisticados (LSTM, Prophet) para predicciones de series temporales energéticas a largo plazo.
- Se recomienda añadir pruebas de integración con Testcontainers para probar la capa de persistencia contra una instancia real de PostgreSQL en el pipeline de CI.
- Las variables de configuración sensibles (secreto JWT, credenciales de BD) deben migrarse a un gestor de secretos (Vault, AWS Secrets Manager) en entornos de producción.

### 10.4 Experiencia y aprendizajes

El desarrollo de GridMind ofrece experiencia práctica en la integración de los componentes más relevantes del ecosistema Spring Boot moderno: la cadena de seguridad de Spring Security con JWT es uno de los aspectos más complejos y mejor implementados del proyecto. La incorporación de WebSocket para comunicación en tiempo real añade una dimensión adicional de valor al sistema, transformándolo de una API REST estática a una plataforma de monitoreo verdaderamente en tiempo real.



