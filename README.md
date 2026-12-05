# MVP-CRM · El día de la clínica

Prototipo de diseño de un panel de recepción para clínicas dentales y estéticas: quién está en consulta, qué viene después con cada trabajador y qué seguimiento por WhatsApp está pendiente.

**Todo son datos de ejemplo. No envía ningún mensaje ni guarda datos de nadie.**

## Ramas

| Rama | Qué es |
|---|---|
| `main` | El encargo (`BRIEF.md`) y el material de partida (`referencia/`) |
| `neon` | **Versión de trabajo:** «Panel de llegadas», oscuro, con lenguaje de tablero de estación |
| `claude` | Versión «Tres sillones», descartada |
| `gh-pages` | Vista previa publicada |

## Cómo verlo

Es un único `index.html`: se abre en el navegador, sin instalar nada (la tipografía se carga de Google Fonts). Vista previa: https://hugooandreuu.github.io/MVP-CRM/

## Esta rama: «Panel de llegadas»

- **Un tablero de filas**, como el de una estación: hora, paciente, tratamiento, con quién y estado. El día entero se lee de un vistazo.
- **Quien está en consulta crece en su sitio**: nombre grande, barra de avance con lo que lleva y lo que queda, y su aviso (por ejemplo, un presupuesto sin respuesta) con el botón para verlo.
- **Las filas se reparten la altura de la pantalla.** Si el día no cabe (portátil bajo, tablet), el tablero se coloca solo en lo que pasa ahora.
- **En un monitor grande todo el panel crece en proporción**, para leerlo desde lejos.
- **El filtro por trabajador es la cabecera del tablero**; al elegir uno, sus filas se hacen más grandes.
- **El pendiente de WhatsApp** va en la columna derecha con el mismo lenguaje de filas; el resultado de la semana cierra la columna.
- El reloj y las cifras son paletas que saltan solo cuando cambia su dato.

Enlaces directos para enseñarlo: `?hora=11:20` (una hora concreta) y `?w=ruiz`, `?w=salas`, `?w=hig` (un trabajador).
