# Arquitectura

DAEDORYX es, hoy, un **sitio estático sin backend** con motores de cálculo y de políticas que se ejecutan en el navegador. No hay servicios de producción detrás de la demo. Esta página describe los componentes del repositorio, cómo se construyen y cómo se verifican.

## Componentes

| Componente | Ficheros | Responsabilidad |
| --- | --- | --- |
| Landing pública | `index.html`, `app.mjs`, `styles.css`, `es/` | Propuesta, arquitectura, calculadora de escenarios y formulario local de contacto. |
| Explorador de amenazas | `security.mjs` | Escenarios ilustrativos de seguridad empresarial y de agentes, con controles de referencia. No detecta nada. |
| Motor económico | `model.mjs` | Cálculo puro de escenarios. Es la fuente de verdad de las fórmulas, con pruebas en `tests/scenario.test.mjs`. |
| Presentación | `present.html`, `present.mjs`, `presentation.css` | Diapositivas con navegación por teclado, impresión a PDF y escenario sincronizado con la calculadora. |
| Laboratorio de decisiones | `demo.html`, `demo.js`, `demo-policy.js` | Seis escenarios y motor de autorización determinista. Pruebas en `tests/demo-policy.test.mjs`. |
| Laboratorio de gobierno (HOL-280) | `governance.html`, `governance.js` | Agente que excede permisos: bloqueado y auditado. Usa `demo-policy.js`. |
| Laboratorio de BI segura (HOL-281) | `bi.html`, `bi.js`, `bi-policy.js` | Respuestas según permisos sobre datos sintéticos. Pruebas en `tests/bi-policy.test.mjs`. |
| Captación de contacto | `waitlist.mjs`, `functions/api/` | Formularios de lista de espera y de solicitud de demo. Las funciones validan los datos, incluyen un campo trampa anti-bots y guardan en almacenamiento KV. |

## Flujo de datos

- Los laboratorios **no hacen peticiones salientes**. Agentes, decisiones, incidentes y métricas son simulados y viven solo en la pestaña del navegador.
- La landing envía la solicitud de demo y el alta en la lista de espera a `/api/demo-request` y `/api/waitlist`, que son funciones de `functions/api/`. Si el envío falla, el texto se copia al portapapeles y el visitante recibe ese aviso. Las funciones no forman parte del paquete `site/` que sube el pipeline actual (ver la nota de despliegue).
- El alojamiento puede guardar registros de acceso HTTP estándar.
- La página de privacidad (`privacy.html`) describe el flujo de datos del prototipo.

## Construcción y empaquetado

| Script | Qué produce |
| --- | --- |
| `npm run check` | Validación de sintaxis, pruebas de cálculo y de políticas, y validación del sitio. |
| `npm run build` (`scripts/build-site.mjs`) | Carpeta `site/` con una **lista explícita** de ficheros públicos. `docs/`, `infra/`, `tests/`, `functions/` y `scripts/` no se publican. |
| `npm run offline` (`scripts/build-offline.mjs`) | Paquete autocontenido para eventos: HTML con CSS y JavaScript incrustados, etiquetado como simulado. |

## Verificación y despliegue

- **`ci.yml` (Verify website):** sintaxis, pruebas, validación del sitio, construcción del paquete offline y comprobaciones de que el paquete contiene las etiquetas y escenarios esperados. Sube el paquete como artefacto de 30 días.
- **`deploy.yml` (verify-and-deploy):** ejecuta pruebas, comprobaciones y construcción. En un push a `main`, publica `site/` en Cloudflare Pages.

> **Atención:** `deploy.yml` publica en Cloudflare Pages en cada push a `main`. Esto no equivale a lanzamiento comercial: las [puertas de publicación](publication-gates.md) siguen vigentes. Las funciones de `functions/api/` no forman parte del paquete `site/` que sube el pipeline actual; su despliegue queda pendiente de verificar.

## Documentación

Esta documentación se construye con MkDocs y el plugin `techdocs-core`, desde `mkdocs.yml` y la carpeta `docs/`. Se publica como TechDocs del repositorio (ver `docs/index.md`). Las reglas de contribución están en `AGENTS.md`.

## Qué no contiene esta arquitectura

- Ninguna dirección de red, endpoint de producción ni credencial.
- Ninguna conexión con modelos, herramientas corporativas, GitHub, Jira ni IAM.
- Ningún componente de Holos Core más allá de la relación descrita en [Relación con Holos Core](holos-core.md).
