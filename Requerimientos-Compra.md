## RF13 - Integración con Mercado Pago

**Tipo:** Funcional  
**Prioridad: MUST**  
**Issue:** [issue #13](https://github.com/Chantun/sneaker_c/issues/13)

### Descripción
El sistema deberá integrar un medio de pago electrónico mediante Mercado Pago.  
El sistema deberá registrar el resultado del proceso de pago y asociarlo con la compra correspondiente.  

### Criterios de aceptación
- [ ] Correcta integración con la API de mercado pago.

### Notas
Este es el único método de pago con el que trabaja el sistema.

---
## RF14 - Proceso de compra

**Tipo:** Funcional  
**Prioridad: MUST**  
**Issue:** [issue #14](https://github.com/Chantun/sneaker_c/issues/14)

### Descripción
Para realizar una compra, el cliente deberá iniciar sesión.  
Si el pago es rechazado, el sistema muestra el mensaje correspondiente, devuelve los productos al carrito y deja el stock intacto.  
El sistema deberá validar la disponibilidad de los productos antes de permitir continuar con una compra.  
Si la compra es exitosa se mostrara el comprobante en pantalla y se enviara por correo electronico.  
El comprobante debe tener:
- **La compra**
- **Descuentos**
- **Importe**

### Criterios de aceptación
- [ ] Solo se puede comprar los productos del carrito.
- [ ] Seleccionar/registrar dirección o usar una de un solo uso.
- [ ] Revisar y mostrar el detalle de la compra.
- [ ] Aplicar descuentos o cupones, si corresponde.
- [ ] Realizar el pago mediante Mercado Pago.
- [ ] Registrar la compra en la base de datos.
- [ ] Generar un comprobante de la operación.
- [ ] Mostrar al usuario una confirmación de la compra.
- [ ] Enviar comprobante por correo electrónico.
- [ ] Permitir el retorno del usuario a la página principal.

### Dependencias
- [RF05 - Inicio de sesión](Requerimientos-Autenticación#rf05---inicio-de-sesión)
- [RF08 - Gestión del carrito](Requerimientos-Perfil#rf08---gestión-del-carrito)
- [RF13 - Integración con Mercado Pago](#integración-con-mercado-pago)