# Docker Hub Image Migration Guide 

A comprehensive guide for migrating Docker Hub artifacts between organizations 

---

## 1. Executive Overview

This guide covers bulk migration of Docker Hub images from one organization to another. Common scenarios include:

- **Acquisition integration**: Moving images from an acquired company's Docker Hub org to the acquirer's org
- **Organizational restructuring**: Consolidating multiple corporate entities into a single org
- **Separation events**: Splitting images between divested business units
- **Brand consolidation**: Retiring legacy org names and consolidating under a new corporate entity

**Key principle**: Images are copied (not moved), preserving all metadata, multi-architecture support, and integrity. The source repository can be retained or deprecated post-migration.

---

## 2. Prerequisites: WHO, WHAT, WHEN, WHERE

### 2.1 WHO - Organizational Roles & Responsibilities

#### Required Personnel

| Role | Responsibility | Privileges Needed |
|------|-----------------|-------------------|
| **Source Org Admin** | Inventory audit, access coordination | Full admin access to source Docker Hub org; can generate access tokens |
| **Destination Org Admin** | Repository preparation, settings configuration | Full admin access to destination Docker Hub org |
| ** Engineer** | Tool execution, verification | Push access to destination org; pull access to source org |
| **Security/Operations** | Access control review, webhook reconfiguration | Knowledge of integrations and deployment pipelines |
| **DevOps Team Lead** | Reference updates, deployment reconfiguration | Knowledge of all image consumers and deployment infrastructure |

#### Access Requirements

- **Pull access to source org**: Required for reading image manifests and metadata
- **Push access to destination org**: Required to create/update repositories and upload images
- **Docker Hub API token**: Generate personal access tokens for each team member with minimal required scope
  - Recommended scopes: `read` (source), `write` (destination)
  - Avoid `all` scope; apply principle of least privilege
- **Registry credentials**: Configure authentication on migration tool environment

### 2.2 WHAT - Artifact Inventory & Scope

#### Pre-Migration Audit

Before starting, inventory ALL artifacts to migrate:

```bash
# List all repositories in source org
# Use Docker Hub API or web UI: https://hub.docker.com/orgs/{ORG}/repositories
```
**Questions to answer:**

- How many repositories are in the source org?
- How many unique tags/images per repository?
- Are there multi-architecture images (linux/amd64, linux/arm64, etc.)?
- Which images are actively used in production? Development? Deprecated?
- Are there untagged images (digests only)? These cannot be migrated with standard tools.
- What is the total data volume? (Affects timeline and tool choice)
- Are any repositories private? Do they require special auth credentials?

#### Categorize Artifacts

Create an inventory.

Things to consider
| Repository | Tags | Multi-Arch | Size (GB) | Status | Notes |
|---|---|---|---|---|---|
| api | v1.0.0, v1.1.0, latest | Yes (amd64, arm64) | 1.2 | Active | Production API |
| web | v2.5.0, v2.6.0, stable | No | 0.8 | Deprecated | Use neworg/web instead |
| worker | v3.0.0 | Yes (amd64, arm64, arm/v7) | 2.1 | Active | Background jobs |

#### Migration Phases

| Phase | Duration | Timing | Owner |
|-------|----------|--------|-------|
| **Planning & Audit** | 1-2 weeks | Before M&A close | Source Org Admin, DevOps Lead |
| **Tool setup & auth** | 2-3 days | Before migration | Migration Engineer |
| **Dry run** | 1 day | Before production | Migration Engineer + DevOps |
| **Production migration** | Hours to days | Off-peak window | Migration Engineer + on-call team |
| **Verification** | 1-2 days | Immediately after | DevOps Team + QA |
| **Reference updates** | 1-2 weeks | During/after migration | DevOps Team + Application teams |
| **Deprecation** | 0-30 days | After verification | Source Org Admin |

#### Scheduling Considerations

- **Off-peak hours**: Schedule migration during low-traffic periods (e.g., 2 AM - 6 AM in company timezone)
- **Team availability**: Ensure migration engineer, devops lead, and on-call support are present
- **Docker Hub maintenance**: Check https://status.docker.io/ for planned maintenance windows; avoid those times
- **Dependent deployments**: Do not schedule during active deployments or incident response
- **Freeze windows**: Consider company change freeze policies (e.g., Q4, major releases)

#### Rollback Window

- Keep source org active for **at least 72 hours** after successful verification
- This allows rapid rollback if references aren't updated correctly
- Communicate to teams: *"Source images will be deprecated on [DATE]. Please confirm all references updated."*

### 2.4 WHERE - Infrastructure & Tool Setup

#### Tool Installation

The migration requires one of:

- **`crane`** (recommended): Simpler, focused on image copying
  ```bash
  # Installation: https://github.com/google/go-containerregistry
  go install github.com/google/go-containerregistry/cmd/crane@latest
  # or download binary from releases
  ```

- **`regctl`** (alternative): More comprehensive registry management
  ```bash
  # Installation: https://github.com/regclient/regclient
  # See: https://regclient.org/usage/regctl/
  ```

**Recommendation**: Use `crane` unless your team already uses `regctl` for broader registry tasks.

#### Environment Setup

Create a dedicated migration environment:

```bash
# Machine/container for running migration scripts
# Requirements:
# - Docker CLI or crane/regctl CLI
# - Bash/shell scripting capability
# - Network access to Docker Hub registry (docker.io)
# - 10+ GB free disk space (if pulling images locally)
# - At least 2 CPU cores, 4 GB RAM

# NO LOCAL PULLING RECOMMENDED: crane and regctl operate registry-to-registry
# without pulling images to local filesystem. This is faster and safer.
```

#### Authentication Configuration

**For `crane`** (uses Docker credential helpers):

```bash
# Configure ~/.docker/config.json with credentials
docker login -u <USERNAME> -p <TOKEN>
# TOKEN: Docker Hub Personal Access Token with push/pull scope

# Verify auth:
crane auth list
```

**For `regctl`** (uses regctl config):

```bash
# Create ~/.regctl/config.json or use environment variables
# See: https://regclient.org/usage/regctl/

# Example environment-based auth:
export REGCTL_USER_HOST=docker.io
export REGCTL_USER_NAME=<USERNAME>
export REGCTL_USER_PASS=<TOKEN>
```

#### Firewall & Network

- **Outbound HTTPS (443)** to `docker.io` and `registry-1.docker.io` (required)
- **Proxy support**: If behind corporate proxy, configure tool auth to use proxy
  - For `crane`: Set `HTTP_PROXY`, `HTTPS_PROXY` environment variables
  - For `regctl`: Configure in `~/.regctl/config.json`

---

## 3. Pre-Migration Checklist

- [ ] **Inventory complete**: All repositories and tags documented
- [ ] **Legal/Compliance approval**: IP audit completed; no licensing conflicts
- [ ] **Access verified**: Source and destination org admins have credentials; migration engineer has both pull and push tokens
- [ ] **Tool installed**: `crane` or `regctl` installed and authenticated on migration machine
- [ ] **Documentation updated**: App team has list of images to migrate with new org references
- [ ] **Dry run completed**: Test migration of 2-3 repositories successful
- [ ] **Rollback plan documented**: Teams know how to revert to old org if needed
- [ ] **Maintenance window scheduled**: Off-peak window booked and communicated
- [ ] **On-call team briefed**: Support knows what's happening; escalation path defined
- [ ] **Deprecation timeline communicated**: Teams informed of source org deprecation date

---

## 4. Migration Execution
**Use case**: One-off migration or testing
### [4.1 Migrate a Single Image Tag] (https://docs.docker.com/docker-hub/repos/manage/hub-images/bulk-migrate/#migrate-a-single-image-tag)

**Use case**: Single repository with multiple versions/tags
### [4.2 Migrate All Tags for a Repository] (https://docs.docker.com/docker-hub/repos/manage/hub-images/bulk-migrate/#migrate-by-digest)



**Use case**: Bulk org migration; multiple repos
### [4.3 Migrate Multiple Repositories] (https://docs.docker.com/docker-hub/repos/manage/hub-images/bulk-migrate/#migrate-multiple-repositories)

## 5. Post-Migration Verification

### [ 5.1 Verify Single Image] (https://docs.docker.com/docker-hub/repos/manage/hub-images/bulk-migrate/#basic-digest-verification)

### [5.2 Verify Multi-Architecture Images] (https://docs.docker.com/docker-hub/repos/manage/hub-images/bulk-migrate/#multi-arch-verification)

### [5.3 Batch Verification] (https://docs.docker.com/docker-hub/repos/manage/hub-images/bulk-migrate/#multi-arch-verification)

## 6. Post-Migration Configuration

After verifying images are in the destination org:

### [6.1 Copy Repository Metadata] (https://docs.docker.com/docker-hub/repos/manage/hub-images/bulk-migrate/#complete-the-migration)