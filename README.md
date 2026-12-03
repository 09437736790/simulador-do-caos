
# Argo CD - Rancher Local

Instalação do Argo CD via Helm em Kubernetes local
gerenciado pelo Rancher.

## Requisitos

- Rancher
- Kubernetes 1.23.1
- Helm 3
- kubectl configurado para o cluster

## Acesso

NodePort:

- HTTP: 30080
- HTTPS: 30443

Acesso local:

http://localhost:30080

Alternativa via port-forward:

```bash
kubectl port-forward -n argocd \
  svc/<service-argocd-server> 8080:80
```

Acessar:

http://localhost:8080

## Instalação

```bash
helm dependency update

helm install argocd . \
  --namespace argocd \
  --create-namespace
```

## Atualização

```bash
helm upgrade argocd . \
  --namespace argocd
```

## Verificação

```bash
kubectl get pods -n argocd
kubectl get svc -n argocd
kubectl get deployments -n argocd
```

## Senha inicial

```bash
kubectl get secrets -n argocd | grep initial-admin

kubectl get secret <secret-name> \
  -n argocd \
  -o jsonpath='{.data.password}' | base64 -d
```

Usuário: admin

## Desinstalação

```bash
helm uninstall argocd -n argocd
```

## Aplicação Simulador do Caos

Os manifests da aplicação estão em `manifests/simulador-do-caos`.

Para instalar diretamente com kubectl:

```bash
kubectl apply -k manifests/simulador-do-caos/app
```

Para gerenciar a aplicação pelo Argo CD:

```bash
kubectl apply -f manifests/simulador-do-caos/application.yaml
```

A aplicação fica disponível em `http://<IP-DO-NODE>:30081`.
