👟 1. Identificación y Contexto del Negocio
Nombre de la empresa: Sneakers.

Ubicación: Concepción del Uruguay, Entre Ríos (sin local físico de atención al público, solo un almacén/depósito de stock).

Dueños/Administradores: Nicolás y Agustín.

Modelo actual y objetivo: Venden calzado por redes sociales y WhatsApp (lo cual seguirán haciendo en paralelo, sin integrarlo al sistema para no sumar complejidad). Buscan dar el salto de calidad, abandonar el Excel y las anotaciones en papel, y formalizar las operaciones mediante un e-commerce web (diseño responsive).

Identidad visual: Se partirá de un logotipo oficial que les darán para extraer los colores principales y guiar el diseño. La estética debe ser formal, limpia y que cumpla su finalidad de manera directa.

👥 2. Tipos de Usuarios y Accesos
El sistema contempla estrictamente dos roles principales:

A. Cliente Final
Autenticación: Preferentemente mediante redes sociales (social login). El login tradicional con usuario y contraseña es opcional; si se implementa, debe funcionar correctamente (con recuperación de contraseña y verificación de doble paso geométrica si se hace de forma tradicional).

Navegación: Puede navegar libremente por el catálogo y ver ofertas sin estar logueado. El sistema recién le exigirá iniciar sesión o registrarse cuando intente añadir productos a favoritos o agregar al carrito.

Gestión de Perfil:

Puede almacenar y gestionar múltiples direcciones de envío.

Durante el proceso de compra, puede confirmar la dirección por defecto, editarla o ingresar una nueva (por ejemplo, si desea enviar un regalo a otra persona).

Puede ver su historial de compras y repetir una compra anterior.

B. Administrador (Admin de Ventas)
Alcance: Control total sobre el catálogo, stock, promociones y visualización de estadísticas. No es un usuario de sistema avanzado: si se "manda una macana", no cuenta con interfaz de reversión rápida y deberá recurrir al soporte técnico.

Gestión de Stock: El stock no se puede modificar manualmente desde una interfaz arbitraria. Se actualiza exclusivamente mediante eventos:

Altas / Ingresos: Órdenes de compra a proveedores (impactan sumando disponibilidad).

Bajas: Ventas al cliente final (descuento automático) o extracciones manuales (por ejemplo, obsequiar un par a un familiar o registrar una merma).

🛒 3. Funcionalidades Principales del E-Commerce
A. Catálogo y Atributos de Productos
Los productos se pueden inventar para la base de datos de prueba y se dividen en: zapatillas urbanas casuales, zapatillas deportivas, accesorios (medias, cordones, plantillas) y combos (armados por el admin combinando productos de baja rotación o stock disponible).

Cada producto cuenta con los siguientes atributos clave:

ID, SKU base, Nombre y Descripción.

Marca y Categoría (calzado deportivo, urbano, accesorio).

Precio de venta y Costo de compra.

Garantía (ej. 3 meses) y Estado (activo / inactivo).

Atributo diferencial ("Uso"): Permite especificar la disciplina o uso (ej. running, básquet, urbano) para alimentar el asistente de búsqueda inteligente.

Variaciones: Talle, color y material.

Manejo de Stock Agotado: Cuando el stock llega a cero, el producto no se oculta: se mantiene visible pero con un cartel de "Sin stock" y se desprioriza visualmente (mandándolos al final del listado para priorizar lo que sí tiene unidades para vender).

B. Asistente de Búsqueda Inteligente (¡El Diferencial!)
Es la característica principal exigida por los dueños.

Ayuda al usuario a filtrar y aconsejar disponibilidad de calzado basándose en el deporte, la necesidad o el uso específico que le quiere dar.

C. Búsqueda, Filtros y Listados
Filtros por marca, categoría, nombre y coincidencias de texto.

Visualización priorizada de productos con pocas unidades o stock disponible.

💳 4. Flujo de Compra y Pagos
Selección: El usuario navega, se loguea al querer comprar, añade productos al carrito, suma unidades y puede aplicar cupones de descuento.

Pasarela de Pago: El único medio de pago integrado es Mercado Pago (soporta tarjeta de crédito con los recargos propios de la plataforma, débito, dinero en cuenta, etc.).

Manejo de Rechazos: Si el pago es rechazado, el sistema muestra el mensaje correspondiente, devuelve los productos al carrito y deja el stock intacto tal como estaba antes de ir a la pasarela.

Comprobante y Avisos: Una vez efectuado el pago con éxito, se redirige al usuario a la app y se le envía un correo electrónico con el comprobante de compra (no se emite factura fiscal del tipo ARCA/AFIP de forma integrada; si hay factura física, la manejan por fuera).

Seguimiento (Tracking de Envío):

No se integran APIs pagas de correo (OCA, Andreani, etc.).

Se resuelve mediante una simulación interna: el administrador, desde su panel, actualiza manualmente el estado del pedido (ej. En camino, Entregado). El cliente puede ver este estado en su perfil y recibir actualizaciones vía mail.

📈 5. Panel de Administración y Estadísticas
El administrador cuenta con un módulo de reportes y estadísticas que incluye:

Productos más vendidos y evolución de las ventas a lo largo del tiempo.

Alertas visuales cuando un producto se está quedando sin stock.

Métricas financieras y de rendimiento (ingresos semanales, etc., presentados de forma clara, sin requerir gráficos complejos obligatorios, pero sumando valor si se incorporan).

Posibilidad de exportar el historial de ventas o informes en formato Excel para respaldar la información histórica que ya venían manejando de forma casera.

Gestión de proveedores vinculada a las órdenes de compra de mercadería.