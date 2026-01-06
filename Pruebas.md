# Pruebas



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
