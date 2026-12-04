# Desviaciones del estándar de TI

Cada fila: qué, por qué, quién lo decidió, fecha. TI decide en la revisión si las acepta.

**Contexto:** este repositorio es código HEREDADO que ya existía antes del estándar. Se sube tal cual para resguardarlo en `zubexdev` y como punto de partida de la RECONSTRUCCIÓN sobre la plantilla Zubex (Node + API, PostgreSQL, Entra ID, Docker). Esta versión **no es la definitiva** y no se promueve a producción como está.

| ID | Qué se desvía | Regla | Por qué | Quién lo decidió | Fecha |
|---|---|---|---|---|---|
| D-01 | El backend de correo es una **Edge Function de Supabase** (servicio gratuito en la nube), no un servicio en la VM de Zubex. Supabase custodia el secreto de la identidad que envía correo (hoy en `MAIL_MODE=mock`, sin envío real). | Guía de correos M5; R4 | La app completa vive en Supabase; no existe backend propio en la VM. Se resuelve en la reconstrucción (correo desde la API). | Javi | 10-nov-2026 |
| D-02 | La app usa Supabase (base de datos, autenticación, almacenamiento) en lugar de PostgreSQL en contenedor dentro de la VM. Se conserva Supabase solo como base de datos en la reconstrucción propuesta. | R4, R2 | Decisión de arquitectura anterior al estándar. | Javi | Anterior al 10-nov-2026 |
| D-03 | ~~Código en cuenta personal de GitHub.~~ **RESUELTA al subir este repositorio a `zubexdev/lab-quejas-clientes`.** El repositorio personal se archiva/elimina después de verificar la subida. | R1 | — | Javi | 10-nov-2026 / al subir |
| D-04 | ~~Cuentas locales de prueba y `login-pruebas.html`.~~ **RESUELTA el 4-dic-2026** (v1.22.0). Todos entran con Microsoft. | R7, R14 | — | Javi | 12-nov-2026 / 4-dic-2026 |
| D-05 | **El proyecto Supabase (nube gratuita, plan Free, fuera de la infraestructura de TI) contiene datos reales** de quejas de clientes (nivel 2). | Límite duro: sin datos reales fuera de la infraestructura de TI; R10 | La app ya está en uso con datos reales; se construyó antes del estándar. Este repositorio NO incluye datos, solo código y migraciones. TI decide el plazo y la forma de retirar los datos de Supabase y cargarlos en el PostgreSQL de la VM. | Javi (declarado a TI) | 4-dic-2026 |
| D-06 | Sin Docker ni `docker compose` en esta versión (sitio estático servido por hosting externo; no hay API en contenedor). | R2, R15, R16 | Código heredado; se resuelve al reconstruir sobre la plantilla. | Javi | 4-dic-2026 |
| D-07 | Autenticación con **Microsoft vía Supabase Auth** (proveedor Azure), no Entra ID OIDC validado en una API propia. El navegador habla directo con la base de datos; la seguridad depende de RLS y funciones SECURITY DEFINER, no de una API que valide identidad. | R7, R8, R9 | Arquitectura sin backend propio. Se resuelve al reconstruir con API en Node que valide el token de Entra ID. | Javi | 4-dic-2026 |
| D-08 | Migraciones en `supabase/migrations/` (no `db/migrations/`) y con objetos propios de Supabase (`auth.uid()`, `auth.users`, `storage.objects`, `pg_cron`, `vault`, `pg_net`). No corren en un PostgreSQL común. | R3, R4 | Heredado de Supabase. Se reescriben en la reconstrucción. | Javi | 4-dic-2026 |
| D-09 | Faltan `STANDARD_CHECKLIST.md`, `FORMULARIO_CAMBIO.md`, `package.json` con versiones exactas y el escaneo de dependencias (R13). El único código de terceros es Chart.js empaquetado en `assets/`. | R11, R13 | Se completan en la reconstrucción; el sitio no usa npm. | Javi | 4-dic-2026 |
| D-10 | La migración de la ronda 24 incluye como semilla 3 correos corporativos reales de destinatarios (a.calidad, g.tavera, auxcedis). Son datos nivel 1 (correos internos). | R10 | Configuración funcional pedida por el negocio; en la reconstrucción pasan a configuración en base de datos, no en el repositorio. | Javi | 4-dic-2026 |

Mitigaciones de D-01: el secreto solo existe como variable de entorno de la función (nunca en el repo ni en chats); la función solo responde a la base de datos (cabecera con llave interna), no recibe destinatarios ni texto de nadie; destinatarios validados contra dominios de Zubex; `MAIL_MODE=mock` prohibido con `APP_ENV=produccion`.

Nota sobre llaves: `assets/js/supabase-client.js` contiene la URL del proyecto y la llave **publicable** de Supabase. Es pública por diseño (solo puede lo que permiten RLS y permisos). Ninguna llave secreta ni de servicio está en el repositorio.
