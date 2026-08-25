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

## CU013 - Gestionar productos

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

## CU16 - Registrar extracción de productos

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

## CU19 - Consultar alertas de bajo stock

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

## CU15 - Gestionar combos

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