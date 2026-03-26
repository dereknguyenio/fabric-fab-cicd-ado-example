# Fabric CI/CD — Azure DevOps Example

End-to-end Azure DevOps pipeline for Microsoft Fabric using [Fabric Automation Bundles](https://github.com/dereknguyenio/fabric-automation-bundles).

Deploys a medallion lakehouse architecture (bronze/silver/gold) across dev, test, and prod with approval gates.

> Looking for GitHub Actions? Use the [GitHub Actions template](https://github.com/dereknguyenio/fabric-fab-cicd-example).

## Pipeline

```
Validate → Deploy Dev → Deploy Test → Deploy Prod (manual approval)
```

## What Gets Deployed

12 Fabric resources per environment: 3 lakehouses, 4 notebooks, 2 pipelines, 1 warehouse, 1 environment, 1 data agent.

## Setup

### 1. Import this repo into Azure DevOps

Go to Azure DevOps → your project → Repos → Import → paste this repo URL.

Or clone and push:
```bash
git clone https://github.com/dereknguyenio/fabric-fab-cicd-ado-example.git
cd fabric-fab-cicd-ado-example
git remote set-url origin https://dev.azure.com/YOUR_ORG/YOUR_PROJECT/_git/fabric-fab-cicd
git push -u origin main
```

### 2. Create a Service Principal

```bash
az ad sp create-for-rbac --name "sp-fabric-cicd"
# Note: appId, password, tenant
```

### 3. Create a Variable Group

Go to Pipelines → Library → **+ Variable group** → name it `fabric-credentials`:

| Variable | Value | Secret? |
|----------|-------|---------|
| `AZURE_TENANT_ID` | Your tenant GUID | No |
| `AZURE_CLIENT_ID` | Service principal app ID | No |
| `AZURE_CLIENT_SECRET` | Service principal secret value | **Yes** |
| `FAB_CAPACITY_ID` | Fabric capacity GUID | No |
| `ADMIN_USER_ID` | Your Entra user GUID (so you can access workspaces) | No |

Find your capacity GUID:
```bash
az rest --method get --url "https://api.fabric.microsoft.com/v1/capacities" --resource "https://api.fabric.microsoft.com"
```

Find your user GUID:
```bash
az ad signed-in-user show --query id -o tsv
```

### 4. Create Environments

Go to Pipelines → Environments → create:

- **dev** — no approvals
- **test** — no approvals
- **production** — add required approvers

### 5. Edit fabric.yml

Change workspace names to something unique:
```yaml
targets:
  dev:
    workspace:
      name: my-team-analytics-dev    # ← change this
```

### 6. Create the Pipeline

Go to Pipelines → New Pipeline → select your repo → choose "Existing Azure Pipelines YAML file" → select `azure-pipelines.yml` → Run.

## Troubleshooting

| Error | Fix |
|-------|-----|
| `Unresolved variables: ${env.FAB_CAPACITY_ID}` | Add `FAB_CAPACITY_ID` to the variable group |
| `Authentication failed` | Check `AZURE_CLIENT_SECRET` is the secret **value** not the ID |
| `Capacity not found` | Verify the GUID and that the capacity is active |
| `exit code 1` with no details | Check the "Doctor" step output for diagnostics |
| Workspace not visible | Add `ADMIN_USER_ID` to the variable group |

Full troubleshooting: https://dereknguyenio.github.io/fabric-automation-bundles/troubleshooting/

## License

MIT
