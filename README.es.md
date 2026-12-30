# Oráculo Pokémon

[English](README.md) · **Español**

*¿Qué dice tu selección de Pokémon sobre ti?*

Un generador pequeño para el género de los subreddits de Pokémon: eliges tu Pokémon favorito de cada tipo de Kanto y el oráculo te devuelve un perfil de personalidad.

- **Determinista y sin IA al ejecutarse.** La misma selección da siempre el mismo resultado. Es lo que permite compartirlo y discutirlo ("a mí me salió esto").
- **Solo Kanto, con el tipado de la primera generación:** 151 Pokémon y 15 tipos (sin Hada ni Acero).
- **Sin backend ni cuentas.** El objetivo es un único HTML estático.

> No es un test psicológico validado. Es un juego: usa vocabulario de personalidad para dar un texto reconocible, al estilo de un horóscopo.

## Cómo funciona

Cada uno de los 15 tipos es un eje de personalidad con dos polos (Agua = sensibilidad, Fuego = intensidad…). Cada Pokémon ocupa un punto de esa escala, con un texto propio. Tus 15 elecciones dan un perfil, un arquetipo y unas tensiones entre elecciones contradictorias. Los Pokémon más raros pesan más que los más populares, y los de doble tipo aportan también a su segundo eje.

El detalle completo está en [`docs/`](docs/), empezando por [Diseño del Oráculo Pokémon](docs/Dise%C3%B1o%20del%20Or%C3%A1culo%20Pok%C3%A9mon.md).

## Estado

Se puede jugar. **Pruébalo: https://rafafields.github.io/pokemon-oracle/** (en inglés por defecto, con selector de español).

Te da un arquetipo, las tres entradas que más dicen de ti, tus contradicciones y una de 95 clases de entrenador con su rareza. El resultado se comparte como enlace o como imagen.

Queda abierto: la revisión humana completa de los textos, la revisión del inglés por un nativo y calibrar con selecciones reales (las rarezas salen de selecciones simuladas).

### Dónde se ha usado IA

El resultado lo calcula un algoritmo normal en tu navegador, sin IA. La IA sí ayudó a hacer el proyecto: los textos y su traducción al inglés son borradores de IA, y los 95 sprites de entrenador se hicieron con un modelo de imagen y se eligieron a mano.

## Qué hay en el repositorio

- `web/`: la página (`template.html` es la fuente; `index.html` se genera con `npm run web`).
- `src/`: el motor y las clases de entrenador, funciones puras sin dependencias que funcionan igual en Node y en el navegador.
- `data/`: ejes, Pokémon, catálogo, polos, tensiones y traducciones en JSON. Se generan desde `docs/` con `npm run data` (necesita Python 3).
- `sim/`: simula miles de selecciones al azar para revisar el reparto de resultados. `npm run sim` (necesita Node 18 o superior).

## Documentación

Todo está en español.

| Documento | Contenido |
|---|---|
| [Diseño](docs/Dise%C3%B1o%20del%20Or%C3%A1culo%20Pok%C3%A9mon.md) | Idea, modelo, riesgos y alcance |
| [Decisiones de diseño](docs/Decisiones%20de%20dise%C3%B1o.md) | Las seis decisiones y su razonamiento |
| [Ejes de personalidad](docs/Ejes%20de%20personalidad.md) | Los 15 ejes y sus polos |
| [Motor de perfil](docs/Motor%20de%20perfil%20y%20reglas%20de%20tensi%C3%B3n.md) | Cálculo del perfil, arquetipos y tensiones |
| [Guía de voz](docs/Gu%C3%ADa%20de%20voz%20y%20estructura%20del%20cat%C3%A1logo.md) | Cómo se escriben las entradas |

## Aviso y atribuciones

Proyecto de fans, sin ánimo de lucro y sin relación con Nintendo, Game Freak ni The Pokémon Company. Pokémon y los nombres de los Pokémon son marcas de sus propietarios: © Nintendo / Creatures Inc. / GAME FREAK inc.

Las imágenes de los Pokémon no se incluyen en el repositorio: la página las carga desde [PokeAPI/sprites](https://github.com/PokeAPI/sprites) (proyecto [PokeAPI](https://pokeapi.co)) y pertenecen a sus propietarios.
