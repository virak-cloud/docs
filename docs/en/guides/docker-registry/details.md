# Registry Details and Management

## Introduction

The details page brings together connection credentials, storage and pull metrics, repository and tag management, password rotation, plan upgrades, and registry deletion. To open it, click the **Details** icon next to a registry in the [Registry List](./list.md).

The top banner displays the registry name, current status, datacenter, creation date, and last sync time, along with three management actions: **Change Password**, **Upgrade Plan**, and **Delete**.

## Change Password

To generate a new password, click **Change Password** in the top banner and confirm the prompt. The platform generates a new password automatically and updates both **Registry Access Credentials** and the **Docker CLI Quickstart** commands right away.

::: warning Note
Changing the password invalidates the previous password immediately. Update any active `docker login` sessions, CI/CD pipelines, and Kubernetes `imagePullSecrets` with the new credentials.
:::

## Upgrade Plan

If you need more storage or monthly bandwidth, you can upgrade your plan without recreating the registry or losing stored images:

1. Click **Upgrade Plan** in the top banner.
2. Check your current plan at the top of the dialog and pick a new plan based on storage, monthly bandwidth, and hourly price.
3. Click **Confirm** to apply the upgrade.

<DarkModeImage
  dark-src="/images/guides/en/dark/docker-registry/registry-upgrade-plan.webp"
  light-src="/images/guides/en/light/docker-registry/registry-upgrade-plan.webp"
  alt="Upgrade Docker Registry Plan Modal"
/>

## Delete Registry

1. Click **Delete** in the top banner (or in the [Registry List](./list.md)).
2. Type the exact registry name in the confirmation dialog and click **Confirm**.

::: danger Warning
Deleting a registry is permanent and cannot be undone. All repositories, container images, and tags inside it are permanently deleted.
:::

## Overview and Usage

Above the tabs, three summary cards show your current usage:

- **Storage Used**: Occupied space, total storage quota, and usage percentage.
- **Artifacts Pulled**: Total pull count (the pull limit is unlimited).
- **Active Plan**: Current plan name, hourly price, and monthly bandwidth cap.

## Details Tab

The **Details** tab displays two cards side by side:

<DarkModeImage
  dark-src="/images/guides/en/dark/docker-registry/registry-details-overview.webp"
  light-src="/images/guides/en/light/docker-registry/registry-details-overview.webp"
  alt="Docker Registry Details Tab Overview"
/>

### Registry Access Credentials

This card holds the credentials required to connect via Docker CLI, Kubernetes, Docker Compose, or CI/CD pipelines, each with a **Copy** button:

- **Registry Host**
- **Project Name**
- **Username**
- **Password** (hidden by default; use the eye icon to reveal it or copy it directly)

::: warning Security
Keep these credentials confidential, as anyone holding them can pull from and push to your private registry. If they are exposed, click **Change Password** in the top banner immediately.
:::

### Docker CLI Quickstart

This card provides four ready-to-copy commands (`docker login`, `docker tag`, `docker push`, and `docker pull`) pre-filled with your registry values. See [CLI & Integration](./cli-and-integration.md) for a complete walkthrough.

## Repositories Tab

Use the **Repositories** tab to browse, search, and manage image repositories in your registry.

<DarkModeImage
  dark-src="/images/guides/en/dark/docker-registry/registry-repositories.webp"
  light-src="/images/guides/en/light/docker-registry/registry-repositories.webp"
  alt="Docker Registry Repositories Tab"
/>

Each repository row shows the repository name and full path, artifact count, pull count, creation date, and last modified timestamp.

### Deleting a Repository

Click the trash icon next to a repository and type its exact name in the confirmation dialog to permanently delete that repository and all artifacts inside it.

### Viewing Repository Artifacts

Expanding a repository row loads its artifacts, showing attached tags, a shortened `Digest`, OS and architecture (such as `linux / amd64`), size, push timestamp, and latest pull timestamp. You can also delete individual artifacts from this list.

<DarkModeImage
  dark-src="/images/guides/en/dark/docker-registry/registry-artifacts-list.webp"
  light-src="/images/guides/en/light/docker-registry/registry-artifacts-list.webp"
  alt="Expanded Repository Artifacts List"
/>

When an artifact has more than two tags, a `+N` badge appears; clicking it lets you copy the remaining tags or jump straight to tag details.

::: info Size units note
Artifact sizes are displayed in decimal units (`KB`, `MB`, `GB`), while total **Storage Used** in the summary card uses binary units, so displayed numbers may differ slightly.
:::

### Artifact Details and Tag Management

Click an artifact's `Digest` or the eye icon to open **Artifact Details**, which has four sections:

<DarkModeImage
  dark-src="/images/guides/en/dark/docker-registry/registry-artifact-details.webp"
  light-src="/images/guides/en/light/docker-registry/registry-artifact-details.webp"
  alt="Artifact Details Modal"
/>

1. **Digest & Pull Command**: The full SHA-256 `Digest` and a copyable `docker pull` command for that artifact (by tag or digest).
2. **General Specifications**: Technical metadata including artifact type, media type, size, OS/architecture, build/push/pull timestamps, author, and supported platforms for multi-arch images.
3. **Tags**: Lists all tags attached to the artifact along with **Immutable** (locked) or **Mutable** status, push/pull timestamps, a delete button, and **Add Tag**.
   - To add a tag, click **Add Tag** and enter a name between 1 and 128 characters (starting with an English letter, digit, or `_`, containing only English letters, digits, `_`, `.`, or `-`). Duplicate tag names within the same repository are rejected.
   - Deleting **Immutable** tags may be restricted by registry rules.
4. **Container Configuration**: Runtime image metadata such as `Entrypoint`, `CMD`, `Working Directory`, `User`, exposed ports, environment variables, and labels.
