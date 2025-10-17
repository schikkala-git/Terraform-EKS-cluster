# Terraform-EKS-cluster
/** Multi-AZ HA: The vpc module created subnets across 3 AZs and eks module places managed control-plane across AZs (EKS control plane is managed by AWS in multiple AZs). Worker nodes are in private subnets spread across AZs (node group desired_count=3 will place nodes across AZs). That gives high availability for both control plane & worker plane.

Node scaling: I used managed node groups. You can add additional node groups for different instance types or for GPU workloads.

Security: Consider using private endpoint for EKS cluster (endpoint_private_access = true and endpoint_public_access = false) for production, and enable proper security groups and EKS IAM roles. The module exposes many options you can tune.

Auth & RBAC: terraform-aws-modules/eks/aws handles the node IAM auth mapping by default (manage_aws_auth). For further RBAC (service accounts with IRSA) see the module docs and create aws_iam_role for service accounts.

Cluster autoscaler / node termination handling: For production HA, deploy the Kubernetes Cluster Autoscaler and the AWS Node Termination Handler (via Helm) — they are not included above to keep example concise. You can add them with the helm provider or helm_release resources.

Kubernetes provider timing: the kubernetes provider is configured using data.aws_eks_cluster and data.aws_eks_cluster_auth. If Terraform complains about provider race conditions, ensure depends_on = [module.eks] present in the data sources as shown.

How to run

Export AWS creds or use an AWS profile/role:

export AWS_PROFILE=your-profile or set AWS_ACCESS_KEY_ID / AWS_SECRET_ACCESS_KEY.

terraform init

terraform plan -out=tfplan

terraform apply tfplan. **//