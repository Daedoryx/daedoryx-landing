# Propuesta de valor

## El problema

Las empresas tienen modelos de IA, conocimiento interno, agentes, automatización y herramientas de ciberseguridad repartidos entre proveedores distintos. Cuando los agentes empiezan a actuar sobre sistemas reales, suele faltar un marco claro de autoridad: quién puede pedir qué, qué puede ejecutar cada agente y quién aprueba lo que importa.

## La propuesta

DAEDORYX propone una **plataforma gobernada** para operar IA dentro de la empresa. Une tres cosas que hoy suelen estar separadas: la seguridad corporativa, la seguridad de los agentes que actúan en nombre de la empresa y la trazabilidad de su trabajo.

La propuesta descansa en dos dominios:

| Dominio | Qué significa para el negocio |
| --- | --- |
| **Proteger la empresa** | Coordinar investigaciones, flujos de defensa y remediación autorizada entre identidad, nube, infraestructura y sistemas de negocio. |
| **Proteger a los agentes** | Tratar cada agente como una identidad no humana: permisos por herramienta, procedencia verificable, separación de funciones, límites a la salida de datos y evidencia de cada ejecución. |

## Principios de diseño

- **Soberanía.** Modelos, datos, agentes y operación quedan bajo el control de la empresa, dentro de la infraestructura que ella elija.
- **Autoridad explícita.** Los agentes proponen; las personas aprueban lo que importa. Una recomendación de la IA no es lo mismo que una acción autorizada.
- **Denegar por defecto.** Un agente no registrado, una herramienta fuera de su alcance o una salida de datos no permitida se bloquean.
- **Evidencia.** Cada decisión deja un rastro que puede revisarse.

## Cómo se expresa el valor económico

La documentación incluye una **calculadora de escenarios** que estima capacidad potencial a partir de supuestos editables: volumen de trabajo, tiempo por tarea, cobertura, reducción de tiempo, coste por hora y coste anual. Sirve para explicar la lógica de una conversación, no para demostrar un resultado.

- Las horas liberadas son **potenciales**, no ahorro realizado.
- Los valores por defecto son un ejemplo, no datos de un cliente ni de DAEDORYX.
- El valor económico real solo puede afirmarse con datos medidos en un piloto.

Detalle del método en [Metodología de escenarios](scenario-methodology.md).

## Lo que la propuesta no es

- No es un SOC, un SIEM ni un EDR, y no inspecciona tráfico de red.
- No detecta ataques con modelos de IA ni inspecciona el contenido de los prompts.
- Las seis amenazas de la web son **ilustrativas**, no incidentes observados ni telemetría de clientes.
- Las políticas de la demo son reglas deterministas y transparentes. Su función es mostrar el punto de control, no proteger un entorno real.

Para el lenguaje que sí puede usarse en material comercial, ver [Resumen ejecutivo](resumen-ejecutivo.md#que-no-afirmar-en-material-comercial) y la [matriz de controles](security-control-matrix.md).
