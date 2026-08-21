## Funcionales

### RF01 - Navegación del catálogo
El sistema deberá permitir a los usuarios navegar y consultar el catálogo de productos sin necesidad de iniciar sesión. El catálogo deberá incluir productos pertenecientes, entre otras, a las siguientes categorías:
- Zapatillas deportivas
- Zapatillas casuales
- Accesorios
- Combos de productos;
Los combos deberán estar condicionados a la disponibilidad de los productos que los componen.

---
### RF02 - Búsqueda de productos
El sistema deberá permitir realizar búsquedas de productos dentro del catálogo.  
La búsqueda deberá permitir filtrar productos utilizando los diferentes atributos disponibles.

---
### RF03 - Asistente de búsqueda
El sistema deberá contar con un asistente que permita recomendar productos a los clientes de acuerdo con sus preferencias y necesidades.  
El asistente podrá utilizar información como:
- Tipo de actividad o uso.
- Preferencias de calzado.
- Categoría del producto.  
El atributo tipo de uso podría utilizarse como información para el asistente de recomendaciones. 

---
### RF04 - Registro e inicio de sesión
El sistema deberá permitir a los usuarios registrarse e iniciar sesión.  
El registro deberá incluir mecanismos de validación y seguridad de credenciales.  
En caso de utilizar un sistema tradicional de registro mediante correo electrónico y contraseña, deberá existir un mecanismo de verificación de contraseña.  
Además, el sistema deberá permitir iniciar sesión utilizando, como mínimo, una red social o proveedor externo.

---
### RF05 - Gestión de favoritos
El sistema deberá permitir a los clientes autenticados agregar y eliminar productos de una lista de favoritos.  
La funcionalidad de favoritos estará disponible únicamente para usuarios que hayan iniciado sesión.

---
### RF06 - Gestión del carrito
El sistema deberá permitir a los clientes agregar productos al carrito de compras.  
El cliente podrá: 
- Agregar productos
- Eliminar productos
- Modificar la cantidad de unidades de un producto
- Continuar agregando productos mientras mantiene un carrito activo
- Visualizar el detalle de los productos seleccionados
- Aplicar cupones de descuento (porcentuales)

---
### RF07 - Gestión de direcciones
El cliente deberá poder registrar una o más direcciones asociadas a su perfil.  
Las direcciones deberán poder:
- Agregarse.
- Modificarse.
- Eliminarse.
- Seleccionarse durante el proceso de compra.
El usuario también deberá tener la posibilidad de registrar o modificar una dirección antes de finalizar una compra.

---
### RF08 - Proceso de compra
Para realizar una compra, el cliente deberá iniciar sesión.  
Si el pago es rechazado, el sistema muestra el mensaje correspondiente, devuelve los productos al carrito y deja el stock intacto.
El sistema deberá validar la disponibilidad de los productos antes de permitir continuar con una compra.  
Durante el proceso de compra, el sistema deberá permitir:
1. Seleccionar o registrar una dirección de envío.
2. Revisar el detalle de la compra.
3. Aplicar descuentos o cupones, si corresponde.
4. Realizar el pago mediante Mercado Pago.
5. Registrar la compra en la base de datos.
6. Generar un comprobante de la operación.
7. Mostrar al usuario una confirmación de la compra.
8. Enviar comprobante por email.
9. Permitir el retorno del usuario a la página principal.  

---
### RF09 - Integración con Mercado Pago
El sistema deberá integrar un medio de pago electrónico mediante Mercado Pago.  
El sistema deberá registrar el resultado del proceso de pago y asociarlo con la compra correspondiente.

---
### RF10 - Seguimiento de pedidos
El sistema deberá permitir a los clientes consultar el estado de sus pedidos.
La información deberá estar disponible:
- Desde la interfaz del sistema.
- Mediante notificaciones enviadas por correo electrónico cuando corresponda.

---
### RF11 - Historial de compras
El sistema deberá permitir a los clientes consultar el historial de compras realizadas.
Para cada compra se deberá mostrar información relevante.
Muestra los detalles como:
- Estado del envio
- Importe  
El cliente puede recomprar un pedido mediante el hisotrial, anadiendolo al carrito.

---
### RF12 - Repetición de compras
El sistema deberá permitir a los clientes repetir compras realizadas anteriormente, anadiendolas de nuevo al carrito.  
El sistema deberá verificar nuevamente la disponibilidad y el precio actual de los productos antes de confirmar una nueva compra.

---
### RF13 - Notificaciones
El sistema deberá contar con la capacidad de enviar notificaciones mediante correo electrónico relacionada con la compra de productos y promociones.

---
### RF14 - Estadisticas
El administrador podra acceder a un apartado de estadisticas de todo tipo, algunos ejemplos:
- Cantidad de ventas.
- Productos más vendidos.
- Ingresos.
- Productos sin stock.
- Productos con bajo nivel de disponibilidad.

---
### RF15 - Extraccion
El administrador de ventas debe poder realizar extracciones de productos.

---
### Usuario
- Navegar por el catálogo sin necesidad de iniciar sesión.
- Buscar y filtrar productos.
- Utilizar un asistente de búsqueda basado en sus preferencias.
- Registrarse e iniciar sesión.
- Gestionar su perfil.
- Gestionar sus direcciones.
- Agregar productos a favoritos.
- Agregar productos al carrito.
- Aplicar cupones de descuento.
- Realizar compras.
- Consultar el estado de sus pedidos.
- Consultar su historial de compras.
- Repetir compras realizadas anteriormente.
- Recibir información sobre promociones por correo electrónico.

---
### Administrador de ventas
- Gestionar productos.
- Gestionar la información asociada a los productos.
- Gestionar promociones.
- Gestionar combos.
- Generar y administrar cupones de descuento.
- Consultar ventas.
- Consultar estadísticas.
- Recibir avisos relacionados con productos sin stock o con bajo stock.
- Puede contactar con el soporte.
- Posibilidad de exportar el historial de ventas o informes en formato Excel para respaldar la información histórica que ya venían manejando de forma casera.
- Actualizar el estado de los envios.
- Se avisara al administrador sobre productos con poco stock.

---
## No funcionales

### RNF01 - Diseño responsive
La plataforma deberá ser responsive y permitir una correcta utilización desde diferentes tipos de dispositivos, especialmente computadoras y dispositivos móviles.  
A su vez la pagina no debe quedar muy cargada.

---
### RNF02 - Seguridad
El sistema deberá implementar mecanismos adecuados para la autenticación y protección de las credenciales de los usuarios.

---
### RNF03 - Integración externa
El sistema deberá integrarse con Mercado Pago para procesar los pagos electrónicos.

---
### RNF04 - Menejo de stock
El stock no puede ser modificado manualmente, solo mediante compra de productos, venta o extraccion.

---
### PNF05 - Disponibilidad
El sistema debera considerar la disponibilidad de los productos.  
El sistema debera alertar al administrador cuando quede poco stock de un determinado producto.  
Cuando un producto no posea unidades disponibles:
- Debera mostrarce como 'no stock'
- Debera reducirse su prioridad en los resultados de busqueda y navegacion.
- No debera permitirse su compra.