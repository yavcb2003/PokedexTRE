# Pokédex · Pokémon TRE

Una Pokédex web para el hackrom **Pokémon TRE**. Tiene los datos de la versión modificada (estadísticas, tipos, habilidades, evoluciones, dónde conseguir cada Pokémon), los objetos y MTs, y las misiones del juego.

**[Abrir la Pokédex](https://yavcb2003.github.io/PokedexTRE/)**

![Captura de la Pokédex](docs/captura.png)

## Qué tiene

- **Pokédex**: búsqueda por nombre, número o tipo, filtros por generación, forma, tipo y método de evolución, y orden configurable.
- **Ficha** de cada Pokémon: sprite (también shiny), tipos, habilidades (con la oculta), estadísticas del hackrom comparadas con las oficiales, evoluciones, cómo se obtiene, notas y objetos relacionados.
- **Comparativa**: dos Pokémon lado a lado.
- **Misiones**: guía de cada misión por región, con los entrenadores y sus equipos. Puedes marcar las que ya has hecho.
- **Objetos**: objetos y MTs con su efecto.
- **Modo sin spoilers**: los sprites de los Pokémon que todavía no has registrado salen borrosos hasta que los marcas.
- **Modo debug**: para editar los datos desde la propia web y exportarlos (`pokedex.json`, `objetos.json`, `misiones.json`) o guardarlos directamente en la carpeta.

Tus registros, misiones completadas y ajustes se guardan en el navegador (localStorage).

## Uso en local

No hace falta instalar nada: abre `index.html` en el navegador. Los datos ya van incluidos en la página.

## Estructura

```
index.html       la Pokédex (HTML, CSS, JS y datos)
pokedex.json     datos de los Pokémon
objetos.json     objetos y MTs
misiones.json    misiones
sprites/         sprites de los Pokémon (normales y shiny)
objetos/         iconos de los objetos
mapas/           mapas de las regiones
```

## Licencia

El código está bajo licencia [MIT](LICENSE). Pokémon, sus nombres y sprites son © Nintendo / Game Freak / The Pokémon Company. Este es un proyecto de fans sin ánimo de lucro.
