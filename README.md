# Catálogo de Productos Institucionales

Aplicación Full-Stack para la administración de un catálogo de productos institucionales. Incluye API REST con seguridad JWT, búsqueda con filtros y paginación, generación de reportes en Excel (Base64) y una interfaz web construida en Angular.

Proyecto desarrollado como examen técnico Full-Stack.

---

## Tabla de contenido

- [Arquitectura](#arquitectura)
- [Tecnologías](#tecnologías)
- [Requisitos previos](#requisitos-previos)
- [Puesta en marcha](#puesta-en-marcha)
  - [1. Base de datos (MariaDB)](#1-base-de-datos-mariadb)
  - [2. Backend (Spring Boot)](#2-backend-spring-boot)
  - [3. Frontend (Angular)](#3-frontend-angular)
- [Autenticación](#autenticación)
- [Endpoints principales](#endpoints-principales)
- [Documentación de la API (Swagger)](#documentación-de-la-api-swagger)
- [Reporte Excel](#reporte-excel)
- [Estructura del proyecto](#estructura-del-proyecto)

---

## Arquitectura

El sistema se compone de dos aplicaciones independientes que se comunican vía HTTP:

- **Backend:** API REST stateless. Valida un token JWT en cada petición mediante un filtro de seguridad. Persiste en MariaDB a través de Spring Data JPA.
- **Frontend:** SPA (Single Page Application) que consume la API. Almacena el JWT y lo adjunta automáticamente a cada petición mediante un interceptor HTTP.

La paginación y el filtrado se resuelven del lado del servidor para optimizar el tráfico y el consumo de recursos: el cliente solicita únicamente la página que necesita.

---

## Tecnologías

**Backend**
- Java 17
- Spring Boot 3.5 (Web, Data JPA, Security, Validation)
- JWT (jjwt 0.12.x)
- Apache POI (generación de Excel)
- springdoc-openapi (Swagger UI)
- Maven

**Frontend**
- Angular 21
- Angular Material
- TypeScript
- RxJS

**Base de datos**
- MariaDB 11

---

## Requisitos previos

Asegúrate de tener instalado:

- **Java 17** o superior — `java -version`
- **Maven 3.8+** — `mvn -version`
- **Node.js 20+** y **npm** — `node -v`
- **Angular CLI 21** — `ng version`
- **MariaDB 11** (local) o **Docker** (alternativa)

---

## Puesta en marcha

### 1. Base de datos (MariaDB)

El proyecto utiliza una base de datos MariaDB local llamada `catalogo_institucional`.

**Crear la base de datos:**

```sql
CREATE DATABASE catalogo_institucional
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
```

**Crear las tablas:**

Ejecuta el script ubicado en `scripts/01_create_schema.sql` (incluido en el repositorio). Crea las tablas `producto` y `usuario` con sus índices y restricciones.

> Alternativa con Docker: si prefieres no instalar MariaDB localmente, puedes levantarla en un contenedor:
> ```bash
> docker run -d --name mariadb-examen \
>   -e MARIADB_ROOT_PASSWORD=root123 \
>   -e MARIADB_DATABASE=catalogo_institucional \
>   -e MARIADB_USER=examen \
>   -e MARIADB_PASSWORD=examen123 \
>   -p 3306:3306 \
>   mariadb:11
> ```

### 2. Backend (Spring Boot)

Configura la conexión en `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mariadb://localhost:3306/catalogo_institucional
spring.datasource.username=TU_USUARIO
spring.datasource.password=TU_PASSWORD
spring.datasource.driver-class-name=org.mariadb.jdbc.Driver

spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=true

jwt.secret=ClaveSecretaExamenInstitucional2026SuperSeguraCambiarEnProd
jwt.expiration=3600000
```

Compila y arranca:

```bash
cd catalogo-unico
mvn clean install
mvn spring-boot:run
```

El backend queda disponible en **http://localhost:8080**.

### 3. Frontend (Angular)

Configura la URL del backend en `src/environments/environment.ts`:

```typescript
export const environment = {
  production: false,
  apiUrl: 'http://localhost:8080/api'
};
```

Instala dependencias y arranca:

```bash
cd catalogo-front
npm install
ng serve
```

El frontend queda disponible en **http://localhost:4200**.

---

## Autenticación

La autenticación se realiza contra la tabla `usuario`, con contraseñas almacenadas de forma segura mediante **hash BCrypt**. El flujo es:

1. El cliente envía usuario y contraseña a `POST /api/auth/login`.
2. El backend valida las credenciales contra la base de datos y, si son correctas, emite un **token JWT**.
3. El cliente adjunta el token en el header `Authorization: Bearer <token>` en cada petición posterior.
4. Un filtro de seguridad valida el token en cada petición; si es inválido o ausente, responde `401`.

**Credenciales de prueba:**

| Usuario | Contraseña |
|---------|------------|
| admin   | admin123   |

> El usuario inicial se inserta mediante el script de base de datos (con la contraseña ya hasheada en BCrypt).

---

## Endpoints principales

| Método | Endpoint                     | Descripción                              | Autenticación |
|--------|------------------------------|------------------------------------------|:-------------:|
| POST   | `/api/auth/login`            | Inicia sesión y devuelve un JWT          | No            |
| GET    | `/api/productos`             | Lista productos con filtros y paginación | Sí            |
| GET    | `/api/productos/{id}`        | Obtiene un producto por su ID            | Sí            |
| POST   | `/api/productos`             | Crea un nuevo producto                   | Sí            |
| PUT    | `/api/productos/{id}`        | Actualiza un producto existente          | Sí            |
| GET    | `/api/productos/reporte`     | Genera reporte Excel (Base64)            | Sí            |

**Parámetros de búsqueda** (`GET /api/productos`):

- `nombre` — filtro parcial por nombre
- `clave` — filtro parcial por clave
- `precioMin` / `precioMax` — rango de precios
- `page` / `size` — paginación
- `sort` — ordenamiento (ej. `precio,desc`)

---

## Documentación de la API (Swagger)

Con el backend en ejecución, la documentación interactiva está disponible en:

- **Swagger UI:** http://localhost:8080/swagger-ui.html
- **OpenAPI JSON:** http://localhost:8080/v3/api-docs

Para probar endpoints protegidos desde Swagger:

1. Ejecuta `POST /api/auth/login` con las credenciales de prueba y copia el token de la respuesta.
2. Pulsa el botón **Authorize** (arriba a la derecha) y pega el token.
3. Ahora puedes ejecutar cualquier endpoint protegido.

---

## Reporte Excel

El endpoint `GET /api/productos/reporte` genera el archivo **en memoria** (sin escribirlo en disco), lo codifica en **Base64** y lo devuelve dentro de un JSON:

```json
{
  "status": 200,
  "message": "Reporte generado correctamente",
  "fileName": "productos.xlsx",
  "fileBase64": "UEsDBBQA...=="
}
```

El frontend decodifica el Base64, reconstruye el archivo `.xlsx` y dispara la descarga en el navegador. El reporte respeta los filtros de búsqueda aplicados en el tablero.

---

## Estructura del proyecto

```
.
├── catalogo-unico/                  # Backend (Spring Boot)
│   ├── src/main/java/...
│   │   ├── config/                  # Seguridad, CORS, OpenAPI
│   │   ├── controller/              # Controladores REST
│   │   ├── dto/                     # Objetos de transferencia
│   │   ├── entity/                  # Entidades JPA
│   │   ├── exception/               # Manejo global de errores
│   │   ├── mapper/                  # Conversión entidad <-> DTO
│   │   ├── repository/              # Repositorios y Specifications
│   │   ├── security/                # JWT (servicio y filtro)
│   │   └── service/                 # Lógica de negocio
│   └── src/main/resources/
│       └── application.properties
│
├── catalogo-front/                  # Frontend (Angular)
│   └── src/app/
│       ├── core/                    # Servicios, interceptor, guard
│       ├── features/                # Login, tablero, formulario
│       └── interface/               # Interfaces / modelos
│
├── scripts/
│   └── 01_create_schema.sql         # Script de creación de BD
│
└── README.md
```

---

## Notas

- Las validaciones se aplican en dos capas: en el frontend (feedback inmediato) y en el backend (Bean Validation), ya que nunca debe confiarse únicamente en la validación del cliente.
- El identificador de negocio de cada producto se genera automáticamente en el servidor con el formato `PRD-AAAAMMDD-HHMMSS-####`.
- La sesión es stateless: el servidor no guarda estado, cada petición se autentica con su propio token.
