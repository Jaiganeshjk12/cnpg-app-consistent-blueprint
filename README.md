# cnpg-app-consistent-blueprint
App consistent Kanister Blueprint for CNPG Operator

This Kanister blueprint is designed to run against a Postgresql cluster CR run with CNPG operator.
### Assumptions
- The blueprint uses the superuser password secret is created by the Operator and assumes the secret name to be `<ClusterName>-superuser`
- It uses the `rw` service to connect to the active postgres instance instead of the read replicas.

Basically this blueprint runs a pre & post backup hooks against the postgres database with `pg_backup_start()` and `pg_backup_stop()` respectively. 

### Deploy the blueprint in Kasten namespace
Create the blueprint from this repository in your cluster.
```bash
kubectl create -f https://raw.githubusercontent.com/Jaiganeshjk12/cnpg-app-consistent-blueprint/refs/heads/main/blueprint.yaml -n kasten-io
```
### Annotate the clusters CR or create a blueprintbinding

Once the Blueprint is created, annotate the `clusters.postgresql.cnpg.io` CR in the application namespace
```bash
kubectl annotate clusters.postgresql.cnpg.io <pg-Clusters-Name> -n <app-namespace> kanister.kasten.io/blueprint=cnpg-postgresql-hooks
```

Alternatively, You could also create a new blueprintbinding pointing to the clusters.postgresql.cnpg.io resources in the cluster. This makes sure that Kasten always uses this blueprint when it backs up the CNPG CR.

```yaml
apiVersion: config.kio.kasten.io/v1alpha1
kind: BlueprintBinding
metadata:
  name: cnpg-blueprint-binding
  namespace: kasten-io
spec:
  blueprintRef:
    name: cnpg-postgresql-hooks
    namespace: kasten-io
  resources:
    matchAll:
    - type:
        operator: In
        values:
        - name: ""
          resource: clusters
          group: postgresql.cnpg.io
          version: v1
```
### Create a policy

Finally, use Veeam Kasten to backup and restore the application.
Once the CNPG clusters CR annotated or blueprintbinding resource is created, Use Kasten to create policy for the application namespace and setup location profile for Kanister action within the policy.

### Limitation
Veeam Kasten doesn't actually backup the operator itself as it could be part of a different namespace. 
It back's up the CR and the data from the PVCs that are part of the postgres cluster. 
During the restores to a new cluster, This blueprint assumes that the operator is already installed in the cluster and the restore would fail without the operator. 

