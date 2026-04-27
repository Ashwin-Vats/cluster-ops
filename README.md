# cluster-ops

This repository contains Ansible playbooks and configurations for provisioning and managing Kubernetes clusters using kOps on AWS.

## Prerequisites

- Ansible >= 2.9
- Python 3
- AWS CLI configured with appropriate permissions
- Terraform installed (for getting outputs)

## Directory Structure

```
cluster-ops/
├── ansible.cfg              # Ansible configuration
├── inventory/
│   └── hosts.ini           # Inventory file
├── playbooks/
│   ├── install-tools.yml   # Install kOps, kubectl, Helm, ArgoCD CLI
│   ├── cluster-create.yml  # Create kOps cluster
│   ├── cluster-upgrade.yml # Upgrade cluster
│   ├── cluster-destroy.yml # Destroy cluster
│   └── addons-bootstrap.yml # Install cluster add-ons
│   ├── tasks/
│   │   └── install_awscli.yml
│   └── templates/
│       ├── cluster.yaml.j2
│       └── letsencrypt-issuer.yaml.j2
└── README.md
```

## Quick Start

### 1. Install Required Tools

```bash
cd cluster-ops
ansible-playbook playbooks/install-tools.yml
```

### 2. Create Kubernetes Cluster

**Note**: Ensure Terraform infrastructure is deployed first.

```bash
# Set environment variables for IAM roles (get from Terraform outputs)
export AWS_EXTERNAL_DNS_ROLE_ARN="arn:aws:iam::123456789012:role/dev-external-dns"
export AWS_CERT_MANAGER_ROLE_ARN="arn:aws:iam::123456789012:role/dev-cert-manager"
export AWS_CLUSTER_AUTOSCALER_ROLE_ARN="arn:aws:iam::123456789012:role/dev-cluster-autoscaler"
export AWS_LBC_ROLE_ARN="arn:aws:iam::123456789012:role/dev-aws-load-balancer-controller"

# Create cluster
ansible-playbook playbooks/cluster-create.yml -e env=dev
```

### 3. Bootstrap Add-ons

```bash
ansible-playbook playbooks/addons-bootstrap.yml -e env=dev
```

## Playbooks

### install-tools.yml
Installs required CLI tools:
- AWS CLI v2
- kubectl (v1.28.0)
- kOps (v1.28.0)
- Helm (v3.13.0)
- ArgoCD CLI (v2.8.0)

### cluster-create.yml
Creates a HA Kubernetes cluster using kOps:
- 3 master nodes (multi-AZ, t3.medium)
- 3+ worker nodes (t3.medium, private subnets)
- Calico networking
- Private topology with bastion
- KMS encryption at rest
- IRSA enabled

**Variables**:
- `env`: Environment name (dev/stage/prod)
- `k8s_version`: Kubernetes version (default: 1.28.0)

### cluster-upgrade.yml
Performs rolling upgrades of the cluster:
- Updates Kubernetes version
- Rolling update of nodes
- Validation after upgrade

### cluster-destroy.yml
Destroys the kOps cluster and cleans up resources.

### addons-bootstrap.yml
Installs essential cluster add-ons:
- Metrics Server
- NGINX Ingress Controller
- AWS Load Balancer Controller
- External DNS (with IRSA)
- Cert Manager (with Let's Encrypt)
- Sealed Secrets
- Cluster Autoscaler (with IRSA)

## Kubernetes Version Selection

**Version: 1.28.0**

**Rationale**:
- Stable LTS version with long-term support
- Compatible with current kOps and add-on versions
- Security patches available until April 2025
- Not the absolute latest to avoid instability
- Well-tested with AWS integrations

## Security Features

- **Private topology**: All nodes in private subnets
- **Bastion access**: Secure SSH access via bastion host
- **KMS encryption**: Secrets encrypted at rest
- **IRSA**: Secure service account access to AWS APIs
- **Network policies**: Calico enforces network segmentation

## Runbooks

### Provisioning New Environment

1. **Deploy Infrastructure** (infra-live):
   ```bash
   cd ../infra-live/dev
   make init
   make plan
   make apply
   ```

2. **Install Tools**:
   ```bash
   cd ../cluster-ops
   ansible-playbook playbooks/install-tools.yml
   ```

3. **Create Cluster**:
   ```bash
   ansible-playbook playbooks/cluster-create.yml -e env=dev
   ```

4. **Bootstrap Add-ons**:
   ```bash
   ansible-playbook playbooks/addons-bootstrap.yml -e env=dev
   ```

### Upgrading Cluster

1. **Update k8s_version in playbook**:
   ```yaml
   new_k8s_version: "1.28.1"
   ```

2. **Run upgrade**:
   ```bash
   ansible-playbook playbooks/cluster-upgrade.yml -e env=dev
   ```

### Recovery Procedures

**Cluster Unresponsive**:
1. Check kOps status: `kops validate cluster <name>`
2. Rolling update: `kops rolling-update cluster <name> --yes`
3. If failed, recreate: `ansible-playbook playbooks/cluster-create.yml -e env=dev`

**Add-on Issues**:
1. Reinstall specific add-on: `helm upgrade --install <addon> <chart>`
2. Check logs: `kubectl logs -n <namespace> deployment/<addon>`

### Cleanup

```bash
ansible-playbook playbooks/cluster-destroy.yml -e env=dev
```

## Troubleshooting

**kOps validation fails**:
- Check AWS credentials: `aws sts get-caller-identity`
- Verify VPC/subnet configuration
- Check security groups allow traffic

**Helm installs fail**:
- Update repos: `helm repo update`
- Check RBAC permissions
- Verify IRSA role ARNs are correct

**DNS issues**:
- Verify Route53 hosted zone
- Check external-dns service account
- Validate IAM permissions

## Monitoring

After bootstrap, monitor cluster health:
```bash
kubectl get nodes
kubectl get pods -A
kubectl cluster-info
```
