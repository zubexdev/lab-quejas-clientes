# Clasificación del proyecto

- Nombre del proyecto: Quejas de Clientes (ZX Procesos) — repositorio `zubexdev/lab-quejas-clientes`
- Responsable funcional (persona del negocio): POR CONFIRMAR (Calidad)
- Desarrollador(es): Felix Javier Leiva Trevino (j.leiva@zubex.com.mx)
- ¿Quién usará la app? (empleados con correo corporativo / empleados sin correo / externos): empleados con correo corporativo (@zubex.com.mx)
- Nivel de datos (0 ficticios, 1 internos, 2 sensibles): 2 (quejas de clientes: nombres de cliente, folios, lotes, adjuntos). El repositorio NO contiene datos reales; solo código.
- ¿Necesita datos de SAP u otro sistema interno? (sí/no, cuáles): no
- Modo de trabajo (Claude en el chat / Claude Code): Claude en el chat (Cowork)
- ¿La app es nueva o ya existe? (nueva / ya existe: cuál es, dónde corre hoy y quién la mantiene): YA EXISTE. Sitio estático (HTML/CSS/JS) + Supabase (base de datos, autenticación con Microsoft, almacenamiento, 2 Edge Functions). Corre en https://qc.zubex.biz (GitHub Pages desde la rama main de `zubexdev/lab-quejas-clientes`) con Supabase (proyecto `Quejas-Clientes`), con autorización de TI (mensaje del 8-dic-2026). La mantiene Javi.
- Puerto del host (APP_PORT): no aplica todavía (sin contenedor en esta versión)
- URL de producción: https://qc.zubex.biz
- Fecha de inicio: sep-2026 (versión actual 1.23.0)
