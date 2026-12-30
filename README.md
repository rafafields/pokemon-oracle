# Pokémon Oracle

**English** · [Español](README.es.md)

*What does your Pokémon selection say about you?*

A small generator for the genre you see on Pokémon subreddits: pick your favourite Pokémon of each Kanto type and the oracle returns a personality profile.

- **Deterministic, no AI at runtime.** The same selection always gives the same result, which is what makes it shareable and arguable ("this is what I got").
- **Kanto only, with first-generation typing:** 151 Pokémon and 15 types (no Fairy, no Steel).
- **No backend, no accounts.** The goal is a single static HTML file.

> This is not a validated psychological test. It is a game: it uses personality vocabulary to give a recognisable text, horoscope-style.

## How it works

Each of the 15 types is a personality axis with two poles (Water = sensitivity, Fire = intensity…). Each Pokémon sits at a point on that scale, with its own text. Your 15 picks produce a profile, an archetype and a few tensions between contradictory choices. Rarer picks weigh more than very popular ones, and dual-type Pokémon also contribute to their second axis.

The result never ties a text to a specific Pokémon, to keep the "magic".

The design documents live in [`docs/`](docs/) and are written in **Spanish**, starting with [Diseño del Oráculo Pokémon](docs/Dise%C3%B1o%20del%20Or%C3%A1culo%20Pok%C3%A9mon.md). The English version of the catalogue, pole phrases and tension texts is in [`docs/en/`](docs/en/).

## Status

Playable. **Try it: https://rafafields.github.io/pokemon-oracle/** (English by default, with a Spanish switch).

You get an archetype, the three entries that say the most about you, your contradictions and one of 95 trainer classes with its rarity. You can share the result as a link or as an image.

Still open: a full human review of the texts, a native review of the English, and calibration with real picks (the rarities come from simulated ones).

### Where AI was used

The result is calculated by a plain algorithm in your browser, with no AI. AI did help to make the project: the texts and their English translation are AI drafts, and the 95 trainer sprites were made with an image model and picked by hand.

## What's in the repository

- `web/`: the page (`template.html` is the source; `index.html` is generated with `npm run web`).
- `src/`: the engine and the trainer classes, pure functions with no dependencies that work the same in Node and in the browser.
- `data/`: axes, Pokémon, catalogue, poles, tensions and translations, as JSON. Generated from `docs/` with `npm run data` (needs Python 3).
- `sim/`: simulates thousands of random selections to check the spread of results. `npm run sim` (needs Node 18 or later).

## Documentation

The documents are in Spanish.

| Document | Content |
|---|---|
| [Design](docs/Dise%C3%B1o%20del%20Or%C3%A1culo%20Pok%C3%A9mon.md) | Idea, model, risks and scope |
| [Design decisions](docs/Decisiones%20de%20dise%C3%B1o.md) | The six decisions and their reasoning |
| [Personality axes](docs/Ejes%20de%20personalidad.md) | The 15 axes and their poles |
| [Engine](docs/Motor%20de%20perfil%20y%20reglas%20de%20tensi%C3%B3n.md) | Profile calculation, archetypes and tensions |
| [Voice guide](docs/Gu%C3%ADa%20de%20voz%20y%20estructura%20del%20cat%C3%A1logo.md) | How the entries are written |
| [English translations](docs/en/) | Catalogue, poles and tensions in English |

## Notice and credits

Fan project, non-profit and unaffiliated with Nintendo, Game Freak or The Pokémon Company. Pokémon and Pokémon character names are trademarks of their owners: © Nintendo / Creatures Inc. / GAME FREAK inc.

Pokémon images are not included in the repository: the page loads them from [PokeAPI/sprites](https://github.com/PokeAPI/sprites) (a [PokeAPI](https://pokeapi.co) project) and they belong to their owners. Icons are from [Pixelarticons](https://github.com/halfmage/pixelarticons) (MIT, see `web/icons.LICENSE.txt`).
