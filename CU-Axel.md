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

**Actor principal:** Administrador  
**Actores secundarios:** -  

### Descripción
Permite al administrador gestionar los productos del catálogo. El administrador puede actualizar las características, cambiar prioridades, agregar etiquetas, modificar precios y actualizar atributos generales de los artículos. 

### Precondiciones
- [ ] El sistema se encuentra disponible.
- [ ] El administrador debe haber iniciado sesión con su cuenta autorizada.  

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
**Actores secundarios:** Ninguno  

### Descripción
Permite al usuario autenticado seleccionar una compra anterior de su historial y volver a cargar los mismos productos directamente en su carrito de compras actual para repetir el pedido de forma rápida.  

### Precondiciones
- [ ] El sistema se encuentra disponible.
- [ ] El usuario debe haber iniciado sesión.
- [ ] El usuario posee al menos una compra anterior registrada en su historial.  

### Postcondiciones
- [ ] Los productos de la compra anterior quedan cargados en el carrito de compras actual del usuario.  

### Secuencia
1. El usuario ingresa a su sección de perfil y selecciona el historial de compras.
2. El sistema muestra el listado de las compras realizadas previamente.
3. El usuario selecciona una compra específica del historial.
4. El usuario presiona la opción para repetir la compra seleccionada.
5. El sistema verifica la disponibilidad de stock actual de los productos de dicha compra.
6. El sistema carga los productos disponibles en el carrito de compras y redirige al usuario (o le muestra una notificación de éxito con el contenido agregado al carrito).