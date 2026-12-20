# Demo de identidad operativa y ejecución verificable

**Ticket:** HOL-273. **Duración del guión:** 5 minutos (rango válido: 4 a 6).

Esta demo muestra dos ideas: que cada agente actúa con una **identidad operativa** propia, con permisos acotados, y que cada decisión de ejecución queda **verificable** en un registro. Es una simulación. No ejecuta acciones reales ni demuestra detección de amenazas.

El detalle técnico de cada escenario está en el [runbook de demo y evento](demo-experience-runbook.md). Esta página es la versión para quien presenta o gestiona el evento.

## Qué se puede y qué no se puede afirmar

| Sí | No |
| --- | --- |
| Cada agente tiene identidad registrada, alcance de herramientas y límites. | Que los agentes de un cliente estén protegidos. |
| Las decisiones son deterministas y se pueden repetir. | Que la demo detecte ataques reales o analice prompts. |
| Una acción sensible queda en revisión hasta que una persona la aprueba (simulado). | Que la aprobación ejecute un pipeline o un despliegue real. |
| Las denegaciones se muestran con su motivo. | Que haya integraciones con GitHub, Jira, IAM o nube. |

## Opciones de ejecución

Elige una opción antes del evento. Las tres se presentan con la misma etiqueta.

1. **Paquete offline (recomendado para eventos).** Se genera con `npm run offline` y produce archivos HTML autocontenidos que funcionan desde `file://`, sin internet ni servidor:
   - `daedoryx-lab-offline.html`: laboratorio de decisiones.
   - `daedoryx-governance-offline.html`: laboratorio de gobierno (HOL-280).
   - `daedoryx-bi-offline.html`: laboratorio de BI segura (HOL-281).
   - `daedoryx-presentation-offline.html`: presentación.
   - `daedoryx-landing-offline.html` y `privacy-offline.html`: web y privacidad.

   Cada archivo muestra la etiqueta **SIMULATED / OFFLINE**. Lleva una copia en un segundo equipo o en una memoria USB.

2. **Sitio web público.** Solo si la web está publicada en una URL real y revisada. Hoy no se presenta como opción de demo.

3. **LIVE SANDBOX.** Solo si se **acredita** un entorno en vivo. Requisitos mínimos: entorno aislado y desechable, sin datos ni cuentas reales, revisión de seguridad completada, URL publicada y criterio de acceso documentado. **Hoy no está acreditado.** No se menciona en la sala ni se entrega como enlace.

## Guión de 5 minutos

| Tiempo | Qué se hace | Qué se dice |
| --- | --- | --- |
| 0:00–0:45 | Mostrar los dos dominios: empresa y agentes. | "La IA recomienda, pero la autorización es otra cosa. Hoy vamos a ver dónde está el control." |
| 0:45–1:30 | **Camino principal.** Elegir *A normal autonomous release* y evaluar. | "Todas las comprobaciones aplicables pasan. Es una autorización simulada, no un despliegue." |
| 1:30–2:30 | **Denegación visible.** Elegir *Prompt injection → data egress* y evaluar. | "La salida de datos al exterior se bloquea por una regla sobre la acción, no por leer el texto del prompt. No es detección de inyección." |
| 2:30–3:30 | **Aprobación humana.** Elegir *Production release approval*. Resultado: REVIEW. Pulsar simular aprobación. | "La acción queda pendiente hasta que una persona la aprueba. El botón no invoca ningún pipeline real." |
| 3:30–4:30 | **Trazabilidad y denegar por defecto.** Exportar el JSON (marcado SYNTHETIC). Cambiar el agente a UNKNOWN y reevaluar. | "Cada decisión queda registrada. Un agente no registrado no obtiene permisos." |
| 4:30–5:00 | Cierre. | "Esto demuestra el modelo de control. Su eficacia en un entorno real está por validar." |

Escenarios adicionales para audiencias concretas (separación de funciones, límite financiero, contención de incidentes) están en el [runbook](demo-experience-runbook.md#optional-paths-by-audience).

## Lectura de las denegaciones

Cuando la demo muestra DENY, indica el control que lo causó:

- **AUTH-02:** la herramienta no está en el alcance del agente.
- **DLP-03:** exportación de datos de cliente a un destino externo.
- **SOD-04:** la misma identidad no puede escribir y revisar su propio cambio.
- **ID-01:** identidad no registrada, denegada por defecto.

La lista completa de controles de la demo está en el [runbook](demo-experience-runbook.md#demos-synthetic-policy-matrix).

## Antes del evento

- Ejecutar `npm run check` y `npm run offline` desde la raíz del repositorio.
- Abrir los archivos offline desde el explorador de archivos, sin servidor, y probar el guión completo.
- Probar la exportación JSON. Algunos navegadores o equipos de kiosco la bloquean.
- Tener la presentación en PDF como respaldo.
- Usar siempre la frase: "Esto es una simulación."
- No prometer disponibilidad, precios, clientes ni resultados.
