# Pulling Changes from `AnimalLiberationTech/actvegan` into `verilyanton/gtd`

This guide documents how to sync updates from the public `AnimalLiberationTech/actvegan` repository into the private `verilyanton/gtd` repository while keeping `verilyanton/gtd` private and preserving its `gtd.matusenco.com` custom domain configuration.

## Prerequisites

- Local clone of `verilyanton/gtd` initialized with `upstream` pointing to `AnimalLiberationTech/actvegan`:

```bash
git remote add upstream [https://github.com/AnimalLiberationTech/actvegan.git](https://github.com/AnimalLiberationTech/actvegan.git)
git remote set-url --push upstream DISABLE
git remote -v
```

## Syncing Changes

```bash
git fetch upstream
git merge upstream/main --no-edit
```

Required updates:
 - public/CNAME
 - src/brand/index.js
 - src/index.css

After applying updates:

```bash
git add .
git commit -m "Update from upstream"
git push origin main
```
