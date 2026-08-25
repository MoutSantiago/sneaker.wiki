## RF01 - Navegación del catálogo

**Tipo:** Funcional  
**Prioridad: MUST**  
**Issue:** [issue #1](https://github.com/Chantun/sneaker_c/issues/1) 

### Descripción
El sistema debe permitir a los usuarios navegar y consultar el catálogo de productos sin necesidad de iniciar sesión.  
El catálogo deberá incluir productos pertenecientes, entre otras, a las siguientes categorías:
- *Zapatillas deportivas*
- *Zapatillas casuales*
- *Accesorios*
- *Combos de productos*  
Los combos deberán estar condicionados a la disponibilidad de los productos que los componen.

### Criterios de aceptación
- [ ] La navegación debe ser accesible sin iniciar sesión.

### Notas
El inicio de sesión se pedirá al intentar acceder a ciertas funcionalidades.

---
## RF02 - Búsqueda de productos

**Tipo:** Funcional  
**Prioridad: MUST**  
**Issue:** [issue #2](https://github.com/Chantun/sneaker_c/issues/2)

### Descripción
El sistema deberá permitir realizar búsquedas de productos dentro del catálogo.  
La búsqueda deberá permitir filtrar productos utilizando los diferentes atributos disponibles.  
Los filtros permiten filtrar por varias categorías como por varios colores.

### Criterios de aceptación
- [ ] Debe poder buscar productos por coincidencia de nombre o descripción.
- [ ] Debe poder filtrar el catalogo en base a los atributos disponibles.

### Dependencias
- [RF01 - Navegación del catálogo](#rf01---navegación-del-catalogo)

---
## RF03 - Asistente de búsqueda

**Tipo:** Funcional  
**Prioridad: MUST**  
**Issue:** [issue #3](https://github.com/Chantun/sneaker_c/issues/3)

### Descripción
El sistema deberá contar con un asistente que permita recomendar productos a los clientes de acuerdo con sus preferencias y necesidades.  
El asistente podrá utilizar información como:
- Tipo de actividad o uso.
- Preferencias de calzado.
- Categoría del producto.

### Criterios de aceptación
- [ ] Se debe poder acceder desde el catalogo.
- [ ] A través de un texto dado debe poder recomendar productos.

### Dependencias
- [RF01 - Navegación del catálogo](#rf01---navegación-del-catalogo)

### Notas
El asistente es marketing, un filtrado de ocación, es decir por el uso que el cliente le quiere dar al calzado, la intención es que se "adapte" a las necesidades del cliente.
