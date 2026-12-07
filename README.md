# Deploy de Aplicação Fullstack em Kubernetes (kind)

## Objetivo

Fazer o deploy da aplicação de mensagens (React + Flask + PostgreSQL) em um cluster kind, com 2 réplicas de frontend e backend, configuração por ConfigMap e Secret, volume persistente para o banco e acesso pelo Ingress NGINX.

## Pré-requisitos

Docker, kind e kubectl. Portas 80 e 443 livres.

## Passo a passo

Todos os comandos são executados na raiz deste repositório.

### 1. Criar o cluster

```bash
kind create cluster --config cluster/kind-config.yaml
```

### 2. Instalar o Ingress NGINX

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.15.1/deploy/static/provider/kind/deploy.yaml

kubectl wait -n ingress-nginx --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller --timeout=180s
```

### 3. Aplicar os manifests

```bash
kubectl apply -f namespace.yaml
kubectl apply -f database/
kubectl apply -f backend/
kubectl apply -f frontend/
kubectl apply -f ingress/
```

Aguarde tudo ficar pronto:

```bash
kubectl -n database rollout status statefulset/postgres
kubectl -n app rollout status deployment/backend
kubectl -n app rollout status deployment/frontend
```

> No primeiro deploy, um pod do backend pode mostrar `RESTARTS 1`: as duas réplicas tentam criar a tabela ao mesmo tempo, uma falha e o Kubernetes a reinicia.

## Acesso

- Aplicação: http://localhost
- API: http://localhost/api/mensagens

## Verificação

**Recursos criados**

```bash
kubectl get pods,svc,ingress -n app
kubectl get pods,svc,pvc -n database
kubectl get pv
```

**Aplicação funcionando**

```bash
curl http://localhost/api/health
curl -X POST http://localhost/api/mensagens -H 'Content-Type: application/json' -d '{"texto":"teste"}'
curl http://localhost/api/mensagens
```

**ConfigMap e Secret no backend**

```bash
kubectl -n app exec deploy/backend -- env | grep -E 'DB_|API_'
```

**Alta disponibilidade**: apague um pod do backend e a API continua respondendo.

```bash
kubectl -n app delete pod $(kubectl -n app get pod -l app=backend -o name | head -1 | cut -d/ -f2)
curl http://localhost/api/mensagens
```

**Persistência**: apague o pod do banco e reinicie o cluster; as mensagens continuam.

```bash
kubectl -n database delete pod postgres-0
kubectl -n database wait --for=condition=ready pod/postgres-0 --timeout=120s
curl http://localhost/api/mensagens

docker restart kind-control-plane
# aguarde os pods voltarem (kubectl get pods -A) e confira de novo
curl http://localhost/api/mensagens
```

## Bônus: TLS com cert-manager

```bash
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.21.0/cert-manager.yaml
kubectl -n cert-manager rollout status deployment/cert-manager-webhook

kubectl apply -f ingress-tls/
kubectl -n app get certificate
```

Acesse https://localhost (certificado autoassinado, o navegador mostra um aviso).

## Remover

```bash
kind delete cluster
```
