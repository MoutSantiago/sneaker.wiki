## RF04 - Registro de Usuario

**Tipo:** Funcional  
**Prioridad: MUST**  
**Issue:** [issue #4](https://github.com/Chantun/sneaker_c/issues/4)

### Descripción
El sistema debe permitir el registro de usuarios mediante al menos una plataforma externa.  
No es necesaria la impelentacion de un sistema tradicional de registro mediante email y contrasena. En caso de implementarla deberá existir un mecanismo de verificación de contraseña e incluir mecanismos de validación y seguridad de credenciales.

### Criterios de aceptación
- [ ] Debe permitirse la registracion con al menos una plataforma externa.
- [ ] no debe permitirse la registracion de un usuario ya registrado.
- [ ] Se debe enviar un email de confirmación tras el registro.

---
## RF05 - Inicio de sesion

**Tipo:** Funcional  
**Prioridad: MUST**  
**Issue:** [issue #5](https://github.com/Chantun/sneaker_c/issues/5)

### Descripción
De la misma forma que el registro, el inicio de secion debe ser posible mediante una plataforma externa.  
Si se permite el registro mediante credenciales, debe permitirse el inicio de secion mediante el mismo metodo.

### Criterios de aceptación
- [ ] Debe permitirse iniciar secion con al menos una plataforma externa.
- [ ] Si no se tiene cuenta se redirige al registro.

### Dependencias
- [RF04 - Registro de usuario](#rf04---registro-de-usuario)
