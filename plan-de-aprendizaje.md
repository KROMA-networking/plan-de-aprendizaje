# Mi plan de aprendizaje · 8 semanas

**Período previsto:** 21/12/2026 al 14/02/2027  
**Rol objetivo:** desarrollador Full Stack Junior con especialización en automatización e inteligencia artificial.

## Diagnóstico

### Lo que ya sé hacer (con evidencia)

- Tengo conocimientos de C++, Java y Python, y experiencia de práctica con Django, SQLite y PostgreSQL. Realicé aplicaciones y desarrollos web; quiero ganar autonomía al diseñar, implementar y mantener integraciones de principio a fin.
- En [Feria Andina](https://github.com/KROMA-networking/IA-FeriaAndina) trabajé individualmente con asistencia de IA en una aplicación web con React, TypeScript, Express y PostgreSQL: catálogo, gestión de productos, pedidos, descuento mayorista, estados y consulta de ventas. [Bitácora M6](https://github.com/KROMA-networking/IA-FeriaAndina/blob/main/docs/bitacora-m6.md).
- Verifiqué los tres roles de la demo y el aislamiento entre cooperativas. El MVP del M6 aprobó 68 pruebas de API y 7 de interfaz, con 92,05 % de cobertura de líneas en la API. Evidencia: [medición de impacto](https://github.com/KROMA-networking/IA-FeriaAndina/blob/main/docs/impacto.md).
- Sé utilizar Git, issues, pull requests, documentación y pruebas automatizadas. En el [PR #11](https://github.com/KROMA-networking/IA-FeriaAndina/pull/11) abordé un problema de recuperación de catálogo con una prueba de regresión.

### Lo que me falta para el rol

Quiero combinar el desarrollo full stack con la automatización de procesos de negocios. Necesito profundizar en n8n, integración entre sistemas mediante APIs, diseño y evaluación de asistentes de IA, manejo de errores, entornos reproducibles y separación de permisos. Me interesa comprender cómo administrar servicios de forma segura; todavía no tengo evidencia de operar estas integraciones en producción a escala empresarial.

## Objetivos

1. **En cuatro semanas (17/01/2027):** implementar un flujo n8n local, conectado a una API de prueba de Feria Andina, que procese eventos simulados de nuevos pedidos y registre un resumen interno sin datos personales. Debe validar entradas, evitar registrar dos veces un mismo evento e informar errores. Evidencia: workflow exportado sin secretos, documentación de ejecución y cinco pruebas registradas (caso válido, entrada inválida, evento duplicado, API indisponible y recuperación).
2. **En ocho semanas (14/02/2027):** integrar un asistente de consultas de Feria Andina en la interfaz web, con un modelo de lenguaje local y un flujo n8n que lea información de catálogo y preguntas frecuentes ficticias. Debe responder en español, reconocer cuando no dispone de información y bloquear solicitudes ajenas a su alcance. Evidencia: PR o rama de práctica, video de demostración con datos ficticios, instrucciones reproducibles y matriz de 12 consultas; objetivo de al menos 10 respuestas adecuadas y ningún acceso a datos privados ni modificación de pedidos.

## Recursos (verificados)

Verificación realizada con ayuda de IA el 15/12/2026: se abrieron las páginas y se comprobó que corresponden a documentación oficial. Antes de implementar, registrar la versión instalada y volver a contrastar los ejemplos con ella.

| Recurso | Link | Lo propuso | Verificado |
|---|---|---|---|
| Docker Compose: servicios, redes y volúmenes | https://docs.docker.com/compose/ | IA | Sí, documentación oficial abierta |
| n8n: instalación mediante Docker Compose (referencia de configuración; no ejecutar el sandbox privilegiado de Assistant) | https://docs.n8n.io/deploy/host-n8n/install-options/install-using-docker-compose | IA | Sí, guía oficial accesible |
| n8n: Webhook | https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook | IA | Sí, describe recepción de eventos y autenticación |
| n8n: HTTP Request | https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest | IA | Sí, describe integración REST |
| n8n: manejo de errores | https://docs.n8n.io/flow-logic/error-handling/ | IA | Sí, redirige a guía oficial vigente |
| Ollama: inicio rápido | https://docs.ollama.com/quickstart | IA | Sí, contempla modelos locales |
| Ollama: API de chat | https://docs.ollama.com/api/chat | IA | Sí, documentación del endpoint de conversación |
| Express: referencia API 4.x | https://expressjs.com/en/4x/api/ | IA | Sí, coincide con la versión mayor utilizada en el proyecto actual |

**Descartados al verificar:**

- https://docs.n8n.io/hosting/installation/docker/ — redirige a una guía marcada explícitamente como desactualizada; se reemplaza por la referencia de Docker Compose.
- https://docs.n8n.io/hosting/installation/npm/ — la guía advierte que este método queda en n8n 2.x, no en la rama posterior; se elige Docker Compose en lugar de enseñar una instalación de una versión anterior.
- https://docs.n8n.io/advanced-ai/intro-tutorial/ — no se pudo abrir durante la verificación; no se usa como recurso obligatorio. Esto no prueba que la página haya dejado de existir.

## Proyecto de práctica

**Feria Andina · Automatización de pedidos y asistente de consultas**

Ampliar el proyecto existente en una rama independiente, sin modificar su versión evaluada mientras se experimenta. Trabajar en un entorno local, con datos de ejemplo y servicios separados. El primer flujo automatiza un registro de eventos simulados; el segundo usa un modelo local para responder preguntas sobre productos, disponibilidad, condiciones de compra y el uso general de la aplicación.

La interfaz React se comunica con la API de Feria Andina, y la API con n8n. El asistente consulta únicamente una fuente de información de demostración de solo lectura. La aplicación conserva las validaciones y permisos en el servidor. No tiene acceso a claves, pedidos privados ni operaciones de escritura. Si el modelo no conoce la respuesta o el servicio no está disponible, se muestra un aviso claro y una opción de atención manual. No habrá pagos reales, despliegue público ni datos de clientes en esta etapa.

La evidencia incluirá archivos de configuración de ejemplo, un README, los workflows exportados sin credenciales ni datos de ejecución privados, resultados de pruebas y una grabación corta de la demo. El proyecto quedará accesible para revisión sin publicar claves ni información personal.

## Cronograma

| Semana | Período | Actividad y evidencia |
|---|---|---|
| 1 | 21–27 dic. | Fundamentos de Docker Compose y n8n; configurar un entorno local, registrar versiones y ejecutar un primer flujo de prueba. |
| 2 | 28 dic.–3 ene. | Construir un webhook con validación de entradas y una integración HTTP con una API de prueba. Guardar ejemplos ficticios de entrada y salida. |
| 3 | 4–10 ene. | Implementar el procesamiento de eventos de pedido simulado, registro de resumen, control de duplicados y manejo de errores. |
| 4 | 11–17 ene. | Ejecutar las cinco pruebas del primer objetivo, documentar instalación y exportar el flujo. Revisar qué funcionó y qué debo mejorar. |
| 5 | 18–24 ene. | Preparar el modelo de lenguaje local y una base de preguntas frecuentes de Feria Andina; comprobar respuestas con ejemplos. |
| 6 | 25–31 ene. | Conectar el flujo de IA con una API de consulta de solo lectura y programar respuestas de respaldo para información insuficiente o errores. |
| 7 | 1–7 feb. | Integrar el asistente en la interfaz web, comprobar consultas válidas, casos fuera de alcance y restricciones de datos. |
| 8 | 8–14 feb. | Ejecutar la matriz de 12 consultas, corregir fallos, verificar las pruebas existentes y grabar la demo. Publicar evidencia y conclusiones. |

## Hábitos

- **Bloques fijos previstos:** todos los días, de 19:00 a 21:00 (hora argentina). Disponibilidad: 2 horas por día, hasta 14 horas semanales. El horario concreto se propone para empezar y puede ajustarse si cambia mi disponibilidad.
- **Lunes a sábado:** 20 minutos de lectura de documentación oficial y recuperación de conocimientos sin mirar apuntes, 90 minutos de práctica, y 10 minutos para registrar resultados, errores y próximos pasos.
- **Domingo:** usar el bloque para revisión semanal, recuperar una tarea o descansar si ya alcanzé el objetivo. Comprobar horas efectivamente dedicadas, pruebas realizadas, commits y bloqueos; actualizar el plan de la semana siguiente.
- **Límite de WIP personal:** un objetivo activo a la vez. Completar la automatización antes de abrir el objetivo del asistente. No iniciar otro curso o tecnología durante el bloque.
- **Si me atraso una semana:** identificar la causa, reducir tareas accesorias y recuperar lo prioritario en el siguiente bloque disponible. Si no alcanza, recortar alcance sin omitir las pruebas y documentar cualquier cambio de plazo. No compensar con maratones ni abandonar el plan.
- **IA como tutora:** intentar cada ejercicio por mi cuenta, pedir pistas en vez de soluciones completas, verificar sugerencias en documentación oficial y explicar de memoria el resultado antes de integrarlo.

## Lista de espera

- Profundizar C++ y arquitectura de software.
- Agentes de voz y automatización de atención por canales externos.
- Integraciones de pago con QR en entornos de prueba y, posteriormente, evaluar requisitos de seguridad y privacidad antes de cualquier uso real.
- Infraestructura de producción, escalado, observabilidad e integración con sistemas industriales/PLC.
- Visión por computadora como proyecto independiente, empezando con datos sintéticos y sin tratar información de personas ni vehículos reales.

## Cómo se elaboró este plan

La IA realizó cinco preguntas antes de recomendar el plan: rol deseado, conocimientos actuales, habilidades a fortalecer, disponibilidad y proyecto de práctica. Elegí Full Stack Junior con especialización en IA y automatización, declaré experiencia previa en C++, Java, Python, Django, SQLite y PostgreSQL, prioricé n8n, agentes y APIs, indiqué disponibilidad de dos horas diarias y elegí ampliar Feria Andina. Se priorizaron dos objetivos conectados y se dejaron los demás intereses en espera. La aplicación de este plan comienza después de su publicación; los resultados anteriores pertenecen al curso, no a estas ocho semanas.
