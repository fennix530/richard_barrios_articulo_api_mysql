# Articulo API MySQL

API REST desarrollada con Spring Boot, Spring Data JPA y MySQL para la gestión de artículos.

## Tecnologías utilizadas

- Java 17
- Spring Boot
- Spring Data JPA
- Hibernate
- MySQL / MariaDB
- Maven
- Postman
- Visual Studio Code

## Requisitos

- Java 17
- MySQL o MariaDB
- Maven (o Maven Wrapper incluido en el proyecto)

## Base de datos

Crear la base de datos:

```sql
CREATE DATABASE articulos_db;
```

## Configuración

Editar el archivo:

`src/main/resources/application.properties`

Ejemplo:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/articulos_db?useSSL=false&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

## Ejecución

Desde la raíz del proyecto:

```bash
.\mvnw.cmd spring-boot:run
```

La aplicación quedará disponible en:

```text
http://localhost:8080
```

## Endpoints disponibles

### Listar artículos

GET

```http
/api/articulos
```

### Obtener artículo por ID

GET

```http
/api/articulos/{id}
```

### Crear artículo

POST

```http
/api/articulos
```

Body:

```json
{
  "nombre": "Teclado",
  "precio": 15000
}
```

### Actualizar artículo

PUT

```http
/api/articulos/{id}
```

Body:

```json
{
  "nombre": "Teclado Mecánico",
  "precio": 25000
}
```

### Eliminar artículo

DELETE

```http
/api/articulos/{id}
```

## Pruebas realizadas

- Crear artículo (POST)
- Listar artículos (GET)
- Obtener artículo por ID (GET)
- Actualizar artículo (PUT)
- Eliminar artículo (DELETE)
- Validación de recursos inexistentes (404 Not Found)

## Repositorio GitHub

https://github.com/fennix530/richard_barrios_articulo_api_mysql

## Video demostrativo

https://youtu.be/pr8KLwn91PA