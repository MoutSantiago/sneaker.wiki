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
- [RF01 - Navegación del catálogo](Requerimientos-Navegacion#rf01---navegación-del-catálogo)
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

## RF30 - Descarga de estadísticas

**Tipo:** Funcional  
**Prioridad: COULD**  
**Issue:** [issue #35](https://github.com/Chantun/sneaker_c/issues/35)

### Descripción
El sistema debe permitir el registro de usuarios mediante al menos una plataforma externa.  
No es necesaria la impelentacion de un sistema tradicional de registro mediante email y contrasena. En caso de implementarla deberá existir un mecanismo de verificación de contraseña e incluir mecanismos de validación y seguridad de credenciales.

### Criterios de aceptación
- [ ] Debe permitirse la registracion con al menos una plataforma externa.
- [ ] no debe permitirse la registracion de un usuario ya registrado.
- [ ] Se debe enviar un email de confirmación tras el registro.