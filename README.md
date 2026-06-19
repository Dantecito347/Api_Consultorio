# API1 - Consultorio Médico

API REST desarrollada con Spring Boot para la gestión de pacientes, médicos y turnos.

Proyecto realizado como práctica académica utilizando Java, Spring Boot, SQL Server y React.

---

## Tecnologías utilizadas

* Java 21
* Spring Boot
* Spring Data JPA
* Spring Security + JWT
* SQL Server
* Maven
* Lombok
* Git y GitHub

---

## Funcionalidades implementadas

### Autenticación

* Registro de usuarios
* Login con usuario y contraseña
* Generación de token JWT
* Protección de endpoints con Spring Security

### Pacientes

* Alta de pacientes
* Listado de pacientes
* Modificación de pacientes
* Eliminación de pacientes
* Búsqueda de pacientes

### Médicos

* Alta de médicos
* Listado de médicos
* Modificación de médicos
* Eliminación de médicos
* Búsqueda por especialidad

### Turnos

* Alta de turnos
* Listado de turnos
* Asociación entre pacientes y médicos

---

## Arquitectura utilizada

El proyecto está organizado en capas:

* Controllers
* Services
* Repositories
* Entities
* DTO Request / Response
* Security (JWT)
* Configuración (CORS)

---

## Relaciones implementadas

### Paciente - Turno

* OneToMany
* ManyToOne

### Médico - Turno

* OneToMany
* ManyToOne

### Paciente - Obra Social

* ManyToMany

---

## Endpoints principales

### Autenticación

POST /auth/register

POST /auth/login

### Pacientes

GET /pacientes

POST /pacientes

PUT /pacientes/{id}

DELETE /pacientes/{id}

### Médicos

GET /medicos

POST /medicos

PUT /medicos/{id}

DELETE /medicos/{id}

GET /medicos/buscar?especialidad=...

### Turnos

GET /turnos

POST /turnos

GET /turnos/buscar?fecha=...

---

## Seguridad

Los endpoints de pacientes, médicos y turnos requieren autenticación mediante token JWT.

El token se obtiene haciendo POST a /auth/login y debe enviarse en el header de cada request:

Authorization: Bearer {token}

---

## Base de datos

Motor utilizado:

* Microsoft SQL Server

Configuración en:

src/main/resources/application.properties

Base utilizada:

consultorio_db

---

## Ejecución del proyecto

### Requisitos

* Java 21
* SQL Server
* Maven Wrapper incluido

### Clonar proyecto

git clone https://github.com/Marcos-MEG-H44/consultorio-api.git

### Ejecutar Backend

Desde la carpeta API1:

.\mvnw.cmd spring-boot:run

El servidor iniciará en:

http://localhost:8080

---

## Estado actual

Proyecto funcional con:

* Autenticación con JWT implementada
* CRUD de Pacientes
* CRUD de Médicos
* Gestión de Turnos
* Persistencia en SQL Server
* Frontend React conectado al Backend

## Repositorios

Backend: https://github.com/Marcos-MEG-H44/consultorio-api

Frontend: https://github.com/Marcos-MEG-H44/API1-consultorio-frontend

## Credenciales de prueba

Usuario: marcos
Contraseña: password

Desarrollado como trabajo práctico para la materia Programación / Desarrollo de Aplicaciones.
