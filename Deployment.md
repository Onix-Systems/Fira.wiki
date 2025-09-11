# Deployment Guide

This guide covers production deployment options for Fira, from simple Docker containers to enterprise Kubernetes clusters.

## Overview

Fira supports multiple deployment strategies:

1. **Docker Compose** - Simple containerized deployment
2. **Kubernetes** - Scalable enterprise deployment
3. **Traditional Server** - Direct server installation
4. **Cloud Platforms** - AWS, GCP, Azure deployment

## Docker Deployment

### Prerequisites

- Docker 20.10+
- Docker Compose 2.0+
- 2GB available RAM
- 5GB available disk space

### Simple Development Deployment

```bash
# Clone repository
git clone https://github.com/your-org/fira.git
cd fira

# Start with default settings
docker-compose up -d

# Access application
open http://localhost:8080
```

### Production Deployment

For production environments with authentication and persistence:

```bash
# Clone repository
git clone https://github.com/your-org/fira.git
cd fira

# Configure users
cp web/users.json.example web/users.json
# Edit web/users.json with your admin credentials

# Configure SSH keys for Git integration
mkdir -p ~/.ssh
# Add your SSH keys to ~/.ssh/

# Start production services
docker-compose -f docker-compose.prod.yml up -d

# Verify deployment
docker-compose logs fira-web
```

### Docker Compose Configuration

**Production Features:**
- User authentication enabled
- Persistent data volumes
- Git integration with SSH keys
- Resource limits and health checks
- Automatic restart policies

**Optional Services:**
```bash
# With Nginx reverse proxy
docker-compose --profile with-nginx up -d

# With monitoring
docker-compose --profile monitoring up -d
```

### Environment Variables

Configure production deployment:

```bash
# Create .env file
cat > .env << EOF
FIRA_REQUIRE_LOGIN=true
FIRA_PORT=8001
FIREBASE_PROJECT_ID=your-project-id
EOF
```

## Kubernetes Deployment

### Prerequisites

- Kubernetes cluster 1.20+
- kubectl configured
- 1GB available cluster RAM
- Persistent storage provider

### Basic Deployment

```bash
# Clone repository
git clone https://github.com/your-org/fira.git
cd fira

# Configure deployment
cp k8s-deployment.yml k8s-deployment-prod.yml
```

### Configuration Steps

1. **Update User Configuration**
   
   Edit the ConfigMap in `k8s-deployment-prod.yml`:
   ```yaml
   data:
     users.json: |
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

2. **Configure SSH Keys**
   
   Generate base64-encoded SSH keys:
   ```bash
   # Generate SSH key pair
   ssh-keygen -t ed25519 -f ./fira_deploy_key
   
   # Encode keys for Kubernetes
   echo -n "$(cat fira_deploy_key)" | base64 -w 0
   echo -n "$(cat fira_deploy_key.pub)" | base64 -w 0
   ```
   
   Update the Secret in `k8s-deployment-prod.yml`:
   ```yaml
   data:
     id_ed25519: <base64-encoded-private-key>
     id_ed25519.pub: <base64-encoded-public-key>
   ```

3. **Update Container Registry**
   
   Build and push your container:
   ```bash
   # Build image
   docker build -f web/Dockerfile -t your-registry/fira:latest .
   
   # Push to registry
   docker push your-registry/fira:latest
   ```
   
   Update deployment image:
   ```yaml
   spec:
     containers:
     - name: fira
       image: your-registry/fira:latest
   ```

### Deploy to Cluster

```bash
# Deploy all resources
kubectl apply -f k8s-deployment-prod.yml

# Check deployment status
kubectl get pods -l app=fira
kubectl get services fira-service

# Access via port forwarding
kubectl port-forward service/fira-service 8080:80
```

### Production Kubernetes Features

**Scalability:**
- Horizontal Pod Autoscaler (2-5 replicas)
- Resource limits and requests
- Rolling update strategy

**Storage:**
- Persistent volumes for data
- ConfigMaps for configuration
- Secrets for sensitive data

**Networking:**
- Service mesh ready
- Ingress controller support
- Load balancer integration

### Ingress Configuration

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: fira-ingress
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  tls:
  - hosts:
    - fira.yourcompany.com
    secretName: fira-tls
  rules:
  - host: fira.yourcompany.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: fira-service
            port:
              number: 80
```

## Cloud Platform Deployment

### AWS ECS

Deploy using Amazon Elastic Container Service:

```bash
# Create task definition
aws ecs register-task-definition --cli-input-json file://aws-task-definition.json

# Create service
aws ecs create-service \
  --cluster fira-cluster \
  --service-name fira-service \
  --task-definition fira:1 \
  --desired-count 2
```

### Google Cloud Run

Deploy serverless containers:

```bash
# Build and deploy
gcloud builds submit --tag gcr.io/PROJECT-ID/fira
gcloud run deploy --image gcr.io/PROJECT-ID/fira --platform managed
```

### Azure Container Instances

```bash
# Deploy container group
az container create \
  --resource-group fira-rg \
  --name fira-container \
  --image your-registry/fira:latest \
  --ports 80 \
  --environment-variables FIRA_REQUIRE_LOGIN=true
```

## Traditional Server Deployment

### Ubuntu/Debian

```bash
# Install dependencies
sudo apt update
sudo apt install python3 python3-pip nginx

# Clone and setup
git clone https://github.com/your-org/fira.git
cd fira/web
pip3 install -r requirements.txt

# Create systemd service
sudo tee /etc/systemd/system/fira.service > /dev/null <<EOF
[Unit]
Description=Fira Project Management
After=network.target

[Service]
Type=simple
User=www-data
WorkingDirectory=/opt/fira/web
ExecStart=/usr/bin/python3 mini-server.py
Environment=FIRA_PORT=8001
Environment=FIRA_REQUIRE_LOGIN=true
Restart=always

[Install]
WantedBy=multi-user.target
EOF

# Enable and start
sudo systemctl enable fira
sudo systemctl start fira
```

### Nginx Configuration

```nginx
server {
    listen 80;
    server_name fira.yourcompany.com;
    
    location / {
        proxy_pass http://127.0.0.1:8001;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
    
    location /static/ {
        alias /opt/fira/web/static/;
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

## Monitoring and Maintenance

### Health Checks

All deployment methods include health check endpoints:

```bash
# Application health
curl http://localhost:8080/api/status

# Detailed system info
curl http://localhost:8080/api/health
```

### Logging

**Docker Compose:**
```bash
docker-compose logs -f fira-web
```

**Kubernetes:**
```bash
kubectl logs -f deployment/fira-app
```

### Backup Strategy

**Database Backup:**
```bash
# Export users and projects
docker exec fira-web python3 -c "
import json
with open('/app/users.json') as f:
    print(json.load(f))
" > backup-users.json
```

**Project Data:**
```bash
# Backup project files
kubectl exec deployment/fira-app -- tar -czf - /app/resources > backup-projects.tar.gz
```

### Updates and Maintenance

**Rolling Updates (Kubernetes):**
```bash
# Update image
kubectl set image deployment/fira-app fira=your-registry/fira:v2.0.0

# Check rollout
kubectl rollout status deployment/fira-app
```

**Docker Compose Updates:**
```bash
# Pull new images
docker-compose pull

# Recreate services
docker-compose up -d --force-recreate
```

## Security Considerations

### Production Checklist

- [ ] Change default admin password
- [ ] Configure HTTPS/TLS certificates
- [ ] Set up firewall rules
- [ ] Enable audit logging
- [ ] Configure backup strategy
- [ ] Set resource limits
- [ ] Enable security scanning
- [ ] Configure secrets management

### Environment Variables

```bash
# Security settings
FIRA_REQUIRE_LOGIN=true
FIRA_SESSION_TIMEOUT=3600
FIRA_MAX_FILE_SIZE=10MB
FIRA_RATE_LIMIT=100

# Git configuration
GIT_AUTHOR_NAME=Fira System
GIT_AUTHOR_EMAIL=system@yourcompany.com

# Optional integrations
FIREBASE_PROJECT_ID=your-project
WEBHOOK_SECRET=your-webhook-secret
```

## Troubleshooting

### Common Issues

**Container won't start:**
```bash
# Check logs
docker logs fira-web
kubectl logs deployment/fira-app

# Verify configuration
docker exec -it fira-web cat /app/users.json
```

**Database connection issues:**
```bash
# Test file permissions
ls -la web/users.json
chmod 644 web/users.json
```

**Network connectivity:**
```bash
# Test port accessibility
telnet localhost 8080
kubectl port-forward service/fira-service 8080:80
```

### Performance Tuning

**Resource Allocation:**
```yaml
resources:
  requests:
    memory: "256Mi"
    cpu: "250m"
  limits:
    memory: "512Mi"
    cpu: "500m"
```

**Scaling Configuration:**
```yaml
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
```

## Support

For deployment issues:
- Review logs and error messages
- Check system requirements
- Verify configuration files
- Contact support: sales@onix-systems.com