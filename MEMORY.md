# MEMORY.md — Diario de Estudio

Memoria entre sesiones. Máximo ~50 líneas: resume o elimina lo que ya no aporte.

## Estado actual

- v1.6: sesiones (registrar/editar/borrar), racha y mejor racha, minutos de la semana,
  días del mes, mapa de calor de 12 semanas y lista. Datos en localStorage; todo se
  calcula desde las fechas guardadas. Spec 001 implementada.
- Modo oscuro: botón en la cabecera, preferencia en `diarioDeEstudio.tema`; sin
  preferencia guardada se sigue la del sistema.
- Spec 002 (objetivo semanal) en `specs/002-objetivo-semanal/spec.md`, borrador v1.1
  pendiente de aprobación.

## Decisiones (y por qué)

- Sin backend ni dependencias: cualquiera debe poder abrirlo con doble clic.
- Fecha editable en el formulario: permite registrar días pasados y ver crecer la racha.
- Racha, mejor racha, minutos de la semana y días del mes se calculan (no se guardan):
  un valor guardado podría quedar desincronizado con los datos reales.
- "Esta semana" empieza en lunes (ISO 8601, convención española), calculado en local.
- Fechas futuras no cuentan en ninguna métrica. No se impiden guardarlas.
- Límite de 1440 min (24 h) por sesión: `max="1440"` en el input y `MAX_MINUTOS_SESION`
  al guardar. Sesiones gigantes ya guardadas no se tocan.
- Mapa de calor: lógica pura en `logic-heatmap.js` + `logic-dates.js` (inglés, puente
  CommonJS para `node --test`); `app.js` solo pinta. Niveles fijos `nivel-0`…`nivel-4`;
  bordes 25/50/75 % al nivel superior; ventana de 12 semanas desde el lunes de hace 11;
  futuros visibles, vacíos y sin tooltip.
- Modo oscuro: tema en `<html data-tema="oscuro">`, colores solo como variables en
  `styles.css` (la rampa del mapa se apaga de noche, mismo orden); `color-scheme` para
  los controles nativos. Script mínimo en `<head>` para aplicar el tema antes de pintar
  y evitar el destello claro; la lógica completa vive en `app.js`.
- Días del mes: días distintos del mes en curso con ≥1 sesión; se calculan por el mismo
  motivo que la racha. Filtro por texto "AAAA-MM-DD", sin funciones de fecha nuevas.
- Edición y borrado: editar reutiliza el formulario y conserva `id`/`creadoEn`; borrar
  pide confirmación. Tras cada cambio se recalculan todas las métricas y el mapa.
- Lista de sesiones: duración y acciones en una fila dentro de una columna derecha fija;
  el tiempo ocupa un ancho reservado y alineado a la derecha (evita descuadres).
- Diseño "cuaderno": papel cuadriculado, hojas, tinta de bolígrafo y subrayador amarillo;
  Georgia + system-ui, sin fuentes externas ni degradados decorativos.
- Deuda: `app.js` sigue en español (constitución nº 6 manda inglés); se refactoriza sin
  cambiar comportamiento en una tarea aparte.

## Aprendizajes y errores a evitar

- Skills de OpenCode: el archivo DEBE llamarse `SKILL.md` (mayúsculas) en su propio
  directorio; `skill.md` no se detecta.
- Formato horario unificado (`formatearMinutos()`): único formato válido para mostrar
  minutos; cualquier sitio nuevo que pinte minutos debe reutilizarla.
- Frontmatter de agentes (`.opencode/agents/*.md`): `resource` y `effect` alineadas bajo
  `action`; si no, YAML inválido y el agente se descarta en silencio (`/reload`).
- Contraste racha actual → mejor racha: la actual puede ser 0 y la mejor 3. Probar ambos
  con huecos de un día.
- La racha cuenta el día una vez; los minutos suman todas las sesiones del día.
- `button:hover` genérico pinta fondo azul: todo botón con fondo propio debe declarar
  `background` en su `:hover`.

## Próximos pasos

- Aprobar la spec 002 (objetivo semanal) y planificarla.
