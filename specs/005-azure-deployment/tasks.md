# Tasks: Azure Deployment (OCP 4.22 + RHOAI + GPU)

## Prerequisites
- [x] Create vars/rhoai-azure.yml with correct Azure settings
- [x] Add azure to agnosticd_cloud_providers list in agnosticd-v2 setup_runtime.yml
- [x] Install Azure CLI (already present at v2.93.0)
- [x] Authenticate: az login via service principal (CLIENT_ID, PASSWORD, TENANT from ~/.azure_env.env)
- [x] Create ~/agnosticd-v2-secrets/secrets-whbr6.yml with correct agnosticd-v2 var names:
      - azure_service_principal, azure_password, azure_tenant, azure_subscription_id
      - az_dnszone_resource_group, base_domain

## Infrastructure Fixes (Azure-specific, no cloud_provider module)
- [x] Add vm_list: [], rhel_remote_host: "", windows_remote_hosts: "", windows_password: "" defaults
- [x] Add install_bastion: false (no bastion VM created for Azure IPI)
- [x] Add bastion_setup_student_user: false (lab-user doesn't exist in EE container)
- [x] Add host_ocp4_installer_install_openshift: false (skip re-install on subsequent runs)
- [x] Add control_plane_instance_type: Standard_D8s_v3 (required for install-config.yaml)
- [x] Add azure_dns_zone, azure_resource_group vars for cert-manager Azure DNS01 validation
- [x] Create /home/root symlink (EE runs as root but home path is /root/ not /home/root/)
- [x] Write osServicePrincipal.json to /root/.azure/ for OCP installer credential loading
- [x] Set HOME=/root in OCP installer environment (so installer finds /root/.azure/)
- [x] Add ignore_errors to host_ocp4_provisioner Root tasks block (sysctl permission denied in EE)
- [x] Guard Fetch kube config + Copy kubeconfig tasks with host_ocp4_installer_install_openshift
- [x] Fix host_ocp4_installer_info kubeadmin-password slurp (read from output dir when skipped)
- [x] Add localhost to bastions group in post_infra.yml (no real bastion for Azure IPI)
- [x] Remove ocp4_workload_machinesets from workloads (no Azure implementation)
- [x] Add Azure GPU MachineSet creation to ocp4_workload_rhoai role (Standard_NC4as_T4_v3)
- [x] Add NFD CR creation retry loop (20×30s) — CRD not ready immediately after ArgoCD deploy
- [x] Scale workers to Standard_D8s_v3×2 for RHOAI dashboard CPU headroom

## DNS
- [x] Create DNS sub-zone rhoai01azure.whbr6.azure.redhatworkshops.io in openenv-whbr6
- [x] Add NS delegation in parent zone whbr6.azure.redhatworkshops.io

## Validation Role Fix
- [x] Fix validate_rhoai check 6: use dict2items for nvidia.com/gpu key
      (Jinja2 map(attribute=) cannot handle keys with dots and slashes)

## Results
- [x] OCP 4.22.22 installed on Azure eastus (openenv-whbr6)
      Console: https://console-openshift-console.apps.ocp.rhoai01azure.whbr6.azure.redhatworkshops.io
- [x] GPU: Standard_NC4as_T4_v3 (NVIDIA T4 16GB) — nvidia.com/gpu=1 allocatable
      NOTE: Standard_NC6s_v3 (V100) has 0 quota in this environment. Use NC4as_T4_v3.
- [x] 8/8 VALIDATION: PASS via ocp4_workload_validate_rhoai Ansible role
      PLAY RECAP: ok=159 changed=25 failed=0
- [x] Teardown: agd destroy — Ansible playbook PASS (failed=0)
      NOTE: Same as GCP — agd destroy deletes Azure VNets/resources but OCP cluster VMs
      require `az group delete --name <infra-rg>` or the OCP installer's destroy.
      Azure IPI creates a separate resource group for cluster infra (ocp-<id>-<region>).
- [x] Tag v0.3.0-azure-final released 2026-11-30 after 8/8 PASS ✅
