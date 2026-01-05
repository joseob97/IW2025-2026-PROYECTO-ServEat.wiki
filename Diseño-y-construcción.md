# Diseño y construcción

# Arquitectura

El proyecto sigue una **arquitectura por capas**, con una fuerte separación de responsabilidades y una clara orientación a modularidad y extensibilidad.

Cada capa tiene una única responsabilidad y se comunica únicamente con la capa inmediatamente inferior, lo que facilita el mantenimiento, las pruebas y la evolución del sistema.

---

# Modelo C4 - Nivel 1: Contexto
<img width="1197" height="921" alt="image" src="https://github.com/user-attachments/assets/9f141d73-42a7-4066-8fdd-b5346d9d1337" />

# Modelo C4 - Nivel 2: Contenedores
<img width="1180" height="1183" alt="image" src="https://github.com/user-attachments/assets/391905d6-94af-4814-a5ed-1a4afd7cb349" />

# Modelo C4 - Nivel 3: Componentes
## Diagrama de Componentes - Backend (Servicios)
<img width="1883" height="1298" alt="image" src="https://github.com/user-attachments/assets/c8b52e41-6878-411b-acd8-b42263c06ec6" />


## Diagrama de Componentes - Aplicación Web (Vistas Vaadin)
<img width="2063" height="895" alt="image" src="https://github.com/user-attachments/assets/5565f247-d88a-4a30-8169-1623453f9da1" />

# Modelo C4 - Diagramas de código UML

## Módulo Usuario
<img width="1024" height="773" alt="image" src="https://github.com/user-attachments/assets/c593038e-0973-4a6c-a1a8-217dc48a37b4" />

## Módulo Menú
<img width="755" height="1390" alt="image" src="https://github.com/user-attachments/assets/43db7641-8e9e-4977-a01f-4e05d1b1e843" />

## Módulo Pedido
<img width="1971" height="1592" alt="image" src="https://github.com/user-attachments/assets/801bf40c-d678-4497-8d26-0f1385034305" />

## Módulo Reserva
<img width="967" height="718" alt="image" src="https://github.com/user-attachments/assets/6267e48b-d0fa-438d-a2cc-340ae758a70c" />

## Módulo Pago
<img width="908" height="815" alt="image" src="https://github.com/user-attachments/assets/20ac0165-90b0-4a4b-9404-2e9cd864578a" />

## Módulo Caja
<img width="1237" height="718" alt="image" src="https://github.com/user-attachments/assets/feeb4d8e-2e6b-4d88-acec-dcfed4ac5ff7" />

# Diagrama de Arquitectura física
<img width="2568" height="1081" alt="image" src="https://github.com/user-attachments/assets/9478c352-2582-44b4-9ca9-149cb98220e0" />


## Capas principales

### 1. Capa de Vista (UI) – Vaadin

- **Tecnología:** Vaadin 24  
- **Paquete:** `com.serveat.view`  
- **Responsabilidad:**  
  Gestiona la presentación y la interacción del usuario.  
  Cada vista (por ejemplo, `PlatoView`, `LoginView`, etc.) define la estructura y comportamiento visual de la aplicación.  
- **Comunicación:**  
  La vista no accede directamente a la base de datos.  
  Se comunica con la capa de servicio (**Service**), que le proporciona los datos y operaciones necesarios.

**Ventajas de Vaadin:**
- Integración nativa con Spring Boot.  
- Comunicación transparente cliente-servidor.  
- Permite construir aplicaciones **SPA (Single Page Application)** 100% en Java.  
- Minimiza el uso de JavaScript o frameworks externos (React, Angular…).

---

### 2. Capa de Servicio (Service)

- **Paquete:** `com.serveat.service` y `com.serveat.service.impl`  
- **Tecnología:** Spring Boot
- **Responsabilidad:**  
  Contiene la lógica de negocio y las reglas del dominio.  
  Actúa como intermediario entre la capa de presentación (Vaadin) y la capa de acceso a datos (Repository).  
  Las interfaces (por ejemplo, `PlatoService`) definen el contrato del servicio, y las implementaciones (`PlatoServiceImpl`) permiten intercambiar la lógica sin afectar a las vistas.

**Ejemplo de extensibilidad:**  
`PagoServiceImpl` (Bizum) podría ser reemplazado por `PagoServicePaypalImpl` sin modificar las vistas ni los repositorios, aplicando el **principio de inversión de dependencias**.

**Ventajas:**
- Alta cohesión y bajo acoplamiento.  
- Facilita la inyección de dependencias con Spring (`@Service`, `@Autowired`).  
- Posibilita el testing unitario con mocks.

---

### 3. Capa de Acceso a Datos (Repository)

- **Paquete:** `com.serveat.repository`  
- **Tecnología:** Spring Data JPA + Hibernate  
- **Responsabilidad:**  
  Abstrae el acceso a la base de datos.  
  Define interfaces que extienden `JpaRepository` o `CrudRepository` (por ejemplo, `PlatoRepository`, `CategoriaRepository`), delegando en Spring Data la implementación de los métodos comunes (`findAll`, `findById`, `save`, etc.).  
  Además, puede definir consultas personalizadas con `@Query` o derivación de nombres de métodos (`findByCategoria`, etc.).

**Ventajas:**
- Código más limpio y declarativo.  
- Independencia del proveedor de base de datos.  
- Soporte transaccional integrado con Spring.

---

### 4. Capa de Dominio (Domain / Model)

- **Paquete:** `com.serveat.domain`  
- **Tecnología:** JPA (Jakarta Persistence API) con anotaciones de mapeo (`@Entity`, `@Table`, `@ManyToOne`, etc.)  
- **Responsabilidad:**  
  Define las **entidades del negocio**, es decir, los objetos que representan las tablas del modelo relacional (`Plato`, `Categoria`, `Pedido`, `Usuario`, etc.).  
  Contiene la estructura de datos, pero no lógica de negocio.

**Ventajas:**
- Representa el modelo conceptual directamente en código.  
- Reutilizable en cualquier capa.

---

### 5. Capa de Configuración y Utilidades

- **Paquete:**
  - `com.serveat.config`: configuración de Spring Security, base de datos o beans.  
  - `com.serveat.util`: utilidades comunes (MapperUtils, formateos, etc.).  
- **Responsabilidad:**  
  Centralizar aspectos transversales como seguridad, mapeo de datos, internacionalización o configuración del contexto.

---

## Patrón de diseño clave

### Inversión de Dependencias (Dependency Injection)

Toda la comunicación entre capas se realiza mediante **interfaces** e **inyección de dependencias** de Spring (`@Autowired`, `@Service`, `@Repository`), lo que permite:

- Cambiar implementaciones fácilmente (Bizum → PayPal, por ejemplo).  
- Facilitar el testing (inyección de mocks).  
- Evitar dependencias rígidas entre componentes.


## Beneficios de esta arquitectura

- **Modularidad:** cada capa cumple un rol claro.  
- **Reusabilidad:** los servicios y repositorios pueden ser reutilizados.  
- **Mantenibilidad:** cambios localizados sin afectar el resto del sistema.  
- **Testabilidad:** se pueden probar capas de forma aislada.  
- **Extensibilidad:** fácil añadir nuevas implementaciones o servicios.  
- **Integración total:** Vaadin y Spring trabajan de forma nativa y coherente.
