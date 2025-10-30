# Análisis de Requisitos


## Diagrama de Casos de Uso
<img width="530" height="1375" alt="casosdeuso" src="https://github.com/user-attachments/assets/3674e76d-c3fa-48a3-a0f8-4ceeac0e1b57" />


## Modelo Conceptual de Datos
<img width="1439" height="761" alt="diagramaclases" src="https://github.com/user-attachments/assets/0fa1a07c-8fe0-4f4d-a1b8-3981ea5b19d3" />


## Requisitos Funcionales como Historias de Usuario (HU Básicas)

### Para el Cliente

#### 1. Ver carta del restaurante
**Como** cliente del restaurante  
**Quiero** visualizar la carta con los platos disponibles  
**Para** conocer las opciones antes de realizar mi pedido  

**Propósito:** Consulta de menú  

**Criterios de aceptación:**
- La carta se muestra de forma legible y organizada por categorías (entradas, platos principales, bebidas, etc.).
- No se requiere autenticación para acceder.
- No es posible realizar pedidos desde esta pantalla, solo visualizar.

---

#### 2. Acceder a la pantalla de inicio
**Como** cliente del restaurante  
**Quiero** ingresar a una pantalla inicial con la información principal del restaurante  
**Para** orientarme y acceder fácilmente a las demás secciones  

**Propósito:** Navegación principal  

**Criterios de aceptación:**
- La pantalla de inicio debe mostrar el nombre del restaurante, logo y menú principal.
- Debe permitir acceder a las secciones: Página principal, Contacto, Información del sitio y Carta.
- Debe tener un diseño claro y simple.

---

#### 3. Consultar información de contacto
**Como** cliente del restaurante  
**Quiero** visualizar la información del sitio y los datos de contacto del restaurante  
**Para** poder comunicarme, ubicar el local o hacer consultas  

**Propósito:** Comunicación con el usuario  

**Criterios de aceptación:**
- Se debe mostrar dirección, número de teléfono y horario de atención.
- Debe ser accesible desde el menú principal.

---

### Para el Camarero

#### 1. Iniciar pedido
**Como** camarero del restaurante  
**Quiero** acceder a una pantalla para iniciar un nuevo pedido de mesa o cliente  
**Para** registrar los productos solicitados y comenzar el proceso de atención  

**Propósito:** Inicio de registro de pedidos  

**Criterios de aceptación:**
- La pantalla debe permitir seleccionar mesa o número de pedido.
- Debe mostrar la carta o menú disponible para agregar productos.
- El pedido debe poder guardarse en estado “en curso” hasta su confirmación.

---

#### 2. Modificar pedido
**Como** camarero del restaurante  
**Quiero** acceder a una pantalla para modificar un pedido en curso  
**Para** actualizar los productos o cantidades según los cambios solicitados por el cliente  

**Propósito:** Flexibilidad en la atención al cliente  

**Criterios de aceptación:**
- Solo los pedidos en estado “en curso” pueden modificarse.
- Se debe poder agregar o eliminar productos, y ajustar cantidades.
- Los cambios deben guardarse automáticamente o requerir confirmación.
- El sistema debe registrar la hora y usuario que hizo la modificación.

---

#### 3. Cancelar pedido
**Como** camarero del restaurante  
**Quiero** tener una pantalla para cancelar un pedido en curso  
**Para** anular pedidos incorrectos o cancelados por el cliente antes de ser enviados a cocina  

**Propósito:** Control y gestión de pedidos no confirmados  

**Criterios de aceptación:**
- Solo se pueden cancelar pedidos en estado “en curso”.
- El sistema debe solicitar confirmación antes de cancelar.
- El pedido cancelado debe marcarse como “anulado” y no enviarse a cocina.
- Debe quedar registro del camarero y el motivo de la cancelación.

---

#### 4. Confirmar pedido (enviar a cocina)
**Como** camarero del restaurante  
**Quiero** acceder a una pantalla para confirmar el pedido y enviarlo a cocina  
**Para** notificar al personal de cocina los platos solicitados y continuar el servicio  

**Propósito:** Comunicación entre camarero y cocina  

**Criterios de aceptación:**
- Solo se pueden confirmar pedidos en estado “en curso”.
- Al confirmar, el pedido cambia a estado “enviado a cocina”.
- El sistema debe generar un aviso o ticket visible para el área de cocina.
- No deben permitirse más modificaciones después de la confirmación.

---

### Para el Cocinero

#### 1. Ver comandas
**Como** cocinero del restaurante  
**Quiero** acceder a una pantalla donde pueda visualizar todas las comandas enviadas por los camareros  
**Para** conocer los pedidos pendientes y organizar la preparación de los platos  

**Propósito:** Gestión y priorización de pedidos en cocina  

**Criterios de aceptación:**
- La pantalla debe mostrar todas las comandas en estado “enviadas a cocina”.
- Cada comanda debe incluir número de mesa, hora de recepción y resumen del pedido.
- Las comandas deben actualizarse automáticamente cuando llegan nuevos pedidos.
- Debe poder filtrarse o ordenarse por hora, prioridad o estado (pendiente, en preparación, completada).

---

#### 2. Ver detalles de un pedido
**Como** cocinero del restaurante  
**Quiero** acceder a una pantalla con los detalles completos de una comanda  
**Para** revisar los platos, cantidades y observaciones antes de preparar el pedido  

**Propósito:** Precisión en la preparación de los pedidos  

**Criterios de aceptación:**
- Desde la lista de comandas debe ser posible seleccionar un pedido para ver su detalle.
- Debe mostrarse la información completa: productos, cantidades, notas del camarero (por ejemplo, “sin sal”, “poco cocido”).
- La pantalla debe permitir marcar el pedido como “en preparación” o “preparado”.
- No debe permitirse editar la información del pedido desde esta pantalla.

---

### Para el Repartidor

#### 1. Actualizar estado del pedido (pedido entregado)
**Como** repartidor del restaurante  
**Quiero** acceder a una pantalla para actualizar el estado del pedido a “entregado”  
**Para** registrar que el pedido fue entregado correctamente al cliente  

**Propósito:** Control y trazabilidad de entregas  

**Criterios de aceptación:**
- Solo los pedidos asignados al repartidor deben poder actualizarse.
- Debe mostrarse el estado actual del pedido (por ejemplo: “en reparto”).
- Al marcar como “entregado”, el pedido debe cambiar de estado en el sistema y registrarse la fecha y hora de entrega.
- El sistema debe confirmar la acción antes de actualizar el estado.
- Una vez entregado, el pedido no debe poder modificarse.

---

#### 2. Ver dirección de reparto y detalles del cliente
**Como** repartidor del restaurante  
**Quiero** acceder a una pantalla donde pueda ver la dirección de entrega y los datos del cliente  
**Para** realizar la entrega correctamente y contactar al cliente si es necesario  

**Propósito:** Apoyo logístico al proceso de reparto  

**Criterios de aceptación:**
- La pantalla debe mostrar dirección completa, nombre y teléfono del cliente.
- Debe mostrar el número de pedido y el detalle de los productos entregados.
- Solo los pedidos asignados al repartidor deben ser visibles.

---

### Para el Administrador

#### 1. Gestionar empleados
**Como** administrador del restaurante  
**Quiero** acceder a una pantalla para gestionar la información de los empleados  
**Para** mantener actualizados los datos del personal y controlar sus roles dentro del sistema  

**Propósito:** Administración del personal y control de acceso  

**Criterios de aceptación:**
- La pantalla debe mostrar un listado de todos los empleados registrados (nombre, rol, estado).
- Debe permitir agregar, editar, desactivar o eliminar empleados.
- Cada empleado debe tener un rol asignado (por ejemplo: camarero, cocinero, repartidor, administrador).
- El sistema debe solicitar confirmación antes de eliminar o desactivar a un empleado.
- Los cambios deben guardarse automáticamente y reflejarse en el control de accesos del sistema.

---

#### 2. Registrar empleado
**Como** administrador del restaurante  
**Quiero** poder registrar nuevos empleados en el sistema  
**Para** permitir que accedan con sus credenciales y roles asignados  

**Propósito:** Gestión de personal y acceso al sistema  

**Criterios de aceptación:**
- Debe permitir ingresar nombre, correo, rol y contraseña.
- El nuevo empleado debe crearse con estado “activo” por defecto.
- Solo el administrador puede realizar el registro.
- El sistema debe validar que el correo no esté duplicado.

---

### Para Todos los Empleados

#### 1. Iniciar sesión (empleados)
**Como** empleado del restaurante (camarero, cocinero, repartidor o administrador)  
**Quiero** acceder a una pantalla de inicio de sesión  
**Para** ingresar al sistema y realizar mis tareas según mi rol  

**Propósito:** Autenticación y control de acceso  

**Criterios de aceptación:**
- Debe solicitar usuario y contraseña.
- El sistema debe validar las credenciales y dirigir al panel correspondiente según el rol.
- Si las credenciales son incorrectas, debe mostrar un mensaje de error.
- Debe existir una opción para cerrar sesión.