# Encargo · panel "El día de la clínica"

## Qué es
Un prototipo de diseño (una página, datos de ejemplo, no envía nada) de un panel para la recepción de una clínica dental o estética. Enseña tres cosas: quién está en consulta ahora, qué viene después con cada trabajador y qué seguimiento por WhatsApp espera a una persona.

## Para quién y dónde se ve
Se enseña en persona a la dueña de una clínica, en un portátil o una tablet, en menos de un minuto. Tiene que ser **muy visible** (se entiende a dos metros) y **muy premium** (parece un producto caro hecho para su clínica).

## De dónde venimos
Dos diseños descartados:
1. Uno de plantilla: verde pino, naranja, tarjetas y píldoras. Rancio.
2. Uno austero (`referencia/prototipo-descartado.html`): lámina blanca, líneas finas, letra pequeña, gris sobre blanco. Sin presencia. **Su aspecto no vale; su lógica, sus datos y sus textos sí.**

Después, tres bocetos estáticos del mismo momento del día (`referencia/tres-direcciones.html`, capturas en `referencia/direccion-*.png`):
- **A · Noche:** oscuro, con luz y profundidad; el paciente en consulta en grande, con barra de progreso de la cita.
- **B · Boutique:** claro y cálido, letra con serifa en nombres y cifras, el paciente actual en un bloque granate que sobresale.
- **C · Tablero:** una columna por trabajador con su color y su estado ("en consulta con…", "libre hasta las 11:00").

## El encargo
**Fusionar lo mejor de los tres en un panel que funcione de verdad** (no un boceto estático). Cada versión decide qué coge de cada uno y lo defiende.

## Lo que tiene que hacer (igual que el prototipo descartado)
- Ver el día de todo el equipo o de un solo trabajador (Dra. Ruiz, Dr. Salas, Higiene).
- Destacar a quien está en consulta ahora, con su aviso si lo tiene ("tiene un presupuesto sin respuesta desde octubre") y el botón "Ver el presupuesto".
- Mando de demostración para mover la hora del día (de 9:00 a 20:00) y ver avanzar la jornada. Sin mover nada, enseña la hora real; fuera de horario arranca a las 10:40.
- Nombre de la clínica editable (lo usan los mensajes).
- Pendiente de WhatsApp: respuestas que esperan a una persona, presupuestos sin respuesta y pacientes que llevan más de 6 meses sin venir. Al abrir uno se ve la conversación o el borrador.
- "Marcar como citada", "Enviar mensaje" (simulado) y "Probar en mi WhatsApp" (abre `wa.me` con el texto; el contacto lo elige quien pulsa).
- Funciona en ordenador (1440), tablet (1024) y móvil (390).

## Reglas que no se tocan
- Rótulo visible "Datos de ejemplo"; "Paciente de ejemplo" en cada conversación; "Borrador de ejemplo"; y al enviar, "Simulación: no se ha enviado ningún mensaje".
- Los mensajes no nombran tratamientos y acaban con "Si prefieres que no te escribamos, responde BAJA."
- Solo se escribe a pacientes con el permiso de seguimiento por WhatsApp registrado; los que no lo tienen se cuentan aparte y no se les escribe.
- Como mucho, un único recordatorio si no contestan.
- Quien no vino a su cita nunca aparece "en consulta".
- Los datos (pacientes, horas, textos) se reutilizan tal cual del prototipo descartado.

## Entrega
- `index.html` en la raíz: HTML, CSS y JavaScript sin librerías ni compilación. Se abre con doble clic.
- Tipografías: se pueden incluir en `fonts/` (licencia abierta).
- Foco de teclado visible, respeta "reducir movimiento", sin errores en consola y sin desplazamiento horizontal.
- El movimiento responde a una acción (abrir, elegir, mover la hora, marcar). Nada decorativo en bucle.
