A step-by-step guide to cloning, building, and running the Spring Boot backend locally.

### Requirements

- **Java 21** — check with `java -version`
- **Git**
- **Docker Desktop** — needed for the MySQL service defined in `compose.yaml`
- **Visual Studio Code**

This project includes the Maven Wrapper, so a separate Maven installation is not required.

## 1. Clone the repository

```bash
git clone https://github.com/Alexapop/Lessons-Of-Wellbeing-from-cats-backend.git
```

2. Start Docker Desktop
The project includes a MySQL service in compose.yaml and the Spring Boot Docker Compose dependency. Keep Docker Desktop running when you start the application.

The Compose file currently defines:

* MySQL using the mysql:latest image
* Database name: mydatabase
* Database user: myuser
* Local-development credentials defined in compose.yaml
* MySQL container port: 3306
* These credentials are for local development only and must not be used in production.

3. Build and run the application
Windows PowerShell
```
.\mvnw.cmd clean install
.\mvnw.cmd spring-boot:run
```

* The Maven Wrapper downloads Maven and the project dependencies automatically when needed.

* The application is configured to use port 8080 by default. Its current configuration in src/main/resources/application.properties only sets the application name; no API endpoints or database URL are configured there yet.

4. Run the tests
The project currently contains a Spring Boot context-loading test.

Windows PowerShell
```
.\mvnw.cmd test
```
### Project configuration
* Spring Boot version: 4.1.1
* Java version: 21
* Application name: lessons-of-wellbeing
* The current application.properties file sets the application name only.
* MySQL and H2 dependencies are present, but application-specific database settings have not yet been added to application.properties.
* Spring Security is included; custom authentication and authorization configuration has not yet been added.
* The current test verifies application context startup.
* REST API endpoints have not yet been added.


| Dependency | Purpose |
| --- | --- |
| `spring-boot-starter-webmvc` | Spring MVC web application support |
| `spring-boot-starter-data-jpa` | JPA persistence support |
| `spring-boot-starter-security` | Spring Security |
| `spring-boot-h2console` | H2 console support |
| `spring-boot-devtools` | Development-time restart support |
| `spring-boot-docker-compose` | Docker Compose integration during development |
| `h2` | H2 database driver |
| `mysql-connector-j` | MySQL JDBC driver |
| `lombok` | Reduces Java boilerplate |
| `spring-boot-starter-data-jpa-test` | JPA testing support |
| `spring-boot-starter-security-test` | Security testing support |
| `spring-boot-starter-webmvc-test` | Web MVC testing support |

