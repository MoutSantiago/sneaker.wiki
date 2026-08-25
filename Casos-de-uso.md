## CU01 - Consultar catálogo

**Actor principal:** Usuario / Usuario no autenticado  
**Actores secundarios:** -  

### Descripción
Permite al usuario consultar el catálogo de productos disponibles en Sneaker sin necesidad de iniciar sesión. El usuario podrá recorrer las categorías y visualizar información general de los productos ofrecidos.

### Precondiciones
- [ ] El sistema se encuentra disponible.
- [ ] Existen productos registrados en el catálogo.

### Postcondiciones
- [ ] El usuario visualiza el catálogo y la información general de los productos disponibles.
- [ ] No se modifica información persistente del sistema.

### Secuencia
1. El usuario ingresa al catálogo.
2. El sistema muestra las categorías disponibles.
3. El usuario selecciona una categoría o visualiza el catálogo general.
4. El sistema muestra los productos correspondientes.
5. El usuario puede seleccionar un producto para consultar su información.
6. El sistema muestra el detalle general del producto.

---
## CU02 - Buscar productos

**Actor principal:** Usuario / Usuario no autenticado  
**Actores secundarios:** -  

### Descripción
Permite al usuario localizar productos dentro del catálogo mediante búsquedas y filtros, y consultar el detalle de un producto determinado.

### Precondiciones
- [ ] El sistema se encuentra disponible.
- [ ] Existen productos registrados en el catálogo.

### Postcondiciones
- [ ] El sistema muestra los productos que cumplen con los criterios de búsqueda y filtrado.
- [ ] El usuario puede consultar el detalle de un producto seleccionado.

### Secuencia
1. El usuario accede a la funcionalidad de búsqueda.
2. El usuario ingresa un criterio de búsqueda o selecciona uno o más filtros.
3. El sistema procesa los criterios ingresados.
4. El sistema muestra los productos que coinciden con los criterios.
5. El usuario puede seleccionar un producto.
6. El sistema muestra el detalle del producto seleccionado.
7. El usuario puede modificar o eliminar los filtros para realizar una nueva búsqueda.

---
## CU03 - Consultar detalles de producto

**Actor principal:** Usuario / Usuario no autenticado  
**Actores secundarios:** -

### Descripción
Permite al usuario ver la información concreta sobre un producto sin la necesidad de haber iniciado sesión.  
Los porductos deben ser accesibles dede el catalogo.  
Tambien se debo poder acceder a ellos mediante el carrito o el historial de compras en caso de que el usuario haya iniciado sesión.

### Precondiciones
- [ ] El sistema se encuentra disponible.
- [ ] El producto que se selecciona debe estar dispoible.

### Postcondiciones
- [ ] El usuario visualiza todas las caracteristicas del producto.
- [ ] No se modifica información persistente del sistema.

### Secuencia
1. El usuario ingresa a un producto.
2. El sistema muestra la información del producto.
3. El usuario explora la información del produto.

---
## CU04 - Registrarse

**Actor principal:** Usuario / Usuario no autenticado  
**Actores secundarios:** Plataforma externa

### Descripción
Permite al usuario registrarse en la plataforma mediante una plataforma externa.

### Precondiciones
- [ ] El sistema se encuentra disponible.
- [ ] El usuraio no se ha registrado previamente.
- [ ] El usuario tiene un correo vinculado con la plataforma externa.

### Postcondiciones
- [ ] El usuario queda registrado en el sistema.
- [ ] El usuario podrá iniciar sesión.

### Secuencia
1. El usuario ingresa al registro.
2. El sistema le da la opción de registrarse con una plataforma externa.
3. El usuario selecciona la plataforma externa.
4. La plataforma se encarga del registro y de los datos del usuario.
5. El usuario queda registrado.
6. El sistema le envia una notificación de confirmación.

---
## CU05 - Iniciar sesión

**Actor principal:** Usuario  
**Actores secundarios:** Proveedor de autenticación externo

### Descripción
Permite al usuario autenticarse en el sistema para acceder a las funcionalidades que requieren identificación, como favoritos, carrito asociado a su cuenta, historial de compras y realización de compras.

### Precondiciones
- [ ] El usuario posee una cuenta registrada o una cuenta válida en el proveedor de autenticación externo.
- [ ] El sistema se encuentra disponible.
- [ ] La integración con el proveedor externo se encuentra configurada, en caso de utilizar autenticación externa.

### Postcondiciones
- [ ] El usuario queda autenticado.
- [ ] El sistema inicia una sesión asociada al cliente.
- [ ] El usuario puede acceder a las funcionalidades que requieren autenticación.

### Secuencia (flujo)
1. El usuario selecciona la opción de iniciar sesión.
2. El sistema muestra las opciones de autenticación disponibles.
3. El usuario selecciona el método de autenticación.
4. Si selecciona autenticación mediante proveedor externo, el sistema lo redirige al proveedor correspondiente.
5. El proveedor autentica al usuario.
6. El proveedor informa al sistema el resultado de la autenticación.
7. El sistema identifica al usuario.
8. El sistema inicia la sesión.
9. El sistema permite al usuario acceder a las funcionalidades correspondientes.

---
## CU06 - Gestionar perfil

**Actor principal:** Usuario  
**Actores secundarios:** -

### Descripción
Permite al usuario ingresar a su perfil y gestional la información en el.  
Adicionalmente, el usuario podrá gestionar favoritos, carrito y direcciones.

### Precondiciones
- [ ] El sistema se encuentra disponible.
- [ ] El usuraio debe haber iniciado sesión.

### Postcondiciones
- [ ] Se registran los cambios que haya hecho en el perfil.

### Secuencia
1. El usuario ingresa a su perfil.
2. El sistema carga la información del usuario.
3. El usuario puede modificar la informacion que no haya sido generada automaticamente en el registro.
4. El usuario puede acceder y modificar a la seccion de favoritos.
5. El usuario puede acceder y modificar a la seccion de direcciones.
6. El usuario puede acceder a su carrito.

---
## CU07 - Consultar historial de compras

**Actor principal:** Usuario  
**Actores secundarios:** -

### Descripción
Permite al usuario autenticado visualizar el listado detallado de todas sus compras pasadas, incluyendo los productos adquiridos, precios, importes totales, descuentos aplicados y el estado general de los pedidos. Adicionalmente, desde esta interfaz el usuario podrá acceder a la opción de repetir una compra anterior.  

### Precondiciones
- [ ] El sistema se encuentra disponible.
- [ ] El usuario debe haber iniciado sesión.
- [ ] El usuario posee al menos una compra registrada en el sistema.  

### Postcondiciones
- [ ] El usuario visualiza el listado de sus compras anteriores.
- [ ] No se modifica información persistente del sistema.  

### Secuencia
1. El usuario ingresa a su sección de perfil.
2. El usuario selecciona la opción de consultar historial de compras.
3. El sistema carga y muestra el listado de compras realizadas con sus respectivos detalles (fecha, productos, montos y estado).
4. El usuario explora el historial de compras.
5. (Opcional) El usuario selecciona una compra anterior para visualizar su detalle completo o utilizar la opción de repetir la compra.

---
## CU08 - Repetir compra

**Actor principal:** Usuario  
**Actores secundarios:** -  

### Descripción
Permite al usuario autenticado recomprar algo desde su historial de compras. Al seleccionar la recompra, el producto se suma al carrito siempre y cuando tenga stock disponible.  

### Precondiciones
- [ ] El sistema se encuentra disponible.
- [ ] El usuario debe haber iniciado sesión.  

### Postcondiciones
- [ ] El producto seleccionado se añade al carrito con los datos actualizados.  

### Secuencia
1. El usuario accede a su historial de compras.
2. El sistema muestra el listado de las compras previas.
3. El usuario selecciona la opción para recomprar un producto de su historial.
4. El sistema verifica que el producto tenga stock disponible.
5. El sistema añade el producto al carrito de compras con sus datos actualizados.
6. El sistema muestra una confirmación de la acción al usuario.

---
## CU09 - Consultar estado del pedido

**Actor principal:** Usuario  
**Actores secundarios:** Servicio de correo electrónico

### Descripción
Permite al usuario consultar el estado actual de sus pedidos realizados y acceder a la información relacionada con el seguimiento de cada pedido.

### Precondiciones
- [ ] El usuario se encuentra autenticado.
- [ ] El usuario posee al menos un pedido registrado.

### Postcondiciones
- [ ] El usuario visualiza el estado actual del pedido seleccionado.
- [ ] No se modifica la información del pedido.

### Secuencia
1. El usuario accede a su historial de pedidos.
2. El sistema muestra los pedidos asociados a su cuenta.
3. El usuario selecciona un pedido.
4. El sistema consulta el estado actual del pedido.
5. El sistema muestra el estado y la información correspondiente.
6. El usuario puede consultar nuevamente el pedido para verificar posibles actualizaciones.

---
## CU10 - Realizar compra

**Actor principal:** Usuario  
**Actores secundarios:** Mercado Pago

### Descripción
Permite al usuario realizar una compra con los productos cargados en su carrito.

### Precondiciones
- [ ] El sistema se encuentra disponible.
- [ ] El usuraio debe haber iniciado sesión.
- [ ] El usuraio debe tener productos en su carrito.

### Postcondiciones
- [ ] Se registra la transacción.
- [ ] Se actualiza el historial de compra del usuario.

### Secuencia
1. El usuario ingresa a comprar carrito.
2. El usuario selecciona una de las direcciones que tiene guardadas o crea una nueva (que se guarda o de un solo uso).
3. El sistema muestra los detalles de la compra.
4. El usuario puede ingresar un cupon de descuento.
5. Se realiza el pago mediante Mercado Pago.
6. Se muestra el comprobante de compra y se envia al correo.
7. Se retorna al usuario a la pagina principal.

---
## CU11 - Utilizar asistente

**Actor principal:** Usuario / Usuario no autenticado  
**Actores secundarios:** -  

### Descripción
Permite al usuario utilizar un asistente que recopila sus preferencias y recomienda productos del catálogo que sean compatibles con ellas.

### Precondiciones
- [ ] El sistema se encuentra disponible.
- [ ] Existen productos registrados.
- [ ] Los productos poseen información suficiente para realizar las recomendaciones.

### Postcondiciones
- [ ] El sistema presenta al usuario una lista de productos recomendados de acuerdo con sus preferencias.
- [ ] No se modifica información del catálogo.

### Secuencia
1. El usuario accede al asistente de recomendaciones.
2. El sistema solicita información relacionada con las preferencias o necesidades del usuario.
3. El usuario proporciona sus preferencias.
4. El sistema analiza las preferencias ingresadas.
5. El sistema consulta las características y etiquetas asociadas a los productos.
6. El sistema identifica los productos compatibles con las preferencias.
7. El sistema muestra los productos recomendados.
8. El usuario puede seleccionar un producto recomendado para consultar su detalle.

---
## CU12 - Gestionar productos

**Actor principal:** Administrador de ventas  
**Actores secundarios:** -  

### Descripción
Permite al administrador gestionar los productos del catálogo. El administrador puede actualizar las características, cambiar prioridades, agregar etiquetas, modificar precios y actualizar atributos generales de los artículos. 

### Precondiciones
- [ ] El sistema se encuentra disponible.
- [ ] El administrador se encuentra autenticado.

### Postcondiciones
- [ ] Se registran y persisten los cambios en los atributos, precios, etiquetas o prioridades de los productos en la base de datos.  

### Secuencia
1. El administrador accede al panel de administración y selecciona la sección de gestión de productos.
2. El sistema muestra el listado actual de productos de la tienda con sus detalles y stock.
3. El administrador selecciona un producto para editarlo o gestionarlo.
4. El administrador modifica los campos permitidos (cambiar prioridad, etiquetar, actualizar características o modificar el precio).
5. El administrador guarda los cambios realizados.
6. El sistema valida la información, actualiza los datos del producto de manera persistente y muestra un mensaje de éxito.

---
## CU13 - Gestionar de promociones y cupones

**Actor principal:** Administrador de ventas  
**Actores secundarios:** -  

### Descripción
Permite al administrador crear, modificar o eliminar promociones y cupones.

### Precondiciones
- [ ] El sistema se encuentra disponible.
- [ ] El administrador debe de haber iniciado seción.

### Postcondiciones
- [ ] Se registran los cambios que se hayan echo en las pormociones.

### Secuencia
1. El administrador accede al panel de administración.
2. El administrador accede a la sección de promociones.
3. El administrador puede crear promociones.
4. El administrador puede modificar promociones existentes.
5. El administrador puede eliminar promociones existentes.

---
## CU14 - Gestionar combos

**Actor principal:** Administrador de ventas  
**Actores secundarios:** -  

### Descripción
Permite al administrador crear combos formados por un calzado y diversos accesorios. El sistema gestiona automáticamente la disponibilidad del combo en función del stock de los productos que lo integran; si uno de los productos componentes se queda sin stock, el combo se elimina o desactiva automáticamente.  

### Precondiciones
- [ ] El sistema se encuentra disponible.
- [ ] El administrador se encuentra autenticado.   

### Postcondiciones
- [ ] Se registra la creación del combo en el sistema de manera persistente.
- [ ] El sistema desactiva o elimina automáticamente el combo si alguno de sus productos componentes se queda sin stock.  

### Secuencia
1. El administrador accede al panel de administración y selecciona la sección de gestión de combos.
2. El sistema muestra la interfaz para la creación de combos.
3. El administrador selecciona un calzado y los diversos accesorios disponibles para conformar el combo.
4. El administrador define los detalles del combo (nombre, precio, etc.) y confirma la creación.
5. El sistema valida que todos los productos seleccionados tengan stock disponible y registra el combo en la base de datos.

---
## CU15 - Registrar extracción de productos

**Actor principal:** Administrador de ventas  
**Actores secundarios:** -  

### Descripción
Permite al administrador extraer productos del catálogo de la tienda de forma manual, registrando obligatoriamente la cantidad, la justificación, la fecha, la hora y el nombre de quien realizó la extracción.  

### Precondiciones
- [ ] El sistema se encuentra disponible.
- [ ] El administrador se encuentra autenticado. 

### Postcondiciones
- [ ] Se registra la extracción en el sistema, actualizando el stock del producto de manera persistente junto con sus datos de auditoría (justificación, fecha, hora y usuario responsable).  

### Secuencia
1. El administrador accede al panel de administración y selecciona la opción de extracción de productos.
2. El sistema muestra el catálogo o listado disponible de productos.
3. El administrador selecciona el producto que quiere extraer.
4. El administrador indica la cantidad de unidades que desea extraer.
5. El administrador ingresa una justificación obligatoria para la extracción.
6. El sistema valida los datos ingresados y registra de forma automática la fecha, hora y el nombre del administrador responsable.
7. El sistema actualiza el stock del producto, guarda el registro de la extracción y muestra un mensaje de confirmación.

---
## CU16 - Consultar estadísticas

**Actor principal:** Administrador de ventas  
**Actores secundarios:** -  

### Descripción
Permite al administrador consultar información estadística relacionada con las ventas y el funcionamiento del negocio para facilitar el seguimiento y la toma de decisiones.

### Precondiciones
- [ ] El administrador se encuentra autenticado.
- [ ] Existen datos registrados en el sistema.

### Postcondiciones
- [ ] El administrador visualiza las estadísticas solicitadas.
- [ ] No se modifica información del sistema.

### Secuencia
1. El administrador accede al módulo de estadísticas.
2. El sistema verifica que el usuario tenga permisos de administrador.
3. El sistema muestra las estadísticas disponibles.
4. El administrador selecciona, si corresponde, el período o criterio que desea consultar.
5. El sistema procesa la información.
6. El sistema muestra los resultados al administrador.

---
## CU17 - Consultar información del stock

**Actor principal:** Administrador de ventas  
**Actores secundarios:** -  

### Descripción
Permite al administrador ver la información sobre el stock actual.  
Adicinalemente podrá ver alertas sobre bajo stock.

### Precondiciones
- [ ] El sistema se encuentra disponible.
- [ ] El administrador debe de haber iniciado seción.

### Postcondiciones
- [ ] No se registran cambios sobre los datos.

### Secuencia
1. El administrador accede al panel de administración.
2. El administrador accede a la sección de stock.
3. El sistema cargará la información generale y alertas.
4. El administrador puede buscar información especifica sobre categorias o productos.
5. El sistema carga la información sobre los productos buscados.
6. El administrador puede explorar la información retornada.

---
## CU18 - Consultar alertas de bajo stock

**Actor principal:** Administrador de ventas  
**Actores secundarios:** -  

### Descripción
Permite al administrador visualizar las alertas generadas por el sistema cuando los productos alcanzan un nivel de stock bajo, facilitando la identificación rápida de aquellos artículos que requieren reposición.  

### Precondiciones
- [ ] El sistema se encuentra disponible.
- [ ] El administrador se encuentra autenticado.  

### Postcondiciones
- [ ] No se modifica información persistente del sistema.  

### Secuencia
1. El administrador accede al panel de administración.
2. El administrador selecciona la sección de estadísticas o alertas de stock.
3. El sistema procesa y muestra el listado de productos que se encuentran por debajo del requisito mínimo de stock.
4. El administrador explora y consulta la información de las alertas mostradas.

---
## CU19 - Actualizar estado del pedido

**Actor principal:** Administrador de ventas  
**Actores secundarios:** Servicio de correo electrónico  

### Descripción
Permite al administrador actualizar el estado de un pedido para reflejar su situación dentro del proceso de entrega y notificar al cliente sobre el cambio.

### Precondiciones
- [ ] El administrador se encuentra autenticado.
- [ ] El administrador posee permisos para gestionar pedidos.
- [ ] El pedido se encuentra registrado en el sistema.
- [ ] El estado seleccionado es válido para el pedido.

### Postcondiciones
- [ ] El estado del pedido queda actualizado.
- [ ] El nuevo estado queda registrado en el sistema.
- [ ] El usuario recibe la notificación correspondiente.

### Secuencia
1. El administrador accede a la gestión de pedidos.
2. El sistema muestra los pedidos disponibles.
3. El administrador selecciona un pedido.
4. El sistema muestra la información y el estado actual del pedido.
5. El administrador selecciona el nuevo estado.
6. El sistema valida que el cambio de estado sea válido.
7. El sistema actualiza el estado del pedido.
8. El sistema registra la modificación.
9. El sistema notifica al usuario sobre el cambio de estado.
10. El sistema muestra al administrador la confirmación de la actualización.