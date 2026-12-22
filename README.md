# hello-manifests

Manifestos Kubernetes da [hello-app](https://github.com/eduardoVL123/hello-app). O ArgoCD acompanha este repositório e aplica no cluster o que estiver aqui.

| Arquivo | O que define |
|---|---|
| `deployment.yaml` | Uma réplica da aplicação, com a imagem fixada pelo hash do commit |
| `service.yaml` | Serviço interno na porta 80 |

Para publicar uma versão nova, atualize a tag em `image:` no `deployment.yaml` e faça o push.

O passo a passo está em [CI-CD-com-Github-Actions](https://github.com/eduardoVL123/CI-CD-com-Github-Actions).
