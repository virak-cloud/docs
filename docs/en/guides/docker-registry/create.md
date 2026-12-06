# Create Registry

## Introduction

You can create a new private container registry from the [Docker Registry](https://panel.virakcloud.com/docker-registry) page. A new registry is always provisioned in the active datacenter selected in the top bar of the dashboard, so make sure the target datacenter is selected before you start.

<DarkModeImage
  dark-src="/images/guides/en/dark/docker-registry/create-registry-modal.webp"
  light-src="/images/guides/en/light/docker-registry/create-registry-modal.webp"
  alt="Create Container Registry Modal"
/>

## Prerequisites

- Select your target datacenter from the top bar of the dashboard.
- Ensure Docker Registry access is enabled on your account and you have no unpaid debt.
- Ensure no other registry in the active datacenter is currently in the **Creating** state.

## Selecting a Plan

The **Create Container Registry** modal lists the plans available in your active datacenter. Each plan card shows:

- **Plan Name**
- **Storage Quota** (in GB)
- **Monthly Bandwidth** (in GB)
- **Hourly Price** (in IRR)

Choose a plan that matches your expected storage and monthly transfer needs. You can upgrade your plan later from the [Details & Management](./details.md) page.

## Registry Name

Enter a unique name in the **Registry Name** field. The name must follow these rules:

- Use English characters only (no spaces or Persian/Arabic characters)
- Be between 3 and 50 characters long
- Start with a lowercase letter or digit and contain only lowercase letters, digits, hyphens (`-`), or underscores (`_`), such as `my-registry` or `app_images_01`

::: info Note
You do not enter a username or password during creation. Once the registry is ready, the platform generates your registry host, project name, username, and password automatically and displays them on the [Details & Management](./details.md) page.
:::

## Submitting and Provisioning

After selecting a plan and entering a valid name, click **Confirm**. Your new registry appears in the [Registry List](./list.md) with the **Creating** status and changes to **Active** once provisioning finishes. Until it becomes **Active**, the details and delete actions remain disabled.


## Next Steps

Once your registry is **Active**, open [Details & Management](./details.md) to copy your credentials or follow [CLI & Integration](./cli-and-integration.md) to start pushing and pulling images.
