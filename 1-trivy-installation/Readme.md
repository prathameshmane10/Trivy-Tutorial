# Trivy Installation on AWS EC2 (Ubuntu)

This guide explains what Trivy is, why it is used, and how to install it on an AWS EC2 instance running Ubuntu.

## What is Trivy?

Trivy is an open-source security scanner used in DevSecOps pipelines. It can scan:

- Docker images
- File systems
- Git repositories
- Kubernetes clusters
- Software Bill of Materials (SBOM) files

Trivy detects vulnerabilities (CVEs), misconfigurations, secrets, and license issues. It is lightweight, fast, and commonly used in CI/CD security workflows.

## Why Use Trivy?

- Secure container images before deployment
- Detect high-risk vulnerabilities early
- Integrate with tools such as GitHub Actions, Jenkins, GitLab CI/CD, and Azure DevOps
- Support DevSecOps and cloud security practices

## Prerequisites

- An AWS EC2 instance running Ubuntu
- SSH access to the instance
- A user account with `sudo` privileges

## Install Trivy

### 1. Update the Ubuntu package index

Run:

```bash
sudo apt-get update -y
```

**Example: updating the Ubuntu package index**

![Ubuntu package update](./images/Installation-1.png)

### 2. Install the required packages

Install `wget` and `gnupg`:

```bash
sudo apt-get install -y wget gnupg
```

`wget` downloads files, while `gnupg` verifies package signatures.

**Example: installing `wget` and `gnupg`**

![Installing wget and gnupg](./images/Installation-2.png)

### 3. Add the Trivy repository

Download Aqua Security's public key, convert it to a GPG keyring, and add the official Trivy repository:

```bash
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key \
  | gpg --dearmor \
  | sudo tee /usr/share/keyrings/trivy.gpg > /dev/null

echo "deb [signed-by=/usr/share/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb generic main" \
  | sudo tee /etc/apt/sources.list.d/trivy.list
```

### 4. Refresh the package index and install Trivy

```bash
sudo apt-get update
sudo apt-get install -y trivy
```

This refreshes APT so that it can find the new repository and installs Trivy.

**Example: adding the repository and installing Trivy**

![Adding the Trivy repository and installing Trivy](./images/Installation-3.png)

## Verify the Installation

Check the installed Trivy version:

```bash
trivy --version
```

The installation screenshot shows Trivy version `0.77.0`:

```text
trivy 0.77.0
```

## Run a Test Scan

Scan the latest Nginx Docker image:

```bash
trivy image nginx:latest
```

Trivy downloads the image if it is not already available locally and reports any detected vulnerabilities.

## Author

Prathamesh Mane