## RF21 - Promociones

**Tipo:** Funcional  
**Prioridad: MUST**  
**Issue:** [issue #26](https://github.com/Chantun/sneaker_c/issues/26)

### Descripción
El sistema deberá mostrar las promociones en los productos en los que aplica.  
Las promociones solo pueden ser creadas y editadas por un administrador.

### Criterios de aceptación
- [ ] Poder crear promociones.
- [ ] Ver las promociones en la navegación.

### Dependencias
- [RF01 - Navegación del catálogo](Requerimientos-Navegación#rf01---navegación-del-catalogo)
- [RF15 - Administrador](Requerimientos-Administración#rf15---administrador)

---
## RF22 - Cupones

**Tipo:** Funcional  
**Prioridad: MUST**  
**Issue:** [issue #27](https://github.com/Chantun/sneaker_c/issues/27)

### Descripción
El usuario deberia poder aplicar cupones porcentuales al momento de realizar una compra.  
Los cupones son creados por un administrador.  
Solo se puede canjear un cupon por compra.  
Cada cupon debe tener:
- **Porcentaje**
- **Usos**
- **Fecha de inicio**
- **Fecha de fin**

### Criterios de aceptación
- [ ] Poder crear cupones.
- [ ] Poder canjear cupones al momento de comprar.

### Dependencias
- [RF14 - Proceso de compra](Requerimientos-Compra#rf14---proceso-de-compra)
- [RF15 - Administrador](Requerimientos-Administración#rf15---administrador)

---
## RF23 - Tarifa de envio

**Tipo:** Funcional  
**Prioridad: SHOULD**  
**Issue:** [issue #28](https://github.com/Chantun/sneaker_c/issues/28)

### Descripción
El sistema debe aplicar una tarifa de envio a la compra dependiendo del importe de la compra y de la ubicacion del envio.

### Criterios de aceptación
- [ ] No se cobra envio si una compra tiene un importe mayor a 200000 pesos.
- [ ] El precio del envio varia según la ubicación.

### Dependencias
- [RF14 - Proceso de compra](Requerimientos-Compra#rf14---proceso-de-compra)

---
## RF24 - Combos

**Tipo:** Funcional  
**Prioridad: MUST**  
**Issue:** [issue #29](https://github.com/Chantun/sneaker_c/issues/29)

### Descripción
El sistema debe permitir la creación de combos los cuales incluyen un calsado y diversos accesorios.  
Los combos solo pueden ser creados por el administrador y verian en función de la disponibilidad de los productos, si uno de los productos que lo conforman se acaba, el combo tambien.

### Criterios de aceptación
- [ ] Que se puedan crear combos.
- [ ] Que se eliminen solos al quedarse sin un producto.

### Dependencias
- [RF15 - Administrador](Requerimientos-Administración#rf15---administrador)