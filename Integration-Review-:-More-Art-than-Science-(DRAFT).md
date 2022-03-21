# Integration Review

## Setup
1. Use catalog aware sensu-backend 
1. Checkout catalog-api repo and build catalog-api tool
1. checkout integration pr locally.
1. Use catalog-api tool with catalog repo dir to serve locally
```
catalog-api catalog server --repo-dir ${CATALOG_REPO_DIR} --watch
```
1. configure local sensu-backend to use catalog-api served locally
1. login to local sensu-backend web-ui and navigate to catalog

## Integration Review Checklist
### Can you search for it in the Catalog?
### Form Walk through
### Install
### Post-Install 
