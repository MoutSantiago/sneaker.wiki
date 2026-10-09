# Sneaker

Sistema de comercio electrónico orientado a la venta de calzado deportivo, casual y accesorios.

El proyecto **Sneaker** surge a partir de la necesidad de digitalizar y centralizar el proceso de comercialización de productos que actualmente se realiza principalmente mediante redes sociales.

El sistema permitirá a los clientes consultar productos, utilizar filtros y búsqueda, gestionar favoritos, administrar su carrito, realizar compras, efectuar pagos mediante Mercado Pago y realizar el seguimiento de sus pedidos.

Además, contará con un panel administrativo destinado a la gestión de productos, promociones, combos, pedidos, información de stock, extracciones de stock y estadísticas.

---

# 1. Metodología de trabajo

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
# 2. Fases del desarrollo

El desarrollo del sistema se dividirá en las siguientes fases:

1. Análisis y consolidación de requerimientos.
2. Diseño del sistema.
3. Desarrollo (backend y frontend).
4. Integración de servicios.
5. Pruebas y correcciones.
6. Peer Review.
7. Preparación y entrega final.

Las diferentes fases podrán desarrollarse parcialmente en paralelo cuando las tareas no presenten dependencias entre sí.

---

# 3. Fase 1 - Análisis y consolidación de requisitos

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

La documentación correspondiente al análisis se encuentra principalmente en la **Wiki del proyecto**, en la página de **Requerimientos**.

---

# 4. Fase 2 - Diseño del sistema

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

## Arquitectura definida

* _Arquitectura del sistema:_ Cliente - Servidor.
* _Frontend:_ NextJS (responsive para dispositivos mobile y desktop).
* _Backend:_ NestJS, con arquitectura en capas (Controlador, Servicios y Repositorio).
* _Bases de datos:_ PostgreSQL.
* El frontend y backend en producción estarán dockerizados, y en desarrollo se incluirá hotreload y bases de datos.

## Resultado esperado

Contar con un diseño técnico y visual suficientemente definido para comenzar la implementación.

---

# 5. Fase 3 - Desarrollo

## Objetivo

En el **desarrollo backend** se implementará la lógica de negocio, persistencia de datos y servicios necesarios para el funcionamiento del sistema. Por otro lado, en el **desarrollo frontend** llevaremos a cabo la interfaz web definida durante la etapa de diseño.
Además, se realizarán test unitarios y de integración durante el desarrollo.

## Resultado esperado

* Contar con un backend funcional que implemente la lógica de negocio y exponga los servicios necesarios para el frontend.
* Contar con una interfaz web funcional, responsive y conectada con los servicios proporcionados por el backend.

---

# 6. Fase 4 - Integración de servicios externos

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

# 7. Fase 5 - Pruebas y correcciones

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

## Resultado esperado

Obtener un sistema funcional con los errores detectados documentados y corregidos.

---


# 8. Fase 6 - Preparación y entrega final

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

# 9. Metodología Scrumban

La metodología elegida para el desarrollo del proyecto será **Scrumban**, un enfoque híbrido que combina la estructura de planificación, los eventos y los objetivos por sprint de Scrum con la gestión visual del flujo de trabajo y las restricciones de trabajo en curso (WIP) de Kanban.
Esta metodología permitirá organizar el desarrollo mediante períodos de planificación definidos, manteniendo al mismo tiempo la flexibilidad necesaria para adaptarse a cambios de prioridades, dificultades técnicas y dependencias entre tareas.

## Sprints
Los sprints tendrán una duración de **2 semanas**. Se estima una dedicación de entre 4 y 6 horas diarias por integrante durante los días hábiles, lo que representa una capacidad teórica de entre 120 y 180 horas por sprint para el equipo completo de tres integrantes.
Al comienzo de cada sprint, el equipo definirá un objetivo y seleccionará las tareas prioritarias que se abordarán, considerando su importancia, complejidad, dependencias y capacidad disponible.
Al finalizar el sprint, se revisarán los resultados obtenidos y se evaluará el cumplimiento del objetivo establecido.

## Priorización
Las tareas se priorizarán mediante el criterio **MoSCoW**, utilizando las siguientes categorías:

* _Must:_ funcionalidades indispensables.
* _Should:_ funcionalidades importantes, pero no imprescindibles para la primera entrega.
* _Could:_ funcionalidades deseables que se implementarán si existe capacidad disponible.
* _Won't:_ funcionalidades que quedan fuera del alcance acordado para la entrega actual.

La prioridad permitirá organizar el orden de desarrollo y seleccionar las tareas para cada sprint.

## Reuniones de seguimiento
Se realizarán reuniones breves varias veces por semana para revisar el avance de las tareas, identificar bloqueos y coordinar el trabajo entre los integrantes.
Además, al inicio de cada sprint se realizará la planificación del período y, al finalizar, una revisión de los resultados y una retrospectiva para identificar oportunidades de mejora.

## Tablero de trabajo
El flujo de trabajo se visualizará mediante **GitHub Projects**, utilizando las siguientes columnas:

* _Backlog:_ tareas identificadas que todavía no fueron seleccionadas para su ejecución.
* _Disponible:_ tareas priorizadas y preparadas para comenzar.
* _En progreso:_ tareas que se encuentran en desarrollo.
* _En revisión:_ tareas pendientes de pruebas, revisión o aprobación.
* _Finalizado:_ tareas completadas, verificadas e integradas.

Las tareas bloqueadas deberán identificarse para facilitar su seguimiento y resolución.

---

# 10. Organización del repositorio

El repositorio se organizará progresivamente a medida que avance el desarrollo.

La estructura prevista es:

```text
sneaker/
├── README.md
├── LICENSE
├── docs/
│   ├── modelo/
│       └── diagrama-clases/   
├── frontend/
├── backend/
├── data/
└── tests/
```

La documentación relacionada con el análisis del sistema permanecerá principalmente en la Wiki.

La Wiki contendrá:
* Home
* Requerimientos (divididos en distintas páginas)
* Casos de uso
* Reglas de negocio
* Plan de desarrollo

El repositorio contendrá principalmente:

* Código fuente.
* Documentación técnica.
* Diagramas necesarios.
* Configuración del proyecto.
* Pruebas.
* Archivos necesarios para ejecutar el sistema.

---

# 11. Estrategia de ramas

Se utilizará una estrategia basada en el **estándar gitflow** para organizar el desarrollo.

Las ramas principales serán:

```text
main
  │
  ├── develop
  │     │
  │     ├── featura/<nombre de la rama> --> develop
  │     ├── release/<nombre de la rama> --> main
  │     ├── bug/<nombre de la rama> --> develop
  ├── hotfix/<nombre de la rama> --> main/develop
```

## main

Contendrá las versiones estables del proyecto.

No se deberán realizar cambios directamente sobre esta rama.

## develop

Será la rama utilizada para integrar las funcionalidades desarrolladas antes de incorporarlas a `main`.

## feature/*

Las funcionalidades nuevas se desarrollarán en `ramas independientes`.

## release/*

Las funcionalidades se cambian desde la rama `develop` a la `main` (producción).

## bug/*

Correcciones de errores en `develop`.

## hotfix/*

Correcciones de errores urgentes en `main`.

Una vez finalizada una funcionalidad, se realizará un Pull Request para integrarla a `develop`.

---

# 12. Gestión mediante GitHub Issues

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
hotfix
```

## Etiquetas por área

```text
frontend
backend
data
```

## Field de GitHub Proyects (prioridad)

```text
must
should
could
wont
```

Las Issues deberán mantenerse actualizadas durante el desarrollo.

Cuando una tarea sea completada y revisada, deberá cerrarse.

---

# 13. Milestones

Las Milestones se utilizarán para agrupar Issues correspondientes a diferentes etapas del desarrollo.

Se propone utilizar:

| Milestone        | Objetivo                                    |
| ---------------- | ------------------------------------------- |
| M1 - Análisis    | Finalizar y validar el análisis             |
| M2 - Diseño      | Finalizar el diseño visual y técnico        |
| M3 - Desarrollo (por prioridad)  | Implementar las funcionalidades principales |
| M4 - Integración | Integrar servicios externos y módulos       |
| M5 - Entrega     | Preparar documentación y versión final      |

Las Issues deberán asociarse a la Milestone correspondiente para facilitar el seguimiento del progreso.

---

# 14. Criterios generales de finalización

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

# 15. Seguimiento del proyecto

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
Disponible
   ↓
En progreso
   ↓
En revisión
   ↓
Finalizado
```

Las tareas deberán mantenerse actualizadas para reflejar su estado real.

Las tareas de mayor tamaño podrán dividirse en subtareas para facilitar el seguimiento y permitir el trabajo paralelo.

---

# 16. Herramientas previstas

| Herramienta            | Uso                                 |
| ---------------------- | ----------------------------------- |
| GitHub                 | Control de versiones y colaboración |
| GitHub Issues          | Gestión de tareas y errores         |
| GitHub Projects        | Seguimiento del proyecto            |
| GitHub Wiki            | Documentación                       |
| Git                    | Control de versiones                |
| Figma                  | Diseño de interfaces y prototipos   |
| draw.io | Elaboración de diagramas            |
| Visual Studio Code     | Desarrollo                          |
| Next.js                  | Desarrollo del frontend             |
| Node.js                | Entorno de ejecución del backend    |
| Nest.js                | Desarrollo del backend                |
| PostgreSQL             | Base de datos                       |
| Mercado Pago           | Procesamiento de pagos              |

