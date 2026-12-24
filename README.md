# Una en la luna

Juego de fiesta en español: sale una pregunta y gana quien da la respuesta válida menos común.

- Todo el juego está en `index.html`. No necesita servidor ni instalación.
- Se juega por turnos en un móvil o en salas con código, cada uno con el suyo.
- Las salas usan servidores MQTT públicos (EMQX y HiveMQ): no escribáis datos privados.
- Las preguntas están en `index.html`, en los bloques `datos` (de más a menos común) y `extra` (respuestas añadidas).
- Lo que no está en las listas se comprueba al momento en Wikipedia en español y, si es una marca, en su web (leída con r.jina.ai). Lo que no tiene que ver vale 0.

Jugar: https://garimazas.github.io/Una-en-la-luna-/
