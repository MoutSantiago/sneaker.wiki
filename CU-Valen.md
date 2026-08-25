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