# OmInsights Engineering

Start here for local development:

- [Developer onboarding](https://github.com/ominsights/ominsights-docs/blob/main/ONBOARDING.md)
- [Repository map](https://github.com/ominsights/ominsights-docs/blob/main/REPO_MAP.md)
- [Shared Python package](https://github.com/ominsights/ominsights-shared)

## Repository Map

| Repo | Purpose | Port | Depends On |
|------|---------|------|------------|
| `ominsights-shared` | Shared Python package | - | CodeArtifact |
| `om-insights-business-service` | Auth, CRUD, billing, documents, KB, query proxy | 8005 | shared, MongoDB, Redis |
| `om-insights-context-engine` | AI orchestration | 8000 | shared, MongoDB, Redis, MCP |
| `om-insights-mcp-servers` | Tool execution | 8001 | shared, MongoDB |
| `om-insights-file-processing` | Document processing | 8002 local | shared, MongoDB, S3/local storage |
| `om-insights-admin-portal-ui` | Angular frontend | 4200 | Business Service API |
| `om-insights-infra` | CDK infrastructure | - | AWS account |
| `ominsights-docs` | Developer onboarding docs | - | GitHub org access |
