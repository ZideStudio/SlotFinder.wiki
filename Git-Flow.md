```mermaid
---
config:
  theme: redux-dark-color
---
gitGraph
  commit id: "Init" tag: "v2026.5.1 (Prod)"
  branch release-v2
  checkout release-v2
  commit id: "Init release-v2"
  branch feat1
  commit id: "Début dev feat1"
  
  checkout release-v2
  branch feat2
  commit id: "Début dev feat2"
  checkout main
  branch hotfix
  commit id: "Fix bug prod"
  checkout main
  merge hotfix id: "Merge hotfix prod" tag: "v2026.5.3 (Prod)"
  checkout release-v2
  merge main id: "Récupération fix"
  checkout feat1
  merge release-v2 id: "Rebase feat1 sur release"
  commit id: "Suite dev feat1"
  checkout release-v2
  merge feat1 id: "Merge feat1"
  checkout feat2
  merge release-v2 id: "Rebase feat2 et hotfix sur release"
  commit id: "Fin dev feat2"
  checkout release-v2
  merge feat2 id: "Merge feat2"
  checkout main
  merge release-v2 id: "Mise en prod V2" tag: "v2026.5.28 (Prod)"
  branch release-v3
  checkout release-v3
  commit id: "Init release-v3"
```