# Docker Registry

## Introduction

Virak Cloud **Docker Registry** provides a private, managed space for storing, versioning, and distributing container images. You do not need to install or maintain registry infrastructure yourself; you can store Docker images in your selected datacenter and access them from Docker CLI, cloud servers, Kubernetes clusters, or CI/CD pipelines.

## Key Features

- **Dedicated storage per datacenter**: Each registry is created in your selected datacenter with storage capacity and monthly bandwidth matching your chosen plan, along with unlimited image pulls.
- **Ready-to-use credentials and Quickstart**: Once your registry is active, the host address, project name, username, password, and ready-to-copy Docker CLI commands are available in the panel.
- **Repository and tag management**: Browse repositories, inspect artifacts and container configuration metadata, add new tags, and remove old tags or artifacts directly from the details page.
- **Non-disruptive plan upgrades**: As your image storage or monthly bandwidth grows, you can upgrade your plan from the details page without recreating the registry.
- **Works across your infrastructure and tooling**: Pull private images into your Virak Cloud [cloud servers](/en/guides/instances/details), Kubernetes clusters (via `imagePullSecrets`), Docker Compose setups, and CI/CD pipelines.

## Core Concepts

- **Registry Host**: The server address of your private registry, used with `docker login` and at the beginning of image paths.
- **Project Name**: An isolated namespace assigned automatically to your registry. All repositories and images live under this namespace in the format `` `<Registry Host>/<Project Name>/<Repository>` ``.
- **Repository**: A logical group holding different versions of a container image (such as `backend-api` or `web-app`).
- **Artifact and Digest**: A specific image build stored inside a repository, uniquely identified by a `Digest` (such as `` `sha256:...` ``).
- **Tag**: A readable label (such as `latest` or `v1.0.0`) attached to an artifact to make referencing images easier. An artifact can have multiple tags.

## In This Section

- [Registry List](./list.md)
- [Create Registry](./create.md)
- [Details & Management](./details.md)
- [CLI & Integration](./cli-and-integration.md)
