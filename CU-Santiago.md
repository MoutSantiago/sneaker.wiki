## CU03 - Consultar detalles de producto

**Actor principal:** Usuario
**Actores secundarios:** Administrador 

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

**Actor principal:** Usuario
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
## CU06 - Gestionar perfil

**Actor principal:** Usuario
**Actores secundarios:** Administrador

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
## CU11 - Realizar compra

**Actor principal:** Usuario
**Actores secundarios:** Merc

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
## CU14 - Gestionar de promociones y cupones

**Actor principal:** Administrador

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
## CU18 - Consultar información del stock

**Actor principal:** Administrador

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
