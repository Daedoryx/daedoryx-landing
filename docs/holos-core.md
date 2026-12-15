# Relación con Holos Core

DAEDORYX se construye sobre **Holos Core**. Esta página describe la relación de forma general, para que el equipo de proyecto sepa qué es responsabilidad de cada parte. Los detalles de Holos Core viven en su propio repositorio y no se documentan aquí.

> **Estado:** posicionamiento definido en el ticket **HOL-202**. Antes de publicar esta relación, hay que confirmar la licencia, el alcance del núcleo de código abierto y el límite de responsabilidades con el equipo de Holos Core.

## Qué es Holos Core

Holos Core es el **núcleo agéntico**: el entorno donde se ejecutan los agentes, se organizan sus tareas y se gestiona el conocimiento que usan. La relación prevista es que ese núcleo sea de código abierto; ese punto está pendiente de confirmar, como se indica arriba.

## Qué aporta DAEDORYX

DAEDORYX es la **capa de producto** sobre ese núcleo:

- Gobierno de agentes: identidades, permisos, separación de funciones y aprobaciones.
- Seguridad empresarial y de agentes como casos de uso.
- Experiencias de demostración, presentación y documentación para dirección.
- Modalidades de despliegue **Enterprise** y **Cloud** (ver [Producto](producto.md)).

## Adaptadores reemplazables

El núcleo no depende de un proveedor concreto. Las integraciones externas entran por **adaptadores** que pueden sustituirse sin reescribir el núcleo:

| Adaptador | Qué conecta | Ejemplo de uso |
| --- | --- | --- |
| Modelo | Modelo de lenguaje local o remoto aprobado. | Inferencia dentro de la infraestructura del cliente. |
| Identidad | Proveedor de identidad de la empresa. | Identidades de personas y agentes. |
| Herramientas | Sistemas donde el agente actúa. | Tickets, repositorios, paneles de datos. |
| Conocimiento | Recuperación de documentación interna. | Respuestas con citas. |
| Evidencia | Registro de decisiones y ejecuciones. | Auditoría exportable. |

Hoy, los laboratorios usan **adaptadores simulados** con datos sintéticos. No hay adaptadores conectados a sistemas reales.

## Modalidades y núcleo

| Modalidad | Relación con el núcleo |
| --- | --- |
| **Enterprise** | El núcleo y la capa de producto se instalan dentro de la infraestructura del cliente. |
| **Cloud** | Servicio gestionado de bajo coste de entrada, operado por DAEDORYX. Disponibilidad por confirmar. |

## Lo que no se publica

- Internals de Holos Core, arquitectura de infraestructura y endpoints.
- Cualquier dato de otros proyectos o clientes.

Antes de publicar, debe verificarse que no hay internals propios expuestos. Ver [Puertas de publicación](publication-gates.md).
