# Tsuga MCP

MCP remote pour [Tsuga](https://app.tsuga.com) — lecture de logs, métriques et traces.

## Setup

### 1. Générer une Operation Key

→ https://app.tsuga.com/settings/api-keys?operation=true

Permissions recommandées : `logs:read`, `metrics:read`, `traces:read`

### 2. Configurer le token

```bash
cp .env.example .env
# Éditer .env et remplacer REPLACE_WITH_REAL_TSUGA_OPERATION_KEY
```

### 3. Enregistrer le MCP dans Claude Code

```bash
source .env
claude mcp add --transport http tsuga https://mcp.tsuga.com/v0/mcp \
  --header "Authorization: Bearer $TSUGA_MCP_TOKEN"
```

### 4. Vérifier

```bash
claude mcp list
claude mcp get tsuga
```

## MCP Tools disponibles

| Tool | Description |
|------|-------------|
| `search-logs` | Rechercher des événements de log |
| `search-spans` | Rechercher des trace spans |
| `aggregate-scalar` | Agréger logs/métriques en valeur scalaire |
| `aggregate-timeseries` | Agréger en séries temporelles |
| `list-services` | Lister les services vus en télémétrie |
| `list-metrics` | Lister les métriques disponibles |
| `get-metric` | Récupérer les données d'une métrique |
| `list-log-patterns` | Lister les patterns de logs détectés |
| `list-monitors` | Lister les monitors/alertes |
| `get-monitor` | Récupérer un monitor par ID |
| `create-monitor` | Créer un monitor/alerte |
| `list-dashboards` | Lister les dashboards |
| `get-dashboard` | Récupérer un dashboard par ID |
| `create-dashboard` | Créer un dashboard |
| `update-dashboard` | Mettre à jour un dashboard |
| `list-routes` | Lister les log routes |

## Mise à jour du token

```bash
# Éditer ~/.claude.json et mettre à jour la valeur Authorization
# Ou relancer la commande claude mcp add (écrase l'existant)
source .env
claude mcp add --transport http tsuga https://mcp.tsuga.com/v0/mcp \
  --header "Authorization: Bearer $TSUGA_MCP_TOKEN"
```
