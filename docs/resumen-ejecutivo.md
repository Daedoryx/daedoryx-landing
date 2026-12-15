# Resumen ejecutivo para jefes de proyecto

Esta página resume DAEDORYX en cuatro preguntas: qué es, en qué estado está, cómo se trabaja y qué viene después. Está escrita para seguimiento de proyecto, no para implementación. Las páginas de detalle están enlazadas al final de cada apartado.

## 1. Qué es DAEDORYX

DAEDORYX es un producto empresarial de **operación gobernada con IA**, construido sobre Holos Core. Busca que la empresa pueda usar agentes de IA sin perder el control de quién actúa, con qué permisos y qué queda registrado.

Tiene dos dominios de seguridad:

- **Seguridad de la empresa:** coordinar investigaciones, flujos de defensa y remediación autorizada.
- **Seguridad de los agentes:** tratar cada agente como una identidad propia, limitar sus herramientas, separar funciones y dejar evidencia de cada acción.

Se ofrecería de dos formas: dentro de la infraestructura del cliente (**Enterprise**) o como servicio gestionado (**Cloud**). Detalle en [Propuesta de valor](propuesta-de-valor.md) y [Producto](producto.md).

## 2. En qué estado está

- **Fase:** vista previa previa a publicación. No hay producto desplegable para clientes ni disponibilidad comercial confirmada.
- **Qué existe:** una web estática, una presentación para eventos y tres laboratorios de demostración (decisiones de agentes, gobierno de agentes HOL-280 y BI segura HOL-281).
- **Qué significa "simulado":** los laboratorios usan reglas deterministas en el navegador. No llaman a modelos, no ejecutan herramientas reales y no tocan sistemas de la empresa.
- **Pendiente antes de publicar:** propiedad intelectual, operador legal, política de privacidad, evidencia de producto, revisión de calidad independiente, integración de contacto y disponibilidad de Cloud, Hybrid y Enterprise. La lista completa está en [Puertas de publicación](publication-gates.md).

Detalle por área en [Estado y roadmap](estado-y-roadmap.md).

## 3. Cómo se trabaja

- **Seguimiento en Jira.** El trabajo se organiza con claves `HOL-xxx`. Cada rama y cada título de PR lleva la clave de su ticket.
- **Cambios por PR.** Ningún cambio entra en la rama principal sin pasar por un pull request. Los PR se abren como borrador y con la etiqueta de revisión pendiente hasta que la revisión se cierra.
- **Revisión independiente.** La revisión la hace una persona distinta a quien implementó el cambio. Nadie aprueba su propio trabajo.
- **Verificación automática.** Cada cambio pasa por comprobaciones automáticas: sintaxis, pruebas de cálculo y de políticas, validación del sitio y construcción del paquete offline.
- **Aprobación humana para publicar.** Ningún cambio se fusiona ni se despliega a producción sin aprobación explícita de la persona responsable.
- **Tablero.** El enlace al tablero de Jira no está en este repositorio. El equipo debe añadirlo aquí cuando exista.

Reglas técnicas para quien contribuya: [AGENTS.md](https://github.com/X-Ops-group/daedoryx-landing/blob/main/AGENTS.md) y [README](https://github.com/X-Ops-group/daedoryx-landing/blob/main/README.md).

## 4. Qué viene después

1. **Cerrar esta documentación y la revisión de publicación** (fase actual).
2. **Confirmar la relación con Holos Core** y el alcance del núcleo de código abierto (HOL-202). Ver [Relación con Holos Core](holos-core.md).
3. **Llevar la demo de identidad operativa** a un paquete offline verificado, y acreditar un entorno en vivo solo si cumple los requisitos (HOL-273). Ver [Demo de identidad operativa](demo-identidad-operativa.md).
4. **Piloto técnico real:** un entorno de demostración aislado, identidades para agentes emitidas por un servicio, control de cada herramienta y una acción real e inofensiva sobre datos sintéticos.
5. **Evidencia independiente:** pruebas de intrusión, modelo de amenazas y revisión legal y de privacidad.

No hay fechas comprometidas en este repositorio. Hasta cerrar los pasos 2 a 5, no conviene prometer fechas de disponibilidad.

## Qué no afirmar en material comercial

- Detección de amenazas en vivo, operación de SOC o SIEM, o protección real de agentes en producción.
- Clientes, resultados, retorno de inversión, certificaciones o disponibilidad general.
- Que las cifras de la calculadora sean resultados medidos. Son escenarios con supuestos editables.
