# Airflow talos-02 — secrets Doppler et bootstrap cluster vierge

## Prérequis plateforme (repo Talos)

Avant `workloads-root` / Airflow :

1. Cluster Talos bootstrappé (Cilium, ingress-nginx, cert-manager, external-dns, Longhorn).
2. Doppler Operator actif : `make CLUSTER=talos-02 apply-doppler-token`
3. AppProject `workloads` autorise `https://airflow.apache.org` (déjà dans Talos `gitops/projects/workloads.yaml`).
4. `APPS_GIT_REPO` / `APPS_GIT_REVISION` dans `cluster.env` + `make gitops-render`.

## Variables Doppler (obligatoires avant le 1er sync `airflow`)

Projet **`k8s-talos-pve1`**, config **`prd`**.

| Variable Doppler | Clé Secret K8s | Génération |
|------------------|----------------|------------|
| `AIRFLOW_FERNET_KEY` | `fernet-key` | `python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"` |
| `AIRFLOW_API_SECRET_KEY` | `api-secret-key` | `openssl rand -hex 32` |
| `AIRFLOW_JWT_SECRET` | `jwt-secret` | `openssl rand -hex 64` |
| `AIRFLOW_POSTGRES_PASSWORD` | `postgres-password` | `openssl rand -base64 24` |
| `AIRFLOW_METADATA_CONNECTION` | `connection` | voir ci-dessous |
| `AIRFLOW_ADMIN_PASSWORD` | `admin-password` | mot de passe UI (user `admin`) |

**`AIRFLOW_METADATA_CONNECTION`** — référence Doppler recommandée :

```text
postgresql+psycopg2://airflow:${AIRFLOW_POSTGRES_PASSWORD}@airflow-postgresql.airflow.svc:5432/airflow?sslmode=disable
```

Sans cette clé, le chart ne peut pas joindre PostgreSQL (plus de `postgres:postgres` généré par défaut).

## Ordre ArgoCD (cluster vierge)

```text
sync-wave -1  airflow-doppler  →  Namespace airflow + DopplerSecret
sync-wave  0  airflow          →  chart Helm 1.21 (Airflow 3.2.1)
```

Vérifier avant / pendant le premier sync `airflow` :

```bash
export KUBECONFIG=clusters/talos-02/kubeconfig   # repo Talos

kubectl -n airflow get secret airflow-credentials -o json \
  | jq -r '.data | keys[]' | grep -v DOPPLER
# Attendu : admin-password api-secret-key connection fernet-key jwt-secret postgres-password
```

## Connexion UI

| Champ | Valeur |
|-------|--------|
| URL | https://airflow-test.alexetnico.com |
| Utilisateur | `admin` |
| Mot de passe | `AIRFLOW_ADMIN_PASSWORD` (Doppler) |

```bash
kubectl -n airflow get secret airflow-credentials \
  -o jsonpath='{.data.admin-password}' | base64 -d; echo
```

L’Application ArgoCD utilise `SkipHooks=true` (hooks Helm `pre-install` du chart, ex. `airflow-broker-url`) pour éviter les sync bloquées.

Les jobs `airflow-run-airflow-migrations` et `airflow-create-user` ne sont pas des hooks (`useHelmHooks: false`) : SkipHooks ne les concerne pas. Leur TTL est désactivé (`ttlSecondsAfterFinished: ~`) — sinon le Job supprimé après coup passe en `Missing` et selfHeal le relance en boucle. L’annotation `argocd.argoproj.io/sync-options: Force=true,Replace=true` fait supprimer/recréer le Job quand son spec change (ex. montée de version).

Pas de sync-wave sur les jobs : tout est appliqué en wave 0 avec PostgreSQL. Les pods Airflow attendent la migration (`wait-for-airflow-migrations`) et `airflow-create-user` réessaie (`restartPolicy: OnFailure`) jusqu’à ce que la DB soit prête.

Ne pas mettre les jobs dans une wave **postérieure** à 0 : ArgoCD attend que le wave 0 soit Healthy, or les pods restent bloqués sur `wait-for-airflow-migrations` tant que la DB n’est pas migrée. Une wave **antérieure** bloquerait aussi : la migration ne peut pas aboutir avant PostgreSQL (wave 0).

`airflow-create-user` crée l’admin ou resynchronise son mot de passe avec `admin-password` (Doppler) à chaque exécution.

**Important** : ne pas définir `webserver.defaultUser` dans `values.yaml` — le chart y lie `createUserJob.enabled` ; sans `enabled: true` explicite, le job admin ne part pas.

**Sync ArgoCD bloquée** : ne pas supprimer l’Application — terminer l’opération et retirer les finalizers des ressources hook en `Terminating` :

```bash
kubectl -n argocd get application airflow -o json | jq 'del(.status.operationState)|del(.operation)' | kubectl replace -f -
kubectl -n airflow patch secret airflow-broker-url --type=json -p='[{"op":"remove","path":"/metadata/finalizers"}]'
```

## DAGs (Git)

Source : [BordetNicolas/DAGs — dossier `dags/`](https://github.com/BordetNicolas/DAGs/tree/main/dags) (repo public, branche `main`), synchronisé via **git-sync** sur le volume `airflow-dags` (PVC Longhorn RWX).

Après modification du repo GitHub, les DAGs apparaissent dans l’UI sous ~30 s (période de sync configurée).

## Opérateurs custom (Git)

Source : [BordetNicolas/AirflowCustom — dossier `operators/`](https://github.com/BordetNicolas/AirflowCustom/tree/main/operators) (repo public, branche `main`).

- PVC partagé `airflow-custom-code` (déployé par `airflow-doppler`)
- git-sync **uniquement sur le dag-processor** (seul écrivain du PVC) → `/opt/airflow/custom_code/repo` ; plusieurs git-sync sur le même root se corrompent mutuellement
- `PYTHONPATH` inclut ce chemin ; scheduler, triggerer et pods **worker** Kubernetes montent le même PVC en lecture seule

Import dans un DAG : `from operators.hello_operator import HelloOperator` (voir `hello_operator_custom.py` dans le repo DAGs).

## Vérifications post-déploiement

```bash
kubectl -n argocd get application airflow-doppler airflow
kubectl -n airflow get pods
kubectl -n airflow get jobs | rg -i 'migrate|create-user'
curl -sI https://airflow-test.alexetnico.com | head -1
```

## Dépannage

| Symptôme | Cause probable | Action |
|----------|----------------|--------|
| ArgoCD bloqué sur Job migration | `connection` manquante ou mauvais mot de passe PG | Compléter Doppler, vérifier le secret |
| `password authentication failed for user postgres` | Ancien secret `airflow-metadata` | Vérifier `data.metadataSecretName: airflow-credentials` dans values |
| UI : identifiants invalides | `createUserJob` pas passé ou Doppler vide | Vérifier job `airflow-create-user` ; recréer user (voir ci-dessous) |
| Triggerer / dag-processor bloqués | PVC `airflow-dags` en RWO | Supprimer le PVC et resync (values : `ReadWriteMany`) |
| UI : `Could not read served logs` / `http://:8793` / `No host supplied` | Bug Airflow 3.x + `KubernetesExecutor` (hostname vide sur retries, [issue #65366](https://github.com/apache/airflow/issues/65366)) | `airflowLocalSettings` dans values (fallback lecture PVC) ; logs des pods worker : `kubectl -n airflow logs <pod-worker>` |
| Tâche failed, `serviceaccount "airflow-worker" not found` (403) | `workers.celery.enableDefault: false` sans `workers.kubernetes.serviceAccount.create: true` | Activer le SA Kubernetes dans values ; resync ArgoCD |

Recréer l’admin manuellement :

```bash
PASS=$(kubectl -n airflow get secret airflow-credentials -o jsonpath='{.data.admin-password}' | base64 -d)
kubectl -n airflow exec deploy/airflow-scheduler -c scheduler -- \
  env AIRFLOW_ADMIN_PASSWORD="$PASS" bash -c \
  'airflow users reset-password -u admin -p "$AIRFLOW_ADMIN_PASSWORD"'
```

Après rotation Doppler :

```bash
kubectl -n airflow rollout restart deployment -l component=scheduler
kubectl -n airflow rollout restart deployment -l component=api-server
```
