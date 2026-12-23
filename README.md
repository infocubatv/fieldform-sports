# Fieldform Sports

Fieldform Sports is a bilingual sports data and forecasting site. Browse match schedules, confirmed final scores, and pregame forecasts. League standings, lineups and head-to-head results are shown when available. Fieldform does not accept bets or link to sportsbooks; predictions do not guarantee results. The public MCP tools are read-only.

- [Official website: schedules, scores and forecasts](https://fieldform.top/en/?utm_source=fieldform_github)
- [Calendario y pronósticos en español](https://fieldform.top/es/?utm_source=fieldform_github)
- [ChatGPT app](https://chatgpt.com/plugins/plugin_asdk_app_6b0a738dff4c8191bc21a8078568f973)
- [Connector guide (English)](https://fieldform.top/en/connectors/)
- [Guía de conectores (español)](https://fieldform.top/es/conectores/)
- [Privacy](https://fieldform.top/privacy?lang=en)
- [Support](https://fieldform.top/chatgpt/support)
- [Terms and data usage](https://fieldform.top/chatgpt/terms)

## Competition guides and schedules / Guías y calendarios

- UEFA Champions League: [English competition guide](https://fieldform.top/en/leagues/ucl?utm_source=fieldform_github) · [guía en español](https://fieldform.top/es/ligas/ucl?utm_source=fieldform_github).
- Premier League: [English competition guide](https://fieldform.top/en/leagues/epl?utm_source=fieldform_github) · [guía en español](https://fieldform.top/es/ligas/epl?utm_source=fieldform_github).

The competition pages explain their format, link to official references and display available matches and scores. A schedule with no listed games does not establish cancellation or the end of a competition. For MCP clients, begin with the exact lowercase league identifier `ucl` or `epl` and `language: "en"` or `"es"`; use returned match IDs for details. Public lookups do not execute wagers.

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

Personal installation is separate from a public marketplace listing. Check the platform's current connector support and availability; this package does not require a separate Fieldform API key.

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

### GitHub Copilot and VS Code

[Open the Fieldform MCP configuration in VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522fieldform%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Ffieldform.top%252Fapi%252Fsports-mcp%253Fclient%253Dcopilot%2522%257D)

Review the server configuration before choosing to install. It uses a remote HTTPS endpoint; no local process or Fieldform API key is required. Alternatively, use the **MCP: Add Server** command in a supported VS Code session, select HTTP, and enter the following address:

```
https://fieldform.top/api/sports-mcp?client=copilot
```

For GitHub Copilot CLI, the supported HTTP configuration command is:

```sh
copilot mcp add --transport http fieldform 'https://fieldform.top/api/sports-mcp?client=copilot'
```

See the [VS Code installation guide](https://code.visualstudio.com/docs/agent-customization/mcp-servers) and [Copilot CLI instructions](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers). This is a custom connection, not a claim of inclusion in GitHub's curated marketplace.

### Gemini CLI

Use the [Streamable HTTP configuration](https://geminicli.com/docs/tools/mcp-server/) in an existing Gemini CLI installation:

```sh
gemini mcp add --transport http fieldform 'https://fieldform.top/api/sports-mcp?client=gemini'
```

Review permissions and use the CLI's MCP tool list to confirm the connection. This is for Gemini CLI, not a claim of publication in the consumer Gemini app or Google Connected Apps.

### Connect in Spanish / Conectar en español

- [Abrir Fieldform en ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b0a738dff4c8191bc21a8078568f973)
- [Abrir la configuración de Fieldform en VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522fieldform%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Ffieldform.top%252Fapi%252Fsports-mcp%253Fclient%253Dcopilot%2522%257D)
- [Guía pública de conectores](https://fieldform.top/es/conectores/?utm_source=fieldform_github)
- Para Copilot CLI y Gemini CLI, utiliza los comandos HTTP anteriores y revisa las solicitudes de permisos. La compatibilidad del servidor no acredita la publicación oficial en cada plataforma.

## Public directories

- [Official MCP Registry entry (JSON)](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.infocubatv%2Ffieldform-sports&limit=10)
- [Glama connector listing](https://glama.ai/mcp/connectors/io.github.infocubatv/fieldform-sports)
- [AIAnytime listing](https://mcp.aianytime.net/s/fieldform-sports/)
- [LobeHub listing](https://lobehub.com/mcp/infocubatv-fieldform-sports)

Directory metadata can lag behind the registry. The presence of a listing does not guarantee publication in another assistant or availability of every tool. Check the registry for the current server version, and inspect the tools offered by your client.

## Tools

The public server reports version **1.3.0**. The remote endpoint negotiates a supported MCP protocol version during initialization. Service versions and negotiated protocols do not establish approval in third-party marketplaces.

| Tool | Use |
| --- | --- |
| `find_matches` | Find upcoming matches by team or league; returns exact IDs and source links. |
| `get_match` | Read one returned match ID, available public estimates and match context. |
| `get_report_availability` | Check the saved report status, dates and availability for one match and language. No charge or report delivery. |

Examples: “What NBA games are coming up?” / “Busca los partidos del Real Madrid y dime las posiciones y los últimos enfrentamientos disponibles.” Use `language: "en"` or `"es"`.

League searches return up to 30 matches per page. Continue with `next_cursor` as `cursor` and `next_league` as `league` until `next_cursor` is null. Keep the language and exact match IDs. Search by team or matchup is a separate, bounded search.

The public ChatGPT directory package is version **1.1.0** as checked on December 19, 2026. Its two published tools are `find_matches` and `get_match`. `get_report_availability` exists on the remote server but remains under review for publication in ChatGPT. Account-linked `get_sports_analysis` requires the relevant configuration, client approval and an eligible subscription; this README does not claim that it is currently published in the ChatGPT directory.

### First lookup / Primera consulta

For direct MCP clients, call `find_matches` with a lowercase league identifier and the requested language:

```json
{"league":"nba","language":"en"}
```

Use `"language":"es"` for Spanish. Read an exact returned match ID with `get_match`; never invent a match ID or pagination cursor. In ChatGPT, try “Find upcoming NBA games” or “Busca los próximos partidos de la NBA”. Public lookups are free; availability varies by client and by match.

## Español

Fieldform ofrece información deportiva de solo lectura. Puedes consultar el calendario, resultados finales, estimaciones previas, posiciones, alineaciones y enfrentamientos cuando estén disponibles. No necesitas una clave de API para las consultas públicas. Instalar el conector en tu cuenta no lo publica en el catálogo de esa plataforma.

Los enlaces devueltos indican el canal declarado por el conector para medir las visitas que llegan a Fieldform; los clientes no identificados se registran por separado. El conector no devuelve el correo ni el identificador privado de la cuenta. No ejecuta apuestas, compras ni transferencias. Fieldform no acepta apuestas ni enlaza a casas de apuestas. Las estimaciones no garantizan resultados. La disponibilidad de datos varía por partido y fuente; no fabrica información ausente.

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

MCP lookups and availability checks are free. Advanced pregame reports combine autonomous AI research and quantitative analysis. The separate [Stripe MPP service](https://fieldform.top/en/for-ai/) on Tempo costs US$0.10 per match, report version and language (English or Spanish). The US$10/month website subscription includes the same reports. Before any authorized payment, check that the live catalog and the specific report both allow purchase. MCP never charges. Estimates are informational and do not guarantee results.

Las consultas y la verificación de disponibilidad en MCP son gratuitas. Los informes prepartido de Avanzado combinan investigación autónoma con IA y análisis cuantitativo. El [servicio independiente de Stripe MPP](https://fieldform.top/es/para-ia/) en Tempo cuesta US$0,10 por partido, versión e idioma (español o inglés). La suscripción web de US$10 al mes incluye los mismos informes. Antes de cualquier pago autorizado, comprueba que el catálogo y el informe permitan la compra. MCP nunca cobra. Las estimaciones son informativas y no garantizan resultados.

## Scope and maintenance

This repository contains connector documentation and the public MCP Registry manifest, not Fieldform's backend, user records, credentials or provider data archives. The live service runs at fieldform.top. Data-source rights remain with their respective owners; this listing does not grant bulk redistribution rights.

The publication workflow uses GitHub's short-lived OIDC identity to publish this repository's registry namespace. It contains no persistent registry key or site secret.
## Connector package

The repository can be installed as a remote MCP plugin. The Grok Build package
uses `.grok-plugin/plugin.json` and `.mcp.json`; Cursor uses
`.cursor-plugin/plugin.json` and `mcp.json`. They connect to the same Fieldform
service with different disclosed source tags. No executable hooks, local shell
commands, filesystem access, downloaded binaries, credentials or API keys are
included. Public tools are `find_matches`, `get_match`, and `get_report_availability`.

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

