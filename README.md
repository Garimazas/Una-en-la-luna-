# Una en la luna

Juego de fiesta en español: sale una pregunta y gana quien da la respuesta válida menos común.

- El juego está en `index.html` y el diccionario de asturiano en `asturiano.txt`. No necesita servidor propio ni instalación.
- Se juega por turnos en un móvil o en salas con código, cada uno con el suyo.
- Las salas usan servidores MQTT públicos (EMQX y HiveMQ): no escribáis datos privados.
- Las preguntas están en `index.html`, en los bloques `datos` (de más a menos común) y `extra` (respuestas añadidas).
- Lo que no está en las listas se comprueba al momento en Wikipedia, el Wikcionario, la Pokédex (PokéAPI), el diccionario de asturiano o, si es una marca, su web (leída con r.jina.ai). No hay votaciones: lo que no tiene que ver vale 0.
- `asturiano.txt` sale de los datos de [Apertium](https://github.com/apertium/apertium-spa-ast) y se distribuye con su licencia, la GPL (`LICENCIA-asturiano.txt`).

Jugar: https://garimazas.github.io/Una-en-la-luna-/
