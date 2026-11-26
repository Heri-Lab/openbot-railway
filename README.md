# OpenBot on Railway (single-container starter)

A starter configuration for deploying [CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot) to Railway using the official published container image.

> **Deployment shape:** one OpenBot container + embedded PostgreSQL + a Railway persistent volume. This is the simplest Railway setup, not a horizontally-scaled architecture. CopilotKit Intelligence is a required external service.

## Quick deploy

1. In Railway, create a new project and add a service using **Docker Image**.
2. Set image to `ghcr.io/copilotkit/openbot:latest`.
3. Set the service's exposed port to `3001` (Railway detects it from `PORT` once set).
4. Attach a persistent volume mounted at **`/var/lib/postgresql** (do not mount at `/var/lib/postgresql/data`).
5. Add the environment variables in the [Environment variables](#environment-variables) section below.
6. Generate a Railway public domain for the service.
7. Set `TRUSTED_ORIGINS` to that exact HTTPS origin (e.g. `https://your-openbot.up.railway.app`).
8. Deploy/redeploy after variables and volume are configured.

## Environment variables

Required for the basic single-user deployment:

| Variable | Value |
| --- | --- |
| `PORT` | `3001` |
| `SERVER_PORT` | `3001` |
| `EMBEDDED_POSTGRES` | `on` |
| `OPENBOT_SINGLE_USER` | `true` |
| `TRUSTED_ORIGINS` | Your Railway HTTPS origin, no trailing slash |
| `KEY_ENCRYPTION_KEY` | Generate a unique base64 secret (instructions below) |
| `INTELLIGENCE_API_URL` | CopilotKit Intelligence API URL for your account/project |
| `INTELLIGENCE_GATEWAY_WS_URL` | CopilotKit Intelligence websocket URL for your account/project |
| `CPK_INTELLIGENCE_API_KEY` | CopilotKit Intelligence project key |
| `OPENAI_API_KEY` | OpenAI API key for built-in Bots (or configure another supported provider) |

Optional but recommended:

| Variable | Value |
| --- | --- |
| `OPENBOT_SELF_HOST_BANNER` | `false` to hide self-hosting help banner |
| `DEPLOYMENT_ID` | A short unique deployment name, e.g. `railway-prod` |
| `AGENT_STALL_TIMEOUT_MS` | `60000` |

### Generate secrets

Generate `KEY_ENCRYPTION_KEY` locally using:

```bash
openssl rand -base64 32
```

Do not reuse the example value or commit secrets to Git.

## CopilotKit Intelligence setup

OpenBot requires CopilotKit Intelligence for durable conversation threads and memory; it does not run in a degraded mode without it. For managed Intelligence, use the API and gateway URLs shown by your CopilotKit account and create/copy the project API key. A self-hosted Intelligence installation has its own deployment and licensing requirements.

## Security warning — single-user mode

`OPENBOT_SINGLE_USER=true` makes **every visitor an administrator**. Use it only for a private deployment, with access restricted at the network/proxy layer or for an individual user. Do not expose this configuration to the public internet or invite others to use it. For a team deployment, disable single-user mode and configure a supported OAuth provider, `BETTER_AUTH_URL`, `BETTER_AUTH_SECRET`, `TRUSTED_ORIGINS`, and `INITIAL_ADMIN_EMAILS` as described in OpenBot's upstream `.env.example` and configuration guide.

## Persistence and backups

- Keep the Railway volume mounted at `/var/lib/postgresql`.
- Back up the volume/database regularly before upgrades or migrations.
- Do not remove the volume when redeploying the service; it contains OpenBot's database.
- The container's other filesystem areas are ephemeral.

## Upgrade strategy

- `latest` follows upstream releases. For more predictable upgrades, replace it with a version tag (e.g. `ghcr.io/copilotkit/openbot:vX.Y.Z`) after checking the release notes.
- Back up first, then deploy the updated image and verify the service logs and app login.

## Troubleshooting

- **Startup/config errors:** inspect the Railway deployment logs; confirm the required Intelligence variables, model key, and a valid non-default encryption key.
- **Origin/callback issues:** ensure `TRUSTED_ORIGINS` exactly matches the deployed HTTPS origin.
- **Database initialization/persistence:** check volume mount path is exactly `/var/lib/postgresql`.
- **Browser computer issues:** Railway runs the full OpenBot container, but resource limits and browser behavior can vary. Test a basic browser action before relying on the deployment.

## Upstream references

- OpenBot repo: https://github.com/CopilotKit/OpenBot
- Deployment guide: https://github.com/CopilotKit/OpenBot/blob/main/docs/deployment.md
- Environment reference: https://github.com/CopilotKit/OpenBot/blob/main/.env.example
- Railway templates documentation: https://docs.railway.com/templates/create

## Notes about Railway templates

Railway's one-click marketplace template is created/published in Railway's Template editor. This repository is a deployment starter and checklist; it is **not itself a published Railway template URL**. Use the steps above to configure a service, then save that project as a template in Railway if you want a reusable one-click deployment.
