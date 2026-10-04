# Sneaker

Sistema de comercio electrónico orientado a la venta de calzado deportivo, casual y accesorios.

El proyecto **Sneaker** surge a partir de la necesidad de digitalizar y centralizar el proceso de comercialización de productos que actualmente se realiza principalmente mediante redes sociales.

El sistema permitirá a los clientes consultar productos, utilizar filtros y búsqueda, gestionar favoritos, administrar su carrito, realizar compras, efectuar pagos mediante Mercado Pago y realizar el seguimiento de sus pedidos.

Además, contará con un panel administrativo destinado a la gestión de productos, promociones, combos, pedidos, información de stock, extracciones de stock y estadísticas.

---

# 1. Introducción

Sneaker es una plataforma web de comercio electrónico desarrollada para la comercialización de calzado deportivo y casual, junto con diferentes accesorios relacionados.

Actualmente, la comercialización se realiza principalmente mediante redes sociales como Instagram y WhatsApp. El objetivo del proyecto es proporcionar una plataforma que permita ampliar el alcance del negocio y centralizar el proceso de venta mediante una solución web.

El sistema estará orientado a consumidores finales y contará con funcionalidades diferenciadas para clientes y administradores.

Entre las principales funcionalidades se encuentran:

- Consulta del catálogo.
- Búsqueda y filtrado de productos.
- Registro e inicio de sesión.
- Gestión de favoritos.
- Gestión del carrito.
- Gestión de direcciones.
- Realización de compras.
- Pago mediante Mercado Pago.
- Consulta del historial de compras.
- Seguimiento de pedidos.
- Asistente de recomendaciones.
- Promociones y descuentos.
- Cupones.
- Combos.
- Gestión administrativa.
- Consulta de estadísticas.
- Gestión de pedidos.
- Control e información del stock.
- Registro de extracciones de stock.
- Sistema de notificaciones.

---

# 2. Objetivos del desarrollo

Los principales objetivos del proyecto son:

- Desarrollar una plataforma web de comercio electrónico responsive.
- Digitalizar el proceso de venta de los productos.
- Facilitar la consulta y búsqueda de productos.
- Permitir a los clientes realizar compras de manera sencilla.
- Integrar un sistema de pagos mediante Mercado Pago.
- Permitir el seguimiento de los pedidos.
- Incorporar un asistente que facilite la búsqueda de productos según las preferencias del usuario.
- Permitir la administración de promociones, descuentos, cupones y combos.
- Proporcionar herramientas de gestión para los administradores.
- Permitir la consulta de estadísticas del negocio.
- Mantener la integridad y consistencia del stock.
- Registrar las extracciones de productos del stock.
- Implementar un sistema de notificaciones.
- Garantizar una interfaz adaptable a diferentes dispositivos.
- Mantener una correcta organización y trazabilidad del desarrollo.

---
# 3. Metodología scrum

La metodología elegida será la metodología ágil scrum.  

## Sprints
Los sprints durarán 2 semanas, con una estimación de 4 a 6 horas de trabajo diarias por integrante del equipo en días hábiles, haciendo un total estimado de 120 horas por sprint.

## Priorización
Las tareas están priorizadas con MoSCoW y se seguirá esta clasificación para el oren de desarrollo.

## Esfuerzo
La estimación de esfuerzo de cada tarea se hará en horas.

## Daily scrum
Se realizarán reuniones cortas con los integrantes del grupo varias veces por semana.

---
# 4. Metodología de trabajo

El desarrollo del proyecto se realizará de manera incremental, dividiendo el trabajo en diferentes fases.

Las tareas serán gestionadas mediante **GitHub Issues**, mientras que el seguimiento general del proyecto se realizará mediante **GitHub Projects** y **Milestones**.

Cada funcionalidad será dividida en tareas que podrán ser asignadas a los diferentes integrantes del equipo.

El flujo general de trabajo será:

```text
Requerimiento
     ↓
Issue
     ↓
Asignación de responsable
     ↓
Rama de desarrollo
     ↓
Implementación
     ↓
Pruebas
     ↓
Pull Request
     ↓
Peer Review
     ↓
Merge
     ↓
Integración
````

Las Issues permitirán mantener una relación entre los requerimientos definidos durante el análisis y las tareas concretas de implementación.

El desarrollo se realizará utilizando ramas independientes para las diferentes funcionalidades, evitando realizar cambios directamente sobre las ramas principales.

---

# 4. Fases del desarrollo

El desarrollo del sistema se dividirá en las siguientes fases:

1. Análisis y consolidación de requisitos.
2. Diseño del sistema.
3. Desarrollo del backend.
4. Desarrollo del frontend.
5. Integración de servicios.
6. Pruebas y correcciones.
7. Peer Review.
8. Preparación y entrega final.

Las diferentes fases podrán desarrollarse parcialmente en paralelo cuando las tareas no presenten dependencias entre sí.

Por ejemplo, el desarrollo del frontend y backend podrá realizarse simultáneamente una vez definidas las interfaces y contratos necesarios.

---

# 5. Fase 1 - Análisis y consolidación de requisitos

## Objetivo

Finalizar y validar la definición funcional del sistema antes de comenzar con el desarrollo.

## Tareas

* Revisar los requerimientos funcionales.
* Revisar los requerimientos no funcionales.
* Revisar las reglas de negocio.
* Revisar los casos de uso.
* Resolver dudas pendientes.
* Validar actores y responsabilidades.
* Revisar las relaciones entre casos de uso.
* Verificar la trazabilidad entre requerimientos y casos de uso.
* Consolidar las decisiones tomadas durante las reuniones con los clientes.
* Revisar las prioridades de los requerimientos.

## Resultado esperado

Obtener una documentación de análisis consolidada que sirva como referencia durante las etapas de diseño, implementación y pruebas.

La documentación correspondiente al análisis se encuentra principalmente en la **Wiki del proyecto**.

---

# 6. Fase 2 - Diseño del sistema

## Objetivo

Definir la estructura técnica y visual del sistema antes de comenzar la implementación.

## Tareas

* Finalizar el diagrama de clases.
* Revisar las relaciones y multiplicidades.
* Definir el modelo de datos.
* Definir la arquitectura general.
* Definir la estructura del frontend.
* Definir la estructura del backend.
* Finalizar wireframes.
* Finalizar mockups.
* Validar la navegación entre las pantallas.
* Definir la estructura responsive.
* Definir los componentes reutilizables.
* Definir las interfaces necesarias para servicios externos.
* Revisar la identidad visual del sistema.

## Resultado esperado

Contar con un diseño técnico y visual suficientemente definido para comenzar la implementación.

---

# 7. Fase 3 - Desarrollo del backend

## Objetivo

Implementar la lógica de negocio, persistencia de datos y servicios necesarios para el funcionamiento del sistema.

## Gestión de usuarios

* Registro de usuarios.
* Inicio de sesión.
* Autenticación mediante proveedor externo.
* Gestión de roles.
* Gestión del perfil.
* Gestión de direcciones.
* Gestión de favoritos.

## Catálogo

* Gestión de productos.
* Gestión de variantes.
* Gestión de categorías.
* Gestión de etiquetas.
* Búsqueda de productos.
* Filtros.
* Control de disponibilidad.

## Carrito y compras

* Gestión del carrito.
* Gestión de ítems.
* Reserva temporal de productos.
* Cálculo del total.
* Aplicación de cupones.
* Validación de stock.
* Creación de pedidos.
* Historial de compras.
* Repetición de compras.

## Pedidos

* Gestión de estados.
* Actualización del estado por parte del administrador.
* Consulta del estado por parte del cliente.

## Promociones y combos

* Gestión de promociones.
* Gestión de descuentos.
* Gestión de cupones.
* Gestión de combos.
* Validación de disponibilidad de combos.

## Stock

* Consulta de información de stock.
* Control de stock.
* Registro de extracciones.
* Registro del motivo de extracción.
* Registro del responsable de la extracción.

## Notificaciones

* Generación de notificaciones.
* Notificaciones relacionadas con compras.
* Notificaciones relacionadas con pagos.
* Notificaciones relacionadas con pedidos.
* Notificaciones administrativas.
* Notificaciones comerciales.

## Estadísticas

* Generación de estadísticas.
* Consultas necesarias para el panel administrativo.
* Información para reportes.

## Resultado esperado

Contar con un backend funcional que implemente la lógica de negocio y exponga los servicios necesarios para el frontend.

---

# 8. Fase 4 - Desarrollo del frontend

## Objetivo

Implementar la interfaz web definida durante la etapa de diseño.

## Interfaz pública

* Página principal.
* Catálogo.
* Búsqueda.
* Filtros.
* Consulta de productos.
* Asistente de recomendaciones.

## Autenticación

* Inicio de sesión.
* Autenticación externa.
* Manejo de sesión.

## Perfil del cliente

* Perfil.
* Favoritos.
* Direcciones.
* Historial de compras.
* Repetición de compras.

## Carrito y compra

* Carrito.
* Modificación de cantidades.
* Aplicación de cupones.
* Selección de dirección.
* Checkout.
* Confirmación de compra.
* Visualización del comprobante.

## Seguimiento

* Consulta del estado del pedido.
* Historial de pedidos.

## Panel administrativo

* Gestión de productos.
* Gestión de promociones.
* Gestión de combos.
* Gestión de pedidos.
* Actualización del estado de pedidos.
* Información de stock.
* Registro de extracciones.
* Estadísticas.

## Responsive

La interfaz será adaptada para:

* Computadoras.
* Tablets.
* Dispositivos móviles.

## Resultado esperado

Contar con una interfaz web funcional, responsive y conectada con los servicios proporcionados por el backend.

---

# 9. Fase 5 - Integración de servicios externos

## Objetivo

Integrar los servicios externos necesarios para completar los principales flujos del sistema.

## Tareas

* Integrar Mercado Pago.
* Implementar confirmación de pagos.
* Implementar actualización del estado del pago.
* Implementar generación del comprobante.
* Implementar disponibilidad del comprobante para el cliente.
* Integrar proveedor de autenticación externa.
* Implementar servicios necesarios para notificaciones.
* Verificar el manejo de errores de los servicios externos.
* Validar la información recibida desde servicios externos.
* Mantener la consistencia entre los servicios externos y la información almacenada.

## Resultado esperado

Contar con los servicios externos integrados y funcionando correctamente dentro de los flujos correspondientes.

---

# 10. Fase 6 - Pruebas y correcciones

## Objetivo

Verificar que el sistema cumpla con los requerimientos definidos y detectar errores antes de la entrega.

## Pruebas funcionales

Se verificará el correcto funcionamiento de:

* Registro e inicio de sesión.
* Navegación del catálogo.
* Búsqueda y filtros.
* Consulta de productos.
* Favoritos.
* Carrito.
* Gestión de direcciones.
* Compra.
* Cupones.
* Promociones.
* Combos.
* Pagos.
* Comprobantes.
* Seguimiento de pedidos.
* Notificaciones.
* Estadísticas.
* Gestión administrativa.
* Extracciones de stock.
* Asistente de recomendaciones.

## Pruebas de integración

Se verificará la comunicación entre:

* Frontend y backend.
* Backend y base de datos.
* Backend y Mercado Pago.
* Sistema y proveedor de autenticación.
* Sistema y servicios de notificaciones.

## Pruebas de reglas de negocio

Se comprobarán, entre otras, las siguientes reglas:

* Un usuario no autenticado no puede realizar una compra.
* Un usuario puede tener como máximo tres direcciones.
* Los productos del carrito cuentan con una reserva temporal.
* El stock debe validarse antes de confirmar una compra.
* Los productos sin stock deben mostrarse como no disponibles.
* Solo se puede aplicar un cupón por compra.
* Los combos deben verificar la disponibilidad de sus componentes.
* Las extracciones de stock deben registrar un motivo y responsable.
* La compra debe contar con una dirección de envío válida.

## Pruebas responsive

Se verificará el funcionamiento de la interfaz en diferentes resoluciones y dispositivos.

## Resultado esperado

Obtener un sistema funcional con los errores detectados documentados y corregidos.

---

# 11. Fase 7 - Peer Review

## Objetivo

Realizar una revisión cruzada del trabajo desarrollado por los integrantes del equipo.

Cada integrante deberá revisar código o funcionalidades desarrolladas por otro integrante.

## Actividades

* Revisar Pull Requests.
* Verificar criterios de aceptación.
* Revisar legibilidad del código.
* Revisar organización del código.
* Detectar posibles errores.
* Verificar que los cambios no afecten otras funcionalidades.
* Verificar el cumplimiento de los requerimientos.
* Proponer correcciones.
* Registrar observaciones en los Pull Requests.

## Flujo

```text
Desarrollo
    ↓
Pull Request
    ↓
Revisión por otro integrante
    ↓
Correcciones
    ↓
Nueva revisión
    ↓
Aprobación
    ↓
Merge
```

## Resultado esperado

Contar con código revisado y aprobado antes de su integración.

---

# 12. Fase 8 - Preparación y entrega final

## Objetivo

Preparar el sistema y la documentación para la entrega final.

## Tareas

* Realizar una revisión general del sistema.
* Verificar los requerimientos implementados.
* Verificar los requerimientos no funcionales.
* Revisar la documentación.
* Actualizar el README.
* Actualizar la Wiki.
* Revisar los diagramas.
* Revisar los mockups.
* Revisar las Issues.
* Cerrar tareas finalizadas.
* Revisar Pull Requests pendientes.
* Preparar la presentación.
* Preparar una demostración del sistema.
* Verificar la organización del repositorio.
* Verificar el funcionamiento de la versión final.

## Resultado esperado

Obtener una versión funcional del sistema con su documentación correspondiente y el repositorio preparado para la entrega.

---

# 13. Cronograma tentativo

El siguiente cronograma representa una planificación inicial del proyecto.

Las fechas podrán modificarse según el avance del equipo, las dependencias entre tareas y las dificultades encontradas durante el desarrollo.

| Fase   | Actividades              | Duración estimada |
| ------ | ------------------------ | ----------------- |
| Fase 1 | Análisis y consolidación | Semana 1          |
| Fase 2 | Diseño del sistema       | Semanas 1 - 2     |
| Fase 3 | Desarrollo del backend   | Semanas 3 - 6     |
| Fase 4 | Desarrollo del frontend  | Semanas 3 - 6     |
| Fase 5 | Integración de servicios | Semanas 5 - 7     |
| Fase 6 | Pruebas y correcciones   | Semanas 7 - 8     |
| Fase 7 | Peer Review              | Semana 8          |
| Fase 8 | Preparación y entrega    | Semana 9          |

Las fases de backend y frontend podrán desarrollarse en paralelo.

---

# 14. Distribución de responsabilidades

La distribución de responsabilidades será gestionada mediante GitHub Issues y GitHub Projects.

La distribución inicial propuesta es:

| Integrante      | Responsabilidades principales                                     |
| --------------- | ----------------------------------------------------------------- |
| Valentino Laiño | Desarrollo frontend, documentación técnica y apoyo en integración |
| Santiago Mout   | Desarrollo backend, lógica de negocio y APIs                      |
| Axel Sandillú   | Base de datos, pruebas e integración                              |
| Equipo completo | Análisis, diseño, revisión, integración y entrega                 |

La distribución podrá modificarse durante el desarrollo según la complejidad de las tareas y la carga de trabajo de cada integrante.

Las tareas específicas deberán asignarse mediante las correspondientes Issues.

---

# 15. Organización del repositorio

El repositorio se organizará progresivamente a medida que avance el desarrollo.

La estructura prevista es:

```text
sneaker/
├── README.md
├── LICENSE
├── docs/
│   ├── modelo/
│   │   └── diagrama-clases/
│   └── planificacion/
│       ├── plan-desarrollo.md
│       └── cronograma.md
├── frontend/
├── backend/
├── database/
└── tests/
```

La documentación relacionada con el análisis del sistema permanecerá principalmente en la Wiki.

La Wiki contendrá:

* Requerimientos.
* Requerimientos no funcionales.
* Casos de uso.
* Reglas de negocio.
* Categorías.
* Dudas y decisiones.
* Mockups.
* Documentación del análisis.
* Plan de desarrollo.

El repositorio contendrá principalmente:

* Código fuente.
* Documentación técnica.
* Diagramas necesarios.
* Configuración del proyecto.
* Pruebas.
* Archivos necesarios para ejecutar el sistema.

---

# 16. Estrategia de ramas

Se utilizará una estrategia basada en ramas para organizar el desarrollo.

Las ramas principales serán:

```text
main
  │
  └── develop
        │
        ├── feature/catalogo
        ├── feature/carrito
        ├── feature/autenticacion
        ├── feature/checkout
        ├── feature/pedidos
        └── feature/estadisticas
```

## main

Contendrá las versiones estables del proyecto.

No se deberán realizar cambios directamente sobre esta rama.

## develop

Será la rama utilizada para integrar las funcionalidades desarrolladas antes de incorporarlas a `main`.

## feature/*

Las funcionalidades nuevas se desarrollarán en ramas independientes.

Ejemplos:

```text
feature/catalogo
feature/carrito
feature/autenticacion
feature/checkout
feature/pedidos
feature/promociones
feature/estadisticas
```

Una vez finalizada una funcionalidad, se realizará un Pull Request para integrarla a `develop`.

---

# 17. Gestión mediante GitHub Issues

Cada tarea relevante del desarrollo deberá estar representada mediante una Issue.

Las Issues permitirán:

* Describir la tarea.
* Asignar responsables.
* Definir prioridades.
* Registrar criterios de aceptación.
* Relacionar tareas.
* Registrar errores.
* Realizar seguimiento del progreso.

## Etiquetas por tipo

```text
feature
bug
documentation
design
testing
```

## Etiquetas por área

```text
frontend
backend
database
integration
```

## Etiquetas por prioridad

```text
must
should
could
wont
```

Las Issues deberán mantenerse actualizadas durante el desarrollo.

Cuando una tarea sea completada y revisada, deberá cerrarse.

---

# 18. Milestones

Las Milestones se utilizarán para agrupar Issues correspondientes a diferentes etapas del desarrollo.

Se propone utilizar:

| Milestone        | Objetivo                                    |
| ---------------- | ------------------------------------------- |
| M1 - Análisis    | Finalizar y validar el análisis             |
| M2 - Diseño      | Finalizar el diseño visual y técnico        |
| M3 - Desarrollo  | Implementar las funcionalidades principales |
| M4 - Integración | Integrar servicios externos y módulos       |
| M5 - Testing     | Realizar pruebas y correcciones             |
| M6 - Entrega     | Preparar documentación y versión final      |

Las Issues deberán asociarse a la Milestone correspondiente para facilitar el seguimiento del progreso.

---

# 19. Criterios generales de finalización

Una funcionalidad será considerada finalizada cuando cumpla con las siguientes condiciones:

* La implementación cumple con el requerimiento correspondiente.
* Se cumplen los criterios de aceptación de la Issue.
* Se realizaron las pruebas correspondientes.
* No existen errores conocidos que impidan su funcionamiento.
* El código se encuentra correctamente organizado.
* Se realizó Peer Review cuando corresponda.
* El Pull Request fue aprobado.
* La funcionalidad fue integrada a la rama correspondiente.
* La documentación necesaria fue actualizada.
* La Issue correspondiente puede cerrarse.

Para una funcionalidad que dependa de otros módulos, también deberá verificarse su correcto funcionamiento en conjunto con dichos módulos.

---

# 20. Seguimiento del proyecto

El avance del proyecto será controlado mediante:

* GitHub Issues.
* GitHub Projects.
* Milestones.
* Pull Requests.
* Revisiones de código.
* Reuniones periódicas del equipo.
* Actualización de la documentación.

El GitHub Project permitirá visualizar el estado de las tareas.

El flujo de estados propuesto es:

```text
Backlog
   ↓
To Do
   ↓
In Progress
   ↓
Review
   ↓
Done
```

Las tareas deberán mantenerse actualizadas para reflejar su estado real.

Las tareas de mayor tamaño podrán dividirse en subtareas para facilitar el seguimiento y permitir el trabajo paralelo.

---

# 21. Herramientas previstas

| Herramienta            | Uso                                 |
| ---------------------- | ----------------------------------- |
| GitHub                 | Control de versiones y colaboración |
| GitHub Issues          | Gestión de tareas y errores         |
| GitHub Projects        | Seguimiento del proyecto            |
| GitHub Wiki            | Documentación                       |
| Git                    | Control de versiones                |
| Figma                  | Diseño de interfaces y prototipos   |
| draw.io / diagrams.net | Elaboración de diagramas            |
| Visual Studio Code     | Desarrollo                          |
| React                  | Desarrollo del frontend             |
| Node.js                | Entorno de ejecución del backend    |
| Express                | Desarrollo de la API                |
| PostgreSQL             | Base de datos                       |
| Mercado Pago           | Procesamiento de pagos              |

---

# 22. Seguimiento y actualización del plan

El presente documento constituye una planificación tentativa del desarrollo del proyecto.

Debido a que el desarrollo puede presentar cambios de alcance, nuevas necesidades o dificultades técnicas, el plan podrá actualizarse durante el avance del proyecto.

Los cambios importantes relacionados con:

* Alcance.
* Prioridades.
* Fechas.
* Responsables.
* Fases.
* Herramientas.
* Arquitectura.
* Funcionalidades.

deberán reflejarse también en las Issues, GitHub Project o documentación correspondiente.

El objetivo es mantener la planificación alineada con el estado real del proyecto y conservar la trazabilidad entre:

```text
Requerimientos
      ↓
Casos de uso
      ↓
Issues
      ↓
Desarrollo
      ↓
Pull Requests
      ↓
Pruebas
      ↓
Funcionalidad final
```

De esta manera, el equipo podrá realizar un seguimiento del desarrollo y verificar que las funcionalidades implementadas correspondan con los requerimientos definidos durante la etapa de análisis.

---

## Estado del proyecto

**Estado actual:** Diseño y planificación.

Las etapas de análisis se encuentran documentadas en la Wiki y el equipo se encuentra avanzando en el diseño técnico y visual del sistema.

El siguiente paso corresponde al inicio de la implementación y la organización de las tareas de desarrollo mediante GitHub Issues, Milestones y Projects.

```

Una aclaración importante: si esto va a ser el **README principal de GitHub**, yo cambiaría ligeramente el enfoque respecto del `plan-desarrollo.md` de la Wiki. Este contenido funciona y cumple con tus 22 títulos, pero un README normalmente debería empezar con una descripción rápida del proyecto, integrantes, estado y enlaces a la Wiki antes de entrar en la planificación. Como vos específicamente pediste que tenga los 22 títulos, mantuve la estructura completa sin eliminar ninguno.
```
