# Git Flow and Deployment Strategy

## Overview

This document outlines the branching strategy, versioning scheme, and deployment workflow for the project.

## Branches

### Main Branches

- **main** - Production-ready code
  - Reflects the current production environment
  - Only receives merge commits from `develop`
  - Protected branch with strict merge requirements

- **develop** - Staging/Recette environment
  - Integration branch for features
  - Receives squash & merge commits from feature branches
  - Continuously deployed to staging environment

### Release Branches

- **release-v{X}** - Temporary branches for future major/minor versions
  - Created when development begins on version n+2 while version n is still in progress
  - Example: Create `release-v2` to begin work on V2 while MVP (V1) is being completed
  - Features for the future version are temporarily merged here
  - Once the current version is released and `develop` transitions to the new version, these branches can be merged or replaced

### Hotfix Branches

- **hotfix/*** - Emergency production fixes
  - Branched from `main`
  - Merge via **merge commit** to `main`
  - Also merge via **merge commit** to `develop` to keep branches in sync

## Merge Strategies

| Source | Destination | Merge Type |
|--------|-------------|------------|
| Feature branches | develop | Squash & Merge |
| develop | main | Merge Commit |
| hotfix | main | Merge Commit |
| hotfix | develop | Merge Commit |

## Release Schedule

- **Production (main)**: Approximately every 3 months
- **Staging (develop)**: Continuous deployment on every commit

## Versioning

Format: `[MAJOR.MINOR].[PATCH]`

- **MAJOR.MINOR** increments: Triggered by features
- **PATCH** increments: Triggered by fixes, chores, documentation, refactors, CI/CD changes, etc.

Versioning follows semantic versioning principles with automation via GitVersion and semantic-release.

## Deployment Workflow

The production deployment process follows these automated steps:

1. **Merge to Main**
   - Merge `develop` into `main` using a merge commit
   - This triggers the CI/CD pipeline

2. **Generate Version Tag**
   - GitVersion generates a new version tag based on commit history and versioning rules
   - Tag is created and pushed to the repository

3. **Generate Release Notes**
   - semantic-release automatically generates release notes based on commits
   - Notes are published to the GitHub release page
   - The release corresponds to the generated version tag

4. **Deploy to Production**
   - Deployment to production environment is automatically triggered following release notes generation
   - Deployment uses the generated version tag for traceability