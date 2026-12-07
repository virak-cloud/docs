# Docker Registry List

## Introduction

On the [Docker Registry](https://panel.virakcloud.com/docker-registry) page, you can view all registries created in your active datacenter, search or filter them by name and status, open a registry's details page, or delete a registry.

<DarkModeImage
  dark-src="/images/guides/en/dark/docker-registry/registry-list.webp"
  light-src="/images/guides/en/light/docker-registry/registry-list.webp"
  alt="Docker Registry List"
/>

## Table Columns

Each row in the list displays the following details:

- **Number**: Row index.
- **Name**: The name you chose when creating the registry.
- **Creation Date**: The date the registry was created.
- **Status**: The current state of the registry. Hover over the status icon to see its label.
- **Actions**: Buttons to view registry details or delete the registry.

## Registry Statuses

Depending on its lifecycle stage or active operation, a registry appears in one of these states:

- **Active**: The registry is ready for use.
- **Creating**: The registry is being provisioned.
- **Upgrading**: A plan upgrade is being applied.
- **Changing password**: A new password is being configured and synced.
- **Deleting**: The registry is being removed.
- **Suspended / Suspending / Unsuspending**: The registry is suspended due to account limits or status changes, or is transitioning between active and suspended states.
- **Failed**: Creation or processing encountered an error.

## Actions

Two actions are available in the **Actions** column for each registry:

- **Details**: Opens the [Registry Details](./details.md) page to view access credentials, Quickstart commands, repositories, password rotation, and plan upgrades. Available when the registry is **Active**, **Upgrading**, or **Changing password**.
- **Delete**: Permanently deletes the registry and all images inside it after you confirm by typing the registry name.

::: info Note
**Change Password** and **Upgrade Plan** are located inside the [Registry Details](./details.md) page rather than in the list table.
:::

## Creating a New Registry

To [create a new registry](./create.md), click **Create Container Registry** at the top of the page. While another registry in the same datacenter is in the **Creating** state, creating a new registry is temporarily disabled.
