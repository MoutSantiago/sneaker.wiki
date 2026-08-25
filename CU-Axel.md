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
**Actores secundarios:** Ninguno  

### Descripción
Permite al administrador gestionar el catálogo de productos de la tienda (calzados y accesorios). Esto incluye dar de alta nuevos productos, modificar sus atributos (talles, colores, precios, categorías), registrar el abastecimiento de stock mediante proveedores o dar de baja lógicamente los artículos que ya no se comercialicen.  

### Precondiciones
- [ ] El sistema se encuentra disponible.
- [ ] El administrador debe haber iniciado sesión con sus credenciales autorizadas.  

### Postcondiciones
- [ ] Se registran, modifican o actualizan los datos y el stock de los productos en la base de datos de manera persistente.  

### Secuencia
1. El administrador accede al panel de administración.
2. El administrador selecciona la sección de gestión de productos / catálogo.
3. El sistema muestra el listado actual de productos con sus detalles y niveles de stock.
4. El administrador selecciona una de las opciones de gestión:
   - **Alta:** Ingresa los datos del nuevo producto (nombre, categorías, talles, colores, precios y stock inicial asociado a una orden de proveedor).
   - **Modificación:** Selecciona un producto existente, edita sus atributos o precios y guarda los cambios.
   - **Baja / Eliminación lógica:** Selecciona un producto para retirarlo o darlo de baja del catálogo activo.
5. El sistema valida la información ingresada, actualiza la base de datos y muestra un mensaje de confirmación al administrador.