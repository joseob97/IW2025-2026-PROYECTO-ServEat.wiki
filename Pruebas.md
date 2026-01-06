# Pruebas

En esta sección se describen las estrategias de pruebas aplicadas en el proyecto, así como las herramientas y métricas empleadas para garantizar la calidad del software desarrollado. El enfoque principal ha estado centrado en pruebas unitarias sobre la lógica de negocio y las vistas, complementadas con pruebas de integración sobre los repositorios y un análisis de cobertura y calidad del código mediante herramientas automáticas.

---

# Pruebas unitarias

La mayor parte del esfuerzo de pruebas se ha concentrado en la **realización de pruebas unitarias**, con el objetivo de validar de forma aislada el comportamiento de los componentes críticos del sistema. Estas pruebas permiten detectar errores de forma temprana y asegurar que la lógica de negocio funciona correctamente ante distintos escenarios, incluidos casos límite.

## Servicios

Un foco principal ha sido la capa de servicios, especialmente aquellos que contienen lógica de cálculo. Un ejemplo representativo es el servicio de cálculo de pedidos, donde se han probado exhaustivamente distintos escenarios:

- Manejo de valores nulos (pedido, líneas, productos o precios).
- Tratamiento de cantidades negativas o inválidas.
- Cálculo correcto de precios base.
- Inclusión y exclusión de ingredientes extra.
- Cálculo del total de un pedido a partir de múltiples líneas.

Estas pruebas garantizan que los cálculos económicos del sistema sean robustos y coherentes, evitando errores críticos en el dominio de la aplicación.

## Vistas

Además de los servicios, se han realizado **pruebas unitarias sobre vistas Vaadin**, utilizando la librería Karibu Testing. Este tipo de pruebas permite validar la correcta construcción de la interfaz de usuario sin necesidad de desplegar la aplicación en un navegador real.

En estas pruebas se ha verificado principalmente:

- La correcta creación de la vista.
- La carga inicial de datos en componentes como grids.
- La presencia de elementos clave de la interfaz (títulos, botones, etc.).
- La interacción básica con los componentes.

Este enfoque permite asegurar que las vistas se comportan correctamente desde el punto de vista funcional y estructural.

---

# Pruebas de integración

Las **pruebas de integración** se han aplicado principalmente sobre la capa de persistencia, concretamente en los repositorios JPA. Estas pruebas se ejecutan dentro de un contexto completo de Spring Boot, utilizando una base de datos de pruebas.

El objetivo de estas pruebas es verificar que:

- Las consultas personalizadas funcionan correctamente.
- Los métodos derivados de Spring Data JPA devuelven los resultados esperados.
- La interacción real con la base de datos es consistente.

Se han probado casos como:

- Comprobación de existencia de registros.
- Búsqueda por campos concretos.
- Recuperación de listas ordenadas y limitadas.
- Comportamiento ante ausencia de datos.

Este tipo de pruebas aporta confianza en la correcta integración entre la aplicación y la base de datos.

---

# Cobertura de código

Para analizar la calidad del código y la efectividad de las pruebas, se ha utilizado un conjunto de herramientas automáticas:

## Herramientas utilizadas

- **JUnit 5**: framework principal para pruebas unitarias e integración.
- **Mockito**: simulación de dependencias en pruebas unitarias.
- **Karibu Testing**: pruebas de vistas Vaadin.
- **Spring Boot Test**: soporte para pruebas de integración.
- **JaCoCo**: generación de informes de cobertura de código.
- **SonarQube**: análisis estático de calidad, cobertura y duplicidad.

La configuración del proyecto incluye los plugins de Maven necesarios para ejecutar pruebas unitarias (Surefire), pruebas de integración (Failsafe) y generar informes de cobertura unificados con JaCoCo.

## Resultados de cobertura y calidad

### Métricas principales (SonarQube)

**Nuevo código**
- Cobertura: ~50%
- Duplicación: ~2.4%
- Security Hotspots: 0

<img width="1175" height="617" alt="Captura de pantalla 2026-01-06 a las 15 59 48" src="https://github.com/user-attachments/assets/57826cf9-8c03-416a-a571-ec96829cd5d7" />



**Código total**
- Seguridad: A (0 incidencias)
- Fiabilidad: A (0 incidencias)
- Mantenibilidad: A
- Cobertura total: ~50%
- Duplicación total: ~4.1%
- Security Hotspots: 0

<img width="1153" height="552" alt="Captura de pantalla 2026-01-06 a las 15 59 23" src="https://github.com/user-attachments/assets/e994bad3-33f1-4b4a-b67a-17469282e56a" />


Aunque la cobertura no alcanza el umbral del 80% recomendado, los resultados muestran un estado general del proyecto sólido, especialmente en los aspectos más críticos:

- No existen problemas de seguridad detectados.
- No hay incidencias de fiabilidad.
- La duplicación de código se mantiene en niveles bajos.
- La lógica de negocio principal está ampliamente cubierta por pruebas.

## Valoración

Dado el tamaño del proyecto y la naturaleza de la aplicación (con una capa de interfaz Vaadin extensa), se ha priorizado cubrir en profundidad la lógica de negocio y los componentes más críticos. La cobertura obtenida se considera adecuada para el alcance del proyecto y coherente con un enfoque realista de pruebas en un entorno académico.

En conjunto, el sistema de pruebas implementado contribuye de forma significativa a la calidad, estabilidad y mantenibilidad del software desarrollado.

# Auditoría web y análisis de rendimiento con Lighthouse

## 1. Introducción

Se ha realizado un análisis del rendimiento de la aplicación mediante la herramienta **Lighthouse**, con el objetivo de evaluar de forma objetiva la calidad técnica de la aplicación web y su comportamiento desde el punto de vista del usuario final.

Este análisis permite identificar cuellos de botella de rendimiento, problemas de accesibilidad, malas prácticas y aspectos básicos de optimización para motores de búsqueda, aportando una visión global del estado de la aplicación.

## 2. Herramienta utilizada: Lighthouse

Lighthouse es una herramienta de auditoría web desarrollada por Google que permite analizar aplicaciones web de forma automática. Evalúa distintos ámbitos fundamentales:

- **Performance**: velocidad de carga y experiencia percibida por el usuario.
- **Accessibility**: cumplimiento de buenas prácticas de accesibilidad.
- **Best Practices**: uso correcto de APIs modernas, seguridad y calidad general.
- **SEO**: optimización básica para motores de búsqueda.

La herramienta genera un informe cuantitativo acompañado de recomendaciones técnicas concretas, lo que la convierte en una referencia ampliamente utilizada en entornos profesionales.

## 3. Metodología de análisis

La auditoría se ha realizado utilizando **Chrome DevTools**, ejecutando Lighthouse sobre la aplicación en ejecución local.

**Parámetros del análisis:**

- **URL auditada**: `http://localhost:8080`
- **Modo de auditoría**: carga inicial de la aplicación
- **Red simulada**: Slow 4G
- **Versión de Lighthouse**: 13.0.1

El uso de un entorno simulado permite evaluar el rendimiento en condiciones más cercanas a un escenario real, evitando resultados optimistas derivados del uso de hardware de alto rendimiento.

## 4. Resultados obtenidos

### 4.1 Puntuaciones generales

<img width="1021" height="708" alt="Captura de pantalla 2026-01-06 a las 15 41 54" src="https://github.com/user-attachments/assets/f871e296-e32f-46ef-ac05-61a777e152c5" />

| Categoría        | Puntuación |
|------------------|------------|
| Performance      | 50         |
| Accessibility    | 95         |
| Best Practices   | 77         |
| SEO              | 83         |

### 4.2 Métricas clave de rendimiento

<img width="1033" height="581" alt="Captura de pantalla 2026-01-06 a las 15 42 17" src="https://github.com/user-attachments/assets/0d3fa72d-0a45-4233-bb49-82d00e790114" />

- **First Contentful Paint (FCP)**: 35.6 s  
- **Largest Contentful Paint (LCP)**: 56.0 s  
- **Total Blocking Time (TBT)**: 270 ms  
- **Cumulative Layout Shift (CLS)**: 0.002  


Estas métricas indican que la aplicación presenta una carga inicial lenta, especialmente en dispositivos móviles, aunque mantiene una buena estabilidad visual durante el renderizado.

## 5. Análisis y observaciones

### 5.1 Rendimiento

- El tiempo hasta que el contenido principal es visible es elevado.
- Se detecta una cantidad significativa de JavaScript no utilizado.
- Existen tareas largas que bloquean el hilo principal.
- Hay recursos que bloquean el renderizado inicial.
- El tamaño total de los recursos descargados supera los 10 MB.

### 5.2 Accesibilidad

- La puntuación es elevada, lo que indica un buen cumplimiento general.
- Se detectan pequeños problemas de contraste de color.
- Falta un landmark principal (`<main>`) en la estructura del documento.

### 5.3 Buenas prácticas

- Uso de algunas APIs obsoletas.
- Ausencia de políticas de seguridad recomendadas como CSP o HSTS.
- Falta de *source maps* para archivos JavaScript de gran tamaño.

### 5.4 SEO

- Ausencia de meta descripción.
- Configuración incompleta del archivo `robots.txt`.
- Estructura HTML mejorable para la indexación.

## 6. Conclusiones

La auditoría realizada con Lighthouse permite extraer las siguientes conclusiones:

- La aplicación presenta una base funcional sólida y una buena experiencia de uso.
- El nivel de accesibilidad es alto, lo que refleja una correcta atención a este aspecto.
- El principal punto de mejora es el rendimiento, especialmente en la carga inicial.
- La cantidad de recursos cargados y el peso del JavaScript afectan negativamente a la experiencia en dispositivos móviles.
- Lighthouse ha resultado una herramienta eficaz para identificar problemas técnicos reales y orientar futuras mejoras.
