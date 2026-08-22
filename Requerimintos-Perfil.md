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
- [RF05 - Inicio de sesion](Requerimientos-Autenticación#rf05---inicio-de-sesion)
- [RF01 - Navegación del catálogo](Requerimientos-Navegación#rf01---navegación-del-catálogo)

---
## RF07 - Gestión de favoritos

**Tipo:** Funcional
**Prioridad:** 

### Descripción
El sistema deberá permitir a los clientes autenticados agregar y eliminar productos de una lista de favoritos.
La funcionalidad de favoritos estará disponible únicamente para usuarios que hayan iniciado sesión.

### Criterios de aceptación
- [ ] Se debe poder acceder a la seccion de favoritos.
- [ ] Los favoritos deben estar en el perfil.

### Dependencias
- [RF05 - Inicio de sesion](Requerimientos-Autenticación#rf05---inicio-de-sesion)
- [RF06 - Perfil](#rf06---perfil)