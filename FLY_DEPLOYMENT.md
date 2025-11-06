# Fly.io Deployment Guide

## Initial Setup

### 1. Install Fly CLI

**Windows (PowerShell):**
```powershell
iwr https://fly.io/install.ps1 -useb | iex
```

**macOS:**
```bash
curl -L https://fly.io/install.sh | sh
```

**Linux:**
```bash
curl -L https://fly.io/install.sh | sh
```

### 2. Authenticate

```bash
fly auth login
```

This will open your browser for authentication.

## First Deployment

### 1. Launch the App

From the `server/` directory:

```bash
fly launch
```

The wizard will:
- Detect your `fly.toml` configuration
- Ask to confirm app name: `uncharted-lands-server`
- Ask to select a region (choose closest to your users)
- Ask to set up PostgreSQL (say "no" if you don't need it yet)
- Ask to deploy now (say "yes")

### 2. Verify Deployment

```bash
# Check app status
fly status

# View logs
fly logs

# Open in browser (health check)
fly open /health
```

## Environment Variables

Set secrets using the Fly CLI:

```bash
# Example: Database URL
fly secrets set DATABASE_URL="postgresql://user:pass@host:5432/db"

# Example: Sentry DSN
fly secrets set SENTRY_DSN="https://xxx@sentry.io/xxx"

# List all secrets
fly secrets list
```

## Subsequent Deployments

After making code changes:

```bash
# Build and deploy
fly deploy

# Deploy with verbose output
fly deploy --verbose

# Deploy and watch logs
fly deploy && fly logs
```

## Monitoring

### View Logs

```bash
# Real-time logs
fly logs

# Last 100 lines
fly logs -n 100

# Filter by level
fly logs --level error
```

### Check Health

```bash
# App status
fly status

# Machine info
fly machine list

# HTTP check
curl https://uncharted-lands-server.fly.dev/health
```

### WebSocket Testing

```bash
# Using websocat (install: cargo install websocat)
websocat wss://uncharted-lands-server.fly.dev

# Using wscat (install: npm i -g wscat)
wscat -c wss://uncharted-lands-server.fly.dev
```

## Scaling

### Adjust Resources

```bash
# Scale to 2 machines
fly scale count 2

# Change VM size
fly scale vm shared-cpu-2x

# Set memory
fly scale memory 512
```

### Auto-scaling Configuration

Edit `fly.toml`:

```toml
[http_service]
  auto_stop_machines = false  # Keep machines running
  auto_start_machines = true  # Start on demand
  min_machines_running = 1    # Minimum instances
```

## Troubleshooting

### Check Logs for Errors

```bash
fly logs --level error
```

### SSH into Machine

```bash
fly ssh console
```

### Restart Machine

```bash
fly machine restart
```

### Check Health Endpoint

```bash
curl https://uncharted-lands-server.fly.dev/health
```

Expected response:
```json
{
  "status": "healthy",
  "uptime": 12345.678,
  "timestamp": "2025-11-06T10:30:00.000Z"
}
```

## Configuration Files

### fly.toml

Main configuration file (already created):
- App name and region
- Build settings
- HTTP service configuration
- Health checks
- Auto-scaling rules

### Dockerfile

Multi-stage build (already created):
- Based on Node.js 22 Alpine
- Builds TypeScript to dist/
- Runs as non-root user
- Exposes port 8080

### .dockerignore

Excludes unnecessary files from Docker build:
- node_modules
- Development files
- Documentation
- Tests

## Cost Estimation

**Free Tier Includes:**
- 3 shared-cpu-1x VMs (256MB RAM each)
- 160GB outbound data transfer

**Current Configuration:**
- 1 shared-cpu-1x VM: **FREE**
- 256MB RAM: **FREE**
- Outbound data: First 160GB **FREE**

**Scaling Costs:**
- Additional shared-cpu-1x: ~$2/month
- Shared-cpu-2x (512MB RAM): ~$4/month
- Dedicated-cpu-1x (2GB RAM): ~$20/month

[Check latest pricing](https://fly.io/docs/about/pricing/)

## Custom Domain

### Add Domain

```bash
fly domains add yourdomain.com
```

### Configure DNS

Add these records to your DNS provider:

```
CNAME yourdomain.com -> uncharted-lands-server.fly.dev
```

### Issue SSL Certificate

```bash
fly certs add yourdomain.com
```

Fly.io automatically provisions Let's Encrypt certificates.

## Best Practices

1. **Always test locally first:**
   ```bash
   npm run dev
   ```

2. **Check build before deploying:**
   ```bash
   npm run build
   npm run lint
   npm run type-check
   ```

3. **Use secrets for sensitive data:**
   ```bash
   fly secrets set SECRET_KEY=value
   ```

4. **Monitor logs after deployment:**
   ```bash
   fly logs
   ```

5. **Set up health checks:**
   - Already configured in `fly.toml`
   - Checks `/health` every 10 seconds

## CI/CD Integration

Add to GitHub Actions workflow:

```yaml
- name: Deploy to Fly.io
  uses: superfly/flyctl-actions/setup-flyctl@master
  
- run: flyctl deploy --remote-only
  env:
    FLY_API_TOKEN: ${{ secrets.FLY_API_TOKEN }}
```

Get your API token:
```bash
fly auth token
```

Add to GitHub Secrets as `FLY_API_TOKEN`.

## Support

- [Fly.io Documentation](https://fly.io/docs/)
- [Fly.io Community](https://community.fly.io/)
- [Status Page](https://status.fly.io/)
