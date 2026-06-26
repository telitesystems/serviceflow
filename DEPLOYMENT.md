DEPLOYMENT.md v1.0
ServiceFlow ERP - Deployment Specification
Version History
Version	Date	Changes
1.0.0	2026-06-25	Initial Enterprise ERP v1.0 deployment specification
1. Infrastructure Overview
1.1 Architecture
┌─────────────────────────────────────────────────────────────┐
│                      Load Balancer                          │
│                    (AWS ALB / Nginx)                       │
└─────────────────────┬─────────────────────────────────────┘
                      │
        ┌─────────────┼─────────────┐
        │             │             │
        ▼             ▼             ▼
┌───────────────┐ ┌───────────────┐ ┌───────────────┐
│  Frontend    │ │  API Server   │ │  API Server   │
│  (React/Vite)│ │  (Gunicorn)   │ │  (Gunicorn)   │
│  Port 3000   │ │  Port 8000    │ │  Port 8000    │
└───────────────┘ └───────────────┘ └───────────────┘
                              │
         ┌────────────────────┼────────────────────┐
         │                    │                    │
         ▼                    ▼                    ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│  PostgreSQL   │   │    Redis      │   │   Celery      │
│  Primary +    │   │   Cache +     │   │  Task Queue   │
│  Replica      │   │   Broker      │   │               │
└───────────────┘   └───────────────┘   └───────────────┘
1.2 Environments
Environment	Purpose	Domain
Development	Local development	localhost:3000
Staging	Testing before production	staging.serviceflow.example.com
Production	Live system	app.serviceflow.example.com
2. Docker Configuration
2.1 Dockerfile (Backend)
FROM python:3.13-slim

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    gcc \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY . .

# Create non-root user
RUN useradd -m -u 1000 appuser && chown -R appuser:appuser /app
USER appuser

EXPOSE 8000

CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "4", "--threads", "2", "app.main:app"]
2.2 Dockerfile (Frontend)
FROM node:20-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
2.3 docker-compose.yml
version: '3.8'

services:
  backend:
    build: ./backend
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=${DATABASE_URL}
      - REDIS_URL=${REDIS_URL}
      - SECRET_KEY=${SECRET_KEY}
    depends_on:
      - postgres
      - redis
    restart: unless-stopped

  frontend:
    build: ./frontend
    ports:
      - "3000:80"
    depends_on:
      - backend
    restart: unless-stopped

  celery:
    build: ./backend
    command: celery -A app.celery worker --loglevel=info
    environment:
      - DATABASE_URL=${DATABASE_URL}
      - REDIS_URL=${REDIS_URL}
    depends_on:
      - postgres
      - redis
    restart: unless-stopped

  postgres:
    image: postgres:16-alpine
    environment:
      - POSTGRES_DB=${DB_NAME}
      - POSTGRES_USER=${DB_USER}
      - POSTGRES_PASSWORD=${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./ssl:/etc/nginx/ssl
    depends_on:
      - frontend
      - backend

volumes:
  postgres_data:
  redis_data:
3. Kubernetes Configuration
3.1 Deployment (backend)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: serviceflow-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: serviceflow-api
  template:
    metadata:
      labels:
        app: serviceflow-api
    spec:
      containers:
      - name: api
        image: serviceflow/api:latest
        ports:
        - containerPort: 8000
        resources:
          requests:
            memory: "512Mi"
            cpu: "250m"
          limits:
            memory: "1Gi"
            cpu: "500m"
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: serviceflow-secrets
              key: database-url
        - name: REDIS_URL
          valueFrom:
            secretKeyRef:
              name: serviceflow-secrets
              key: redis-url
3.2 Service
apiVersion: v1
kind: Service
metadata:
  name: serviceflow-api
spec:
  selector:
    app: serviceflow-api
  ports:
  - port: 80
    targetPort: 8000
  type: ClusterIP
3.3 Horizontal Pod Autoscaler
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: serviceflow-api-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: serviceflow-api
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
3.4 Ingress
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: serviceflow-ingress
  annotations:
    kubernetes.io/ingress.class: nginx
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  tls:
  - hosts:
    - app.serviceflow.example.com
    secretName: serviceflow-tls
  rules:
  - host: app.serviceflow.example.com
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: serviceflow-api
            port:
              number: 80
      - path: /
        pathType: Prefix
        backend:
          service:
            name: serviceflow-frontend
            port:
              number: 80
4. CI/CD Pipeline
4.1 GitHub Actions Workflow
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-python@v5
      with:
        python-version: '3.13'
    - name: Install dependencies
      run: pip install -r requirements.txt
    - name: Run tests
      run: pytest --cov=app tests/

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - name: Build Docker images
      run: |
        docker build -t serviceflow/api:${{ github.sha }} ./backend
        docker build -t serviceflow/frontend:${{ github.sha }} ./frontend
    - name: Push to registry
      run: |
        echo ${{ secrets.DOCKER_TOKEN }} | docker login -u ${{ secrets.DOCKER_USER }} --password-stdin
        docker push serviceflow/api:${{ github.sha }}
        docker push serviceflow/frontend:${{ github.sha }}

  deploy-staging:
    needs: build
    if: github.ref == 'refs/heads/develop'
    runs-on: ubuntu-latest
    steps:
    - name: Deploy to staging
      run: kubectl apply -f k8s/staging/
    - name: Run migrations
      run: kubectl exec deployment/serviceflow-api -- alembic upgrade head

  deploy-production:
    needs: build
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production
    steps:
    - name: Deploy to production
      run: kubectl apply -f k8s/production/
    - name: Run migrations
      run: kubectl exec deployment/serviceflow-api -- alembic upgrade head
5. Database Migration
5.1 Migration Commands
# Create new migration
alembic revision --autogenerate -m "Add customers table"

# Run migrations
alembic upgrade head

# Rollback one migration
alembic downgrade -1

# Rollback to specific revision
alembic downgrade abc123

# Show current revision
alembic current

# Show migration history
alembic history
5.2 Migration Best Practices
Always use autogenerate for schema changes
Write manual migration for data migrations
Test migrations on staging before production
Never modify existing migrations
Include rollback scripts for data migrations
6. Monitoring & Logging
6.1 Prometheus Metrics
# app/metrics.py
from prometheus_client import Counter, Histogram, Gauge

REQUEST_COUNT = Counter(
    'serviceflow_requests_total',
    'Total requests',
    ['method', 'endpoint', 'status']
)

REQUEST_LATENCY = Histogram(
    'serviceflow_request_latency_seconds',
    'Request latency',
    ['method', 'endpoint']
)

ACTIVE_USERS = Gauge(
    'serviceflow_active_users',
    'Number of active users'
)
6.2 Health Check Endpoint
@app.get("/health")
async def health_check():
    checks = {
        "database": await check_database(),
        "redis": await check_redis(),
        "celery": await check_celery()
    }
    
    if all(checks.values()):
        return {"status": "healthy", "checks": checks}
    return {"status": "unhealthy", "checks": checks}, 503
7. Backup & Recovery
7.1 Backup Schedule
Type	Frequency	Retention
Full Backup	Daily at 2 AM	30 days
Incremental	Hourly	7 days
WAL Archiving	Continuous	7 days
Database Snapshot	Weekly	12 weeks
7.2 Recovery Procedures
# Point-in-time recovery
pg_restore -h hostname -U username -d dbname backup.dump

# Full restore
pg_restore -c -d serviceflow backup.dump
8. Security Hardening
8.1 Container Security
Run as non-root user
Read-only root filesystem
No privileged containers
Regular vulnerability scanning
Minimal base images
8.2 Network Policies
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-network-policy
spec:
  podSelector:
    matchLabels:
      app: serviceflow-api
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: nginx-ingress
    ports:
    - protocol: TCP
      port: 8000
