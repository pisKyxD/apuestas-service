# apuestas-service

Microservicio de **apuestas deportivas** del casino (FastAPI).
Comparte la base de datos PostgreSQL y el `JWT_SECRET` con `casino-backend`.

- Prefijo de rutas: `/api/apuestas` · Docs: `/docs`
- Puerto: **8005**

## Endpoints

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/api/apuestas/eventos` | Eventos deportivos abiertos con cuotas |
| POST | `/api/apuestas` | Realizar una apuesta |
| GET | `/api/apuestas/mis-apuestas` | Apuestas del usuario autenticado |
| POST | `/api/apuestas/eventos/{id}/resolver` | (admin) Resolver evento |
| POST | `/api/apuestas/eventos/{id}/simular` | Simular partido |
| GET | `/livez` | Liveness probe (Kubernetes) |
| GET | `/readyz` | Readiness probe — verifica BD (200/503) |

## Variables de entorno

| Variable | Valor por defecto | Descripción |
|----------|------------------|-------------|
| `DB_HOST` | `localhost` | Host de PostgreSQL |
| `DB_PORT` | `5432` | Puerto de PostgreSQL |
| `DB_USER` | `casino` | Usuario de PostgreSQL |
| `DB_PASSWORD` | `casino` | Contraseña de PostgreSQL |
| `DB_NAME` | `casino_db` | Nombre de la BD |
| `JWT_SECRET` | `cambiame` | Clave para validar JWT del backend |
| `CORS_ORIGIN` | `http://localhost:4200` | Origen permitido para CORS |

## Ejecutar en local

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload --port 8005
```

## Construir imagen Docker

```bash
docker build -t apuestas-service:latest .
docker run --rm apuestas-service:latest whoami  # debe mostrar: appuser
```

## Desplegar en EKS

```bash
aws eks update-kubeconfig --region us-east-1 --name vidal-casino
kubectl apply -f k8s/
kubectl get pods -l app=apuestas-service
```

## CI/CD

El pipeline se dispara con push a la rama `deploy`:

```
dev → merge a deploy → GitHub Actions → ECR → EKS
```

## Secrets requeridos en GitHub

`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`, `AWS_REGION`, `AWS_ACCOUNT_ID`, `EKS_CLUSTER`

## Troubleshooting

| Síntoma | Causa | Solución |
|---------|-------|----------|
| `ImagePullBackOff` | Credenciales AWS expiradas | Actualizar secrets en GitHub |
| `/readyz` responde 503 | BD no disponible | Verificar pod de postgres |
| `CrashLoopBackOff` | Error en variables de entorno | `kubectl logs deployment/apuestas-service` |
