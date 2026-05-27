# GridMind — Wiki Técnica

> **Intelligent Energy Management Platform**  
> Repositorio: `juansem08/repositoriopruebagrindmide` · Rama: `main` · 87 commits

---

## Tabla de contenidos

1. [Descripción del proyecto](#1-descripción-del-proyecto)
2. [Arquitectura](#2-arquitectura)
3. [Estructura de archivos](#3-estructura-de-archivos)
4. [Dependencias](#4-dependencias)
5. [Instalación y configuración](#5-instalación-y-configuración)
6. [API REST](#6-api-rest)
7. [Seguridad](#7-seguridad)
8. [Docker y despliegue](#8-docker-y-despliegue)

---

## 1. Descripción del proyecto

GridMind es una plataforma backend de gestión inteligente de energía, construida sobre Spring Boot 3.5 con Java 17. Expone una API REST segura, comunicación en tiempo real vía WebSocket, autenticación JWT y un módulo dedicado de inteligencia artificial para el análisis y predicción del consumo energético.

| Atributo | Valor |
|---|---|
| Lenguaje principal | Java (97.5%) |
| Otros lenguajes | HTML 2.1%, Dockerfile 0.4% |
| Build tool | Maven (wrapper incluido) |
| Framework | Spring Boot 3.5.11 |
| Versión Java | Java 17 (compatible con 21) |
| Base de datos | PostgreSQL |
| Contenedor | Docker (multi-stage) |
| Documentación API | OpenAPI 3 / Swagger |

---

## 2. Arquitectura

El proyecto sigue una arquitectura en capas clásica de Spring Boot, separando claramente las responsabilidades entre presentación, negocio y acceso a datos.

### Capas del sistema

| Capa | Componentes | Responsabilidad |
|---|---|---|
| Presentación | Controllers, REST API, WebSocket | Recibe y responde peticiones HTTP/WS |
| Negocio | Services, IA Service | Lógica de negocio y procesamiento inteligente |
| Persistencia | Repositories, JPA/Hibernate | Acceso y mapeo de datos a PostgreSQL |
| Seguridad | Spring Security, JWT Filter | Autenticación y autorización stateless |

### Módulos del proyecto

| Directorio / Módulo | Descripción |
|---|---|
| `src/` | Código fuente principal: controllers, services, repositories, entities, security |
| `ia-service` | Módulo de inteligencia artificial para análisis y predicciones energéticas |
| `frontend` | Referencia al cliente o integración front-end del sistema |
| `docs/` | Documentación técnica adicional del proyecto |
| `.mvn/wrapper/` | Maven Wrapper para ejecución sin instalación previa de Maven |
| `test-websocket.html` | Herramienta de prueba manual para la conexión WebSocket |

---

## 3. Estructura de archivos

```
repositoriopruebagrindmide/
├── .mvn/wrapper/              # Maven Wrapper binaries
├── .vscode/                   # Configuración del editor
├── docs/                      # Documentación adicional
├── src/
│   └── main/
│       ├── java/com/gridmind/backend/
│       │   ├── controller/    # REST Controllers
│       │   ├── service/       # Lógica de negocio
│       │   ├── repository/    # Spring Data JPA
│       │   ├── model/         # Entidades JPA
│       │   └── security/      # JWT, filtros, configuración
│       └── resources/
│           └── application.properties
├── frontend                   # Módulo front-end
├── ia-service                 # Módulo IA
├── Dockerfile
├── pom.xml
├── mvnw / mvnw.cmd
├── test-websocket.html
└── README.md
```

### Convenciones de código

| Convención | Detalle |
|---|---|
| Lombok | Reduce boilerplate con `@Data`, `@Builder`, `@AllArgsConstructor` |
| Bean Validation | Anotaciones `@Valid` y constraints en DTOs de entrada |
| Spring Data JPA | Repositorios con métodos derivados y `@Query` personalizadas |
| Package raíz | `com.gridmind.backend` |
| GroupId Maven | `com.gridmind` |
| ArtifactId Maven | `backend` |

---

## 4. Dependencias

### Spring Boot Starters

| Artefacto | Versión | Propósito |
|---|---|---|
| `spring-boot-starter-web` | 3.5.11 | API REST con Tomcat embebido |
| `spring-boot-starter-data-jpa` | 3.5.11 | Persistencia con Hibernate/JPA |
| `spring-boot-starter-security` | 3.5.11 | Autenticación y autorización |
| `spring-boot-starter-validation` | 3.5.11 | Validación de entradas con Bean Validation |
| `spring-boot-starter-websocket` | 3.5.11 | Comunicación bidireccional en tiempo real |
| `spring-boot-devtools` | runtime | Hot reload en desarrollo |

### Seguridad JWT

| Artefacto | Versión | Propósito |
|---|---|---|
| `jjwt-api` | 0.11.5 | API pública para crear y parsear JWT |
| `jjwt-impl` | 0.11.5 (runtime) | Implementación del algoritmo de firma |
| `jjwt-jackson` | 0.11.5 (runtime) | Serialización JSON de los claims del token |

### Base de datos y utilitarios

| Artefacto | Scope | Propósito |
|---|---|---|
| `postgresql` | runtime | Driver JDBC para PostgreSQL |
| `lombok` | opcional | Generación de código en tiempo de compilación |
| `springdoc-openapi-starter-webmvc-ui` | 2.8.0 | Swagger UI / OpenAPI 3 automático |
| `spring-security-test` | test | Utilidades de prueba para Spring Security |

---

## 5. Instalación y configuración

### Prerrequisitos

- Java 17+ instalado (`java -version`)
- Maven **no requerido** globalmente — el wrapper `mvnw` está incluido
- PostgreSQL corriendo con una base de datos creada

### Pasos

```bash
# 1. Clonar el repositorio
git clone https://github.com/juansem08/repositoriopruebagrindmide.git
cd repositoriopruebagrindmide

# 2. Ejecutar (Linux/Mac)
./mvnw spring-boot:run

# 2. Ejecutar (Windows)
mvnw.cmd spring-boot:run
```

El servidor quedará disponible en `http://localhost:8080`.

### Configuración de base de datos

Editar `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/gridmind
spring.datasource.username=tu_usuario
spring.datasource.password=tu_contraseña
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=false
```

### Documentación Swagger

Con el servidor corriendo, acceder a:

```
http://localhost:8080/swagger-ui.html
```

---

## 6. API REST

> Los endpoints exactos son generados automáticamente por Swagger/OpenAPI. Los siguientes son inferidos de la estructura del proyecto y el dominio de gestión energética.

### Autenticación (pública)

| Método | Endpoint | Descripción |
|---|---|---|
| `POST` | `/api/auth/login` | Enviar credenciales, retorna token JWT |
| `POST` | `/api/auth/register` | Registrar nuevo usuario en el sistema |

### Recursos energéticos (requieren JWT)

| Método | Endpoint | Descripción |
|---|---|---|
| `GET` | `/api/devices` | Listar todos los dispositivos registrados |
| `POST` | `/api/devices` | Registrar un nuevo dispositivo |
| `GET` | `/api/readings` | Consultar lecturas de consumo energético |
| `GET` | `/api/readings/{id}` | Lectura específica por ID |
| `GET` | `/api/alerts` | Listar alertas del sistema |
| `POST` | `/api/alerts` | Crear nueva alerta |

### WebSocket

| Endpoint | Acceso | Descripción |
|---|---|---|
| `ws://localhost:8080/ws` | Autenticada | Canal principal de datos en tiempo real |

Para probar WebSocket manualmente, abrir el archivo `test-websocket.html` en el navegador con el servidor en ejecución.

---

## 7. Seguridad

El proyecto implementa autenticación stateless mediante **JSON Web Tokens (JWT)** con la librería JJWT 0.11.5, integrada con Spring Security.

### Flujo de autenticación

1. El cliente envía credenciales a `POST /api/auth/login`
2. Spring Security valida las credenciales contra PostgreSQL (`UserDetailsService`)
3. El servidor genera y firma un token JWT con el secreto configurado
4. El cliente almacena el token e incluye `Authorization: Bearer <token>` en cada petición
5. El `JwtFilter` intercepta cada request, valida el token y establece el `SecurityContext`
6. Spring Security aplica las reglas de autorización según los roles del usuario

### Componentes de seguridad

| Componente | Responsabilidad |
|---|---|
| `JwtUtil` | Genera, firma y valida tokens. Extrae claims (usuario, expiración, roles) |
| `JwtFilter` | Interceptor que procesa el header `Authorization` en cada request |
| `SecurityConfig` | Define rutas públicas (`/api/auth/**`) y protegidas. Configura CORS y CSRF |
| `UserDetailsService` | Carga el usuario desde PostgreSQL para que Spring Security lo valide |
| `PasswordEncoder` | BCrypt para almacenamiento seguro de contraseñas |

---

## 8. Docker y despliegue

El proyecto incluye un `Dockerfile` multi-stage que separa la fase de compilación (Maven + JDK 21) de la fase de ejecución (JRE 21 liviano).

### Dockerfile

```dockerfile
# Etapa 1 — Compilar
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean package -DskipTests

# Etapa 2 — Imagen liviana de ejecución
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Comandos

```bash
# Construir la imagen
docker build -t gridmind-backend .

# Ejecutar con variables de entorno
docker run -p 8080:8080 \
  -e SPRING_DATASOURCE_URL=jdbc:postgresql://host:5432/gridmind \
  -e SPRING_DATASOURCE_USERNAME=usuario \
  -e SPRING_DATASOURCE_PASSWORD=contraseña \
  gridmind-backend
```

> **Nota:** La imagen base usa Java 21 (Temurin) mientras que el `pom.xml` configura `java.version=17`. El JAR compilado con target 17 ejecuta correctamente sobre JRE 21.

---

*GridMind Wiki · generado mayo 2026*
