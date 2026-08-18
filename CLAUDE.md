# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

OverlodsWars is a single-player RPG whose core gameplay is a collectible card game (Yu-Gi-Oh-style
battles) layered under an RPG structure. The project is in early scaffolding: no game engine,
programming language, art pipeline, or story content has been chosen yet. Do not assume a tech
stack (e.g. Unity, Godot, a specific language) unless it is evident from files actually present in
the repo — check before recommending build/run/test commands, since none exist yet.

## Repository layout

- `GameDesignDocuments/` — design docs (currently `Overview.md`, still empty).
- `CardDatabase.csv` — the card data table, semicolon-delimited. Columns defined so far:
  `Name;Category;Supertype;Type1;Effect;Power;Shields;`. No rows exist yet; when adding cards,
  match this schema and delimiter.
- `Code/` — intended location for the game's source code (currently empty).
- `Tools/` — intended location for auxiliary tooling (currently empty, e.g. future card-data
  import/export or build scripts).

## Working in this repo right now

Since `Code/` and `Tools/` are empty and no engine/language has been chosen, there are no
build/lint/test commands to run yet. When the user introduces a stack (engine, language, package
manager), update this file with the actual commands rather than guessing generic ones.
