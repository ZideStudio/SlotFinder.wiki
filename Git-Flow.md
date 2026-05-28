```mermaid
---
config:
  theme: redux-dark-color
---
gitGraph
    %% Commit initial sur main taggé v2.1
    commit id: "last merge commit" tag: "v2.1"
    
    %% Création de develop depuis main
    branch develop
    checkout develop
    commit id: "init dev"
    
    %% Création de feature 1 et feature 2 depuis develop (qui a maintenant son propre point)
    branch feature-1
    checkout develop
    branch feature-2
    
    %% Un commit sur feature 2
    checkout feature-2
    commit id: "commit feat2"
    
    %% Merge de feature 2 sur develop (squash merge)
    checkout develop
    merge feature-2 id: "squash feat2"
    
    %% Création de hotfix 1 depuis main
    checkout main
    branch hotfix-1
    checkout hotfix-1
    commit id: "commit hotfix"
    
    %% Merge de hotfix 1 sur main avec tag v2.2
    checkout main
    merge hotfix-1 id: "merge commit hotfix" tag: "v2.2"
    
    %% Merge de hotfix 1 sur develop
    checkout develop
    merge hotfix-1 id: "merge hotfix on dev"
    
    %% Un commit sur feature 1
    checkout feature-1
    commit id: "commit feat1"
    
    %% --- AJOUTS ET CORRECTIONS ---
    %% Rebase de feature 1 sur develop (Simulé chronologiquement par un commit d'alignement)
    commit id: "rebase (feat2+hotfix)"
    
    %% Merge de feature 1 sur develop (merge commit)
    checkout develop
    merge feature-1 id: "squash feat1"
    %% -----------------------------
    
    %% Branche last-feature tirée de develop
    branch last-feature
    
    %% Branche release-v3 (tirée de develop) avec un commit direct (feature 4)
    checkout develop
    branch release-v3
    checkout release-v3
    commit id: "squash feat4"
    
    %% last-feature a un commit, puis est mergée sur develop
    checkout last-feature
    commit id: "commit last-feat"
    checkout develop
    merge last-feature id: "merge last-feat"
    
    %% develop est mergé sur main avec le tag v3.0
    checkout main
    merge develop id: "merge commit develop" tag: "v3.0"
    
    %% release-v3 est mergée sur develop
    checkout develop
    merge release-v3 id: "merge release-v3"
```