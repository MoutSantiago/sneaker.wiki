## RF04 - Registro de Usuario OAuth

**Tipo:** Funcional  
**Prioridad: MUST**  
**Issue:** [issue #4](https://github.com/Chantun/sneaker_c/issues/4)

### Descripción
El sistema debe permitir el registro de usuarios mediante al menos una plataforma externa.  

### Criterios de aceptación
- [ ] Debe permitirse la registración con al menos una plataforma externa.
- [ ] No debe permitirse la registración de un usuario ya registrado.
- [ ] Se debe enviar un email de confirmación tras el registro.

---
## RF05 - Inicio de sesión OAuth

**Tipo:** Funcional  
**Prioridad: MUST**  
**Issue:** [issue #5](https://github.com/Chantun/sneaker_c/issues/5)

### Descripción
De la misma forma que el registro, el inicio de sesión debe ser posible mediante una plataforma externa.

### Criterios de aceptación
- [ ] Debe permitirse iniciar sesión con al menos una plataforma externa.
- [ ] Si no se tiene cuenta se redirige al registro.

- [RF04 - Registro de usuario](#rf04---registro-de-usuario-oauth)
- [RF25 - Registro de usuario tradicional](#rf25---registro-de-usuario-tradicional)

---
## RF25 - Registro de Usuario tradicional

**Tipo:** Funcional  
**Prioridad: COULD**  
**Issue:** [issue #30](https://github.com/Chantun/sneaker_c/issues/30)

### Descripción
El sistema debe permitir el registro tradicional mediante correo y contraseña.  
El sistema debe asegurarse de la seguiridad de los datos del ususario.

### Criterios de aceptación
- [ ] Debe permitirse la registración con correo y contraseña.
- [ ] No debe permitirse la registración de un usuario ya registrado.
- [ ] Se debe enviar un email de confirmación tras el registro.
- [ ] Se enviara un correo de verificación para confirmar que se es dueño del correo.

---
## RF26 - Inicio de sesión tradicional

**Tipo:** Funcional  
**Prioridad: COULD**  
**Issue:** [issue #31](https://github.com/Chantun/sneaker_c/issues/31)

### Descripción
El sistema debe permitir el inicio de sesión tradicional con correo y contraseña.

### Criterios de aceptación
- [ ] Debe permitirse el inicio de sesión con correo y contraseña.
- [ ] Si no se tiene cuenta se redirige al registro.

### Dependencias
- [RF25 - Registro de usuario tradicional](#rf25---registro-de-usuario-tradicional)

