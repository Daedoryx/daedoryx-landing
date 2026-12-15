# Estado y roadmap

Estado a la fecha de esta documentación. Cada área indica su evidencia en el repositorio. Si el código cambia, esta tabla debe revisarse.

## Estado por área

| Área | Estado | Evidencia |
| --- | --- | --- |
| Web pública | Vista previa. Indexación desactivada. | `robots.txt`, `_headers`, metadatos `noindex`. |
| Presentación | Lista para eventos en código. Pruebas en equipos y pantallas de evento pendientes. | `present.html`, `present.mjs`. |
| Laboratorio de decisiones | Simulado. Seis escenarios. | `demo.html`, `demo-policy.js`, `tests/demo-policy.test.mjs`. |
| Laboratorio de gobierno (HOL-280) | Simulado. | `governance.html`, `governance.js`. |
| Laboratorio de BI segura (HOL-281) | Simulado, con datos sintéticos. | `bi.html`, `bi.js`, `bi-policy.js`, `tests/bi-policy.test.mjs`. |
| Calculadora de escenarios | Explicativa. No es evidencia de resultados. | `model.mjs`, `tests/scenario.test.mjs`. |
| Captación de contacto | Código presente. Configuración de producción **no verificada**. Los laboratorios no envían datos. | `waitlist.mjs`, `functions/api/`. |
| Servicio real de agentes | **No existe** en este repositorio. | No aplica. |
| Disponibilidad Cloud, Hybrid, Enterprise y Appliance | **Por confirmar.** | [Producto](producto.md). |
| Documentación TechDocs | En construcción. | `mkdocs.yml`, `docs/`. |

## Puertas de publicación pendientes

Antes de cualquier publicación comercial, estas puertas deben estar cerradas:

- Propiedad intelectual verificada y sin internals de Holos expuestos.
- Operador legal, canal de contacto, términos y política de privacidad.
- Inventario de funciones: qué existe y qué es solo dirección arquitectónica.
- Disponibilidad confirmada de Cloud, Hybrid y Enterprise.
- Pruebas de accesibilidad, navegador y rendimiento en un entorno desplegado real.
- Integración segura de contacto, o retirada de cualquier afirmación de captación.
- Revisión independiente de la PR, sin autoaprobación.

Lista completa: [Puertas de publicación](publication-gates.md).

## Roadmap

El orden es el de dependencias. No hay fechas comprometidas.

1. **Documentación y revisión de publicación.** Fase actual.
2. **Relación con Holos Core.** Confirmar licencia, alcance del núcleo de código abierto y límites de responsabilidad (HOL-202).
3. **Demo de identidad operativa.** Paquete offline verificado con etiqueta simulada. Entorno en vivo solo si se acredita (HOL-273).
4. **Piloto técnico.**
   - Entorno de demostración aislado, con cuotas y reinicio automático.
   - Identidades no humanas emitidas por un servicio, con credenciales de corta duración.
   - Un motor de políticas aplicado en cada invocación de herramienta, con aprobaciones vinculadas a la petición exacta.
   - Una acción real e inofensiva sobre un entorno sintético.
   - Registro de evidencia correlacionado y con control de manipulación.
5. **Evidencia independiente.** Pruebas de intrusión, modelo de amenazas, pruebas adversariales y verificación externa. Solo después, afirmaciones de eficacia.
6. **Publicación comercial.** Solo con todas las puertas cerradas.

El paso 4 es la condición para afirmar en cualquier material que el producto aplica controles en ejecución. Hasta entonces, la demo es una simulación.
