# OpenBot on Railway (experimental)

This repository targets **OpenBot by Earendil** ([openbot.run](https://openbot.run)), the local-first AI coworker/agent workspace that can run Pi, Claude Code, Codex and other providers.

It does **not** target CopilotKit's similarly named OpenBot.

## Important: Railway compatibility

OpenBot's official container is designed to run on a Linux host with container security settings and user-namespace support. The official Docker instructions require:

- `seccomp=./seccomp.json`
- `no-new-privileges:true`
- shared memory of 1 GiB
- persistent storage mounted at `/data`

Railway supports persistent volumes and Docker-image deployments, but its normal service configuration does not expose all Docker runtime security options (notably a custom seccomp profile). Therefore this is an **experimental deployment path, not an officially supported or verified Railway deployment**. The container may fail to start if Railway's runtime does not provide the kernel/user-namespace features OpenBot needs. For a dependable production deployment, use an Ubuntu 24.04/26.04 VPS following the upstream self-hosted-server or Docker guide.

## Deploy on Railway

1. Create a Railway project and add this GitHub repository as a service.
2. Railway will build the included `Dockerfile`, which is based on the official image `ghcr.io/nightly-labs/openbot:latest`.
3. Add a Railway **Volume** and mount it at **`/data`**. This is essential: it stores the OpenBot server's home, settings, sign-ins, workspaces and agent data.
4. Deploy the service. **Do not configure a public HTTP port or health check**: the official container publishes no port and makes outbound connections only.
5. Open a shell into the running service using the Railway CLI:
   
   ```bash
   railway link
   railway ssh --service <your-service-name>
   ```

6. In the container shell, sign in:
   
   ```bash
   openbot login
   ```

   Enter the email address and one-time code sent by OpenBot. After login, the server should appear in the server list for that OpenBot account.
7. Open the OpenBot desktop app, iPhone app, or [openbot.run/app](https://openbot.run/app) with the same account and select the new server. Connect Pi or another provider from the app's provider settings.

If `railway ssh` does not provide an interactive terminal for the login prompt, use the official one-time server claim flow from the desktop app's **Add server → Other options → New server on another computer** flow. That claim is single-use and expires after 15 minutes; do not commit it or paste it into repository files.

## Configuration

No application port, database URL, API key, or CopilotKit Intelligence variables are required for this server image. Provider sign-in happens in OpenBot after the server is registered.

The persistent Railway volume must be mounted at `/data`. Do not use an ephemeral filesystem for this path.

## Official container details

- Image: `ghcr.io/nightly-labs/openbot:latest`
- Architectures: `linux/amd64` and `linux/arm64`
- Persistent data: `/data`
- Published ports: none
- Container shared memory expected by upstream Docker example: `1g`
- Stop grace period in upstream Docker example: 60 seconds

The upstream Docker Compose file also applies a custom seccomp profile and `no-new-privileges`. Those options are intentionally not represented as Railway environment variables because they are Docker runtime security settings, not app configuration.

## Updating

The Dockerfile currently tracks `latest`. For controlled upgrades, pin the base image to a release tag after checking the upstream release notes. Back up the Railway volume before upgrades. OpenBot warns against rolling back to an older version after a database migration.

## Troubleshooting

- **Container exits at startup:** likely a host-kernel, user-namespace, or container-security compatibility issue. Check Railway deploy logs. If required kernel features are unavailable, move the deployment to a supported Ubuntu VPS.
- **Server does not appear in the app:** confirm `openbot login` completed successfully and that the same OpenBot account is used in the client.
- **Lost settings/workspaces after redeploy:** verify that the Railway volume is attached at exactly `/data`.
- **No web page on the Railway domain:** expected. The official container does not publish an HTTP web interface or port. Use the OpenBot client to connect.

## Upstream documentation

- [OpenBot website](https://openbot.run/)
- [Pi provider](https://openbot.run/providers/pi)
- [Official source repository](https://github.com/nightly-labs/openbot)
- [Official Docker guide](https://github.com/nightly-labs/openbot/blob/main/docs/docker.md)
- [Self-hosted server guide](https://github.com/nightly-labs/openbot/blob/main/docs/self-hosted-server.md)

## License

This repository contains deployment instructions and a Dockerfile. OpenBot itself is a separate upstream project; see its repository for its license and notices.
