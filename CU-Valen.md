## CU01 - Consultar catálogo

**Actor principal:** Usuario / Usuario no autenticado  
**Actores secundarios:** -  
**Diagrama:** [CU01 - Diagrama de casos de uso](http//...)

### Descripción
Permite al usuario consultar el catálogo de productos disponibles en Sneaker sin necesidad de iniciar sesión. El usuario podrá recorrer las categorías y visualizar información general de los productos ofrecidos.

### Precondiciones
- [ ] El sistema se encuentra disponible.
- [ ] Existen productos registrados en el catálogo.

### Postcondiciones
- [ ] El usuario visualiza el catálogo y la información general de los productos disponibles.
- [ ] No se modifica información persistente del sistema.

### Secuencia (flujo)
1. El usuario ingresa al catálogo.
2. El sistema muestra las categorías disponibles.
3. El usuario selecciona una categoría o visualiza el catálogo general.
4. El sistema muestra los productos correspondientes.
5. El usuario puede seleccionar un producto para consultar su información.
6. El sistema muestra el detalle general del producto.

### Notas
Opcional

## CU02 - Buscar y consultar productos

**Actor principal:** Usuario / Usuario no autenticado  
**Actores secundarios:** -  
**Diagrama:** [CU02 - Diagrama de casos de uso](http//...)

### Descripción
Permite al usuario localizar productos dentro del catálogo mediante búsquedas y filtros, y consultar el detalle de un producto determinado.

### Precondiciones
- [ ] El sistema se encuentra disponible.
- [ ] Existen productos registrados en el catálogo.

### Postcondiciones
- [ ] El sistema muestra los productos que cumplen con los criterios de búsqueda y filtrado.
- [ ] El usuario puede consultar el detalle de un producto seleccionado.

### Secuencia (flujo)
1. El usuario accede a la funcionalidad de búsqueda.
2. El usuario ingresa un criterio de búsqueda o selecciona uno o más filtros.
3. El sistema procesa los criterios ingresados.
4. El sistema muestra los productos que coinciden con los criterios.
5. El usuario puede seleccionar un producto.
6. El sistema muestra el detalle del producto seleccionado.
7. El usuario puede modificar o eliminar los filtros para realizar una nueva búsqueda.

### Notas
Opcional

## CU05 - Iniciar sesión

**Actor principal:** Usuario  
**Actores secundarios:** Proveedor de autenticación externo

**Diagrama:** [CU05 - Diagrama de casos de uso](http//...)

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

### Notas
Opcional

## CU09 - Consultar estado del pedido

**Actor principal:** Usuario / Usuario no autenticado  
**Actores secundarios:** Servicio de correo electrónico, si el usuario consulta el estado mediante una notificación.

**Diagrama:** [CU09 - Diagrama de casos de uso](http//...)

### Descripción
Permite al usuario consultar el estado actual de sus pedidos realizados y acceder a la información relacionada con el seguimiento de cada pedido.

### Precondiciones
- [ ] El usuario se encuentra autenticado.
- [ ] El usuario posee al menos un pedido registrado.

### Postcondiciones
- [ ] El usuario visualiza el estado actual del pedido seleccionado.
- [ ] No se modifica la información del pedido.

### Secuencia (flujo)
1. El usuario accede a su historial de pedidos.
2. El sistema muestra los pedidos asociados a su cuenta.
3. El usuario selecciona un pedido.
4. El sistema consulta el estado actual del pedido.
5. El sistema muestra el estado y la información correspondiente.
6. El usuario puede consultar nuevamente el pedido para verificar posibles actualizaciones.

### Notas
Opcional

## CU12 - Utilizar asistente

**Actor principal:** Usuario / Usuario no autenticado  
**Actores secundarios:** -  
**Diagrama:** [CU12 - Diagrama de casos de uso](http//...)

### Descripción
Permite al usuario utilizar un asistente que recopila sus preferencias y recomienda productos del catálogo que sean compatibles con ellas.

### Precondiciones
- [ ] El sistema se encuentra disponible.
- [ ] Existen productos registrados.
- [ ] Los productos poseen información suficiente para realizar las recomendaciones.

### Postcondiciones
- [ ] El sistema presenta al usuario una lista de productos recomendados de acuerdo con sus preferencias.
- [ ] No se modifica información del catálogo.

### Secuencia (flujo)
1. El usuario accede al asistente de recomendaciones.
2. El sistema solicita información relacionada con las preferencias o necesidades del usuario.
3. El usuario proporciona sus preferencias.
4. El sistema analiza las preferencias ingresadas.
5. El sistema consulta las características y etiquetas asociadas a los productos.
6. El sistema identifica los productos compatibles con las preferencias.
7. El sistema muestra los productos recomendados.
8. El usuario puede seleccionar un producto recomendado para consultar su detalle.

### Notas
Opcional

## CU17 - Consultar estadísticas

**Actor principal:** Administrador de ventas
**Actores secundarios:** -  
**Diagrama:** [CU17 - Diagrama de casos de uso](http//...)

### Descripción
Permite al administrador consultar información estadística relacionada con las ventas y el funcionamiento del negocio para facilitar el seguimiento y la toma de decisiones.

### Precondiciones
- [ ] El administrador se encuentra autenticado.
- [ ] Existen datos registrados en el sistema.

### Postcondiciones
- [ ] El administrador visualiza las estadísticas solicitadas.
- [ ] No se modifica información del sistema.

### Secuencia (flujo)
1. El administrador accede al módulo de estadísticas.
2. El sistema verifica que el usuario tenga permisos de administrador.
3. El sistema muestra las estadísticas disponibles.
4. El administrador selecciona, si corresponde, el período o criterio que desea consultar.
5. El sistema procesa la información.
6. El sistema muestra los resultados al administrador.

### Notas
Opcional

## CU20 - Actualizar estado del pedido

**Actor principal:** Administrador de ventas
**Actores secundarios:** Servicio de correo electrónico 
**Diagrama:** [CU20 - Diagrama de casos de uso](http//...)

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

### Secuencia (flujo)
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

### Notas
Opcional