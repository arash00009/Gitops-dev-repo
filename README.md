# GitOps Dev Repository

Manifests synkade av FluxCD till `devops-portfolio-dev`-klustret (provisionerat via [terraform-k8s-platform](https://github.com/arash00009/terraform-k8s-platform)).

FluxCD pollar detta repo var 1:a minut och applicerar ändringar automatiskt — inga manuella `kubectl apply` behövs.

## Struktur
- `apps/hello-world/` – exempelapplikation (nginx demo) som demonstrerar GitOps-flödet
- `clusters/dev/` – Flux egen konfiguration (genererad av `flux bootstrap`)
