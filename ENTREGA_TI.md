# Entrega a TI

> ESTADO: aplicación en producción en https://qc.zubex.biz (GitHub Pages + Supabase, con autorización de TI). Este documento resume el proyecto; las desviaciones están en `DESVIACIONES.md`.

## Proyecto
- Nombre y repositorio (`zubexdev/lab-...`): Quejas de Clientes — `zubexdev/lab-quejas-clientes`
- Versión a desplegar (hash **completo** del commit o tag): no aplica (no se despliega esta versión)
- Desarrollador(es) y responsable funcional: Felix Javier Leiva Trevino (j.leiva@zubex.com.mx) / responsable funcional POR CONFIRMAR
- Contacto del desarrollador ante incidentes: j.leiva@zubex.com.mx
- ¿Reconstruye una app que ya existía? no (es la misma app en producción): "Quejas de Clientes / ZX Procesos", hoy corre como sitio estático + Supabase (proyecto `Quejas-Clientes`), la mantiene Javi.
- ¿Lleva un contenedor Python además del de Node? no

## Qué hace la app
- Descripción: registro y seguimiento de quejas de clientes de Zubex: alta, dictamen de Calidad, recolección/CEDIS, envío de material a planta, cierre, bitácora, gráficas y reportes de tiempos. Avisos por correo en 4 eventos.
- Quién la usa y cuántas personas aproximadamente: empleados con correo corporativo (Calidad, Comercial, CEDIS, administración). Número POR CONFIRMAR.
- ¿Solo red interna, o debe verse desde Internet / por externos? Solo empleados; TI decide el alcance.

## Acceso y autenticación
- Método: hoy Microsoft vía Supabase Auth (desviación D-07). Se mantiene mientras TI autorice la arquitectura con Supabase.
- Roles que necesita la app: admin, calidad, comercial, cedis, gerente comercial (se mapearán a roles/grupos de Entra ID).

## Datos reales
- Nivel de datos: 2
- Qué datos reales se cargarán: quejas de clientes (folio, cliente, lote, defecto, dictamen, adjuntos), usuarios (nombre, correo corporativo). Hoy ya existen en Supabase (desviación D-05). **Este repositorio no contiene datos reales.**
- ¿Hay datos personales? sí (nombre y correo de empleados)
- Responsable de los datos que autoriza su uso en el piloto: POR CONFIRMAR (vacío: TI no monta nada con datos reales)

## Integraciones
- SAP u otro sistema interno: no aplica
- Correo saliente: sí, 4 avisos desde la plataforma (hoy modo simulado); el envío real lo definirá TI.

## Variables
- Variables que entrega TI: no aplica en esta versión; ninguna.
- Confirmo que no hay más variables que las de `.env.example`: sí

## Revisión
- `DESVIACIONES.md` actualizado: sí (D-01 a D-10)
- Compuerta 1 de `STANDARD_CHECKLIST.md`: no aplica a un sitio estático con Supabase (ver DESVIACIONES.md).
- Urgencia o fecha deseada: POR CONFIRMAR
