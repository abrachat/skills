# Abrachat para agentes de código

Abrachat son asistentes de IA que atienden por WhatsApp, Instagram, Messenger y web, con un equipo humano detrás. Este repo le da a tu agente de código (Claude Code, Cursor, Codex) lo que necesita para trabajar sobre tu cuenta.

## Qué trae

- **Skill `abrachat-tools`**: cómo crear, probar y publicar una tool que conecta a tu asistente con una API (consultar stock, crear un pedido, buscar un turno).
- **Servidor MCP**: `https://ai.abrachat.com/mcp`. Se conecta con tu cuenta de Abrachat.

## Instalar

Sólo la skill, en cualquier agente:

```bash
npx skills add abrachat/skills
```

En Claude Code, la skill y el MCP juntos:

```bash
claude plugin marketplace add abrachat/skills
claude plugin install abrachat@abrachat
```

Sólo el MCP:

```bash
claude mcp add --transport http abrachat https://ai.abrachat.com/mcp
```

## Usar

Pedile a tu agente lo que querés que tu asistente pueda hacer y pasale la documentación de tu API. El agente escribe la tool, la prueba contra tu API y te la muestra antes de publicar.

## Más

- Guía: https://ai.abrachat.com/developers/tools
- Referencia de la API: https://ai.abrachat.com/developers
