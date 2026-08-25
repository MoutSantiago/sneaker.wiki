## CU01 - Consultar catálogo

**Actor principal:** Usuario / Usuario no autenticado  
**Actores secundarios:** -  
**Diagrama:** [CU01 - Diagrama de flujo](http//...)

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
**Diagrama:** [CU01 - Diagrama de flujo](http//...)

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

## CU01 - Consultar catálogo

**Actor principal:** Usuario / Usuario no autenticado  
**Actores secundarios:** -  
**Diagrama:** [CU01 - Diagrama de flujo](http//...)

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