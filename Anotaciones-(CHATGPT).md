# 1. Información general del negocio
Nombre del negocio: Sneacker.
Propietarios: Nicolás y Agustín.
Ubicación: Concepción del Uruguay, Entre Ríos.
Actividad comercial: Venta de calzado deportivo, calzado casual y accesorios relacionados.
Situación actual: Actualmente realizan ventas principalmente a través de redes sociales,
Instagram y WhatsApp. Poseen un almacén de stock desde el cual gestionan los productos
disponibles.
Objetivo del sistema: Desarrollar una plataforma de comercio electrónico que permita a los
clientes consultar y buscar productos, gestionar compras y realizar pagos en línea. Además, el
sistema deberá permitir a los administradores gestionar productos, promociones, ventas y
estadísticas del negocio.

# 2. Tipos de usuarios
Del relevamiento surge inicialmente la existencia de dos actores principales.
Cliente
Es el usuario que utiliza la plataforma para consultar productos y realizar compras.
Podrá:
● Navegar por el catálogo sin necesidad de iniciar sesión.
● Buscar y filtrar productos.
● Utilizar un asistente de búsqueda basado en sus preferencias.
● Registrarse e iniciar sesión.
● Gestionar su perfil.
● Gestionar sus direcciones.
● Agregar productos a favoritos.
● Agregar productos al carrito.
● Aplicar cupones de descuento.
● Realizar compras.
● Consultar el estado de sus pedidos.
● Consultar su historial de compras.
● Repetir compras realizadas anteriormente.
● Recibir información sobre promociones por correo electrónico.
Administrador de ventas
Es el usuario encargado de la administración general del e-commerce.
Podrá:
● Gestionar productos.
● Gestionar la información asociada a los productos.
● Gestionar promociones.
● Generar y administrar cupones de descuento.
● Consultar ventas.
● Consultar estadísticas.
● Recibir avisos relacionados con productos sin stock o con bajo stock.
Acá hay algo importante para analizar: ustedes anotaron que el administrador "maneja todo,
stock, promociones, etc.", pero también que no debería existir una interfaz para modificar
directamente el stock. Eso debe transformarse en una regla de negocio clara.

# 3. Requerimientos funcionales

## RF01 – Navegación del catálogo
El sistema deberá permitir a los usuarios navegar y consultar el catálogo de productos sin
necesidad de iniciar sesión.
El catálogo deberá incluir productos pertenecientes, entre otras, a las siguientes categorías:
● Zapatillas deportivas.
● Zapatillas casuales.
● Accesorios.
● Combos de productos.
Los combos deberán estar condicionados a la disponibilidad de los productos que los
componen.

## RF02 – Búsqueda de productos
El sistema deberá permitir realizar búsquedas de productos dentro del catálogo.
La búsqueda deberá permitir filtrar productos utilizando los diferentes atributos disponibles,
tales como:
● Marca.
● Categoría.
● Precio.
● Talle.
● Color.
● Material.
● Estado.
● Tipo de uso.
● Disponibilidad.
Este requerimiento después convendría analizarlo mejor, porque decir "filtrar por todos los
atributos" puede generar filtros innecesarios. Por ejemplo, probablemente no tenga sentido que
el cliente pueda filtrar por costo de compra, ya que ese es un dato interno del negocio.

## RF03 – Asistente de búsqueda
El sistema deberá contar con un asistente que permita recomendar productos a los clientes de
acuerdo con sus preferencias y necesidades.
El asistente podrá utilizar información como:
● Tipo de actividad o uso.
● Preferencias de calzado.
● Categoría del producto.
● Otras características relevantes del producto.
Este punto todavía está bastante abierto y sería uno de los principales aspectos para volver a
consultar con el cliente. Habría que definir exactamente cómo funciona el asistente.
Por ejemplo:
"Busco unas zapatillas para correr."
El asistente podría realizar preguntas adicionales y recomendar productos disponibles según
las respuestas del cliente.

## RF04 – Registro e inicio de sesión
El sistema deberá permitir a los usuarios registrarse e iniciar sesión.
El registro deberá incluir mecanismos de validación y seguridad de credenciales.
En caso de utilizar un sistema tradicional de registro mediante correo electrónico y contraseña,
deberá existir un mecanismo de verificación de contraseña.
Además, el sistema deberá permitir iniciar sesión utilizando, como mínimo, una red social o
proveedor externo.
Acá hay una posible ambigüedad: cuando anotaron "el login debe hacerse con mínimo una
red social", habría que confirmar si significa:
1. El sistema debe permitir login tradicional y también login con Google/Facebook, por
ejemplo.
o
2. El sistema debe utilizar exclusivamente autenticación mediante redes sociales.
Yo interpretaría inicialmente la primera opción, pero es algo para validar con los clientes.

## RF05 – Gestión de favoritos
El sistema deberá permitir a los clientes autenticados agregar y eliminar productos de una lista
de favoritos.
La funcionalidad de favoritos estará disponible únicamente para usuarios que hayan iniciado
sesión.

## RF06 – Gestión del carrito
El sistema deberá permitir a los clientes agregar productos al carrito de compras.
El cliente podrá:
● Agregar productos.
● Eliminar productos.
● Modificar la cantidad de unidades de un producto.
● Continuar agregando productos mientras mantiene un carrito activo.
● Visualizar el detalle de los productos seleccionados.
● Aplicar cupones de descuento.
El sistema deberá validar la disponibilidad de los productos antes de permitir continuar con la
compra.

## RF07 – Gestión de direcciones
El cliente deberá poder registrar una o más direcciones asociadas a su perfil.
Las direcciones deberán poder:
● Agregarse.
● Modificarse.
● Eliminarse.
● Seleccionarse durante el proceso de compra.
El usuario también deberá tener la posibilidad de registrar o modificar una dirección antes de
finalizar una compra.

## RF08 – Proceso de compra
Para realizar una compra, el cliente deberá iniciar sesión.
Durante el proceso de compra, el sistema deberá permitir:
1. Seleccionar o registrar una dirección de envío.
2. Revisar el detalle de la compra.
3. Aplicar descuentos o cupones, si corresponde.
4. Realizar el pago mediante Mercado Pago.
5. Registrar la compra en la base de datos.
6. Generar un comprobante de la operación.
7. Mostrar al usuario una confirmación de la compra.
8. Permitir el retorno del usuario a la página principal.

## RF09 – Integración con Mercado Pago
El sistema deberá integrar un medio de pago electrónico mediante Mercado Pago.
El sistema deberá registrar el resultado del proceso de pago y asociarlo con la compra
correspondiente.
Acá hay que tener cuidado con el requerimiento original de:
"Se espera que se le envíe un comprobante para que luego vuelva al inicio."
Conviene definir qué comprobante es, quién lo genera y cómo se entrega. Podría ser:
● Un comprobante visual dentro de la plataforma.
● Un comprobante enviado por correo electrónico.
● Ambos.

## RF10 – Seguimiento de pedidos
El sistema deberá permitir a los clientes consultar el estado de sus pedidos.
La información deberá estar disponible:
● Desde la interfaz del sistema.
● Mediante notificaciones enviadas por correo electrónico cuando corresponda.
Sería conveniente definir los posibles estados del pedido. Por ejemplo:
● Pendiente.
● Pago confirmado.
● En preparación.
● Enviado.
● Entregado.
● Cancelado.
Estos estados todavía deberían ser confirmados con los clientes.

## RF11 – Historial de compras
El sistema deberá permitir a los clientes consultar el historial de compras realizadas.
Para cada compra se deberá mostrar información relevante, como:
● Fecha.
● Productos adquiridos.
● Cantidades.
● Importe.
● Estado del pedido.

## RF12 – Repetición de compras
El sistema deberá permitir a los clientes repetir compras realizadas anteriormente.
El sistema deberá verificar nuevamente la disponibilidad y el precio actual de los productos
antes de confirmar una nueva compra.
Esto es importante como regla de negocio: una compra anterior no debería repetirse
automáticamente con el precio viejo si el precio actual cambió.

# 4. Gestión de productos
Cada producto deberá contar con información general y variaciones.
Información general del producto
Se identificaron los siguientes atributos:
● ID.
● Descripción.
● Marca.
● Categoría.
● Precio de venta.
● Costo de compra.
● Garantía.
● Estado.
● Tipo de uso.
El atributo tipo de uso podría utilizarse como información para el asistente de
recomendaciones.
Por ejemplo:
● Running.
● Entrenamiento.
● Uso casual.
● Básquet.
● Fútbol.
● Outdoor.
Esto habría que confirmarlo con los clientes.
Variaciones del producto
Un producto podrá tener diferentes variaciones según:
● Talle.
● Color.
● Material.
Acá aparece una cuestión importante de modelado. Probablemente no convenga pensar
solamente:
Producto → talle, color y material.
Porque podrían existir combinaciones específicas.
Por ejemplo:
Producto: Nike Air Max
Variante Talle Color Stoc
k
Variante 1 40 Blanco X
Variante 2 41 Blanco X
Variante 3 40 Negro X
Esto será importante cuando diseñen el modelo de base de datos.

# 5. Gestión de stock
El sistema deberá considerar la disponibilidad de los productos.
Cuando un producto no posea unidades disponibles:
● Deberá mostrarse como sin stock.
● Deberá reducirse su prioridad en los resultados de búsqueda y navegación.
● No deberá permitir su compra.
Además, el sistema deberá generar información o alertas para el administrador relacionadas
con productos sin stock.
Regla importante
No deberá existir una interfaz que permita modificar directamente el stock de un producto.
Este requerimiento necesita una aclaración adicional con los clientes: si no existe una interfaz
para modificar el stock, ¿cómo ingresa nuevo stock al sistema?
Posiblemente quieran que el stock se actualice automáticamente como consecuencia de otras
operaciones, pero eso hay que confirmarlo.

# 6. Promociones y descuentos
El sistema deberá permitir la existencia de promociones aplicables a productos o grupos de
productos.
Las promociones podrán incluir descuentos porcentuales.
El administrador deberá poder generar cupones de descuento.
El sistema deberá permitir que los clientes apliquen cupones durante el proceso de compra.
Sería recomendable definir después las reglas de los cupones, por ejemplo:
● Fecha de vencimiento.
● Cantidad máxima de usos.
● Descuento porcentual o monto fijo.
● Compra mínima.
● Productos o categorías a los que aplica.

# 7. Notificaciones
El sistema deberá permitir el envío de notificaciones por correo electrónico a los clientes.
Las notificaciones podrán estar relacionadas con:
● Estado de los pedidos.
● Confirmación de compra.
● Promociones.
● Descuentos.
● Otras comunicaciones comerciales.
También sería conveniente definir si el usuario debe poder elegir si desea recibir o no correos
promocionales. Eso normalmente debería estar separado de los correos obligatorios
relacionados con una compra.

# 8. Estadísticas y administración
El administrador deberá disponer de funcionalidades para consultar información estadística
sobre el funcionamiento del negocio.
Inicialmente podrían incluirse estadísticas relacionadas con:
● Cantidad de ventas.
● Productos más vendidos.
● Ingresos.
● Productos sin stock.
● Productos con bajo nivel de disponibilidad.
Este requerimiento todavía está muy general. "Manejar estadísticas" debería transformarse
después en requerimientos más específicos.
Por ejemplo:
El administrador deberá poder visualizar las ventas totales realizadas durante un
período determinado.
El administrador deberá poder visualizar los productos más vendidos durante un
período determinado.

# 9. Reglas de negocio identificadas
Esta sección es importante porque muchos de sus requerimientos en realidad no son
funcionalidades, sino reglas que el sistema debe cumplir.
RN01. Un usuario podrá navegar por el catálogo sin iniciar sesión.
RN02. Un usuario deberá autenticarse para realizar una compra.
RN03. Un usuario deberá autenticarse para utilizar la funcionalidad de favoritos.
RN04. Un producto sin stock deberá identificarse como no disponible y no podrá ser adquirido.
RN05. Los productos sin stock deberán tener menor prioridad en los resultados de navegación
y búsqueda.
RN06. La disponibilidad de los productos deberá ser considerada para la creación de combos.
RN07. No deberá existir una interfaz destinada a la modificación directa del stock.
RN08. La repetición de una compra deberá validar nuevamente la disponibilidad de los
productos y sus precios actuales.
RN09. La información de una compra deberá persistirse en la base de datos.
RN10. El proceso de compra deberá requerir una dirección de envío válida.

# 10. Requerimientos no funcionales
## RNF01 – Diseño responsive
La plataforma deberá ser responsive y permitir una correcta utilización desde diferentes tipos
de dispositivos, especialmente computadoras y dispositivos móviles.

## RNF02 – Seguridad
El sistema deberá implementar mecanismos adecuados para la autenticación y protección de
las credenciales de los usuarios.

## RNF03 – Integración externa
El sistema deberá integrarse con Mercado Pago para procesar los pagos electrónicos.

## RNF04 – Comunicación
El sistema deberá contar con la capacidad de enviar comunicaciones mediante correo
electrónico.


Mi recomendación para el siguiente paso
Yo todavía no tomaría todo esto como requerimientos definitivos. Lo que hicieron en la
primera reunión es un relevamiento inicial. Ahora deberían transformarlo en algo como:
Información del negocio → Actores → Requerimientos funcionales → Reglas de negocio
→ Requerimientos no funcionales → Dudas a validar con el cliente.
Hay varios puntos que yo marcaría específicamente para la segunda reunión, porque todavía
son ambiguos:
1. Asistente de búsqueda: ¿será un chatbot, un sistema de preguntas o simplemente
filtros inteligentes?
2. Login con redes sociales: ¿será obligatorio o complementario al login tradicional?
3. Stock: si no habrá una interfaz para modificarlo, ¿cómo se cargará el nuevo stock?
4. Envíos: ¿cómo se realizan? ¿Hay retiro en el local? ¿Trabajan con correo o cadetería?
5. Estados del pedido: ¿cuáles serán exactamente?
6. Comprobante: ¿se mostrará en pantalla, se enviará por correo o ambos?
7. Promociones: ¿qué tipos de promociones existen además de descuentos
porcentuales?
8. Cupones: ¿qué restricciones tendrán?
9. Estadísticas: ¿qué métricas concretas necesita ver el administrador?
10. Administración: ¿habrá un único administrador o varios usuarios administrativos?
11. Devoluciones o cancelaciones: ¿el sistema deberá permitirlas?
12. Datos de productos: ¿quién carga los productos inicialmente y cómo se actualizan?
13. Correos promocionales: ¿el cliente podrá aceptar o rechazar recibirlos?
14. Direcciones: ¿un cliente puede tener varias direcciones guardadas?
15. Productos y variantes: ¿el stock se controla por producto general o por combinación
de talle/color?
La base que tienen está bastante completa para una primera entrevista. El siguiente paso
lógico sería convertir esto en un documento de requerimientos formal, con identificadores,
prioridad, descripción, actor involucrado y criterios de aceptación. Eso les serviría después
directamente para construir los casos de uso, historias de usuario, modelo de dominio y
base de datos.