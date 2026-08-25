## RNF01 - Diseño responsive

**Tipo:** No funcional  
**Prioridad: SHOULD**  
**Issue:** [issue #21](https://github.com/Chantun/sneaker_c/issues/21)

### Descripción
El sistema solo debe ser desarrollado para web, pero debe estar adaptado para multitud de dispositivos, como computadoras y celulares.

---
## RNF02 - Seguridad

**Tipo:** No funcional  
**Prioridad: MUST**  
**Issue:** [issue #22](https://github.com/Chantun/sneaker_c/issues/22)

### Descripción
El sistema deberá implementar mecanismos adecuados para la autenticación y protección de las credenciales de los usuarios.

---
## RNF03 - Integración externa

**Tipo:** No funcional  
**Prioridad: MUST**  
**Issue:** [issue #23](https://github.com/Chantun/sneaker_c/issues/23)

### Descripción
El sistema deberá integrarse con Mercado Pago para procesar los pagos electrónicos.

---
## RNF04 - Manejo de stock

**Tipo:** No funcional  
**Prioridad: MUST**  
**Issue:** [issue #24](https://github.com/Chantun/sneaker_c/issues/24)

### Descripción
El stock no puede ser modificado manualmente, solo mediante compra de productos, venta o extracción.

---
## RNF05 - Disponibilidad

**Tipo:** No funcional  
**Prioridad: MUST**  
**Issue:** [issue #25](https://github.com/Chantun/sneaker_c/issues/25)

### Descripción
El sistema deberá considerar la disponibilidad de los productos.  
El sistema deberá alertar al administrador cuando quede poco stock de un determinado producto.  
Cuando un producto no posea unidades disponibles:
- Deberá mostrarse como 'no stock'
- Deberá reducirse su prioridad en los resultados de búsqueda y navegación.
- No deberá permitirse su compra.
