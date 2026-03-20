# Kubernetes - Fluxo de Caixa

## 🚀 Quick Start — Do zero ao deploy

Guia completo passo a passo para quem está configurando o ambiente pela primeira vez.

### 1. Clonar os repositórios

```bash
cd c:\Ambiente

# Backend (Spring Boot + Java 21)
git clone <url-do-repo>/fluxocaixa.git

# Frontend (Next.js + TypeScript)
git clone <url-do-repo>/fluxocaixa-front.git

# Infra (manifestos Kubernetes)
git clone <url-do-repo>/fluxocaixa-infra.git
```

Estrutura esperada:
```
c:\Ambiente\
  ├── fluxocaixa\          # Backend
  ├── fluxocaixa-front\    # Frontend
  └── fluxocaixa-infra\    # Kubernetes manifests
```

### 2. Habilitar o Kubernetes

**Docker Desktop (recomendado no Windows):**
1. Abra o **Docker Desktop**
2. Vá em **Settings → Kubernetes**
3. Marque **Enable Kubernetes**
4. Clique **Apply & Restart** e aguarde o ícone ficar verde

**Minikube (alternativa):**
```bash
minikube start
```

Verifique se está funcionando:
```bash
kubectl config use-context docker-desktop   # ou minikube
kubectl cluster-info
```

### 3. Construir a imagem do Backend

```bash
cd c:\Ambiente\fluxocaixa
docker build -t fluxocaixa-app:latest .
```

> Isso compila o Java com Maven e gera a imagem com o JAR. Leva ~1–2 min na primeira vez.

### 4. Construir a imagem do Frontend

```bash
cd c:\Ambiente\fluxocaixa-front
docker build -t fluxocaixa-front:latest --build-arg NEXT_PUBLIC_API_URL=http://localhost:30080 .
```

> ⚠️ O `--build-arg NEXT_PUBLIC_API_URL=http://localhost:30080` é **obrigatório**. Sem ele, o frontend não sabe onde está o backend.

### 5. Fazer o deploy no Kubernetes

```bash
kubectl apply -k c:\Ambiente\fluxocaixa-infra\k8s
```

### 6. Aguardar todos os pods ficarem prontos

```bash
kubectl get pods -n fluxocaixa -w
```

Aguarde até os 3 pods mostrarem `1/1 Running`:
```
NAME                        READY   STATUS    RESTARTS   AGE
backend-xxxxx               1/1     Running   0          1m
frontend-xxxxx              1/1     Running   0          1m
keycloak-xxxxx              1/1     Running   0          2m
```

> O Keycloak demora mais (~1–2 min). É normal ver `0/1` no início.

Pressione `Ctrl+C` para sair do modo watch.

### 7. Acessar a aplicação

| Serviço  | URL |
|----------|-----|
| **App**  | http://localhost:30000 |
| Keycloak Admin | http://localhost:30180 (admin / admin) |

### 8. Pronto! 🎉

Faça login com as credenciais configuradas no Keycloak e comece a usar.

---

## Pré-requisitos

- Docker Desktop com Kubernetes habilitado **ou** Minikube
- `kubectl` configurado e apontando para o cluster local:
  ```bash
  # Docker Desktop
  kubectl config use-context docker-desktop

  # Minikube
  minikube start
  kubectl config use-context minikube
  ```

## Build das imagens

Antes de fazer o deploy, construa as imagens Docker localmente:

```bash
# Backend (Spring Boot)
cd c:\Ambiente\fluxocaixa
docker build -t fluxocaixa-app:latest .

# Frontend (Next.js)
cd c:\Ambiente\fluxocaixa-front
docker build -t fluxocaixa-front:latest --build-arg NEXT_PUBLIC_API_URL=http://localhost:30080 .
```

> **Importante:** A variável `NEXT_PUBLIC_API_URL` é embutida no JavaScript em **build time** (padrão do Next.js para variáveis `NEXT_PUBLIC_*`). Se alterar a porta NodePort do backend, é necessário **reconstruir** a imagem do frontend.

## Deploy

```bash
# Aplicar todos os manifests de uma vez via Kustomize
kubectl apply -k c:\Ambiente\fluxocaixa-infra\k8s

# Ou aplicar individualmente (na ordem)
kubectl apply -f k8s/namespace.yml
kubectl apply -f k8s/keycloak/
kubectl apply -f k8s/backend/
kubectl apply -f k8s/frontend/
kubectl apply -f k8s/nodeport-services.yml
```

## Acesso (via NodePort)

| Serviço    | URL                        | Credenciais padrão       |
|------------|----------------------------|--------------------------|
| Frontend   | http://localhost:30000     | (via Keycloak)           |
| Backend    | http://localhost:30080     | (protegido por JWT)      |
| Keycloak   | http://localhost:30180     | admin / admin            |
| Swagger UI | http://localhost:30080/swagger-ui.html | (público)      |
| H2 Console | http://localhost:30080/h2-console      driver: jdbc:h2:file:/data/fluxocaixa    | (público)      |

## Arquitetura de rede

```
Browser (localhost)
  │
  ├── :30000 ──→ frontend (pod :3000)
  ├── :30080 ──→ backend  (pod :8080)
  └── :30180 ──→ keycloak (pod :8080)

Comunicação interna (pod-to-pod via ClusterIP):
  frontend ──→ backend.fluxocaixa.svc.cluster.local:8080
  frontend ──→ keycloak.fluxocaixa.svc.cluster.local:8080
  backend  ──→ keycloak.fluxocaixa.svc.cluster.local:8080
```

## Variáveis de ambiente

### Backend (`backend-config` ConfigMap)

| Variável | Valor | Descrição |
|---|---|---|
| `SPRING_DATASOURCE_URL` | `jdbc:h2:file:/data/fluxocaixa` | URL do banco H2 persistido em PVC |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:3000,http://localhost:30000` | Origens CORS permitidas |
| `SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_ISSUER_URI` | `http://localhost:30180/realms/fluxocaixa` | Issuer público para validação JWT |
| `SPRING_SECURITY_OAUTH2_RESOURCESERVER_JWT_JWK_SET_URI` | `http://keycloak...svc:8080/.../certs` | JWK endpoint interno (pod-to-pod) |

### Frontend (`frontend-config` ConfigMap)

| Variável | Valor | Descrição |
|---|---|---|
| `NEXTAUTH_URL` | `http://localhost:30000` | URL pública do frontend |
| `KEYCLOAK_ISSUER` | `http://localhost:30180/realms/fluxocaixa` | Issuer público (redirects no browser) |
| `KEYCLOAK_ISSUER_INTERNAL` | `http://keycloak...svc:8080/realms/fluxocaixa` | Issuer interno (chamadas server-side) |
| `NEXT_PUBLIC_API_URL` | `http://localhost:30080` | URL da API no browser (build time) |
| `API_URL_INTERNAL` | `http://backend...svc:8080` | URL da API interna (server-side) |

### Keycloak

| Configuração | Valor | Descrição |
|---|---|---|
| `--hostname` | `http://localhost:30180` | Hostname público (define o `iss` nos tokens JWT) |
| `--hostname-backchannel-dynamic` | `true` | Permite chamadas internas com hostname diferente |

## Verificar status

```bash
kubectl get all -n fluxocaixa
kubectl get pvc -n fluxocaixa
```

## Ver logs

```bash
kubectl logs -n fluxocaixa deployment/keycloak
kubectl logs -n fluxocaixa deployment/backend
kubectl logs -n fluxocaixa deployment/frontend
```

## 🔄 Passo a passo: aplicar alterações

### Alterei código Java no Backend

Qualquer mudança em arquivos `.java`, `application.yml`, `pom.xml`, etc:

```bash
# 1. Reconstruir a imagem Docker do backend
cd c:\Ambiente\fluxocaixa
docker build -t fluxocaixa-app:latest .

# 2. Reiniciar o pod para usar a nova imagem
kubectl rollout restart deployment/backend -n fluxocaixa

# 3. Acompanhar até ficar pronto
kubectl rollout status deployment/backend -n fluxocaixa
```

### Alterei código no Frontend (Next.js)

Qualquer mudança em `.tsx`, `.ts`, `.css`, `package.json`, etc:

```bash
# 1. Reconstruir a imagem Docker do frontend
cd c:\Ambiente\fluxocaixa-front
docker build -t fluxocaixa-front:latest --build-arg NEXT_PUBLIC_API_URL=http://localhost:30080 .

# 2. Reiniciar o pod para usar a nova imagem
kubectl rollout restart deployment/frontend -n fluxocaixa

# 3. Acompanhar até ficar pronto
kubectl rollout status deployment/frontend -n fluxocaixa
```

> ⚠️ **Não esqueça o `--build-arg`!** Sem ele, o `NEXT_PUBLIC_API_URL` volta para o default e a aplicação não consegue chamar o backend.

### Alterei um ConfigMap (variáveis de ambiente)

Se mudou algo em `k8s/backend/configmap.yml` ou `k8s/frontend/configmap.yml`:

```bash
# 1. Aplicar o ConfigMap atualizado
kubectl apply -f c:\Ambiente\fluxocaixa-infra\k8s\backend\configmap.yml
kubectl apply -f c:\Ambiente\fluxocaixa-infra\k8s\frontend\configmap.yml

# 2. Reiniciar os pods afetados (ConfigMap não recarrega automaticamente)
kubectl rollout restart deployment/backend deployment/frontend -n fluxocaixa

# 3. Acompanhar
kubectl rollout status deployment/backend -n fluxocaixa
kubectl rollout status deployment/frontend -n fluxocaixa
```

### Alterei um manifesto Kubernetes (deployment, service, etc.)

Se mudou algo em `deployment.yml`, `service.yml`, `nodeport-services.yml`, etc:

```bash
# 1. Aplicar tudo de uma vez
kubectl apply -k c:\Ambiente\fluxocaixa-infra\k8s

# 2. Verificar se os pods subiram corretamente
kubectl get pods -n fluxocaixa
```

### Alterei Backend + Frontend ao mesmo tempo

```bash
# 1. Rebuild do backend
cd c:\Ambiente\fluxocaixa
docker build -t fluxocaixa-app:latest .

# 2. Rebuild do frontend
cd c:\Ambiente\fluxocaixa-front
docker build -t fluxocaixa-front:latest --build-arg NEXT_PUBLIC_API_URL=http://localhost:30080 .

# 3. Reiniciar ambos
kubectl rollout restart deployment/backend deployment/frontend -n fluxocaixa

# 4. Acompanhar
kubectl rollout status deployment/backend -n fluxocaixa
kubectl rollout status deployment/frontend -n fluxocaixa
```

### Algo deu errado e quero recomeçar do zero

```bash
# 1. Remover tudo
kubectl delete -k c:\Ambiente\fluxocaixa-infra\k8s

# 2. (Opcional) Limpar PVCs se quiser resetar o banco
kubectl delete pvc --all -n fluxocaixa

# 3. Recriar tudo
kubectl apply -k c:\Ambiente\fluxocaixa-infra\k8s

# 4. Acompanhar
kubectl get pods -n fluxocaixa -w
```

## Troubleshooting

| Sintoma | Causa provável | Solução |
|---|---|---|
| `Failed to fetch` no browser | CORS bloqueando | Verificar `CORS_ALLOWED_ORIGINS` no ConfigMap do backend |
| `Erro 401` ao salvar/consultar | Token JWT inválido | Fazer logout/login; verificar se `--hostname` do Keycloak bate com o issuer-uri do backend |
| Pod em `CrashLoopBackOff` | Erro na aplicação | `kubectl logs -n fluxocaixa deployment/<nome>` |
| Pod em `Pending` | PVC ou recursos insuficientes | `kubectl describe pod -n fluxocaixa <nome-do-pod>` |
| Alteração não aparece | Imagem antiga em cache | Verificar se fez `docker build` antes do `rollout restart` |
| `Salário: R$ 0,00` após login | Resumo não carregou | Verificar logs do backend e se o token está sendo enviado |

## Remover tudo

```bash
kubectl delete -k c:\Ambiente\fluxocaixa-infra\k8s
```

## 🛑 Encerrar a aplicação

### Parar apenas os pods (mantém configurações e dados)

```bash
# Escala todos os deployments para 0 réplicas
kubectl scale deployment/backend deployment/frontend deployment/keycloak --replicas=0 -n fluxocaixa
```

Para subir novamente:
```bash
kubectl scale deployment/keycloak --replicas=1 -n fluxocaixa
kubectl scale deployment/backend --replicas=1 -n fluxocaixa
kubectl scale deployment/frontend --replicas=1 -n fluxocaixa
```

> O Keycloak deve subir primeiro, pois backend e frontend dependem dele.

### Remover toda a aplicação (mantém dados do banco)

```bash
# Remove deployments, services, configmaps, etc.
kubectl delete -k c:\Ambiente\fluxocaixa-infra\k8s
```

> Os PVCs (dados do H2 e Keycloak) **não são removidos** automaticamente. Na próxima vez que fizer deploy, os dados estarão lá.

### Remover tudo incluindo dados

```bash
# 1. Remove a aplicação
kubectl delete -k c:\Ambiente\fluxocaixa-infra\k8s

# 2. Remove os volumes persistentes (APAGA TODOS OS DADOS)
kubectl delete pvc --all -n fluxocaixa

# 3. Remove o namespace
kubectl delete namespace fluxocaixa
```

> ⚠️ **Isso apaga o banco H2 e os dados do Keycloak (usuários, realm, etc.).**

### Limpar as imagens Docker (liberar espaço em disco)

```bash
docker rmi fluxocaixa-app:latest
docker rmi fluxocaixa-front:latest

# (Opcional) Limpar imagens e caches não utilizados
docker system prune -f
```

## ⚠️ Observações

- O banco H2 é persistido em um PVC. Se o PVC for deletado, os dados serão perdidos.
- O backend usa `strategy: Recreate` e `replicas: 1` porque o H2 não suporta acesso concorrente ao mesmo arquivo.
- Para produção, recomenda-se migrar para PostgreSQL.
- O Keycloak `--hostname` **deve** corresponder à porta NodePort exposta, pois define o campo `iss` nos tokens JWT. Se houver mismatch, o backend rejeitará os tokens com erro 401.
- Variáveis `NEXT_PUBLIC_*` do Next.js são embutidas no build — alterações exigem reconstrução da imagem Docker.
- As portas NodePort estão mapeadas para acesso local:
  - Frontend: 30000 → 3000
  - Backend: 30080 → 8080
  - Keycloak: 30180 → 8080
