# QA profesional — formulario Fase 1

> **Estado vigente (29 de noviembre de 2026):** el formulario y Turnstile fueron retirados de la iteración local por decisión del usuario. La landing local ofrece WhatsApp como único canal de contacto. Los resultados históricos de abajo describen la versión anterior del formulario; no son un QA de la interfaz actual. GitHub Pages y producción no se actualizaron en esta tarea.

**Fecha:** 15 de noviembre de 2026. **Entorno:** servidor local y configuración de Cloudflare, rama `feat/formulario-privacidad-turnstile-fase1`. **Estado global:** PASS para publicar el código preparado en GitHub Pages, con el formulario deshabilitado. La prueba del widget real en el servidor de producción queda pendiente del despliegue de esa versión.

## Resultado por área

| Área | Estado | Evidencia |
|---|---|---|
| Integridad y marca | PASS | Diff limitado a formulario en los tres HTML, estilos del formulario y lógica necesaria. Portada, navegación, WhatsApp, secciones y metadatos conservados. Capturas locales de escritorio 1440 px y móvil 390 px: mismo degradado, columnas, paleta y tipografía. |
| Empresa obligatoria | PASS | `required`, máximo 100, `autocomplete=organization`, rechazo de tres espacios y error anunciado; valor válido elimina el error. |
| Contacto | PASS | Un texto no válido muestra error; `+59179391508` lo elimina. Correo validado por patrón de frontend; la validación del servidor queda pendiente. |
| Consentimiento y privacidad | PASS para interfaz | Checkbox no premarcado, etiqueta asociada y panel de información expandible. Probado abierto en inglés y traducido a español sin perder el estado. El texto indica que la política completa espera aprobación. |
| Idiomas | PASS | Generación ES/EN/PT-BR sin errores; cambio ES → EN → PT-BR → ES preservó el valor de Empresa y tradujo el error activo. Con el widget de prueba, ES → EN → PT-BR conservó Empresa, el panel de privacidad abierto y el botón deshabilitado; consola sin errores. |
| Responsive | PASS | 27 combinaciones iniciales: 360, 390, 430, 600, 768, 900, 1024, 1440 y 1920 px por tres idiomas. Nueva comprobación con Turnstile local a 360, 390, 768 y 1440 px: sin desbordamiento; botón siempre deshabilitado. |
| Sintaxis y recursos | PASS | `node --check` en `main.js` y `language-init.js`; seis HTML locales y de rama con campos, nodos y rutas correctos; `git diff --check` sin errores. Consola del navegador local sin errores. |
| Seguridad frontend | PASS limitado | Sin acción de envío, sin petición al CRM, sin Secret Key ni otros secretos en los archivos cambiados; datos del formulario no se guardan en `localStorage`. Honeypot fuera de foco y árbol accesible. |
| Cloudflare Turnstile | PASS configuración y local / NOT TESTED en producción | La Site Key oficial de prueba se completó en `127.0.0.1` y el botón siguió deshabilitado. En el panel de Cloudflare, el widget `IMPULSO365-Contacto` tiene `impulso365.dev` autorizado y modo Managed. Cloudflare incluye subdominios bajo ese hostname. La clave real solo se inicia en el dominio oficial; GitHub Pages muestra estado de vista previa. El widget real se probará tras desplegar esta versión en producción. |
| Política pública | BLOCKED | Borrador ES/EN/PT-BR privado; faltan identidad legal, contacto de privacidad, retención, proveedores, transferencias, fundamentos y vigencia aprobados. |
| Envío/CRM/backend | NOT TESTED | Fuera de Fase 1. Botón deshabilitado y `submit` cancelado; Siteverify, endpoint y rate limiting son Fase 2. |
| Lighthouse, Core Web Vitals, lector de pantalla y otros navegadores | NOT TESTED | No hay mediciones comparables ni auditoría asistiva completa en este entorno. No se afirma WCAG 2.2 AA integral. |

## Matriz de aceptación

| Indicador | Peso | Estado |
|---|---:|---|
| Integridad funcional y regresiones | 30 % | PASS local |
| Seguridad y privacidad | 25 % | PASS para código preparado y formulario sin envío; política legal y backend pendientes para activar envíos |
| Fidelidad de marca y responsive | 20 % | PASS local |
| Accesibilidad y UX | 15 % | PASS en estructura; lector de pantalla NOT TESTED |
| Calidad y rendimiento | 10 % | PASS en sintaxis; Lighthouse y Core Web Vitals NOT TESTED |

El formulario sigue sin envío. Este QA autoriza subir el código preparado a GitHub Pages; no autoriza activar el formulario ni publicar la política legal incompleta. No se asigna una puntuación de 95/100 a un flujo que todavía no recibe solicitudes.

## Riesgos y siguiente paso

El 16 de noviembre de 2026 se combinó el PR #2 (`896af59`) y el despliegue automático a `impulso365.dev` finalizó correctamente. El 16 de noviembre se diagnosticó que el HTML seguía apuntando a `main.js?v=20261112-i18n2`, aunque el comportamiento de Turnstile se había actualizado después. La referencia versionada del script se actualizó a `20261116-turnstile`.

## Actualización de privacidad y producción — 16 de noviembre de 2026

- PR #4 (`9d989b7`) combinado en `main`; GitHub Actions informó éxito para despliegue automático de producción. La publicación de GitHub Pages también terminó y ambas se verificaron.
- El panel pasó a llamarse «Información sobre privacidad y seguridad» y comunica que el formulario aún no recibe ni almacena solicitudes, y que se publicará la política completa antes de habilitarlo.
- El widget Managed real se cargó y mostró verificación completada en `impulso365.dev`. Esto confirma el flujo visual del navegador; **no confirma la validación server-side mediante Siteverify**.
- **Pendiente principal:** crear/configurar la API receptora dentro del CRM y conectarla al formulario de forma segura. También quedan pendientes Siteverify en servidor, aprobación de la política legal y QA end-to-end antes de habilitar el envío.
- El botón siguió deshabilitado; no se transmitieron ni almacenaron solicitudes de contacto.

## QA de la iteración local sin formulario — 29 de noviembre de 2026

**Resultado:** PASS para la versión local en el alcance de esta iteración. No se modificaron GitHub Pages ni producción.

| Área | Estado | Evidencia |
|---|---|---|
| Contacto | PASS | La sección final solo ofrece el botón de WhatsApp. Se revisaron portada, cierre de Servicios y contacto; los CTA apuntan a `https://wa.me/59179391508`. |
| Formulario y protección | PASS | Las tres páginas (ES/EN/PT-BR) ya no contienen formulario, Turnstile, consentimiento ni avisos del flujo anterior. No quedan referencias a `#formulario` ni estilos o lógica asociados en los archivos activos. |
| Idiomas | PASS | Generación de EN y PT-BR completada. Se corrigió una etiqueta del botón de contacto que quedaba en español; los tres idiomas muestran la llamada a WhatsApp en su idioma. |
| Navegación y enlaces locales | PASS | IDs únicos, anclas internas resueltas y rutas/recursos locales presentes en las tres páginas. |
| Responsive y presentación | PASS local limitado | Revisión visual en navegador local a un ancho móvil de aproximadamente 424 px. Se ajustó el botón para mantener legible su etiqueta en una sola línea. No se ejecutó una matriz completa de anchos ni prueba de escritorio en esta iteración. |
| Sintaxis | PASS | `node --check` para `main.js` y `language-init.js`; parser de HTML, generador de idiomas y balance de bloques CSS verificados. |
| Seguridad del flujo | PASS | No hay captura ni envío de datos de contacto en la interfaz local. Los CTA únicamente abren el enlace oficial de WhatsApp en una pestaña nueva con `noopener noreferrer`. El destino no se abrió durante QA. |
| Auditorías avanzadas | NOT TESTED | Lighthouse/Core Web Vitals, lector de pantalla, navegador adicional y revisión legal integral. |

El informe anterior conserva los resultados históricos del formulario. El alcance vigente es contacto únicamente por WhatsApp; volver a incorporar un formulario requiere una decisión nueva y una integración receptora aprobada.
