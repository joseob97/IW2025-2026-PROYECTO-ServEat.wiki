# Análisis de Requisitos


## Diagrama de Casos de Uso
<img width="1057" height="1408" alt="image" src="https://github.com/user-attachments/assets/0572e4d1-5cd5-4ce0-8a75-ee993a37ca8c" />

## Especificación de Casos de Uso - ServEat

> **Plataforma de gestión para restaurantes rápidos**

---

## Índice de Actores

| Actor | Descripción |
|-------|-------------|
| **Cliente** | Usuario registrado que realiza pedidos online o en mesa |
| **Camarero** | Empleado que atiende mesas y gestiona pedidos presenciales |
| **Cocinero** | Empleado responsable de preparar los pedidos en cocina |
| **Repartidor** | Empleado que entrega pedidos a domicilio |
| **Administrador** | Empleado con permisos totales para gestionar el sistema |

---

## CU-01: Registro de Cliente

### Descripción
Permite a un usuario no registrado crear una cuenta de cliente en el sistema.

### Actores
- Cliente (no autenticado)

### Precondiciones
- El usuario no tiene sesión iniciada

### Flujo Principal
1. El usuario accede a la vista de registro (`/registro`)
2. El sistema muestra el formulario con los campos: nombre, email, usuario, contraseña, teléfono, dirección
3. El usuario completa todos los campos obligatorios
4. El usuario pulsa el botón "Registrarse"
5. El sistema valida los datos introducidos
6. El sistema verifica que el nombre de usuario no exista
7. El sistema verifica que el email no esté registrado
8. El sistema cifra la contraseña con BCrypt
9. El sistema guarda el nuevo cliente con estado activo y rol "CLIENTE"
10. El sistema muestra notificación de éxito
11. El sistema redirige a la vista de login (`/login`)

### Flujos Alternativos
**FA-01: Datos inválidos**
- En el paso 5, si algún campo no cumple las validaciones:
  - El sistema muestra mensaje "Corrige los errores del formulario"
  - El sistema marca los campos con error
  - El caso de uso vuelve al paso 3

### Flujos de Excepción
**FE-01: Usuario duplicado**
- En el paso 6, si el nombre de usuario ya existe:
  - El sistema muestra "El nombre de usuario ya existe"
  - El caso de uso termina sin crear cuenta

**FE-02: Email duplicado**
- En el paso 7, si el email ya está registrado:
  - El sistema muestra "El email ya está registrado"
  - El caso de uso termina sin crear cuenta

### Postcondiciones
- El cliente queda registrado en el sistema
- El cliente puede iniciar sesión con sus credenciales

---

## CU-02: Iniciar Sesión

### Descripción
Permite a usuarios (clientes o empleados) autenticarse en el sistema.

### Actores
- Cliente
- Empleado (Camarero, Cocinero, Repartidor, Administrador)

### Precondiciones
- El usuario tiene una cuenta activa en el sistema

### Flujo Principal
1. El usuario accede a la vista de login (`/login`)
2. El sistema muestra el formulario de inicio de sesión
3. El usuario introduce su nombre de usuario y contraseña
4. El usuario envía el formulario
5. El sistema valida las credenciales mediante Spring Security
6. El sistema crea la sesión del usuario
7. El sistema redirige según el rol:
   - Cliente → Panel de cliente
   - Camarero → Panel de camarero
   - Cocinero → Panel de cocinero
   - Repartidor → Panel de repartidor
   - Administrador → Panel de administración

### Flujos de Excepción
**FE-01: Credenciales incorrectas**
- En el paso 5, si las credenciales no son válidas:
  - El sistema muestra error de autenticación en el formulario
  - El caso de uso vuelve al paso 3

**FE-02: Usuario desactivado**
- En el paso 5, si el usuario está desactivado:
  - El sistema redirige a `/login?disabled`
  - El sistema muestra "Tu usuario está desactivado. Contacta con un administrador."
  - El caso de uso termina

### Postcondiciones
- El usuario tiene sesión activa en el sistema
- El usuario puede acceder a las funcionalidades de su rol

---

## CU-03: Crear Pedido en Mesa (Camarero)

### Descripción
Permite al camarero crear un nuevo pedido asociado a una mesa del restaurante.

### Actores
- Camarero

### Precondiciones
- El camarero tiene sesión iniciada
- El camarero está en la vista de iniciar pedido

### Flujo Principal
1. El camarero accede a la vista "Iniciar Pedido" (`/camarero/iniciar-pedido`)
2. El sistema muestra el selector de número de mesa
3. El camarero selecciona el número de mesa
4. El camarero pulsa "Crear Pedido en Mesa"
5. El sistema crea una nueva `ReservaMesa` con estado ABIERTA
6. El sistema crea un nuevo `Pedido` con:
   - Código único autogenerado
   - Estado: EN_CURSO
   - Estado Cocina: PENDIENTE_ACEPTACION
   - Tipo: MESA
   - Asociación a la reserva de mesa
7. El sistema muestra la carta de productos dividida por categorías
8. El sistema habilita el carrito de pedido
9. El camarero navega por las categorías y visualiza productos
10. El camarero selecciona cantidad de cada producto deseado
11. El camarero puede personalizar ingredientes (ver CU-04)
12. El camarero pulsa "Añadir" para cada producto
13. El sistema añade el producto al carrito
14. El sistema actualiza el resumen del carrito con subtotal
15. El camarero revisa el carrito y pulsa "Confirmar Pedido"
16. El sistema cambia el estado del pedido a EN_COCINA
17. El sistema muestra notificación de confirmación
18. El sistema deshabilita la edición del pedido

### Flujos Alternativos
**FA-01: Modificar cantidad en carrito**
- En cualquier momento antes del paso 15:
  - El camarero modifica la cantidad de un producto en el carrito
  - El sistema recalcula el subtotal
  - El flujo continúa

**FA-02: Eliminar producto del carrito**
- En cualquier momento antes del paso 15:
  - El camarero pulsa eliminar en una línea del carrito
  - El sistema elimina la línea del pedido
  - El sistema recalcula el subtotal

**FA-03: Filtrar productos**
- En el paso 9, el camarero puede:
  - Buscar por texto (nombre de producto)
  - Filtrar por categoría
  - El sistema muestra solo productos coincidentes

### Flujos de Excepción
**FE-01: Carrito vacío**
- En el paso 15, si el carrito está vacío:
  - El sistema no permite confirmar
  - El camarero debe añadir al menos un producto

### Postcondiciones
- Existe un pedido confirmado en estado EN_COCINA
- El pedido está visible para los cocineros
- La mesa queda asociada al pedido

---

## CU-04: Personalizar Ingredientes de Producto

### Descripción
Permite personalizar los ingredientes de un producto antes de añadirlo al pedido.

### Actores
- Camarero
- Cliente

### Precondiciones
- Existe un pedido en curso
- Se ha seleccionado un producto con ingredientes personalizables

### Flujo Principal
1. El usuario pulsa "Personalizar" en un producto
2. El sistema muestra un diálogo con:
   - Nombre del producto
   - Lista de ingredientes de la receta base
   - Para cada ingrediente: checkbox de inclusión y campo de cantidad extra
3. El usuario puede desmarcar ingredientes para quitarlos
4. El usuario puede añadir cantidad extra de ingredientes
5. El sistema calcula el precio adicional por extras
6. El usuario establece la cantidad de unidades
7. El usuario pulsa "Añadir al carrito"
8. El sistema crea una `LineaPedido` con:
   - Producto base
   - Cantidad seleccionada
   - Lista de `LineaPedidoIngrediente` con personalizaciones
   - Precio calculado incluyendo extras
9. El sistema cierra el diálogo
10. El sistema actualiza el carrito mostrando la personalización

### Flujos Alternativos
**FA-01: Cancelar personalización**
- En cualquier momento antes del paso 7:
  - El usuario pulsa "Cancelar"
  - El sistema cierra el diálogo sin cambios
  - El producto no se añade al carrito

### Postcondiciones
- La línea de pedido incluye las personalizaciones
- El precio refleja los ingredientes extra

---

## CU-05: Gestionar Pedidos en Cocina (Cocinero)

### Descripción
Permite al cocinero visualizar y gestionar el estado de los pedidos en preparación.

### Actores
- Cocinero

### Precondiciones
- El cocinero tiene sesión iniciada

### Flujo Principal
1. El cocinero accede a "Pedidos Pendientes Cocina"
2. El sistema muestra lista de pedidos con estado cocina PENDIENTE_ACEPTACION o ACEPTADO
3. El cocinero selecciona un pedido para ver detalle
4. El sistema muestra la comanda con:
   - Código de pedido
   - Número de mesa (si aplica)
   - Tipo de pedido (Mesa/Recoger/Domicilio)
   - Lista de productos con cantidades y personalizaciones
5. El cocinero cambia el estado del pedido:
   - PENDIENTE_ACEPTACION → ACEPTADO (acepta el pedido)
   - ACEPTADO → EN_PREPARACION (comienza a preparar)
   - EN_PREPARACION → LISTO (termina preparación)
6. El sistema actualiza el estado y notifica
7. El sistema actualiza la vista de pedidos

### Flujos Alternativos
**FA-01: Cancelar pedido desde cocina**
- En el paso 5, si el pedido está en PENDIENTE_ACEPTACION:
  - El cocinero puede cambiar a CANCELADO
  - El sistema registra la cancelación
  - El pedido sale de la lista activa

**FA-02: Ver histórico**
- El cocinero accede a "Pedidos Cocina Hoy" o "Histórico"
- El sistema muestra pedidos ya completados con filtros

### Postcondiciones
- El estado del pedido queda actualizado
- El cambio es visible para camareros y clientes

---

## CU-06: Crear Pedido Online (Cliente)

### Descripción
Permite a un cliente registrado crear un pedido desde la aplicación web.

### Actores
- Cliente

### Precondiciones
- El cliente tiene sesión iniciada

### Flujo Principal
1. El cliente accede a "Crear Pedido"
2. El sistema muestra opciones de tipo de pedido:
   - Para recoger
   - A domicilio
   - En mesa
3. El cliente selecciona el tipo de pedido
4. Si es DOMICILIO, el cliente introduce/confirma dirección de entrega
5. Si es MESA, el cliente introduce número de mesa
6. El sistema muestra la carta de productos por categorías
7. El cliente navega, selecciona productos y personaliza ingredientes
8. El cliente añade productos al carrito (memoria, no persistido)
9. El cliente revisa el carrito con resumen de precios
10. El cliente procede al pago (ver CU-07)
11. Tras pago confirmado, el sistema crea el `Pedido` con:
    - Código único
    - Estado: EN_COCINA
    - Tipo según selección
    - Cliente asociado
    - Líneas de pedido del carrito
    - Pago asociado
12. El sistema muestra confirmación con código de pedido
13. El sistema redirige a seguimiento de pedido

### Flujos Alternativos
**FA-01: Modificar carrito**
- Antes del paso 10, el cliente puede:
  - Cambiar cantidades
  - Eliminar productos
  - Añadir más productos

**FA-02: Cancelar antes de pagar**
- Antes del paso 10:
  - El cliente abandona el flujo
  - No se crea ningún pedido

### Flujos de Excepción
**FE-01: Fallo en pago**
- En el paso 10, si el pago falla:
  - Ver CU-07 excepciones
  - El pedido no se crea

### Postcondiciones
- Existe un pedido confirmado y pagado
- El pedido está visible en cocina
- El cliente puede hacer seguimiento

---

## CU-07: Realizar Pago Online

### Descripción
Permite al cliente pagar su pedido mediante pasarela de pago simulada.

### Actores
- Cliente

### Precondiciones
- El cliente tiene un carrito con productos
- El cliente ha iniciado el proceso de checkout

### Flujo Principal
1. El cliente accede a la pasarela de pago
2. El sistema muestra resumen del pedido con importe total
3. El sistema muestra métodos de pago disponibles:
   - TARJETA
   - PAYPAL
4. El cliente selecciona método de pago
5. El sistema crea un registro de `Pago` con:
   - Estado: PENDIENTE
   - Método seleccionado
   - Importe del pedido
6. El cliente introduce datos de pago (simulado)
7. El cliente confirma el pago
8. El sistema procesa la confirmación:
   - Estado pago: CONFIRMADO
   - Referencia de proveedor generada
   - Fecha de confirmación
9. El sistema crea/confirma el pedido asociado
10. El sistema muestra confirmación de pago exitoso

### Flujos Alternativos
**FA-01: Pago en efectivo (solo presencial)**
- Para pedidos de mesa gestionados por camarero
- El pago se registra como EFECTIVO
- El camarero confirma el cobro

### Flujos de Excepción
**FE-01: Pago rechazado**
- En el paso 8, si el pago falla:
  - El sistema marca pago como FALLIDO
  - El sistema registra motivo del fallo
  - El sistema muestra error al cliente
  - El cliente puede reintentar con otro método

**FE-02: Timeout**
- Si el cliente abandona la pasarela:
  - El pago queda en PENDIENTE
  - El pedido no se confirma

### Postcondiciones
- El pago queda registrado con estado final
- Si confirmado, el pedido se crea/confirma

---

## CU-08: Modificar Pedido (Cliente)

### Descripción
Permite al cliente modificar un pedido antes de que cocina lo acepte.

### Actores
- Cliente

### Precondiciones
- El cliente tiene un pedido con estado cocina PENDIENTE_ACEPTACION
- El pedido pertenece al cliente

### Flujo Principal
1. El cliente accede a "Mis Pedidos Activos"
2. El sistema muestra pedidos del cliente
3. El cliente selecciona un pedido modificable
4. El sistema verifica que el estado cocina sea PENDIENTE_ACEPTACION
5. El sistema muestra la vista de edición con productos actuales
6. El cliente puede:
   - Modificar cantidades de líneas existentes
   - Eliminar líneas
   - Modificar personalización de ingredientes
7. El sistema calcula el nuevo total
8. El cliente confirma los cambios
9. Si hay diferencia de precio:
   - Si aumenta: cliente debe pagar ajuste (ver CU-09)
   - Si disminuye: se genera reembolso/crédito
10. El sistema actualiza el pedido
11. El sistema registra la modificación (usuario y fecha)
12. El sistema muestra confirmación

### Flujos de Excepción
**FE-01: Pedido ya aceptado**
- En el paso 4, si el estado cocina no es PENDIENTE_ACEPTACION:
  - El sistema muestra mensaje de que no se puede modificar
  - El caso de uso termina sin cambios

### Postcondiciones
- El pedido refleja las modificaciones
- Se registra quién y cuándo modificó
- Ajustes de pago gestionados

---

## CU-09: Pagar Ajuste por Modificación

### Descripción
Gestiona el cobro adicional cuando una modificación de pedido aumenta el importe.

### Actores
- Cliente

### Precondiciones
- El cliente ha modificado un pedido
- La modificación resulta en un importe mayor

### Flujo Principal
1. El sistema calcula la diferencia de precio
2. El sistema muestra resumen del ajuste:
   - Importe original
   - Importe nuevo
   - Diferencia a pagar
3. El sistema redirige a pasarela de pago por el ajuste
4. El cliente realiza el pago del ajuste
5. El sistema confirma el ajuste
6. El sistema actualiza el pedido con las modificaciones
7. El sistema muestra confirmación

### Flujos de Excepción
**FE-01: Cliente cancela pago de ajuste**
- Las modificaciones no se aplican
- El pedido mantiene su estado original

### Postcondiciones
- El ajuste queda cobrado
- El pedido refleja las modificaciones

---

## CU-10: Cancelar Pedido (Cliente)

### Descripción
Permite al cliente cancelar su pedido antes de que cocina lo acepte.

### Actores
- Cliente

### Precondiciones
- El cliente tiene un pedido con estado cocina PENDIENTE_ACEPTACION

### Flujo Principal
1. El cliente accede a sus pedidos activos
2. El cliente selecciona el pedido a cancelar
3. El sistema verifica estado cocina PENDIENTE_ACEPTACION
4. El cliente introduce motivo de cancelación (opcional)
5. El cliente confirma la cancelación
6. El sistema actualiza el pedido:
   - Estado: ANULADO
   - Estado cocina: CANCELADO
   - Motivo de cancelación
   - Usuario que canceló
   - Fecha de cancelación
7. El sistema gestiona reembolso si aplica
8. El sistema muestra confirmación

### Flujos de Excepción
**FE-01: Pedido ya en preparación**
- Si cocina ya aceptó el pedido:
  - El sistema no permite cancelar
  - El sistema muestra mensaje explicativo

### Postcondiciones
- El pedido queda en estado ANULADO
- El reembolso se procesa si corresponde

---

## CU-11: Editar Pedido (Camarero)

### Descripción
Permite al camarero modificar un pedido de mesa antes de que cocina lo acepte.

### Actores
- Camarero

### Precondiciones
- Existe un pedido en estado cocina PENDIENTE_ACEPTACION

### Flujo Principal
1. El camarero accede a "Pedidos"
2. El sistema muestra lista de pedidos editables
3. El camarero selecciona un pedido
4. El sistema carga el detalle editable
5. El camarero puede:
   - Modificar cantidades de productos
   - Eliminar líneas de pedido
   - Modificar ingredientes de líneas
6. El sistema recalcula el total
7. El camarero confirma los cambios
8. El sistema actualiza el pedido
9. El sistema registra: usuario modificador y fecha
10. El sistema muestra confirmación

### Flujos de Excepción
**FE-01: Pedido no editable**
- Si el estado cocina es ACEPTADO o posterior:
  - El sistema muestra solo vista de lectura
  - No permite modificaciones

### Postcondiciones
- El pedido refleja los cambios
- Queda registro de la modificación

---

## CU-12: Cancelar Pedido (Camarero)

### Descripción
Permite al camarero cancelar un pedido antes de que cocina lo acepte.

### Actores
- Camarero

### Precondiciones
- Existe un pedido en estado cocina PENDIENTE_ACEPTACION

### Flujo Principal
1. El camarero accede a la vista de pedido
2. El camarero pulsa "Cancelar Pedido"
3. El sistema solicita motivo de cancelación
4. El camarero introduce el motivo
5. El camarero confirma
6. El sistema actualiza:
   - Estado: ANULADO
   - Estado cocina: CANCELADO
   - Cancelado por: username del camarero
   - Motivo y fecha de cancelación
7. El sistema muestra confirmación

### Postcondiciones
- El pedido queda anulado
- Registro completo de la cancelación

---

## CU-13: Gestionar Reparto (Repartidor)

### Descripción
Permite al repartidor gestionar las entregas de pedidos a domicilio.

### Actores
- Repartidor

### Precondiciones
- El repartidor tiene sesión iniciada
- Existen pedidos a domicilio listos para reparto

### Flujo Principal
1. El repartidor accede a "Pedidos Disponibles"
2. El sistema muestra pedidos con:
   - Tipo: DOMICILIO
   - Estado cocina: LISTO
   - Estado reparto: PENDIENTE_ASIGNACION
3. El repartidor selecciona un pedido para asignarse
4. El sistema actualiza:
   - Repartidor asignado
   - Estado reparto: ASIGNADO
   - Fecha de asignación
5. El repartidor accede a "Mis Repartos"
6. El sistema muestra sus pedidos asignados
7. El repartidor marca "En reparto" al salir
8. El sistema actualiza:
   - Estado reparto: EN_REPARTO
   - Fecha de salida
9. El repartidor llega al destino y marca "Entregado"
10. El sistema actualiza:
    - Estado reparto: ENTREGADO
    - Fecha de entrega
11. El sistema muestra confirmación

### Flujos Alternativos
**FA-01: Reportar incidencia**
- En cualquier punto del reparto:
  - El repartidor puede reportar incidencia
  - El sistema cambia estado reparto a INCIDENCIA
  - El repartidor introduce descripción del problema

### Postcondiciones
- El estado de reparto queda actualizado
- Registro completo de tiempos de entrega

---

## CU-14: Seguimiento de Pedido (Cliente)

### Descripción
Permite al cliente ver el estado actual de sus pedidos.

### Actores
- Cliente

### Precondiciones
- El cliente tiene sesión iniciada
- El cliente tiene pedidos realizados

### Flujo Principal
1. El cliente accede a "Seguimiento de Pedidos"
2. El sistema muestra dos secciones:
   - Pedidos activos
   - Pedidos anteriores
3. El cliente selecciona un pedido
4. El sistema muestra detalle:
   - Código de pedido
   - Fecha de creación
   - Tipo de pedido
   - Estado actual (cocina y reparto si aplica)
   - Lista de productos
   - Importe total
   - Información de pago
5. Si el pedido es a domicilio y está en reparto:
   - Muestra información del repartidor
   - Estado de la entrega

### Postcondiciones
- El cliente visualiza la información actualizada

---

## CU-15: Gestionar Empleados (Administrador)

### Descripción
Permite al administrador crear, editar y gestionar empleados del sistema.

### Actores
- Administrador

### Precondiciones
- El administrador tiene sesión iniciada

### Flujo Principal (Crear empleado)
1. El administrador accede a "Gestión de Empleados"
2. El sistema muestra lista de empleados existentes
3. El administrador pulsa "Nuevo Empleado"
4. El sistema muestra formulario con campos:
   - Nombre
   - Username
   - Contraseña
   - Email
   - Teléfono
   - Dirección
   - Rol (CAMARERO/COCINERO/REPARTIDOR/ADMIN)
5. El administrador completa los campos
6. El administrador confirma
7. El sistema valida datos
8. El sistema cifra la contraseña
9. El sistema guarda el empleado como habilitado
10. El sistema muestra confirmación

### Flujos Alternativos
**FA-01: Editar empleado**
1. El administrador selecciona un empleado de la lista
2. El sistema muestra formulario con datos actuales
3. El administrador modifica campos necesarios
4. El administrador confirma
5. El sistema actualiza el empleado

**FA-02: Desactivar empleado**
1. El administrador cambia el estado "enabled" a false
2. El empleado no puede iniciar sesión

### Flujos de Excepción
**FE-01: Username duplicado**
- El sistema muestra error
- No se crea/actualiza el empleado

**FE-02: Email duplicado**
- El sistema muestra error
- No se crea/actualiza el empleado

### Postcondiciones
- El empleado queda registrado/actualizado
- El empleado puede (o no) acceder al sistema según su estado

---

## CU-16: Gestionar Clientes (Administrador)

### Descripción
Permite al administrador visualizar y gestionar clientes registrados.

### Actores
- Administrador

### Precondiciones
- El administrador tiene sesión iniciada

### Flujo Principal
1. El administrador accede a "Gestión de Clientes"
2. El sistema muestra lista de clientes con:
   - Nombre
   - Email
   - Username
   - Teléfono
   - Estado (activo/inactivo)
3. El administrador puede buscar/filtrar clientes
4. El administrador selecciona un cliente para editar
5. El sistema muestra formulario de edición
6. El administrador puede modificar datos o desactivar cuenta
7. El administrador confirma cambios
8. El sistema actualiza el cliente

### Postcondiciones
- Los cambios quedan reflejados en el cliente

---

## CU-17: Gestionar Menú (Administrador)

### Descripción
Permite al administrador gestionar productos, categorías e ingredientes del menú.

### Actores
- Administrador

### Precondiciones
- El administrador tiene sesión iniciada

### Flujo Principal (Gestión de Productos)
1. El administrador accede a "Gestión de Menús"
2. El sistema muestra:
   - Lista de productos existentes
   - Opciones para categorías e ingredientes
3. El administrador puede crear/editar/eliminar productos
4. Para cada producto se gestiona:
   - Nombre y código
   - Descripción
   - Precio base
   - Categoría
   - Imagen (opcional)
   - Ingredientes y receta base (ProductoIngrediente)
5. El administrador configura qué ingredientes son personalizables
6. El administrador establece precios de ingredientes extra
7. El administrador confirma cambios
8. El sistema actualiza el menú

### Flujos Alternativos
**FA-01: Gestionar Categorías**
- Crear/editar/eliminar categorías de productos

**FA-02: Gestionar Ingredientes**
- Crear/editar ingredientes globales
- Establecer nombres y precios

### Postcondiciones
- El menú refleja los cambios
- Los nuevos productos aparecen en la carta

---

## CU-18: Consultar Estadísticas (Administrador)

### Descripción
Permite al administrador visualizar estadísticas del negocio.

### Actores
- Administrador

### Precondiciones
- El administrador tiene sesión iniciada

### Flujo Principal
1. El administrador accede al panel de estadísticas
2. El sistema muestra métricas como:
   - Número de pedidos por período
   - Ingresos totales
   - Productos más vendidos
   - Tiempos de preparación
   - Estadísticas de reparto
3. El administrador puede filtrar por fechas
4. El administrador puede exportar datos

### Postcondiciones
- El administrador visualiza los datos solicitados

---

## CU-19: Gestionar Caja

### Descripción
Permite controlar el estado de caja y realizar cierres.

### Actores
- Administrador

### Precondiciones
- El administrador tiene sesión iniciada

### Flujo Principal
1. El administrador accede a gestión de caja
2. El sistema muestra estado actual:
   - Estado de caja (ABIERTA/CERRADA)
   - Total de ventas del día
   - Desglose por método de pago
3. El administrador puede realizar cierre de caja
4. El sistema genera un `CierreCaja` con:
   - Fecha de cierre
   - Totales
   - Desglose
5. El sistema guarda el cierre
6. El sistema muestra resumen

### Postcondiciones
- El cierre queda registrado
- Se puede consultar histórico de cierres

---

## CU-20: Exportar Datos (Administrador)

### Descripción
Permite al administrador exportar datos del sistema.

### Actores
- Administrador

### Precondiciones
- El administrador tiene sesión iniciada

### Flujo Principal
1. El administrador accede a "Exportar Datos"
2. El sistema muestra opciones de exportación:
   - Pedidos
   - Clientes
   - Empleados
   - Estadísticas
3. El administrador selecciona qué exportar
4. El administrador selecciona formato (PDF)
5. El administrador confirma
6. El sistema genera el documento utilizando PDFBox
7. El sistema ofrece descarga del archivo

### Postcondiciones
- El administrador obtiene el archivo exportado

---

## CU-21: Gestionar Notificaciones

### Descripción
El sistema envía notificaciones automáticas en eventos clave.

### Actores
- Sistema (automático)
- Administrador (configuración)

### Flujo Principal
1. El sistema detecta un evento notificable:
   - Nuevo pedido en cocina
   - Pedido listo
   - Pedido en reparto
   - Pedido entregado
   - Cancelaciones
2. El sistema genera la notificación correspondiente
3. El sistema la muestra a los usuarios afectados
4. Los usuarios pueden ver notificaciones en su panel

### Postcondiciones
- Los usuarios reciben información oportuna

---

## CU-22: Consultar Carta (Usuario Público)

### Descripción
Permite a cualquier visitante ver la carta del restaurante sin autenticarse.

### Actores
- Usuario no autenticado

### Precondiciones
- Ninguna

### Flujo Principal
1. El usuario accede a la página de carta (`/carta`)
2. El sistema muestra los productos disponibles
3. El usuario puede navegar por categorías
4. El usuario visualiza información de cada producto:
   - Nombre
   - Descripción
   - Precio
   - Imagen
5. Para realizar pedidos, el usuario debe registrarse/iniciar sesión

### Postcondiciones
- El usuario visualiza la información del menú

---

## CU-23: Consultar Información del Local (Usuario Público)

### Descripción
Permite ver información del establecimiento.

### Actores
- Usuario no autenticado

### Flujo Principal
1. El usuario accede a la página de información
2. El sistema muestra:
   - Horarios
   - Ubicación
   - Información de contacto
   - Descripción del establecimiento

### Postcondiciones
- El usuario obtiene la información buscada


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