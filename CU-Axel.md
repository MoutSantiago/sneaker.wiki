## CU07 - Consultar historial de compras

**Actor principal:** Usuario  
**Actores secundarios:** Ninguno  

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
5. *(Opcional)* El usuario selecciona una compra anterior para visualizar su detalle completo o utilizar la opción de repetir la compra.