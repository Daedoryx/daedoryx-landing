# Producto

Esta página describe las dos formas en que se ofrecería DAEDORYX y el estado de cada una. Ninguna está confirmada como disponible.

## Modalidades de despliegue

| | **Enterprise** (AI in a Box) | **Cloud** |
| --- | --- | --- |
| **Qué es** | Plataforma completa instalada dentro de la infraestructura del cliente. | Servicio gestionado para evaluar operaciones de agentes con gobierno. |
| **Dónde viven los datos** | Modelos, agentes, conocimiento, datos y registros permanecen en la infraestructura del cliente. Nada se envía a DAEDORYX. | Se procesan en infraestructura gestionada por DAEDORYX, bajo un acuerdo de tratamiento de datos. |
| **Para quién** | Organizaciones con requisitos de soberanía, datos sensibles o entornos aislados. | Equipos que quieren una vía rápida para evaluar el modelo operativo. |
| **Posicionamiento de coste** | Coste según infraestructura y despliegue. | Objetivo de entrada de bajo coste, sin precio publicado. |
| **Estado** | Requiere validación técnica y un proceso de descubrimiento previo. | **Disponibilidad por confirmar.** |

Las modalidades **Hybrid** y **Appliance** están en fase de propuesta:

- **Hybrid** conectaría servicios gestionados con límites privados y sistemas existentes. Qué datos quedan de cada lado se define en cada despliegue. Es una propuesta de arquitectura, no un producto.
- **Appliance** sería una unidad de hardware preconfigurada para entornos aislados. Es un concepto: especificación y disponibilidad por confirmar.

## Capacidades del producto

El producto se describe en seis capacidades. El estado de todas es **de diseño**: la demo las ilustra, pero no implican funciones desplegadas.

1. **Runtime de IA soberano:** integración con modelos locales o remotos aprobados.
2. **Cerebro empresarial:** conocimiento, recuperación y memoria gobernados.
3. **Fuerza de trabajo agéntica:** agentes especializados coordinados hacia un resultado acotado y autorizado.
4. **Ejecución gobernada:** herramientas, flujos, permisos y aprobaciones que limitan lo que el agente puede hacer.
5. **Ciberseguridad agéntica:** protección de la empresa y de los agentes que actúan en su nombre.
6. **Observabilidad y evidencia:** trazabilidad y uso para que el trabajo agéntico sea auditable.

## Qué existe hoy

Hoy no hay un producto desplegable para clientes. Lo que sí existe es material de demostración:

| Componente | Qué demuestra | Qué no demuestra |
| --- | --- | --- |
| Web pública (landing) | Propuesta, arquitectura y dos dominios de seguridad. | Funciones en producción. |
| Presentación para eventos | Narrativa de 11 diapositivas (`present.html`), con modo de presentación. | Resultados de clientes. |
| Laboratorio de decisiones | Seis escenarios con reglas deterministas de autorización y aprobación humana simulada. | Detección de amenazas ni conexión con sistemas reales. |
| Laboratorio de gobierno (HOL-280) | Un agente que excede sus permisos queda bloqueado y auditado. | Integración con IAM o sistemas corporativos. |
| Laboratorio de BI segura (HOL-281) | Respuestas según permisos sobre datos sintéticos, con citas y acciones pendientes de aprobación. | Acceso a datos reales de la empresa. |

Todos los laboratorios están etiquetados como **simulados**. Ver [Demo de identidad operativa](demo-identidad-operativa.md) y [Estado y roadmap](estado-y-roadmap.md).
