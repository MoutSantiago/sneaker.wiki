## RF06 - Acceso al perfil

**Tipo:** Funcional  
**Prioridad: SHOULD**  
**Issue:** [issue #6](https://github.com/Chantun/sneaker_c/issues/6)

### Descripción
El usuario podrá acceder a su perfil, donde se muestra su nombre, email e información varia sobre sus compras y preferencias.   
Este apartado solo será accesible si el usuario ha iniciado sesión.
En el perfil solo se pueden editar las características que no son generadas en el registro.

### Criterios de aceptación
- [ ] Se debe poder acceder al apartado de perfil.
- [ ] Si no se ha iniciado sesión se solicitara que lo haga.

### Dependencias
- [RF05 - Inicio de sesión](Requerimientos-Autenticación#rf05---inicio-de-sesión)
- [RF01 - Navegación del catálogo](Requerimientos-Navegación#rf01---navegación-del-catálogo)

---
## RF07 - Gestión de favoritos

**Tipo:** Funcional  
**Prioridad: SHOULD**  
**Issue:** [issue #7](https://github.com/Chantun/sneaker_c/issues/7)

### Descripción
El sistema deberá permitir a los clientes autenticados agregar y eliminar productos de una lista de favoritos.  
La funcionalidad de favoritos estará disponible únicamente para usuarios que hayan iniciado sesión.

### Criterios de aceptación
- [ ] Se debe poder acceder a la sección de favoritos.
- [ ] Los favoritos deben estar en el perfil.

### Dependencias
- [RF05 - Inicio de sesión](Requerimientos-Autenticación#rf05---inicio-de-sesión)
- [RF06 - Acceso al perfil](#rf06---acceso-al-perfil)

---
## RF08 - Gestión del carrito

**Tipo:** Funcional  
**Prioridad: MUST**  
**Issue:** [issue #8](https://github.com/Chantun/sneaker_c/issues/8)

### Descripción
El sistema deberá permitir a los clientes agregar productos al carrito de compras y acceder a el mediante su perfil.

### Criterios de aceptación
- [ ] Se debe poder añadir productos al carrito.
- [ ] Se debe poder acceder al carrito desde el perfil.
- [ ] Dentro del carrito se debe poder eliminar productos.
- [ ] Se debe poder modificar la cantidad de unidades de un producto en el carrito.
- [ ] Se puede visualizar el detalle de los productos seleccionados.
- [ ] Se debe dejar aplicar cupones de descuento.
- [ ] Cuando se ingresa un producto al carrito, se debe reservar por unos 2-3 minutos.

### Dependencias
- [RF05 - Inicio de sesión](Requerimientos-Autenticación#rf05---inicio-de-sesión)
- [RF06 - Acceso al perfil](#rf06---acceso-al-perfil)

---
## RF09 - Gestión de direcciones

**Tipo:** Funcional  
**Prioridad: SHOULD**  
**Issue:** [issue #9](https://github.com/Chantun/sneaker_c/issues/9)

### Descripción
El cliente deberá poder registrar y manejar hasta un máximo de 3 direcciones asociadas a su perfil.  
Las mismas serán accesibles mediante el apartado del perfil, donde se podrá hacer varias operaciones sobre ellas.

### Criterios de aceptación
- [ ] Se debe poder acceder a las direcciones mediante el perfil.
- [ ] Se puede almacenar hasta 3 direcciones.
- [ ] Se puede modificar direcciones ya existentes.
- [ ] Se puede eliminar direcciones registradas.

### Dependencias
- [RF05 - Inicio de sesión](Requerimientos-Autenticación#rf05---inicio-de-sesión)
- [RF06 - Acceso al perfil](#rf06---acceso-al-perfil)

### Notas
Las direcciones también deben ser seleccionables al momento de realizar una compra.

---
## RF10 - Historial de compras

**Tipo:** Funcional  
**Prioridad: MUST**  
**Issue:** [issue #10](https://github.com/Chantun/sneaker_c/issues/10)

### Descripción
El sistema deberá permitir a los clientes consultar el historial de compras realizadas.  
Las mismas serán accesibles a través del perfil del usuario.  
Cada compra mostrara características como:
- **Estado del envió**
- **Importe**
- **Productos**

### Criterios de aceptación
- [ ] Se debe poder acceder al historial mediante el perfil.
- [ ] Debe mostrar todas las comprar realizadas.

### Dependencias
- [RF06 - Acceso al perfil](#rf06---acceso-al-perfil)

---
## RF11 - Repetición de compras

**Tipo:** Funcional  
**Prioridad: SHOULD**  
**Issue:** [issue #11](https://github.com/Chantun/sneaker_c/issues/11)

### Descripción
El cliente debe poder re-comprar algo desde su historial de compras.  
Al re-comprar el producto se le añadirá al historial con los datos actualizados en caso de que siga con stock.

### Criterios de aceptación
- [ ] Al seleccionar la re-compra el producto se suma al carrito.
- [ ] Se verifica que el producto tenga stock.

### Dependencias
- [RF10 - Historial de Compras](#rf10---historial-de-compras)

---
## RF12 - Seguimiento de pedidos

**Tipo:** Funcional  
**Prioridad: MUST**  
**Issue:** [issue #12](https://github.com/Chantun/sneaker_c/issues/12)

### Descripción
El sistema deberá permitir a los clientes consultar el estado de sus pedidos.  
Esta función debe estar alojada en el perfil y debe enviar notificaciones al usuario cada vez que se produce un cambio con el estado de su pedido.  
Los estados del envió son:
- **En preparación**
- **En camino**
- **Llegó**

### Criterios de aceptación
- [ ] Se debe poder ver el estado de los pedidos desde el perfil.
- [ ] Se enviaran notificaciones a los usuarios para avisar sobre el estado de sus pedidos.

### Dependencias
- [RF06 - Acceso al perfil](#rf06---acceso-al-perfil)
- [RF14 - Proceso de compra](Requerimientos-Compra#rf14---proceso-de-compra)

---
## RF34 - Reseñas

**Tipo:** Funcional  
**Prioridad: SHOULD**  
**Issue:** [issue #45](https://github.com/Chantun/sneaker_c/issues/45)

### Descripción
El sistema deberia permitir a los clientes reseñar a los porductos que hayan comprado y ya hayan llegado.  
Esta función debe estar alojada en el historial de compras y en la pagina del producto comprado.  
Las reseñas deben mostrarse en la pagina del producto.

### Criterios de aceptación
- [ ] Se debe poder crear reseñas con rating de 1 - 5 y un comentario.
- [ ] Las reseñas deben ser vistas dese la pestaña del producto.

### Dependencias
- [RF10 - Historial de compras](#rf10---historial-de-compras)
- [RF12 - Seguimiento de pedidos](#rf12---seguimiento-de-pedidos)