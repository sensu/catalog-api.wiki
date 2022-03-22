# Integration Review

## Setup
1. Use catalog aware sensu-backend (ex : ci build:  sensu/sensu-ci:26ea8e9d6d4441fd5cb156e259b56a7a57279c30-rhel7)
2. Use catalog aware sensuctl ( ex: sensu/sensu-ci:26ea8e9d6d4441fd5cb156e259b56a7a57279c30-rhel7)
3. Checkout catalog-api repo and build catalog-api tool
4. checkout integration pr under review locally.
5. Use catalog-api tool with catalog repo dir to serve locally
```
catalog-api catalog server --repo-dir ${CATALOG_REPO_DIR} --watch
```
6. configure local sensu-backend to use catalog-api served locally with sensuctl

```yaml
---
type: GlobalConfig
api_version: web/v1
metadata:
  name: workshop
spec:
  signin_message: Welcome to the **Sensu Go Workshop**!
  always_show_local_cluster: true
  catalog:
    url: "http://localhost:8083"
    release_version: version
```
7. login to local sensu-backend web-ui and navigate to catalog

## Integration Review Checklist
### Catalog Listing
1. logo looks good
2. searchable by tags?
3. searchable by provider?
4. searchable by class?
5. Should not include secrets! Use env-vars questions instead
5. All links in readme work?
6. Changelog entries look good?

### Form Walk through
### Install
### Post-Install 
