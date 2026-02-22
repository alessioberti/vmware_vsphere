# AWX Setup — ansible-linux-infra

## 1. Project AWX

| Campo | Valore |
|---|---|
| Name | `ansible-linux-infra` |
| SCM Type | Git |
| SCM URL | `https://github.com/iren-it/ansible-linux-infra` |
| SCM Branch | `main` |
| Update on Launch | ✅ |
| Allow Branch Override | ❌ |

---

## 2. Credential Types Custom

### NetBox Token
```yaml
input_fields:
  - id: netbox_token
    type: string
    label: "NetBox API Token"
    secret: true
injector_fields:
  extra_vars:
    netbox_token: "{{ netbox_token }}"
```

### VMware vCenter
```yaml
input_fields:
  - id: vcenter_username
    type: string
    label: "vCenter Username"
  - id: vcenter_password
    type: string
    label: "vCenter Password"
    secret: true
injector_fields:
  extra_vars:
    vcenter_username: "{{ vcenter_username }}"
    vcenter_password: "{{ vcenter_password }}"
```

---

## 3. Job Templates

### vm_create
| Campo | Valore |
|---|---|
| Name | `[linux-infra] VM Create` |
| Project | `ansible-linux-infra` |
| Playbook | `playbooks/vm_create.yml` |
| Inventory | `localhost` (inventory statico con solo localhost) |
| Credentials | `NetBox Token`, `VMware vCenter` |
| Allow Simultaneous | ❌ |

**Survey:**
| Variabile | Tipo | Default | Note |
|---|---|---|---|
| `change_number` | Text | — | Regex: `^(CHG\|RITM\|INC)[0-9]{7,10}$` |
| `ambiente` | Choice | `NPV` | NPV \| PRD |
| `run_mode` | Choice | `check` | check \| apply |
| `vm_definitions` | Textarea | — | YAML list |
| `vm_disk_oracle_gb` | Integer | `100` | Solo per role cdb |
| `vm_disk_data_gb` | Integer | `200` | Solo per role cdb |
| `vm_disk_reco_gb` | Integer | `100` | Solo per role cdb |

---

### storage_provision
| Campo | Valore |
|---|---|
| Name | `[linux-infra] Storage Provision` |
| Playbook | `playbooks/storage_provision.yml` |
| Inventory | `vSphere Constructed` (tag-based) |
| Limit | Passato dal workflow node (VM appena create) |
| Credentials | `CyberArk SSH`, `VMware vCenter` |

**Survey:**
| Variabile | Tipo | Default |
|---|---|---|
| `change_number` | Text | — |
| `run_mode` | Choice | `check` |
| `vm_role` | Choice | `cdb` |

---

### storage_extend
| Campo | Valore |
|---|---|
| Name | `[linux-infra] Storage Extend` |
| Playbook | `playbooks/storage_extend.yml` |
| Inventory | `vSphere Constructed` |
| Limit | **Obbligatorio** — singola VM |
| Credentials | `CyberArk SSH`, `VMware vCenter` |
| Allow Simultaneous | ❌ |

**Survey:**
| Variabile | Tipo | Default | Note |
|---|---|---|---|
| `change_number` | Text | — | |
| `run_mode` | Choice | `check` | |
| `target_mount` | Choice | — | /oracle \| /oradata/DATA \| /oradata/RECO |
| `new_size_gb` | Integer | — | Dimensione TOTALE target |

---

## 4. Workflow: Full Stack Greenfield CDB

Configurato nel **progetto ansible-oracle-apex** — usa i Job Template
di ansible-linux-infra come nodi iniziali.

```
[linux-infra] VM Create (check → apply)
         ↓ success
[linux-infra] Storage Provision (check → apply)
         ↓ success
[linux-infra] Storage Extend /oracle
         ↓ success
[linux-infra] Storage Extend /oradata/DATA
         ↓ success
[linux-infra] Storage Extend /oradata/RECO
         ↓ success
Inventory Refresh (vSphere Constructed)
         ↓ success
[oracle-apex] Oracle Home Install
         ↓ success
[oracle-apex] Oracle CDB Create
```

**Nota sui nodi Storage Extend**: i tre nodi di extend portano ciascun
disco dal sizing iniziale (10GB) al valore target specificato nel Survey
di VM Create. Possono essere eseguiti in parallelo (tre nodi indipendenti
sullo stesso host) — AWX li gestisce correttamente perché targetano
mount point diversi.
