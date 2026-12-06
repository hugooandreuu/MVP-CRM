# MVP-CRM · El día de la clínica

Prototipo de diseño de un panel de recepción para clínicas dentales y estéticas: quién está en consulta, qué viene después con cada trabajador y qué seguimiento por WhatsApp está pendiente.

**Todo son datos de ejemplo. No envía ningún mensaje ni guarda datos de nadie.**

## Ramas

| Rama | Qué es |
|---|---|
| `main` | El panel (`index.html`), el encargo (`BRIEF.md`) y el material de partida (`referencia/`) |
| `neon` | Rama de trabajo del panel; lo que se da por bueno pasa a `main` |
| `gh-pages` | Vista previa publicada |

## Cómo verlo

Es un único `index.html`: se abre en el navegador, sin instalar nada (la tipografía se carga de Google Fonts). Vista previa: https://hugooandreuu.github.io/MVP-CRM/

## El panel: «Panel de llegadas»

Dos pantallas, con la misma cabecera y el mismo reloj:

**Hoy** (lo que pasa ahora)

- **Un tablero de filas**, como el de una estación: hora, paciente, tratamiento, con quién y estado. El día entero se lee de un vistazo.
- **Quien está en consulta crece en su sitio**: nombre grande, barra de avance (un tramo cada 5 minutos) con lo que queda, y su aviso (por ejemplo, un presupuesto sin respuesta) con el botón para verlo.
- **Si no hay nadie en consulta**, una línea marca la hora en su sitio dentro del día.
- **El diagrama del día** va en la cabecera: un carril por trabajador y un tramo por cita, con la aguja de la hora cruzándolos.
- **«Reproducir el día»** hace avanzar la hora sola, de 9:00 al final de la última cita, en unos 20 segundos; al pasar el ratón por una cita se enciende su tramo en el diagrama.
- **El tablero se mueve como uno de estación** solo cuando se toca algo: las filas caen en cascada al cambiar de trabajador o de pantalla. La tecla «Sonido» (apagada de serie) añade el clic de las paletas.
- **El filtro por trabajador es la cabecera del tablero**, con las citas que le quedan a cada uno; al elegir uno, sus filas se hacen más grandes.
- **El pendiente de WhatsApp** va en la columna derecha: quién ha contestado y espera respuesta, y tres cifras que llevan a «Seguimiento».

**Seguimiento** (todo lo que está pendiente por WhatsApp)

- **La lista completa**, agrupada por lo que toca hacer: han contestado y esperan respuesta, por escribir, escritos sin respuesta todavía, han pedido cita esta semana y no se les escribe más.
- **La conversación del paciente elegido** queda fija al lado, como un registro: quién escribió, cuándo y qué. Desde ahí se marca como citada o se envía el borrador (simulado).
- **Los pasos de cada paciente** (aviso, un único recordatorio y respuesta) se ven en tres casillas en su fila y, con nombre, en su conversación.
- **El resultado de la semana** va arriba, contado sobre la propia lista, con una casilla por aviso enviado.

En las dos: las filas se reparten la altura de la pantalla, en un monitor grande todo crece en proporción y en móvil la conversación se abre como una hoja.

Enlaces directos para enseñarlo: `?hora=11:20` (una hora concreta), `?w=ruiz`, `?w=salas`, `?w=hig` (un trabajador) y `?vista=seguimiento` (la segunda pantalla).
