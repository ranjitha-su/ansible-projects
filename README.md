# ansible-projects

A collection of Ansible playbooks for automating infrastructure deployments across AWS EC2, AWS EKS, and DigitalOcean. This repo covers four independent deployment scenarios — Nginx on Kubernetes, Nexus Sonatype Repository, a Java/MySQL application via Docker Compose, and a Node.js app on DigitalOcean.

---

## Shared Files

**`project-vars.yaml`** — Centralised variable file referenced by all playbooks. Stores values such as image versions, ports, usernames, and other environment-specific config so playbooks stay clean and reusable.

**`hosts`** — Static Ansible inventory. Defines target hosts manually by IP or hostname. Used for DigitalOcean and other non-AWS targets.

**`inventory_aws_ec2.yaml`** — Dynamic inventory configuration using the [AWS EC2 Ansible plugin](https://docs.ansible.com/ansible/latest/collections/amazon/aws/aws_ec2_inventory.html). Automatically discovers and groups EC2 instances based on tags, regions, and filters — no need to hardcode IPs for AWS targets.

**`ansible.cfg`** — Project-level Ansible configuration. Typically sets the default inventory path, remote user, SSH key, and other runtime defaults so you don't need to pass flags on every command.

---

## Playbooks

---

### 1. Deploy Nginx to AWS EKS — `deploy-to-k8s-playbook.yaml`

Automates the deployment of **Nginx** to an AWS EKS (Elastic Kubernetes Service) cluster. Creates a dedicated Kubernetes namespace and applies a Nginx manifest (Deployment + Service).

**Prerequisites:**
- `kubernetes.core` Ansible collection (`ansible-galaxy collection install kubernetes.core`)
- Python `kubernetes` package (`pip install kubernetes`)
- A valid kubeconfig file for your EKS cluster

**What it does:**
1. Creates the `my-app` namespace on the EKS cluster (idempotent).
2. Applies `nginx-combined-config.yaml` into the `my-app` namespace.
nginx-combined-configl.yaml can be found here:
`https://gitlab.com/ranjitha-projects/bootcamp-submissions/kubernetes-demo-deploying-project/-/blob/main/nginx-combined-config.yaml?ref_type=heads`


**Run:**
```bash
ansible-playbook deploy-to-k8s-playbook.yaml
```

**Verify:**
```bash
kubectl get pods -n my-app
kubectl get svc -n my-app

http://<service-LB-External-Address>:8080
```

> Update the `kubeconfig` and `kubernetes manifest` paths inside the playbook to match your local environment before running.

Related repositories:
AWS EKS cluster creation:\
https://gitlab.com/ranjitha-projects/infrastructure/terraform-learn/-/tree/feature/tf-with-eks?ref_type=heads
---

### 2. Deploy Nexus Sonatype Repository — `deploy-nexus-playbook.yaml`

Automates the installation and configuration of **Nexus Repository Manager** (Sonatype) on an EC2 instance. Nexus is used as a private artifact repository for Maven, npm, Docker, and other package managers.

**Prerequisites:**
- EC2 instance reachable via SSH
- Target host defined in `hosts` or discoverable via `inventory_aws_ec2.yaml`
- Java installed on the target (or handled by the playbook)

**What it does:**
1. Connects to the target EC2 instance.
2. Downloads and installs Nexus Repository Manager.
3. Configures Nexus as a service and starts it.

**Run:**
```bash
ansible-playbook deploy-nexus-playbook.yaml -i hosts
```

**Verify:**

Once the playbook completes, Nexus is accessible at:
```
http://<your-ec2-ip>:8081
```

---

### 3. Deploy Java/MySQL App via Docker Compose — `deploy-docker-ec2-user-playbook.yaml` & `deploy-docker-new-user-playbook.yaml`

Installs Docker and Docker Compose
Deploys a **Java application with a MySQL database** to an EC2 instance using **Docker Compose**. Two playbook variants handle different user contexts on the target server:

`deploy-docker-ec2-user-playbook.yaml` - Deploys using default `ec2-user`
`deploy-docker-new-user-playbook.yaml` - Creates a custom Linux user before deployment

**Prerequisites:**
- EC2 instance
- App image available in a container registry (e.g. Docker Hub, ECR)

**What it does:**
1. Connects to the EC2 instance as the appropriate user.
2. Copies the `docker-compose.yaml` on the remote host.
3. Pulls the latest images and deployes the app with `docker compose up -d`.

**Run:**
```bash
# For ec2-user (standard AWS AMI)
ansible-playbook deploy-docker-ec2-user-playbook.yaml -i inventory_aws_ec2.yaml

# For a custom created linux user
ansible-playbook deploy-docker-new-user-playbook.yaml -i inventory_aws_ec2.yaml
```

**Verify:**
```bash
# SSH into the instance and check running containers
docker ps

# Check application logs
docker compose logs -f
```

---

### 4. Deploy Node.js App to DigitalOcean — `deploy-nodejsapp-playbook.yaml`

Automates the deployment of a **Node.js application** to a DigitalOcean Droplet. Handles dependency installation and process management so the app runs persistently.

**Prerequisites:**
- DigitalOcean Droplet reachable via SSH
- Droplet IP/hostname defined in the `hosts` static inventory

**What it does:**
1. Connects to the DigitalOcean Droplet.
2. Installs Node.js dependencies via `community.general.npm` module.
3. Starts the application via `ansible.builtin.command` module.

**Run:**
```bash
ansible-playbook deploy-nodejsapp-playbook.yaml -i hosts
```

**Verify:**
```bash
ps aux | grep node
```

---

## General Prerequisites

All playbooks require:

- Ansible installed on control node/laptop `>= 2.12`
- Python `>= 3.8`
- SSH key pair configured for your target hosts
- AWS credentials configured (for EC2/EKS playbooks) via `~/.aws/credentials` or environment variables

Install all required Ansible collections at once:

```bash
ansible-galaxy collection install kubernetes.core amazon.aws community.docker
```
