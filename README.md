# 🛠️ HelpDesk API - Spring Boot

Este es el backend de un sistema de **HelpDesk** (Gestión de Tickets de Soporte) diseñado para la resolución y seguimiento de incidencias técnicas. 

Este proyecto fue desarrollado como parte de un camino de aprendizaje para dominar **Spring Boot**, **Spring Security**, **JPA/Hibernate** y bases de datos relacionales con **PostgreSQL**.

---

## 🚀 Características del Proyecto (Roadmap de Aprendizaje)

El desarrollo del proyecto está estructurado en fases incrementales para facilitar el aprendizaje de Spring Boot desde cero:

### 🔹 Fase 1: API REST Básica y Persistencia (CRUD)
* **Gestión de Tickets**: Crear, listar, actualizar y eliminar tickets (Título, Descripción, Estado, Prioridad, Fecha de creación).
* **Categorías**: Clasificación de tickets (ej. *Hardware, Software, Redes*).
* **Persistencia**: Integración con PostgreSQL usando Spring Data JPA.

### 🔹 Fase 2: Relaciones y Lógica de Negocio
* **Usuarios y Roles**: Distinción entre tres tipos de usuarios:
  * **Cliente**: Crea tickets y ve el estado de sus solicitudes.
  * **Técnico**: Resuelve los tickets asignados y actualiza su estado.
  * **Administrador**: Gestiona usuarios, categorías y asigna tickets a técnicos.
* **Comentarios/Historial**: Hilo de mensajes en cada ticket para la comunicación entre cliente y técnico.

### 🔹 Fase 3: Seguridad y Autenticación (Spring Security)
* **Registro e Inicio de Sesión**: Autenticación mediante tokens **JWT (JSON Web Tokens)**.
* **Control de Acceso basado en Roles**: Restricciones de endpoints para que, por ejemplo, un cliente no pueda borrar tickets de otros usuarios.

### 🔹 Fase 4: Características Avanzadas
* **Paginación y Filtrado**: Buscar tickets por estado, prioridad o fecha de manera eficiente.
* **Notificaciones**: Simulación o envío real de correos electrónicos al cambiar el estado de un ticket.

---

## 🛠️ Tecnologías Utilizadas

* **Lenguaje**: Java 21
* **Framework Principal**: Spring Boot 3.x / 4.x
  * **Spring Web**: Creación de endpoints REST.
  * **Spring Data JPA**: Abstracción e interacción con la base de datos.
  * **Spring Security**: Seguridad, autenticación y autorización.
* **Base de Datos**: PostgreSQL
* **Herramientas de productividad**: Lombok, MapStruct (opcional), Spring Boot DevTools.
* **Gestor de Dependencias**: Maven

---

## 📋 Requisitos Previos

Para ejecutar este proyecto de forma local, necesitas tener instalado:

1. **Java JDK 21** o superior.
2. **PostgreSQL** (base de datos ejecutándose localmente o en un contenedor Docker).
3. Un IDE de desarrollo (IntelliJ IDEA, Eclipse, VS Code, Google Antigravity).

---

## ⚙️ Configuración y Ejecución

### 1. Clonar el repositorio
```bash
git clone https://github.com/gonzalezz13/helpDesk.git
cd helpDesk
```

### 2. Configurar la Base de Datos
Crea una base de datos en PostgreSQL llamada `helpdesk_db`.

Configura las credenciales en tu entorno o edita temporalmente tu archivo local (asegúrate de no subir contraseñas sensibles al repositorio público):

En `src/main/resources/application.properties`:
```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/helpdesk_db
spring.datasource.username=tu_usuario
spring.datasource.password=tu_contraseña
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

### 3. Ejecutar la aplicación
Puedes ejecutar la aplicación desde tu IDE o usando el Maven wrapper incluido en la terminal:

**En Windows:**
```cmd
mvnw.cmd spring-boot:run
```

**En Linux / macOS:**
```bash
chmod +x mvnw
./mvnw spring-boot:run
```

La API estará disponible en `http://localhost:8080`.

---

## 🗺️ Estructura del Código

El proyecto sigue una arquitectura en capas estándar de Spring Boot:

* `com.helpdesk.api.controller`: Capa de entrada (Endpoints REST que reciben las solicitudes HTTP).
* `com.helpdesk.api.service`: Capa de negocio (Contiene la lógica de la aplicación).
* `com.helpdesk.api.repository`: Capa de acceso a datos (Interfaces que heredan de `JpaRepository`).
* `com.helpdesk.api.model` u `entity`: Clases que representan las tablas de la base de datos.
* `com.helpdesk.api.dto`: Objetos de Transferencia de Datos (para filtrar qué datos enviamos/recibimos en la API).
* `com.helpdesk.api.config`: Clases de configuración (Seguridad, CORS, etc.).

---

## 📬 Contacto / Redes

**Vicente Arnal** — Desarrollador Full Stack

- 💼 [LinkedIn](https://linkedin.com/in/vicentearnal)
- 🐙 [GitHub](https://github.com/gonzalezz13)
