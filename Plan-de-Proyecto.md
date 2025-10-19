# Plan de Proyecto ServEat


## 1. Introducción
El proyecto **ServEat** tiene como objetivo desarrollar una **plataforma web de gestión integral para locales de comida rápida**, orientada a **optimizar la operativa diaria** y **mejorar la experiencia del cliente**.

La aplicación ofrecerá una **solución modular, accesible y personalizable**, dirigida principalmente a **pequeños restaurantes y negocios de restauración rápida** que desean **digitalizar su gestión** sin depender de herramientas propietarias o de alto coste.

Además, **ServEat** se desarrollará bajo un **enfoque *open-source***, promoviendo la **colaboración comunitaria**, la **transparencia** en el desarrollo y la **mejora continua** a lo largo del ciclo de vida del proyecto.

---

### 2. Miembros del equipo y roles asignados
- Álvaro Jaén Seiva: Scrum Master, Programador, Diseñador Interfaz de Usuario.
- Victor Manuel Vidal Molina: Arquitecto de Software, Programador, Analista.
- José Luis Olmo Barberá: Administrador de Sistemas, Programador, Tester.
- Alejandro Rodríguez Vega: Product Owner, Analista, Diseñador Interfaz de Usuario.

## 3. Contexto y objetivos de negocio
### Contexto
- Mercado objetivo: **pequeños restaurantes de comida rápida**.  
- Problema: falta de soluciones profesionales accesibles y fáciles de usar.  
- Oportunidad: ofrecer un sistema **open-source, modular y personalizable**, que permita gestionar el negocio y atraer clientes con una versión gratuita inicial.  

### Objetivos de negocio
1. **Captación de clientes**
   - Interfaz sencilla e intuitiva.
   - Versión gratuita con valor inmediato.
2. **Modelo de monetización**
   - Servicios premium: módulos avanzados, personalización, soporte técnico, mantenimiento mensual.  
   - Integración con servicios externos (delivery, contabilidad).  
3. **Estrategia tecnológica**
   - Código abierto para fomentar colaboración y transparencia.  
   - Arquitectura modular para ampliar funcionalidades.  
   - Personalización para adaptarse a cada negocio.  

---

## 4. Objetivos del sistema
### Front-office (cliente)
- Carta digital interactiva.  
- Toma de pedidos en línea y en local.  
- Pago multi-método.  
- Seguimiento del estado del pedido.
- Experiencia intuitiva y rápida.  

### Back-office (gestión operativa)
- Gestión de pedidos y control de su estado.  
- Configuración dinámica de menús.  
- Análisis de negocio y métricas.  
- Gestión de usuarios y roles.  

---

## 5. Usuarios y perfiles
- **Cliente final**: Consulta la carta, realiza pedidos y pagos.
- **Repartidor**: Visualiza pedidos asignados y actualiza su estado de entrega. 
- **Administrador/Propietario**: Configura menús, analiza métricas y gestiona empleados. 
- **Cajero**: Gestiona pedidos presenciales, cobros y actualiza estados.  

---

### 6. Método de Desarrollo
El desarrollo del proyecto ServEat seguirá la metodología ágil SCRUM, centrada en la entrega iterativa e incremental del producto. Este enfoque permite adaptar el desarrollo de forma flexible ante posibles cambios en los requisitos y facilita la mejora continua del sistema a lo largo del tiempo.

SCRUM divide el trabajo en sprints (iteraciones) en concreto las realizaramos cada 2 semanas.

## 7. Tecnologías y herramientas
| Tipo | Tecnología |
|------|------------|
| Lenguaje | Java 21 |
| Backend | Spring Framework 6 |
| Frontend | Vaadin 24 |
| Base de datos | MySQL |
| Control de versiones | GitHub |
| Gestión de dependencias | Apache Maven |
| Comunicación | Discord |
| Documentación | GitHub Wiki |
| Modelado | MermaidJS y PlantUML |
| Automatización | GitHub Actions |
| Entorno de desarrollo | IntelliJ IDEA |

---

## 8. Definición de "Done"
Una tarea se considera completada si:
- Cumple los **requisitos funcionales establecidos**.  
- Todas las **pruebas** (unitarias, integración y funcionales) son correctas.  
- El **código ha sido revisado** por otro miembro del equipo.  
- No genera **vulnerabilidades** ni errores críticos.  
- El **código es legible y mantenible**.  
- Se ha actualizado la **Wiki/documentación**.
- Se sube el **código al repositorio remoto**.  

---

## 9. Reuniones del equipo
Serán de aproximadamente 20-25 minutos. Se realizarán 2 reuniones por semana.
- **Lunes**: planificación de tareas y revisión de avances.  
- **Miércoles**: seguimiento del sprint y resolución de bloqueos.  
- **Reuniones extras**: según necesidad, coordinadas por Discord.  

Básicamente se busca:
- Revisar el progreso de las tareas asignadas
- Coordinar las siguientes actividades
- Resolver dudas y posibles bloqueos
- Evaluar el avance del sprint actual y preparar el siguiente (este cuando finalice la iteracción)

## 10. Roadmap del proyecto

**Duración total:** _octubre 2025 – enero 2026_  
**Método:** _SCRUM con iteraciones (sprints) de 2 semanas_

> **Nota:** Este roadmap tiene un carácter orientativo e informativo. Las fechas, actividades y entregables descritos pueden ajustarse a lo largo del desarrollo según las necesidades reales del equipo, la complejidad de las tareas y el ritmo de avance de cada iteración. Su propósito principal es ofrecer una visión general de la planificación y servir como guía para la organización del trabajo.

---

### Fase 0 — Inicio del proyecto (Semana 1)

**Objetivo:** Preparar el entorno y la planificación.

**Actividades:**
- Crear repositorio en GitHub (`IW2025-2026-ServEat`).
- Configurar la Wiki del proyecto (páginas iniciales).
- Asignar roles y herramientas de trabajo.
- Redactar y publicar el Plan de Proyecto.

**Entregable:** `Plan de Proyecto` (Hito 0)

---

### Fase 1 — Análisis de requisitos (Semanas 2–3)

**Objetivo:** Identificar requisitos, casos de uso y modelos de datos.

**Actividades:**
- Establecer las principales historias de usuario y seleccionar las que entran en la iteración.
- Crear diagramas de casos de uso y de clases (Mermaid / PlantUML).
- Validación interna del backlog y priorización.

**Entregable:** `Documento de Análisis de Requisitos` (Hito 1)

---

### Fase 2 — Diseño y arquitectura (Semanas 4–5)

**Objetivo:** Diseñar la arquitectura del sistema y el prototipo de interfaz.

**Actividades:**
- Diagramas de arquitectura (componentes, despliegue) y diseño de la base de datos.
- Mockups y prototipos de interfaz (Vaadin / Figma).
- Configuración inicial del proyecto Maven y esqueleto del repositorio.

**Entregable:** `Diseño técnico y prototipo funcional` (Hito 2)

---

### Fase 3 — Desarrollo (Semanas 6–10)

**Objetivo:** Implementar los módulos principales mediante iteraciones.

**Sprint 1 (Semanas 6–8):**
- Implementación de la gestión de usuarios y autenticación.
- Implementación de la gestión del menú, creación de pedidos y flujos de estado.
- Pruebas unitarias iniciales y configuración de CI.

**Sprint 2 (Semanas 9–10):**
- Integración de pagos y sistema de notificaciones.
- Desarrollo del panel de administración y métricas básicas.
- Pruebas funcionales e integración de componentes.

**Entregables:**
- `Versión 0.1` (Hito 3)  
- `Versión 0.2` (Hito 4)

---

### Fase 4 — Pruebas y validación (Semanas 11–12)

**Objetivo:** Garantizar la calidad del software y corregir defectos.

**Actividades:**
- Ejecución de pruebas unitarias y de integración (JUnit, Mockito Test).
- Pruebas funcionales.
- Revisión de código, corrección de errores y verificación de requisitos.

**Entregable:** `Informe de Pruebas` (Hito 5)

---

### Fase 5 — Despliegue y cierre (Semana 13)

**Objetivo:** Desplegar la aplicación, documentarla y preparar la defensa.

**Actividades:**
- Despliegue en servidor local o remoto.
- Añadir más datos representativos a la base de datos.
- Preparación del entorno para la defensa.
- Redacción de la documentación final.

**Entregable:** `Versión Final y Defensa` (Hito Final — 08/01/2026)

---

## 10. Guía de Trabajo para la Creación de Historias de Usuario

### Historias de Usuario

Se redactarán en el **lenguaje del usuario** y describen qué debe **construir** o **entregar** el equipo de desarrollo. Por lo tanto, el **objetivo principal**, más que generar una **documentación extensa**, es fomentar la **conversación** y la **colaboración**.

### Refinación progresiva del Product Backlog

El **Product Backlog** se refinará de forma continua, priorizando los **elementos** con mayor probabilidad de desarrollo en los próximos **Sprints**. Esto permitirá prepararse frente a **cambios inesperados** en las **prioridades del producto**.

### División o “Slicing” de Historias de Usuario

Cuando una **historia de usuario** resulte demasiado **amplia** o **compleja**, se dividirá en **partes más pequeñas**.  
Esto permite **entregar valor al usuario** con mayor frecuencia, obtener **retroalimentación temprana** y **sincronizar mejor** al equipo de trabajo.

Se tendrá en cuenta el **principio de Pareto**, según el cual el **20% de las funcionalidades** puede satisfacer el **80% de las necesidades del usuario**. Por tanto, se priorizará el **valor más relevante** en las primeras entregas.

### Recomendaciones para redactar Historias de Usuario

Se seguirá el modelo de las 3 “C”:

1. **Card (Tarjeta):** la historia debe ser breve, capaz de resumirse en una tarjeta o ficha.  
2. **Conversation (Conversación):** debe invitar al diálogo entre el equipo y el Product Owner.  
3. **Confirmation (Confirmación):** debe incluir un mecanismo claro de validación mediante criterios de aceptación o pruebas.

### Crear la Historia de Usuario

El título será breve y comenzará con un verbo en infinitivo, seguido de un complemento que indique la acción principal.

**Verbo + Complemento**

| Correcto | Incorrecto |
|-----------|-------------|
| Eliminar usuario inactivo | Detalles del usuario (demasiado genérico) |
| Cambiar contraseña | Carrito de compras |
| Publicar post | Configuración del usuario |

Se usará la siguiente estructura estándar:

> Como `<rol o tipo de usuario>`  
> Quiero `<necesidad o acción>`  
> Para `<obtener un valor o beneficio>`

**Ejemplo:**

> Como cliente del banco  
> Quiero cambiar mi contraseña  
> Para mantener segura mi cuenta

### Ejemplos de Historias de Usuario

| Título | Descripción | Propósito |
|--------|--------------|------------|
| Cambiar contraseña | Como cliente del banco quiero cambiar mi contraseña para mantener segura mi cuenta. | Seguridad del usuario |
| Suscribirse al boletín | Como visitante del sitio web quiero suscribirme a la lista de correo para recibir noticias por email. | Comunicación |
| Desactivar usuario | Como administrador quiero desactivar un usuario para evitar accesos no autorizados. | Control de acceso |
| Guardar datos en la nube | Como usuario registrado quiero almacenar mis datos en la nube para acceder desde otros dispositivos. | Accesibilidad |

### Criterios de aceptación

Por ejemplo:

**Título:** Ver lista de productos ordenados por precio  
**Descripción:** Como cliente de la tienda en línea quiero ver los productos ordenados por precio para encontrar fácilmente las mejores ofertas.

**Criterios de aceptación:**
- Los productos deben mostrarse de menor a mayor precio por defecto.  
- Debe ser posible ordenarlos también de mayor a menor.

### Errores a evitar

- “Como usuario, quiero desarrollar la pantalla de la aplicación para gestionar el carrito.”  
  Esto no es correcto, ya que no describe una necesidad del usuario, sino una tarea técnica.

- “Como usuario, quiero que el botón sea azul y con el texto en mayúsculas.”  
  Se refiere a aspectos del diseño técnico, no a una funcionalidad ni a un valor para el usuario.

- “Como usuario, quiero que la página web vaya rapidísimo.”  
  Es una afirmación ambigua y no medible, sin criterios de validación claros.

## 11. Control de Versiones

### Gestión de Versiones

Para la gestión de versiones se empleará una nomenclatura común al momento de realizar los *commits*.  

### Tipos de commits permitidos

- **FEAT:** Incorporación de nuevas funcionalidades o características al sistema.  
- **FIX:** Solución de errores o fallos detectados en el código.  
- **PERF:** Mejoras destinadas a optimizar el rendimiento o la eficiencia del software.  
- **REFACTOR:** Reorganización o depuración del código sin alterar su comportamiento funcional.  
- **STYLE:** Ajustes relacionados con la presentación o el formato del código (espaciado, indentación, puntuación, etc.), sin afectar la lógica.  
- **TEST:** Implementación o actualización de pruebas automatizadas para verificar el correcto funcionamiento del sistema.  
- **DOCS:** Inclusión o modificación de documentación, como archivos README, guías o manuales técnicos.  
- **BUILD:** Cambios vinculados con el proceso de construcción del proyecto, sus dependencias o la configuración del entorno.  
- **CI:** Actualizaciones en la configuración o scripts de integración continua.  
- **CHORE:** Tareas de mantenimiento menores que no modifican el código de producción (por ejemplo, actualización de paquetes o comentarios internos).

### Recomendaciones para redactar commits

- **Usar un lenguaje claro y directo:** Explica brevemente qué se modificó y el motivo del cambio, evitando tecnicismos innecesarios.  
- **Realizar commits pequeños y específicos:** Cada commit debe enfocarse en una única acción, ya sea una mejora, una corrección o una adición puntual.  
- **Redactar en modo imperativo:** Utiliza el verbo como una orden o instrucción, por ejemplo: “corrige error de autenticación” o “añade validación de campos”.  
- **Incluir referencias a tareas o incidencias:** Si corresponde, agrega el número de *issue* asociado (por ejemplo, `#102`).  