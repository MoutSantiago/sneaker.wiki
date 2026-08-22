## RF04 - Registro de Usuario

**Tipo:** Funcional
**Prioridad:** 

### Descripción
El sistema debe permitir el registro de usuarios mediante al menos una plataforma externa.  
No es necesaria la impelentacion de un sistema tradicional de registro mediante email y contrasena. En caso de implementarla deberá existir un mecanismo de verificación de contraseña e incluir mecanismos de validación y seguridad de credenciales.

### Criterios de aceptación
- [ ] Debe permitirse la registracion con al menos una plataforma externa.
- [ ] Se debe enviar un email de confirmación tras el registro.

---
## RF05 - Inicio de sesion

**Tipo:** Funcional
**Prioridad:** 

### Descripción
De la misma forma que el registro, el inicio de secion debe ser posible mediante una plataforma externa.  
Si se permite el registro mediante credenciales, debe permitirse el inicio de secion mediante el mismo metodo.

### Criterios de aceptación
- [ ] Debe permitirse iniciar secion con al menos una plataforma externa.

### Dependencias
- [RF04 - Registro de usuario](#rf04---registro-de-usuario)

---
## RF06 - Perfil

**Tipo:** Funcional
**Prioridad:** 

### Descripción
El usuario porda acceder a su perfil, donde se muestra su nombre, email e informacion varia sobre sus compras y preferencias.  
Este apartado solo sera accesible si el usuario ha iniciado sesion.

### Criterios de aceptación
- [ ] Se debe poder acceder al apartado de perfil.
- [ ] Si no se ha iniciado sesion se solicitara que lo haga.

### Dependencias
- [RF05 - Inicio de sesion](#rf05---inicio-de-sesion)
- [RF01 - Navegación del catálogo](Requerimientos-Navegación#rf01---navegación-del-catálogo)