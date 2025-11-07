# Pokémon MCP Server — Live PokeAPI (Gen 1–3 friendly)

Nelson Escalante - 22046

<a href="https://glama.ai/mcp/servers/@EscasanN/MCP_Pokemon">
  <img width="380" height="200" src="https://glama.ai/mcp/servers/@EscasanN/MCP_Pokemon/badge" alt="Pokémon Server MCP server" />
</a>

# Descripcion

Servidor MCP que consulta PokeAPI.

## Requisitos
- Node.js 18+
- npm

## Instalar y ejecutar
```bash
npm install
npm run build
npm start
```
Debe de salir: `[pokemon-mcp-server] Ready on stdio (PokeAPI live).`

## Herramientas disponibles
- `search_names` — búsqueda difusa/substring en Pokémon y movimientos.
- `get_pokemon` — ficha (tipos, base stats, habilidades).
- `get_learnset` — learnset con filtros `version_group` y `method` (`level|machine|tutor|egg|all`).
- `get_evolutions` — cadena/grafo de evoluciones desde species -> evolution_chain.
- `type_matchup` — multiplicador ofensivo entre tipos (usa relaciones de PokeAPI).
- `calc_stats` — cálculo final dado nivel, IV/EV y naturaleza.
- `validate_moveset` — legalidad de movimientos por `version_group`.
- `suggest_moveset` — sugerencia heurística basada en STAB/coverage (consulta tipos de los movimientos).
- `team_analysis` — sinergias/weak/resist/immune para un equipo (consulta tipos en PokeAPI y tabla de tipos).

## Notas
- Hay caché en memoria para evitar llamadas repetidas.