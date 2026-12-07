# Docker CLI and Infrastructure Integration

This guide covers authenticating with your private registry using **Docker CLI**, pushing and pulling images, and deploying private images on Virak Cloud **Cloud Servers**.

## Prerequisites and Credentials

Before starting, make sure you have:

- An active registry in your target datacenter (if you have not created one yet, see [Create Registry](./create.md))
- Docker installed and running locally or in your CI/CD environment
- Your registry credentials from the **Details** tab in [Registry Details](./details.md): **Registry Host**, **Project Name**, **Username**, and **Password**

<DarkModeImage
  dark-src="/images/guides/en/dark/docker-registry/registry-credentials-quickstart.webp"
  light-src="/images/guides/en/light/docker-registry/registry-credentials-quickstart.webp"
  alt="Registry Access Credentials and Docker CLI Quickstart"
/>

## Working with Docker CLI

On the **Details** tab, the **Docker CLI Quickstart** card provides these four commands pre-filled with your registry details.

### 1. Log in to the Registry

Use the login command from Quickstart:

```bash
docker login <registry_host> -u <username> -p <password>
```

To avoid storing your password in shell history or CI/CD logs, pass it over standard input with `--password-stdin`:

```bash
echo "<password>" | docker login <registry_host> -u <username> --password-stdin
```

When you see `Login Succeeded`, your session is ready to push and pull images.

### 2. Tag or Build Your Image

Images pushed to Virak Cloud Docker Registry must use this path format:

```text
<registry_host>/<project_name>/<repository>:<tag>
```

Tag an existing local image:

```bash
docker tag my-image:latest <registry_host>/<project_name>/my-image:latest
```

Or specify the full path when building with `docker build`:

```bash
docker build -t <registry_host>/<project_name>/my-image:v1.0.0 .
```

::: info Note
Tag names must be 1 to 128 characters long, start with an English letter, digit, or `_`, and contain only English letters, digits, `_`, `.`, and `-`.
:::

### 3. Push the Image (`docker push`)

```bash
docker push <registry_host>/<project_name>/my-image:latest
```

If the `my-image` repository does not exist yet, the first `docker push` creates it automatically in the **Repositories** tab.

### 4. Pull the Image (`docker pull`)

Pull by tag:

```bash
docker pull <registry_host>/<project_name>/my-image:latest
```

Or pull an exact immutable version by its `Digest` (copyable from Artifact Details in [Details & Management](./details.md)):

```bash
docker pull <registry_host>/<project_name>/my-image@sha256:<digest>
```

## Using Private Images on Virak Cloud Servers

### 1. Connect via SSH and Install Docker

Copy your server's `IPv4` address from [Cloud Server Details](/en/guides/instances/details) and connect with your credentials or SSH key:

```bash
ssh <server_user>@<server_ipv4>
```

If Docker is not installed on Ubuntu or Debian, install and start it:

```bash
sudo apt-get update
sudo apt-get install -y docker.io
sudo systemctl enable --now docker
```

### 2. Log in, Pull, and Run the Container

```bash
echo "<password>" | docker login <registry_host> -u <username> --password-stdin
docker pull <registry_host>/<project_name>/my-image:latest
docker run -d --name my-app --restart unless-stopped -p 80:8080 <registry_host>/<project_name>/my-image:latest
```

### 3. Automating Docker Setup at Boot (`cloud-init`)

When creating a new server on [Create Cloud Server](/en/guides/instances/create/), you can enable **Initial script** (`cloud-init`) to install Docker automatically on first boot:

```yaml
#cloud-config
package_update: true
packages:
  - docker.io
runcmd:
  - systemctl enable --now docker
```

::: tip Security note
Avoid putting plaintext registry passwords inside `cloud-init` scripts, since user-data can persist in instance metadata or system logs. Authenticate after boot over SSH or through your CI/CD pipeline.
:::
