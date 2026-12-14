# Fieldform Sports

Fieldform Sports is a bilingual sports data and forecasting site. Browse match schedules, confirmed final scores, and pregame forecasts. League standings, lineups and head-to-head results are shown when available. Fieldform does not accept bets or link to sportsbooks; predictions do not guarantee results. The public MCP tools are read-only.

- [Official website: schedules, scores and forecasts](https://fieldform.top/)
- [ChatGPT app](https://chatgpt.com/plugins/plugin_asdk_app_6b0a738dff4c8191bc21a8078568f973)
- [Privacy](https://fieldform.top/privacy?lang=en)
- [Support](https://fieldform.top/chatgpt/support)
- [Terms and data usage](https://fieldform.top/chatgpt/terms)

## Verified forecast examples / Pronósticos comprobados

- [English: Three forecasts checked against their final scores](https://fieldform.top/en/predictions/verified-history/)
- [Español: Tres pronósticos comprobados con su resultado final](https://fieldform.top/es/predicciones/historial)

Both versions show the forecast recorded before each game alongside its final score. This selected sample (two correct picks and one miss) is not an overall accuracy rate.

Las dos versiones muestran el pronóstico registrado antes de cada partido y su marcador final. La muestra (dos aciertos y un fallo) no es una tasa general de aciertos.

## Connect

Transport: **Streamable HTTP**. Public tools do not require a Fieldform account or an API key.

```
https://fieldform.top/api/sports-mcp?client=registry
```

### Claude

Add a custom connector using the URL below. Availability and the number of custom connectors depend on your Claude plan. This repository is independent of Anthropic's curated directory.

```
https://fieldform.top/api/sports-mcp?client=claude
```

### Grok

In Grok's Connectors, select New Connector → Custom and use:

```
https://fieldform.top/api/sports-mcp?client=grok
```

Personal installation is separate from a public marketplace listing. Grok's general-chat marketplace distribution is currently announced as coming soon. Fieldform does not require purchasing a Grok Bot plan.

### Cursor and other remote MCP clients

```json
{
  "mcpServers": {
    "fieldform": {
      "url": "https://fieldform.top/api/sports-mcp?client=cursor"
    }
  }
}
```

## Tools

| Tool | Use |
| --- | --- |
| `find_matches` | Find upcoming matches by team or league; returns exact IDs and source links. |
| `get_match` | Read one returned match ID, available public estimates and match context. |

Examples: “What NBA games are coming up?” / “Busca los partidos del Real Madrid y dime las posiciones y los últimos enfrentamientos disponibles.” Use `language: "en"` or `"es"`.

The approved ChatGPT app also supports `get_sports_analysis` for an existing linked Fieldform account with the required access. Account linking is currently configured for ChatGPT; this guide does not promise authenticated access on other clients.

## Español

Fieldform ofrece información deportiva de solo lectura. Puedes consultar el calendario, resultados finales, estimaciones previas, posiciones, alineaciones y enfrentamientos cuando estén disponibles. No necesitas una clave de API para las consultas públicas. Instalar el conector en tu cuenta no lo publica en el catálogo de esa plataforma.

Los enlaces devueltos identifican el cliente para medir las visitas que llegan a Fieldform. El conector no devuelve el correo ni el identificador privado de la cuenta. No ejecuta apuestas, compras ni transferencias. Fieldform no acepta apuestas ni enlaza a casas de apuestas. Las estimaciones no garantizan resultados. La disponibilidad de datos varía por partido y fuente; no fabrica información ausente.

## Reports for AI assistants / Informes para asistentes de IA

Fieldform provides a public, read-only discovery interface for saved pregame statistical reports:

- [English service description](https://fieldform.top/en/for-ai/)
- [Descripción del servicio en español](https://fieldform.top/es/para-ia/)
- [Live service catalog and purchase status](https://fieldform.top/api/agent-commerce/catalog)
- [Report inventory (English)](https://fieldform.top/api/agent-commerce/inventory?language=en)
- [Inventario de informes (español)](https://fieldform.top/api/agent-commerce/inventory?language=es)
- [OpenAPI description](https://fieldform.top/api/agent-commerce/openapi.json)

The separate discovery MCP endpoint is:

```
https://fieldform.top/api/wever-mcp
```

It offers `find_matches` and `get_report_availability`. Use a returned match ID and the requested language. The inventory is paginated; follow its returned cursor. Availability and preparation dates come from the live service, not this README. If an update is pending, use the latest available report with its actual preparation date. Do not treat a historical report as a live forecast.

Report purchases are a separate service. Until the live catalog explicitly enables purchases, discovery remains free and no payment should be attempted. Do not infer payment readiness, data coverage or access to a full report from an availability response. Reports are informational estimates, not wagers or guaranteed results.

La búsqueda y comprobación de disponibilidad son gratuitas. Consulta el catálogo en tiempo real antes de intentar una compra. Si hay una actualización pendiente, conserva la fecha real del último informe disponible. No presentes un estudio histórico como pronóstico en directo.

## Scope and maintenance

This repository contains connector documentation and the public MCP Registry manifest, not Fieldform's backend, user records, credentials or provider data archives. The live service runs at fieldform.top. Data-source rights remain with their respective owners; this listing does not grant bulk redistribution rights.

The publication workflow uses GitHub's short-lived OIDC identity to publish this repository's registry namespace. It contains no persistent registry key or site secret.
## Connector package

The repository can be installed as a remote MCP plugin. The Grok Build package
uses `.grok-plugin/plugin.json` and `.mcp.json`; Cursor uses
`.cursor-plugin/plugin.json` and `mcp.json`. They connect to the same Fieldform
service with different disclosed source tags. No executable hooks, local shell
commands, filesystem access, downloaded binaries, credentials or API keys are
included. Public tools are `find_matches` and `get_match`.

Outbound endpoint: `https://fieldform.top/api/sports-mcp` over HTTPS, for public
read-only sports requests. The source tag is documented in the privacy notice.
The public package neither places wagers nor initiates purchases/transfers.
Authenticated ChatGPT-only functionality is not exposed by these manifests.

The MIT license covers the connector package files and documentation in this
repository. It does not license Fieldform's hosted backend, private accounts,
brand assets, or third-party sports datasets; their separate terms still apply.

Marketplace submission, marketplace approval and personal installation are
different steps. A GitHub PR does not make the plugin publicly listed until its
catalog maintainers approve and merge it.

