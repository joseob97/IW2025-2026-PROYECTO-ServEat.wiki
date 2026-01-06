# Despliegue y operaciones

## Introducción

Este apartado describe el proceso de **despliegue, operación y mantenimiento** de la aplicación **ServEat**, incluyendo la infraestructura utilizada, la automatización del despliegue, la gestión de entornos y la integración de herramientas de análisis automático de calidad del código.

El objetivo es demostrar un flujo completo de **operación continua**, alineado con los principios de la **Ingeniería Web moderna**, cubriendo tanto el despliegue de la aplicación como la supervisión de su calidad técnica.

---

## Plataforma de despliegue

La aplicación se encuentra desplegada en la plataforma **Render**, un proveedor **PaaS (Platform as a Service)** que permite el despliegue de aplicaciones web de forma automatizada a partir de repositorios Git.

<img width="512" height="256" alt="image" src="https://github.com/user-attachments/assets/1ac14a38-5960-4a00-b10f-8c36e062a4ca" />


### URL pública del despliegue

La aplicación está disponible en la siguiente dirección:

```properties
https://iw2025-2026-proyecto-serveat.onrender.com
```

> **Nota:** al utilizar el plan gratuito de Render, la primera petición tras un periodo de inactividad puede tardar varios segundos debido al proceso de reactivación del servicio.

---

## Tecnologías empleadas

- Java 21  
- Spring Boot  
- Vaadin  
- PostgreSQL  
- Docker  
- Render  
- GitHub  
- GitHub Actions  
- SonarCloud  

---

## Arquitectura de despliegue

La arquitectura de despliegue se basa en los siguientes componentes:

- Repositorio GitHub como origen del código fuente.  
- Plataforma Render como entorno de ejecución en la nube.  
- Aplicación Spring Boot empaquetada en una imagen Docker.  
- Base de datos PostgreSQL gestionada por Render.  
- Configuración dinámica mediante variables de entorno.  
- Automatización completa del despliegue mediante workflows de GitHub Actions.  

Esta arquitectura permite un despliegue **reproducible, escalable y desacoplado** del entorno local de desarrollo.

---

## Contenerización con Docker

La aplicación se empaqueta en un contenedor Docker definido mediante un `Dockerfile`.

Este enfoque permite:

- Aislar la aplicación del entorno subyacente.  
- Garantizar la consistencia entre entornos.  
- Facilitar el despliegue automático en plataformas PaaS.  

Render utiliza este contenedor para construir y ejecutar la aplicación en cada despliegue.

---

## Despliegue automático (CI/CD)

Se ha implementado un flujo de **despliegue continuo (CI/CD)** mediante **GitHub Actions**, definido en el siguiente workflow:

- `.github/workflows/deploy-render.yml`

### Flujo de despliegue

1. Se realiza un push a la rama `main`.  
2. Render clona automáticamente el repositorio desde GitHub.  
3. Se construye la imagen Docker.  
4. Se arrancan los servicios necesarios.  
5. La nueva versión queda accesible públicamente.  

Este proceso no requiere intervención manual, garantizando la **entrega continua** de nuevas versiones del software.

---

## Base de datos

La aplicación utiliza **PostgreSQL** como sistema gestor de base de datos.

- **Entorno local:** PostgreSQL configurado manualmente.  
- **Entorno cloud:** PostgreSQL gestionado por Render.  

Durante la fase de desarrollo, el esquema de la base de datos se gestiona mediante la siguiente configuración:

```properties
spring.jpa.hibernate.ddl-auto=update 
```

Esta configuración permite una evolución rápida del modelo de datos durante el desarrollo.

## Configuración para entorno de presentación

De cara a la presentación final del proyecto, esta propiedad se modificará a:

```properties
spring.jpa.hibernate.ddl-auto=validate
```

## Configuración del esquema de base de datos

El uso de `validate` es una opción más segura en entornos estables, ya que evita modificaciones automáticas del esquema y garantiza que la estructura de la base de datos coincide con las entidades JPA definidas.

En el perfil de desarrollo (`dev`) se inicializan datos de demostración mediante un componente `DataInitializer`.

---

## Variables de entorno

Para el correcto funcionamiento de la aplicación, se utilizan variables de entorno configuradas directamente en **Render**.

### Variables principales

#### Base de datos

- `DB_URL`  
- `DB_USER`  
- `DB_PASS`  

#### Perfiles

- `SPRING_PROFILES_ACTIVE`  
- `dev`: entorno de desarrollo y demostración  

#### Seguridad

- `DEMO_PASSWORD`  

#### Correo electrónico

- `SERVEAT_MAIL_PASSWORD`  

---

## Ejecución en local

La ejecución local está orientada al desarrollo y a la realización de pruebas.

### Requisitos

- Java 21  
- PostgreSQL  
- IntelliJ IDEA  

### Pasos

1. Abrir el proyecto en **IntelliJ IDEA**.  
2. Ejecutar la clase `ServEatApplication`.  
3. Configurar las variables de entorno en la *Run Configuration*:

```properties
SPRING_PROFILES_ACTIVE=dev
DB_URL=jdbc:postgresql://localhost:xxxx
DB_USER=xxxx
DB_PASS=xxxx
DEMO_PASSWORD=xxxx
```
Las credenciales reales no se incluyen en el repositorio por motivos de seguridad y se gestionan exclusivamente a través del panel de configuración de Render.


4. Acceder a la aplicación en:
```properties
http://localhost:8080/
```
---

## Entornos de ejecución

La aplicación se ejecuta en distintos entornos según la fase del proyecto, utilizando perfiles de Spring para adaptar su comportamiento.

| Entorno | Perfil | Uso                          |
|-------:|:------:|------------------------------|
| Local  | dev    | Desarrollo y pruebas         |
| Render | dev    | Entorno remoto de demostración |

---

## Análisis automático de calidad (SonarCloud)

Como parte de las operaciones del proyecto, se ha integrado **SonarCloud** para el análisis automático de calidad del código.

Este análisis permite evaluar métricas como:

- Cobertura de código  
- Duplicidad  
- Mantenibilidad  
- Fiabilidad  
- Seguridad  

### Integración con CI

El análisis se ejecuta automáticamente mediante el siguiente workflow de GitHub Actions:

- `.github/workflows/sonarcloud.yml`

Este workflow se integra con el proceso de **CI** y recoge los resultados de cobertura generados por **JaCoCo**, utilizando el archivo:

- `target/site/jacoco/jacoco.xml`

De este modo, cada ejecución del pipeline proporciona información objetiva sobre la calidad del código y permite detectar problemas de forma temprana, facilitando la mejora continua del proyecto.

---

## Observaciones finales

- El despliegue en Render proporciona un entorno cloud funcional y accesible.  
- El uso de Docker garantiza consistencia entre entornos.  
- La automatización del despliegue reduce errores manuales.  
- La integración con SonarCloud aporta un control continuo de la calidad técnica.  
- La transición de `ddl-auto=update` a `ddl-auto=validate` refuerza la seguridad del entorno de presentación.  
- El sistema cumple los principios de operación continua y mantenimiento propios de un proyecto de Ingeniería Web.
