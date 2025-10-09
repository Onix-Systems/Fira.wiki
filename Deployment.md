# Deployment Guide

This guide covers production deployment options for Fira, from simple Docker containers to Kubernetes clusters.

## Overview

Fira supports multiple deployment strategies:

1. **Docker Compose** - Simple containerized deployment with Nginx reverse proxy
2. **Kubernetes/GitLab CI** - Production deployment via GitLab CI/CD pipeline
3. **Traditional Server** - Direct server installation with mini-server.py (zero dependencies)

## Docker Deployment

### Prerequisites

- Docker 20.10+
- Docker Compose v3.8+
- 512MB available RAM
- 1GB available disk space

### Quick Start

```bash
# Download latest release
wget https://github.com/your-org/fira/releases/latest/download/fira.zip
# Or download manually from GitHub Releases page

# Extract archive
unzip fira.zip
cd fira

# Start with default settings
docker-compose up -d

# Access application
open http://localhost:8080

# Default credentials: admin/admin123
```

The Docker deployment uses a multi-stage build with Nginx + Supervisor:
- **Nginx** serves on port 80 (exposed as 8080)
- **mini-server.py** API backend runs on internal port 8001
- **Supervisor** manages both processes

### Docker Compose Configuration

The existing `docker-compose.yml` includes:
- Health checks every 30 seconds
- Automatic restart policy (`unless-stopped`)
- Volume mount for project resources at `/app/resources/`
- Port mapping: `8080:80` (host:container)

**Current Configuration:**
```yaml
version: '3.8'
services:
  app:
    build:
      context: .
      dockerfile: web/Dockerfile
    ports:
      - "8080:80"
    volumes:
      - ./gbl-commander-kmp:/app/resources/gbl-commander-kmp:ro
    environment:
      - PYTHONUNBUFFERED=1
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:80"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s
```

### Customizing User Configuration

Edit `web/users.json` before building:

```json
{
  "users": [
    {
      "id": "1",
      "username": "admin",
      "password": "your-secure-password",
      "email": "admin@yourcompany.com",
      "role": "admin",
      "active": true,
      "git_name": "Admin User",
      "git_email": "admin@yourcompany.com"
    }
  ]
}
```

**Roles:**
- `admin` - Full access, user management, Git operations
- `editor` - Create/edit tasks, Git operations
- `viewer` - Read-only access

### Environment Variables

Configure via `docker-compose.yml` environment section:

```yaml
environment:
  - PYTHONUNBUFFERED=1
  - FIRA_REQUIRE_LOGIN=true  # Enable authentication
  - FIRA_PORT=8001           # API backend port (internal)
```

## Kubernetes Deployment via GitLab CI

### Prerequisites

- GitLab repository with CI/CD enabled
- Kubernetes cluster with kubectl access
- GitLab Container Registry
- `grdp-ctl` deployment tool configured

### CI/CD Pipeline

The project uses `.gitlab-ci.yml` with two stages:

**1. Build Stage** (only on `fira` branch):
```yaml
webBuild:
  stage: build
  only:
    - fira
  image: docker:latest
  services:
    - docker:dind
  script:
    - docker login -u gitlab-ci-token -p ${CI_JOB_TOKEN} ${CI_REGISTRY}
    - docker build --network=host -f web/Dockerfile -t ${DOCKER_REPOSITORY_IMAGE} .
    - docker push ${DOCKER_REPOSITORY_IMAGE}
```

**2. Deploy Stage**:
```yaml
webDeploy:
  stage: deploy
  only:
    - fira
  script:
    - grdp-ctl
    - kubectl get pods -n ${K8S_NAMESPACE}
    - kubectl get ingress -n ${K8S_NAMESPACE}
```

### Required GitLab CI Variables

Configure in GitLab project settings (Settings → CI/CD → Variables):

```bash
DOCKER_REPOSITORY_IMAGE    # Full image path: registry.gitlab.com/yourorg/fira
K8S_NAMESPACE              # Kubernetes namespace for deployment
K8S_HOSTNAME               # Domain name (e.g., fira.yourcompany.com)
CONTAINER_PORT             # Container port (80 for Nginx)
DEPLOY_DOCKER_IMAGE        # Deployment helper image with grdp-ctl
```

### Kubernetes Configuration

The actual `deployment.yml` uses environment variable substitution and includes:

**Deployment:**
```yaml
apiVersion: extensions/v1beta1  # Legacy API - consider upgrading
kind: Deployment
metadata:
  name: ${CI_PROJECT_NAME}
  namespace: ${K8S_NAMESPACE}
spec:
  selector:
    matchLabels:
      app: ${CI_PROJECT_NAME}
  template:
    spec:
      containers:
      - name: ${CI_PROJECT_NAME}
        image: ${DOCKER_REPOSITORY_IMAGE}
        ports:
        - containerPort: ${CONTAINER_PORT}
        envFrom:
        - secretRef:
            name: env-secrets
      imagePullSecrets:
      - name: gitlab-registry
```

**Service:**
```yaml
kind: Service
apiVersion: v1
metadata:
  name: ${CI_PROJECT_NAME}
  namespace: ${K8S_NAMESPACE}
spec:
  selector:
    app: ${CI_PROJECT_NAME}
  ports:
  - protocol: TCP
    port: ${CONTAINER_PORT}
    targetPort: ${CONTAINER_PORT}
```

**Ingress with TLS:**
```yaml
apiVersion: extensions/v1beta1  # Legacy API
kind: Ingress
metadata:
  name: ${CI_PROJECT_NAME}
  namespace: ${K8S_NAMESPACE}
  annotations:
    ingress.kubernetes.io/ssl-redirect: "true"
    kubernetes.io/tls-acme: "true"
    certmanager.k8s.io/cluster-issuer: letsencrypt-prod
    kubernetes.io/ingress.class: "nginx"
spec:
  tls:
  - hosts:
    - ${K8S_HOSTNAME}
    secretName: ssl-cert
  rules:
  - host: ${K8S_HOSTNAME}
    http:
      paths:
      - backend:
          serviceName: ${CI_PROJECT_NAME}
          servicePort: ${CONTAINER_PORT}
```

### Kubernetes Secrets

Create required secrets before deployment:

```bash
# Create environment secrets
kubectl create secret generic env-secrets \
  --from-literal=FIRA_REQUIRE_LOGIN=true \
  --from-literal=FIRA_PORT=8001 \
  -n ${K8S_NAMESPACE}

# Create GitLab registry pull secret
kubectl create secret docker-registry gitlab-registry \
  --docker-server=${CI_REGISTRY} \
  --docker-username=${CI_DEPLOY_USER} \
  --docker-password=${CI_DEPLOY_PASSWORD} \
  -n ${K8S_NAMESPACE}
```

### Manual Kubernetes Deployment

For manual deployments without GitLab CI:

```bash
# Set environment variables
export CI_PROJECT_NAME=fira
export K8S_NAMESPACE=production
export K8S_HOSTNAME=fira.yourcompany.com
export CONTAINER_PORT=80
export DOCKER_REPOSITORY_IMAGE=your-registry/fira:latest

# Apply deployment with variable substitution
envsubst < deployment.yml | kubectl apply -f -

# Check deployment
kubectl get pods -n ${K8S_NAMESPACE}
kubectl get services -n ${K8S_NAMESPACE}
kubectl get ingress -n ${K8S_NAMESPACE}

# View logs
kubectl logs -n ${K8S_NAMESPACE} -l app=${CI_PROJECT_NAME} --tail=100 -f
```

### Important Notes for Kubernetes

⚠️ **API Version Warning**: The current `deployment.yml` uses deprecated `extensions/v1beta1` API. For Kubernetes 1.22+, update to:
- `apps/v1` for Deployment
- `networking.k8s.io/v1` for Ingress

⚠️ **Single Replica**: Current configuration deploys single replica (no auto-scaling). This is appropriate for file-based systems to avoid concurrency issues.

⚠️ **No Persistent Volumes**: The current setup doesn't define PersistentVolumeClaims. Project data is stored in container filesystem. For production, consider adding volumes for `/app/resources` and `/app/users.json`.

## Traditional Server Deployment (Zero Dependencies)

Fira's `mini-server.py` requires **no external dependencies** - only Python 3.x standard library.

### Ubuntu/Debian Installation

```bash
# Install Python (usually pre-installed)
sudo apt update
sudo apt install python3 unzip wget

# Download latest release
wget https://github.com/your-org/fira/releases/latest/download/fira.zip
# Or download manually from GitHub Releases page

# Extract archive
unzip fira.zip
cd fira/web

# Test server directly
python3 mini-server.py
# Runs on http://localhost:8080

# Access application
open http://localhost:8080
# Default credentials: admin/admin123
```

### Systemd Service

Create production service:

```bash
# Create systemd service file
sudo tee /etc/systemd/system/fira.service > /dev/null <<'EOF'
[Unit]
Description=Fira Project Management
After=network.target

[Service]
Type=simple
User=www-data
WorkingDirectory=/opt/fira/web
ExecStart=/usr/bin/python3 mini-server.py
Environment=FIRA_PORT=8080
Environment=FIRA_REQUIRE_LOGIN=true
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
EOF

# Copy files to /opt
sudo mkdir -p /opt/fira
sudo cp -r . /opt/fira/
sudo chown -R www-data:www-data /opt/fira

# Enable and start
sudo systemctl daemon-reload
sudo systemctl enable fira
sudo systemctl start fira
sudo systemctl status fira
```

### Nginx Reverse Proxy (Optional)

For HTTPS and better performance:

```nginx
server {
    listen 80;
    server_name fira.yourcompany.com;

    # Redirect to HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name fira.yourcompany.com;

    ssl_certificate /etc/letsencrypt/live/fira.yourcompany.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/fira.yourcompany.com/privkey.pem;

    # Proxy to mini-server.py
    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # WebSocket support (if needed)
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }

    # Optional: direct static file serving
    location ~* \.(jpg|jpeg|png|gif|ico|css|js)$ {
        root /opt/fira/web;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }
}
```

Install Nginx and configure:
```bash
sudo apt install nginx certbot python3-certbot-nginx
sudo certbot --nginx -d fira.yourcompany.com
sudo systemctl restart nginx
```

## Monitoring and Maintenance

### Health Checks

The application doesn't have dedicated `/api/health` or `/api/status` endpoints by default. Monitor using:

```bash
# Docker
docker ps | grep fira
docker logs app-fira-1 --tail=50

# Kubernetes
kubectl get pods -n ${K8S_NAMESPACE}
kubectl logs -l app=fira -n ${K8S_NAMESPACE} --tail=50

# Systemd
sudo systemctl status fira
sudo journalctl -u fira -n 50 -f

# HTTP check
curl -I http://localhost:8080/
```

### Logging

**Docker Compose:**
```bash
docker-compose logs -f app
docker logs app-fira-1 --tail=100 -f
```

**Kubernetes:**
```bash
kubectl logs -n ${K8S_NAMESPACE} -l app=fira --tail=100 -f
```

**Systemd:**
```bash
sudo journalctl -u fira -f
sudo journalctl -u fira --since "1 hour ago"
```

### Backup Strategy

Fira uses file-based storage (no database):

**1. Users Configuration:**
```bash
# Docker
docker cp app-fira-1:/app/users.json ./backup-users-$(date +%Y%m%d).json

# Kubernetes
kubectl cp ${K8S_NAMESPACE}/$(kubectl get pod -n ${K8S_NAMESPACE} -l app=fira -o jsonpath='{.items[0].metadata.name}'):/app/users.json ./backup-users-$(date +%Y%m%d).json

# Direct filesystem
cp /opt/fira/web/users.json ./backup-users-$(date +%Y%m%d).json
```

**2. Project Data (Markdown files):**
```bash
# Docker
docker cp app-fira-1:/app/resources ./backup-resources-$(date +%Y%m%d)

# Kubernetes
kubectl exec -n ${K8S_NAMESPACE} $(kubectl get pod -n ${K8S_NAMESPACE} -l app=fira -o jsonpath='{.items[0].metadata.name}') -- tar czf - /app/resources > backup-resources-$(date +%Y%m%d).tar.gz

# Direct filesystem
tar czf backup-resources-$(date +%Y%m%d).tar.gz /opt/fira/web/resources
```

**3. Automated Backup Script:**
```bash
#!/bin/bash
BACKUP_DIR=/backups/fira
mkdir -p ${BACKUP_DIR}
DATE=$(date +%Y%m%d-%H%M%S)

# Backup users
docker cp app-fira-1:/app/users.json ${BACKUP_DIR}/users-${DATE}.json

# Backup projects
docker cp app-fira-1:/app/resources ${BACKUP_DIR}/resources-${DATE}
tar czf ${BACKUP_DIR}/resources-${DATE}.tar.gz ${BACKUP_DIR}/resources-${DATE}
rm -rf ${BACKUP_DIR}/resources-${DATE}

# Keep only last 7 days
find ${BACKUP_DIR} -type f -mtime +7 -delete

echo "Backup completed: ${DATE}"
```

### Updates and Maintenance

**Docker Compose:**
```bash
# Pull latest code
git pull origin fira

# Rebuild and restart
docker-compose build --no-cache
docker-compose up -d --force-recreate

# Or with downtime
docker-compose down
docker-compose up -d
```

**Kubernetes via GitLab CI:**
```bash
# Simply push to fira branch - CI/CD handles everything
git push origin fira

# Monitor deployment
kubectl rollout status deployment/${CI_PROJECT_NAME} -n ${K8S_NAMESPACE}
```

**Systemd:**
```bash
# Pull latest code
cd /opt/fira
sudo -u www-data git pull origin fira

# Restart service
sudo systemctl restart fira
sudo systemctl status fira
```

## Security Considerations

### Production Checklist

- [x] Change default admin password in `users.json`
- [x] Enable authentication via `FIRA_REQUIRE_LOGIN=true`
- [ ] Configure HTTPS/TLS (via Nginx or Ingress)
- [ ] Set up firewall rules (allow only 80/443)
- [ ] Configure backup strategy (users.json + resources/)
- [ ] Restrict file permissions (`chmod 640 users.json`)
- [ ] Use secrets management (Kubernetes Secrets, not plain env vars)
- [ ] Regular security updates (`apt update && apt upgrade`)

### User Password Security

⚠️ **Warning**: The current system stores passwords in **plain text** in `users.json`. For production:

1. Never commit `users.json` to version control
2. Add to `.gitignore`
3. Use strong passwords (12+ characters)
4. Consider implementing password hashing (future enhancement)

### Environment Variables

Available configuration:

```bash
# Core settings
FIRA_PORT=8080              # Server port (default: 8080)
FIRA_REQUIRE_LOGIN=true     # Enable authentication (default: false)
PYTHONUNBUFFERED=1          # Immediate log output (Docker)

# These are documented but may not be implemented:
# FIRA_SESSION_TIMEOUT=3600
# FIRA_MAX_FILE_SIZE=10MB
# FIRA_RATE_LIMIT=100
```

## Troubleshooting

### Common Issues

**1. Container won't start:**
```bash
# Check logs
docker logs app-fira-1
docker-compose logs app

# Check if port 8080 is already in use
sudo lsof -i :8080
netstat -tulpn | grep 8080

# Try different port
# Edit docker-compose.yml: ports: - "8090:80"
```

**2. Authentication not working:**
```bash
# Verify users.json exists and is valid JSON
docker exec app-fira-1 cat /app/users.json
python3 -m json.tool < web/users.json

# Check environment variable
docker exec app-fira-1 env | grep FIRA_REQUIRE_LOGIN
```

**3. 404 errors / files not found:**
```bash
# Check file structure inside container
docker exec app-fira-1 ls -la /app/
docker exec app-fira-1 ls -la /app/resources/

# Verify Nginx configuration
docker exec app-fira-1 cat /etc/nginx/nginx.conf
docker exec app-fira-1 nginx -t
```

**4. Kubernetes pod not starting:**
```bash
# Check pod status
kubectl describe pod -n ${K8S_NAMESPACE} -l app=fira

# Check logs
kubectl logs -n ${K8S_NAMESPACE} -l app=fira --all-containers=true

# Check secrets
kubectl get secret env-secrets -n ${K8S_NAMESPACE} -o yaml

# Check image pull
kubectl get events -n ${K8S_NAMESPACE} --sort-by='.lastTimestamp'
```

**5. File permissions issues:**
```bash
# Fix permissions in Docker
docker exec app-fira-1 chown -R root:root /app
docker exec app-fira-1 chmod 644 /app/users.json

# Fix permissions on host
sudo chown -R www-data:www-data /opt/fira
sudo chmod 640 /opt/fira/web/users.json
```

### Performance Tuning

The current Docker/K8s configuration doesn't specify resource limits. For production:

**Docker Compose** - add to service:
```yaml
deploy:
  resources:
    limits:
      cpus: '0.5'
      memory: 512M
    reservations:
      cpus: '0.25'
      memory: 256M
```

**Kubernetes** - add to container spec:
```yaml
resources:
  requests:
    memory: "256Mi"
    cpu: "250m"
  limits:
    memory: "512Mi"
    cpu: "500m"
```

### Debug Mode

Enable verbose logging:

```bash
# Add to docker-compose.yml or deployment
environment:
  - FIRA_DEBUG=1  # If supported by mini-server.py
  - PYTHONUNBUFFERED=1

# Or run mini-server.py directly with debug
docker exec -it app-fira-1 /bin/sh
cd /app
python3 -u mini-server.py  # -u for unbuffered output
```

## Migration from Development to Production

1. **Update users.json** with production credentials
2. **Set environment variables**: `FIRA_REQUIRE_LOGIN=true`
3. **Configure HTTPS** via Nginx or Ingress
4. **Setup automated backups** for users.json and resources/
5. **Configure monitoring** and alerting
6. **Test disaster recovery** by restoring from backup
7. **Document runbook** for your team

## Additional Resources

- **CLAUDE.md** - Project architecture and development workflow
- **README.md** - Quick start guide
- **docs/api.md** - REST API reference (if available)
- **.gitlab-ci.yml** - CI/CD pipeline configuration

## Support

For deployment issues:
- Review logs using commands above
- Check environment variables and secrets
- Verify file permissions and ownership
- Review CLAUDE.md for project architecture
- Contact: sales@onix-systems.com