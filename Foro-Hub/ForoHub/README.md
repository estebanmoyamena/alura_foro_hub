📋 Descripción del Proyecto
ForoHub es una API RESTful moderna desarrollada con Spring Boot 3 que implementa un sistema de foros completo con autenticación JWT, roles de usuario, sistema de votación y gestión de contenido. Este proyecto demuestra las mejores prácticas de desarrollo con Spring Boot y arquitectura hexagonal.

🚀 Características Principales
🔐 Autenticación JWT - Sistema seguro de autenticación con tokens

👥 Roles de Usuario - USER, MODERATOR, ADMIN con permisos granularizados

🗳️ Sistema de Votos - Upvotes/downvotes para temas y comentarios

🏷️ Etiquetas Categorizadas - Organización de contenido por categorías

🔍 Búsqueda Avanzada - Filtrado multicriterio con paginación

📊 Sistema de Reputación - Puntos de reputación para usuarios

📝 Documentación Completa - OpenAPI 3.0 con Swagger UI

🛡️ Validación de Datos - Validaciones robustas con Bean Validation

🗄️ Migraciones - Control de versiones de base de datos con Flyway

🧪 Tests - Suite completa de pruebas unitarias e integración

🛠️ Tecnologías Utilizadas
Java 17 - Lenguaje de programación

Spring Boot 3.2.0 - Framework principal

Spring Security - Autenticación y autorización

JWT - Tokens de autenticación

PostgreSQL - Base de datos principal

H2 - Base de datos para testing

Flyway - Migraciones de base de datos

OpenAPI 3.0 - Documentación de API

Lombok - Reducción de código boilerplate

JUnit 5 & Mockito - Testing

📦 Estructura del Proyecto
text
src/
├── main/
│   ├── java/com/forohub/
│   │   ├── adapter/          # Adaptadores hexagonal architecture
│   │   │   ├── in/web/       # Controladores
│   │   │   └── out/persistence/ # Entidades y repositorios
│   │   ├── domain/           # Lógica de negocio
│   │   └── application/      # Servicios y casos de uso
│   └── resources/
│       ├── db/migration/     # Scripts de migración
│       └── application.properties
└── test/                     # Pruebas unitarias e integración
⚙️ Configuración e Instalación
Prerrequisitos
Java 17 o superior

PostgreSQL 12+

Maven 3.6+

IntelliJ IDEA (recomendado)

1. Clonar el Repositorio
   bash
   git clone https://github.com/tu-usuario/forohub.git
   cd forohub
2. Configurar Base de Datos
   sql
   CREATE DATABASE forohub;
   CREATE USER forohub_user WITH PASSWORD 'password';
   GRANT ALL PRIVILEGES ON DATABASE forohub TO forohub_user;
3. Configurar Application Properties
   properties
# Database
spring.datasource.url=jdbc:postgresql://localhost:5432/forohub
spring.datasource.username=forohub_user
spring.datasource.password=password

# JWT Secret (cambiar en producción)
jwt.secret=mySuperSecretKeyForJWTGeneration2024
jwt.expiration=86400000
4. Ejecutar Migraciones
   bash
   mvn flyway:migrate
5. Ejecutar la Aplicación
   bash
   mvn spring-boot:run
   📡 Endpoints de la API
   Autenticación
   POST /api/auth/register - Registrar nuevo usuario

POST /api/auth/login - Iniciar sesión

Temas (Topics)
GET /api/topics - Listar temas (con filtros)

POST /api/topics - Crear nuevo tema (USER)

GET /api/topics/{id} - Obtener tema por ID

PUT /api/topics/{id} - Actualizar tema (AUTHOR/MOD)

DELETE /api/topics/{id} - Eliminar tema (MOD/ADMIN)

Comentarios
GET /api/topics/{topicId}/comments - Listar comentarios

POST /api/topics/{topicId}/comments - Crear comentario (USER)

PUT /api/comments/{id} - Actualizar comentario (AUTHOR/MOD)

DELETE /api/comments/{id} - Eliminar comentario (MOD/ADMIN)

Usuarios
GET /api/users/me - Perfil del usuario actual

GET /api/users/{username} - Perfil público de usuario

PUT /api/users/me - Actualizar perfil propio

👤 Roles y Permisos
Rol	Permisos
USER	Crear temas/comentarios, votar, editar propio contenido
MODERATOR	Todo lo de USER + moderar contenido, eliminar temas/comentarios
ADMIN	Todo lo de MODERATOR + gestionar usuarios, configuraciones
🧪 Ejecutar Tests
bash
# Todos los tests
mvn test

# Tests con cobertura
mvn test jacoco:report

# Tests específicos
mvn test -Dtest=TopicServiceTest
📊 Base de Datos
Diagrama ER
text
Users → Topics → Comments
↓       ↓
Votes    Tags
Tablas Principales
users - Información de usuarios y credenciales

topics - Temas del foro con metadatos

comments - Comentarios en temas (con respuestas anidadas)

tags - Etiquetas para categorizar contenido

user_votes - Registro de votos de usuarios

🔐 Seguridad
JWT-based authentication

BCrypt password encoding

Role-based authorization

SQL injection prevention

XSS protection

CORS configuration

🚀 Despliegue
Docker (Recomendado)
bash
docker build -t forohub .
docker run -p 8080:8080 forohub
Traditional Deployment
bash
mvn clean package
java -jar target/forohub-1.0.0.jar
📈 Monitoreo y Logs
La aplicación incluye:

Logging con SLF4J

Health checks en /actuator/health

Metrics en /actuator/metrics

Info de aplicación en /actuator/info