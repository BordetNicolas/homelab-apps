# homelab-apps — repo applications (workloads)

Dépôt Git **séparé** du repo plateforme TalosGitOps. ArgoCD y accède via l’Application `workloads-root` (`clusters/<CLUSTER>/apps/`).

## Structure

```text
homelab-apps/
  backstage/               # application Backstage et catalogue déclaratif
  clusters/
    talos-02/
      apps/                # manifests Application ArgoCD
      manifests/           # values, secrets Doppler et stockage associés
```

## Exemples

- `clusters/talos-02/apps/10-whoami.yaml` et les manifests associés ;
- `30-workflows-argo.yaml` pointe vers le repo [WorkflowsArgo](https://github.com/BordetNicolas/WorkflowsArgo.git).

## Airflow (talos-02)

Checklist cluster vierge : [`clusters/talos-02/manifests/airflow/DOPPLER.md`](clusters/talos-02/manifests/airflow/DOPPLER.md).

## Backstage (talos-02)

Portail Backstage 1.57.0 déployé avec le chart officiel 2.12.0, PostgreSQL/Longhorn et GitHub OAuth. Le catalogue combine la découverte des dépôts `BordetNicolas` et les entités déclaratives de [`backstage/catalog/`](backstage/catalog/). TechDocs est généré localement et persisté sur Longhorn.

- Application personnalisée : [`backstage/`](backstage/)
- Déploiement et secrets : [`clusters/talos-02/manifests/backstage/DOPPLER.md`](clusters/talos-02/manifests/backstage/DOPPLER.md)
- Guide d’exploitation : [`docs/backstage.md`](https://github.com/BordetNicolas/TalosGitOps/blob/main/docs/backstage.md)
- Build GHCR : workflow `Build Backstage image`
