# Mockups de la Plataforma E-Commerce "Sneaker"
## 👤 Módulos para Usuario (Público / Autenticado)

### 1. Mockup: Inicio / Catálogo (`CU01`)
* Barra de navegación superior con logotipo, buscador, ícono de favoritos, ícono de carrito (con contador) y botón de acceso a perfil/iniciar sesión [cite: 1].
* Sección de categorías o grid con los productos disponibles del catálogo general sin requerir sesión [cite: 1].
* Etiqueta visual de promociones si aplican a los artículos [cite: 1].
* Acceso rápido al asistente de recomendaciones/búsqueda [cite: 1].

### 2. Mockup: Resultados de Búsqueda y Filtros (`CU02`)
* Panel o barra lateral de filtros múltiples (por varias categorías, colores y atributos) [cite: 1].
* Listado de productos filtrados. Productos sin stock muestran etiqueta de "no stock" y menor prioridad [cite: 1].
* Tarjetas de producto con nombre, precio y promoción activa si corresponde [cite: 1].

### 3. Mockup: Asistente de Búsqueda / Recomendaciones (`CU11`)
* Interfaz de interacción donde el usuario ingresa sus preferencias/necesidades [cite: 1].
* Listado de productos recomendados compatibles con los criterios ingresados por el usuario [cite: 1].

### 4. Mockup: Detalle de Producto (`CU03`)
* Galería de imágenes del calzado o accesorio.
* Talle, color (si es calzado) o características (si es accesorio), precio e indicador de promoción activa [cite: 1].
* Indicador de stock (si no hay unidades, muestra "no stock" y deshabilita compra) [cite: 1].
* Botones de acción: "Añadir al carrito" y botón de "Favoritos" (corazón, requiere sesión) [cite: 1].

### 5. Mockup: Registro / Inicio de Sesión (`CU04`, `CU05`, `CU25`, `CU26`)
* Opción de registro/inicio de sesión mediante proveedor externo (OAuth) [cite: 1].
* Opción de registro/inicio de sesión tradicional con correo y contraseña (marcado como Won't/no prioritario según MoSCoW, o interfaz adaptada a la definición del proyecto) [cite: 1].

### 6. Mockup: Perfil de Usuario (`CU06`)
* Visualización de nombre, email e información general del usuario (editable solo en campos permitidos no generados automáticamente) [cite: 1].
* Accesos internos a:
  * Gestión de favoritos (`RF07`) [cite: 1].
  * Gestión de direcciones (máximo 3 direcciones) (`CU06`, `RF09`) [cite: 1].
  * Carrito de compras (`RF08`) [cite: 1].
  * Historial de compras (`CU07`) [cite: 1].
  * Seguimiento de pedidos (`CU09`) [cite: 1].

### 7. Mockup: Historial de Compras y Repetición (`CU07`, `CU08`)
* Listado detallado de compras pasadas (fecha, productos, montos, estado) [cite: 1].
* Opción de repetir/re-comprar un producto del historial (verifica stock antes de sumar al carrito) [cite: 1].

### 8. Mockup: Seguimiento de Pedidos (`CU09`)
* Listado de pedidos asociados a la cuenta del cliente con su estado de entrega actual [cite: 1].

### 9. Mockup: Proceso de Compra / Checkout (`CU10`)
* Selección o alta de dirección de envío (máximo 3 guardadas o de un uso) [cite: 1].
* Resumen de detalles de la compra, aplicación de tarifa de envío (según importe y ubicación) y campo para cupones porcentuales (máximo 1 cupón) [cite: 1].
* Botón de pago integrado con **Mercado Pago** [cite: 1].
* Pantalla de comprobante de compra exitosa (con reenvío por correo) o mensaje de error de pago rechazado (devuelve productos al carrito sin alterar stock) [cite: 1].

---

## 🛠️ Módulos para Administrador (`CU12` a `CU19`)

### 10. Mockup: Panel de Administración General (`CU16`)
* Menú lateral o dashboard con acceso a gestión de productos, stock, pedidos, promos/cupones, combos, extracciones, estadísticas y soporte [cite: 1].

### 11. Mockup: Gestión de Productos (`CU12`)
* Listado de productos del catálogo con detalles, stock y precios.
* Edición de prioridad, etiquetas, características y precios (el stock se actualiza por orden de compra, venta o extracción, no manual) [cite: 1].

### 12. Mockup: Gestión de Promociones y Cupones (`CU13`)
* Formulario/tabla para crear, modificar o eliminar promociones aplicables a productos [cite: 1].
* Creación y gestión de cupones de descuento porcentual [cite: 1].

### 13. Mockup: Gestión de Combos (`CU14`)
* Interfaz para crear combos formados por un calzado y diversos accesorios [cite: 1].
* Visualización del estado del combo (se desactiva/elimina automático si un componente se queda sin stock) [cite: 1].

### 14. Mockup: Registro de Extracción de Productos (`CU15`)
* Selector de producto, cantidad a extraer, campo obligatorio de justificación [cite: 1].
* Registro automático de fecha, hora y administrador responsable [cite: 1].

### 15. Mockup: Consultar Estadísticas (`CU16`)
* Apartado con gráficos de ventas/rendimiento del negocio [cite: 1].
* Opción de descarga de estadísticas en formato Excel (`RF30`) [cite: 1].

### 16. Mockup: Información de Stock y Alertas (`CU17`, `CU18`)
* Vista general del stock actual con filtros por productos o categorías [cite: 1].
* Alertas visuales de bajo stock (por debajo del umbral / 10 unidades) [cite: 1].
* Visualización de órdenes de carga de stock de proveedores (`RF31`) [cite: 1].

### 17. Mockup: Actualizar Estado del Pedido (`CU19`)
* Listado de pedidos de la tienda.
* Selector para actualizar el estado de entrega del pedido (disparando notificación al correo del cliente) [cite: 1].

### 18. Mockup: Soporte (`RF19`)
* Apartado dentro del panel de administración para contacto con soporte técnico/operativo [cite: 1].