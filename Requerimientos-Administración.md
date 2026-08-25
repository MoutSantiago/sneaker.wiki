## RF15 - Administrador

**Tipo:** Funcional  
**Prioridad: MUST**  
**Issue:** [issue #15](https://github.com/Chantun/sneaker_c/issues/15)

### Descripción
Los administradores son una cuenta normal pero con funciones añadidas.

### Criterios de aceptación
- [ ] Debe mostrar la disponibilidad de los productos.
- [ ] Debe tener acceso al panel de administración.
- [ ] Se le enviaran notificaciones relacionadas con estadísticas.

---
## RF16 - Panel de administración

**Tipo:** Funcional  
**Prioridad: MUST**  
**Issue:** [issue #16](https://github.com/Chantun/sneaker_c/issues/16)

### Descripción
El administrador debe poder ingresar a un panel especial donde tiene todas las opciones de administración.

### Criterios de aceptación
- [ ] El panel se debe acceder desde la pagina principal.

### Dependencias
- [RF01 - Navegación del catálogo](Requerimientos-Navegación#rf01---navegación-del-catálogo)
- [RF15 - Administrador](#rf15---administrador)

---
## RF17 - Extracción

**Tipo:** Funcional  
**Prioridad: SHOULD**  
**Issue:** [issue #17](https://github.com/Chantun/sneaker_c/issues/17)

### Descripción
El administrador debe poder extraer productos del catalogo.  

### Criterios de aceptación
- [ ] Debe poder seleccionar un producto que quiere extraer.
- [ ] Debe seleccionar la cantidad que quiere extraer.
- [ ] Se debe dar una justificación.
- [ ] Se debe almacenar el nombre de quien hizo la extracción.
- [ ] Se debe almacenar fecha y hora de la extracción.

### Dependencias
- [RF16 - Panel de administración](#rf16---panel-de-administración)

---
## RF18 - Estadísticas

**Tipo:** Funcional  
**Prioridad: SHOULD**  
**Issue:** [issue #18](https://github.com/Chantun/sneaker_c/issues/18)

### Descripción
El administrador podrá acceder a un apartado de estadísticas de todo tipo (preferentemente con gráficos), algunos ejemplos:
- Cantidad de ventas.
- Productos más vendidos.
- Ingresos.
- Productos sin stock.
- Productos con bajo nivel de disponibilidad.

### Criterios de aceptación
- [ ] Debe poder accederse mediante el panel de administración.
- [ ] Debe mostrar todas las estadísticas posibles

### Dependencias
- [RF16 - Panel de administración](#rf16---panel-de-administración)

---
## RF19 - Soporte

**Tipo:** Funcional  
**Prioridad: MUST**  
**Issue:** [issue #19](https://github.com/Chantun/sneaker_c/issues/19)

### Descripción
Los administradores tendrán un apartado en el panel de administración donde puedan contactar con el soporte.

### Criterios de aceptación
- [ ] Debe dar acceso a un correo para contacto con el soporte.

### Dependencias
- [RF16 - Panel de administración](#rf16---panel-de-administración)

---
## RF30 - Descarga de estadísticas

**Tipo:** Funcional  
**Prioridad: COULD**  
**Issue:** [issue #35](https://github.com/Chantun/sneaker_c/issues/35)

### Descripción
El administrador debe poder descargar las estadísticas en formato exel desde el apartado de estadísticas.

### Criterios de aceptación
- [ ] Debe permitirse la descarga de estadísticas en formato exel.

### Dependencias
- [RF18 - Estadísticas](#rf18---estadísticas)

---
## RF31 - Orden de compra

**Tipo:** Funcional  
**Prioridad: MUST**  
**Issue:** [issue #36](https://github.com/Chantun/sneaker_c/issues/36)

### Descripción
El administrador debe poder cargar una orden de compra con los artículos comprados, el proveedor, la fecha y monto.  
Si el los artículos ya existían en la base da datos, solo modifica el stock disponible.  
Si los artículos no existían, se generaran con valores base y prioridad 0, los cuales tendrán que ser modificados por un administrador.

### Criterios de aceptación
- [ ] El administrador debe poder registrar compras stock.
- [ ] Los cambios deben reflejarse en la base de datos.
- [ ] Los productos ya existentes se les aumenta el stock.
- [ ] Los productos nuevos se generan con valores por defecto y prioridad 0.

---
## RF32 - Información del stock

**Tipo:** Funcional  
**Prioridad: SHOULD**  
**Issue:** [issue #37](https://github.com/Chantun/sneaker_c/issues/37)

### Descripción
El administrador debe poder acceder a una sección dedicada para ver la información actual del stock.  
Esta sección debe ser accesible desde el panel de administración.  
Debe mostrar información general sobre el stock.  
Debe mostrar alertas sobre bajo stock.  
Debe permitir al administrador filtrar por productos o categorías para ver información especifica.

### Criterios de aceptación
- [ ] El administrador debe poder acceder a la sección de stock.
- [ ] Debe mostrar información general sobre el stock.
- [ ] Debe mostrar alertas de bajo stock.
- [ ] Se debo poder buscar información sobre productos o categorías especificas.

---
## RF33 - Actualizar pedidos

**Tipo:** Funcional  
**Prioridad: MUST**  
**Issue:** [issue #38](https://github.com/Chantun/sneaker_c/issues/38)

### Descripción
El administrador debe ser quien actualiza la información sobre el estado de cada pedido.  
Solo puede actualizar el estado de hacia delante:
- En preparación => En camino
- En camino => Llegó

### Criterios de aceptación
- [ ] El administrador debe poder acceder a la sección de pedidos.
- [ ] El sistema debe cargar los pedidos que están en curso.
- [ ] El administrador puede actualizar el estado del pedido.