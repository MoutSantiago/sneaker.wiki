## RF21 - Promociones

**Tipo:** Funcional  
**Prioridad:**  
**Issue:**

### Descripción
El sistema deberá mostrar las promociones en los productos en los que aplica.  
Las promociones solo pueden ser creadas por un administrador.

### Criterios de aceptación
- [ ] Poder crear promociones.
- [ ] Ver las promociones en la navegación.

### Dependencias
- [RF01 - Navegación del catálogo](Requerimientos-Navegación#rf01---navegación-del-catalogo)
- [RF15 - Administrador](Requerimientos-Administración#rf15---administrador)

---
## RF22 - Cupones

**Tipo:** Funcional  
**Prioridad:**  
**Issue:**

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
- [RF01 - Navegación del catálogo](Requerimientos-Navegación#rf01---navegación-del-catalogo)
- [RF14 - Proceso de compra](Requerimientos-Compra#rf14---proceso-de-compra)