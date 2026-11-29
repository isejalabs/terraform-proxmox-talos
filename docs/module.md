# Module Technical Documentation

The following is a technical documentation of the module, [auto-generated](https://github.com/terraform-docs/terraform-docs) from the modules's `variables.tf`, `providers.tf`, `output.tf` and other files.  Hence, it's always up-to-date with the latest module implementation.

For the [input variables](#inputs) see also the dedicated [Variables Documentation](variables.md).  Besides some example code, it is giving more details as Terraform does not provide the possibility to document special types such as `object` and `map` – which are used by the module extensively.  There's a workaround available (cf. ['How to describe an object type variable in Terraform?'](https://stackoverflow.com/questions/72183481/how-to-describe-an-object-type-variable-in-terraform)), though this is producing output in the descriptions table column which cannot be read thoroughly.

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_kubernetes"></a> [kubernetes](#requirement\_kubernetes) | 2.38.0 |
| <a name="requirement_proxmox"></a> [proxmox](#requirement\_proxmox) | 0.116.0 |
| <a name="requirement_restapi"></a> [restapi](#requirement\_restapi) | 2.0.1 |
| <a name="requirement_talos"></a> [talos](#requirement\_talos) | 0.12.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_local"></a> [local](#provider\_local) | n/a |

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_proxmox_csi_plugin"></a> [proxmox\_csi\_plugin](#module\_proxmox\_csi\_plugin) | ./bootstrap/proxmox-csi-plugin | n/a |
| <a name="module_sealed_secrets"></a> [sealed\_secrets](#module\_sealed\_secrets) | ./bootstrap/sealed-secrets | n/a |
| <a name="module_talos"></a> [talos](#module\_talos) | ./talos | n/a |
| <a name="module_volumes"></a> [volumes](#module\_volumes) | ./bootstrap/volumes | n/a |

## Resources

| Name | Type |
|------|------|
| [local_file.kube_config](https://registry.terraform.io/providers/hashicorp/local/latest/docs/resources/file) | resource |
| [local_file.talos_config](https://registry.terraform.io/providers/hashicorp/local/latest/docs/resources/file) | resource |
| [local_file.talos_machine_configs](https://registry.terraform.io/providers/hashicorp/local/latest/docs/resources/file) | resource |
| [local_file.talos_machine_secrets](https://registry.terraform.io/providers/hashicorp/local/latest/docs/resources/file) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_cilium_config"></a> [cilium\_config](#input\_cilium\_config) | Cilium configuration | <pre>object({<br/>    bootstrap_manifest_path = optional(string, "talos/inline-manifests/cilium-install.yaml")<br/>    values_file_path        = optional(string, "talos/inline-manifests/cilium-values.default.yaml")<br/>  })</pre> | <pre>{<br/>  "bootstrap_manifest_path": "talos/inline-manifests/cilium-install.yaml",<br/>  "values_file_path": "talos/inline-manifests/cilium-values.default.yaml"<br/>}</pre> | no |
| <a name="input_cluster"></a> [cluster](#input\_cluster) | Cluster configuration | <pre>object({<br/>    gateway                          = string<br/>    gateway_api_version              = string<br/>    kubernetes_version               = string<br/>    name                             = string<br/>    proxmox_cluster                  = string<br/>    allow_scheduling_on_controlplane = optional(bool, false)<br/>    api_server                       = optional(string)<br/>    extra_manifests                  = optional(list(string), [])<br/>    kubelet                          = optional(string)<br/>    machine_features                 = optional(string)<br/>    on_boot                          = optional(bool, true)<br/>    subnet_mask                      = optional(string, "24")<br/>    talos_machine_config_version     = optional(string)<br/>    vip                              = optional(string)<br/>  })</pre> | n/a | yes |
| <a name="input_env"></a> [env](#input\_env) | environment (e.g. prod, qa, dev) | `string` | `""` | no |
| <a name="input_image"></a> [image](#input\_image) | Talos image configuration | <pre>object({<br/>    schematic_path        = string<br/>    version               = string<br/>    arch                  = optional(string, "amd64")<br/>    factory_url           = optional(string, "https://factory.talos.dev")<br/>    platform              = optional(string, "nocloud")<br/>    datastore             = optional(string, "local")<br/>    update_schematic_path = optional(string)<br/>    update_version        = optional(string)<br/>  })</pre> | n/a | yes |
| <a name="input_nodes"></a> [nodes](#input\_nodes) | Configuration for cluster nodes, including optional host devices passed through to each node's VM | <pre>map(object({<br/>    cpu                  = number<br/>    host_node            = string<br/>    ip                   = string<br/>    machine_type         = string<br/>    ram_dedicated        = number<br/>    vm_id                = number<br/>    bridge               = optional(string, "vmbr0")<br/>    cpu_limit            = optional(number)<br/>    cpu_type             = optional(string, "x86-64-v2-AES")<br/>    cpu_units            = optional(number)<br/>    datastore            = optional(string, "local-zfs")<br/>    disk_size            = optional(number, 20)<br/>    dns                  = optional(list(string))<br/>    igpu                 = optional(bool, false)<br/>    mac_address          = optional(string, null)<br/>    on_boot              = optional(bool) # unset inherits cluster.on_boot<br/>    talos_config_patches = optional(list(string), [])<br/>    update               = optional(bool, false)<br/>    # Proxmox startup/shutdown behaviour of the VM. Lower `order` starts first and stops last.<br/>    # `down_delay` is the shutdown timeout in seconds before Proxmox kills the VM (default 180).<br/>    startup = optional(object({<br/>      order      = optional(number)<br/>      up_delay   = optional(number)<br/>      down_delay = optional(number)<br/>    }))<br/>    # Each device must use exactly one host USB ID/port or cluster-wide USB mapping.<br/>    usb_devices = optional(list(object({<br/>      host    = optional(string)<br/>      mapping = optional(string)<br/>      usb3    = optional(bool, false)<br/>    })), [])<br/>    vlan_id = optional(number, 0)<br/>  }))</pre> | n/a | yes |
| <a name="input_proxmox"></a> [proxmox](#input\_proxmox) | Proxmox provider configuration | <pre>object({<br/>    cluster_name = string<br/>    endpoint     = string<br/>    insecure     = bool<br/>    username     = string<br/>  })</pre> | n/a | yes |
| <a name="input_proxmox_api_token"></a> [proxmox\_api\_token](#input\_proxmox\_api\_token) | API token for Proxmox | `string` | n/a | yes |
| <a name="input_sealed_secrets_config"></a> [sealed\_secrets\_config](#input\_sealed\_secrets\_config) | Sealed-secrets configuration | <pre>object({<br/>    certificate_path = string<br/>    key_path         = string<br/>  })</pre> | <pre>{<br/>  "certificate_path": "assets/sealed-secrets/certificate/sealed-secrets.cert",<br/>  "key_path": "assets/sealed-secrets/certificate/sealed-secrets.key"<br/>}</pre> | no |
| <a name="input_talos_config_patches"></a> [talos\_config\_patches](#input\_talos\_config\_patches) | Paths to additional Talos Machine Configuration patches | <pre>list(<br/>    object({<br/>      path         = string<br/>      machine_type = optional(string, "all") # "all", "controlplane", "worker"<br/>    })<br/>  )</pre> | `[]` | no |
| <a name="input_volumes"></a> [volumes](#input\_volumes) | Additional storage volumes: directory and disk use Talos User Volumes; proxmox-csi creates Proxmox disks and Kubernetes PersistentVolumes. Partition volumes are not supported. | <pre>map(<br/>    object({<br/>      # common<br/>      size = string                          # in GB (not GiB)<br/>      type = optional(string, "proxmox-csi") # "directory", "disk", "proxmox-csi"<br/>      # directory and disk<br/>      machine_type = optional(string, "worker") # "all", "controlplane", "worker"<br/>      # disk and proxmox-csi<br/>      datastore = optional(string) # default is to use the main VM's datastore  <br/>      # proxmox-csi only<br/>      node   = optional(string)<br/>      format = optional(string, "raw")<br/>      vmid   = optional(number, 9999)<br/>    })<br/>  )</pre> | `{}` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_kube_config"></a> [kube\_config](#output\_kube\_config) | Sensitive Kubernetes kubeconfig for cluster administration. |
| <a name="output_talos_config"></a> [talos\_config](#output\_talos\_config) | Sensitive Talos client configuration for cluster administration. |
<!-- END_TF_DOCS -->