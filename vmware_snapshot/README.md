# Role: vmware_snapshot

Role Ansible per gestione **snapshot VMware vSphere** con supporto sia **hot** (VM accesa) che **cold** (VM spenta) snapshot.

## Funzionalità

- ✅ **create** - Crea snapshot (hot o cold mode)
- ✅ **remove** - Rimuove snapshot specifico
- ✅ **remove_all** - Rimuove tutti gli snapshot
- ✅ **list** - Mostra snapshot esistenti (utility/debug)

## Use Cases

### Hot Snapshot (Default - Raccomandato 95% casi)
- Patching applicativo
- Config changes reversibili
- Deploy standard
- Database backup (con quiesce)

**Vantaggi**: Zero downtime, VM continua a funzionare  
**Tempo**: ~10-30 secondi

### Cold Snapshot (Solo operazioni critiche)
- Upgrade kernel/GRUB
- Resize disk/partizioni
- Driver storage/network critici
- Operazioni che richiedono unmount filesystem

**Downtime**: 2-4 minuti (shutdown + snapshot + boot)  
**Quando**: Solo se hot snapshot non è sicuro

## Requisiti

### Prerequisiti vCenter
- vCenter >= 7.0
- VMware Tools installato (per quiesce e cold snapshot)
- vCenter credential con permessi snapshot management

### Prerequisiti Ansible
- Ansible >= 2.9
- Collection `vmware.vmware` >= 2.0.0

### Installazione Collection
```bash
ansible-galaxy collection install vmware.vmware
```

## Variabili

### Obbligatorie

| Variabile | Descrizione | Esempio |
|-----------|-------------|---------|
| `snapshot_action` | Action da eseguire | `create`, `remove`, `remove_all`, `list` |
| `snapshot_vm_name` | Nome VM in vCenter | `{{ guest_name }}` |
| `snapshot_datacenter` | Datacenter vCenter | `{{ datacenter }}` |

### Opzionali - Snapshot Mode

| Variabile | Default | Descrizione |
|-----------|---------|-------------|
| `snapshot_mode` | `hot` | `hot` o `cold` |
| `snapshot_quiesce` | `true` | Flush filesystem (hot) |
| `snapshot_memory` | `false` | Include RAM (hot) |
| `snapshot_cold_shutdown_timeout` | `300` | Timeout shutdown (cold) |
| `snapshot_cold_boot_wait` | `120` | Wait dopo boot (cold) |
| `snapshot_cold_verify_tools` | `true` | Verifica Tools dopo boot |

### Opzionali - Naming

| Variabile | Default | Descrizione |
|-----------|---------|-------------|
| `snapshot_name` | auto-generated | Nome snapshot |
| `snapshot_description` | auto-generated | Descrizione |
| `snapshot_debug` | `false` | Debug mode |

### Variabili vCenter (iniettate da AWX)

- `vcenter_hostname`
- `vcenter_username`
- `vcenter_password`
- `vcenter_validate_certs`

## Utilizzo

### Create Hot Snapshot (Raccomandato)

Crea snapshot con VM accesa:

```yaml
---
- name: Oracle Patching con Snapshot
  hosts: oracle_servers
  
  pre_tasks:
    - name: Create snapshot before patching
      include_role:
        name: vmware_snapshot
      vars:
        snapshot_action: create
        snapshot_vm_name: "{{ guest_name }}"
        snapshot_datacenter: "{{ datacenter }}"
        # snapshot_mode: hot è il default
        # snapshot_quiesce: true è il default
  
  tasks:
    - name: Apply Oracle patches
      ...
  
  post_tasks:
    - name: Remove snapshot if success
      include_role:
        name: vmware_snapshot
      vars:
        snapshot_action: remove
        snapshot_vm_name: "{{ guest_name }}"
        snapshot_datacenter: "{{ datacenter }}"
        snapshot_name: "{{ snapshot_name_created }}"
      when: playbook_success | default(true)
```

### Create Cold Snapshot

Crea snapshot con VM spenta (per operazioni critiche):

```yaml
---
- name: Kernel Upgrade con Cold Snapshot
  hosts: critical_servers
  serial: 1  # Uno alla volta!
  
  pre_tasks:
    - name: Create COLD snapshot before kernel upgrade
      include_role:
        name: vmware_snapshot
      vars:
        snapshot_action: create
        snapshot_vm_name: "{{ guest_name }}"
        snapshot_datacenter: "{{ datacenter }}"
        snapshot_mode: cold  # ⚠️ DOWNTIME!
        snapshot_name: "Pre-Kernel-Upgrade-{{ ansible_date_time.date }}"
  
  tasks:
    - name: Upgrade kernel
      yum:
        name: kernel
        state: latest
    
    - name: Reboot
      reboot:
        reboot_timeout: 600
```

### Remove Specific Snapshot

```yaml
- name: Cleanup snapshot after successful changes
  include_role:
    name: vmware_snapshot
  vars:
    snapshot_action: remove
    snapshot_vm_name: "{{ guest_name }}"
    snapshot_datacenter: "{{ datacenter }}"
    snapshot_name: "AWX-12345-1234567890"
```

### Remove All Snapshots

```yaml
- name: Cleanup all old snapshots
  include_role:
    name: vmware_snapshot
  vars:
    snapshot_action: remove_all
    snapshot_vm_name: "{{ guest_name }}"
    snapshot_datacenter: "{{ datacenter }}"
```

### List Snapshots (Debug)

```yaml
- name: Show current snapshots
  include_role:
    name: vmware_snapshot
  vars:
    snapshot_action: list
    snapshot_vm_name: "{{ guest_name }}"
    snapshot_datacenter: "{{ datacenter }}"
```

## Esempi Completi

### Workflow Completo con Gate + Snapshot

```yaml
---
- name: Production Patching - Full Workflow
  hosts: production_servers
  serial: 5  # Batch di 5 alla volta
  
  pre_tasks:
    # 1. Verifica gate di sicurezza
    - include_role:
        name: vmware_tag_gate
      vars:
        tag_gate_action: check
        tag_gate_vm_name: "{{ guest_name }}"
        tag_gate_datacenter: "{{ datacenter }}"
        tag_gate_expected_value: "0"
    
    # 2. Crea snapshot HOT
    - include_role:
        name: vmware_snapshot
      vars:
        snapshot_action: create
        snapshot_vm_name: "{{ guest_name }}"
        snapshot_datacenter: "{{ datacenter }}"
        snapshot_mode: hot
        snapshot_name: "Pre-Patching-{{ tower_job_id }}"
    
    # 3. Autenticazione CyberArk
    - include_role:
        name: cyberark_auth
  
  tasks:
    - name: Apply patches
      yum:
        name: '*'
        state: latest
    
    - name: Restart services
      systemd:
        name: "{{ item }}"
        state: restarted
      loop: "{{ services_to_restart }}"
  
  post_tasks:
    # 4. Remove snapshot (solo se success)
    - include_role:
        name: vmware_snapshot
      vars:
        snapshot_action: remove
        snapshot_vm_name: "{{ guest_name }}"
        snapshot_datacenter: "{{ datacenter }}"
        snapshot_name: "{{ snapshot_name_created }}"
      when: ansible_failed_task is not defined
    
    # 5. Reset tag manutenzione
    - include_role:
        name: vmware_tag_gate
      vars:
        tag_gate_action: set
        tag_gate_vm_name: "{{ guest_name }}"
        tag_gate_datacenter: "{{ datacenter }}"
        tag_gate_set_value: "1"
      when: ansible_failed_task is not defined
```

### Conditional: Hot vs Cold

```yaml
---
- name: Smart Snapshot - Auto Hot/Cold
  hosts: all
  
  vars:
    # Cold solo per kernel upgrade
    use_cold_snapshot: "{{ 'kernel' in ansible_run_tags }}"
  
  pre_tasks:
    - include_role:
        name: vmware_snapshot
      vars:
        snapshot_action: create
        snapshot_vm_name: "{{ guest_name }}"
        snapshot_datacenter: "{{ datacenter }}"
        snapshot_mode: "{{ 'cold' if use_cold_snapshot else 'hot' }}"
```

## Cold Snapshot - Dettagli Tecnici

### Flusso Operativo

```
1. Get VM power state ──→ powered-on
2. Shutdown graceful  ──→ Wait fino a powered-off (max 5 min)
3. Create snapshot    ──→ VM spenta, no quiesce, no memory
4. Power on VM        ──→ Start VM
5. Wait VMware Tools  ──→ Verifica tools running (max 2 min)
6. Return control     ──→ VM fully operational
```

### Emergency Recovery

Se cold snapshot **fallisce** durante processo:
- Role tenta **automaticamente** di riaccendere VM
- Log dettagliato del failure
- Alert operatore per verifica manuale

### Performance Impact

| Operazione | Tempo Tipico | Note |
|------------|--------------|------|
| Shutdown VM | 30-60s | Dipende da servizi |
| Snapshot (cold) | 10-20s | VM spenta = veloce |
| Boot VM | 30-90s | Dipende da OS |
| **TOTALE DOWNTIME** | **2-4 minuti** | Per VM tipica |

## Configurazione AWX

### vCenter Credential

1. **Resources → Credentials → Add**
2. **Credential Type**: VMware vCenter
   ```
   Name: vCenter Production
   vCenter Host: vcenter.iren.local
   Username: svc-ansible@vsphere.local
   Password: ***
   ```

### Job Template

```
Name: Oracle Patching with Snapshot
Inventory: vCenter Dynamic Inventory
Credentials:
  [+] vCenter Production  ← Credential vCenter
  [+] ICT_879-AWX-CCP    ← CyberArk (se usato)
Extra Variables:
  ---
  snapshot_mode: hot  # o cold per operazioni critiche
```

## Troubleshooting

### Errore: "VM not found"

**Causa**: Nome VM non matcha vCenter

**Soluzione**:
```yaml
# Verifica nome
snapshot_vm_name: "{{ guest_name }}"  # Dal dynamic inventory
# Debug
snapshot_debug: true
```

### Cold Snapshot: VM non si riaccende

**Causa**: Boot timeout o VMware Tools non running

**Soluzione**:
```yaml
# Aumenta timeout
snapshot_cold_boot_wait: 300  # 5 minuti
# Skip verifica tools (use con cautela)
snapshot_cold_verify_tools: false
```

### Snapshot Sprawl

**Problema**: Troppi snapshot accumulati

**Soluzione**:
```yaml
# Cleanup periodico
- include_role: vmware_snapshot
  vars:
    snapshot_action: remove_all
```

## Best Practices

### 1. Quando usare Hot vs Cold

| Operazione | Raccomandato |
|------------|--------------|
| Patching applicativo | **HOT** |
| Config changes | **HOT** |
| Database upgrade | **COLD** oppure **HOT** (con quiesce) |
| Kernel upgrade | **COLD** |
| Disk resize | **COLD** |
| Driver critici | **COLD** |

### 2. Snapshot Retention

```yaml
# Rimuovi snapshot dopo success
post_tasks:
  - include_role: vmware_snapshot
    vars:
      snapshot_action: remove
    when: ansible_failed_task is not defined

# Keep snapshot se failure (rollback possibile)
```

### 3. Naming Convention

```yaml
snapshot_name: "{{ operation }}-{{ tower_job_id }}-{{ ansible_date_time.date }}"
# Esempio: Patching-12345-2026-01-31
```

### 4. Batch Processing

```yaml
# Per 100+ VMs, usa serial
serial: 10  # 10 alla volta
# Evita overload vCenter
```

### 5. Monitoring

- Verifica snapshot non rimangano > 72h
- Alert su snapshot sprawl
- Dashboard Grafana per metriche

## Security & Compliance

### ISO 27001
- ✅ Rollback capability per change management
- ✅ Audit trail completo in AWX
- ✅ Documented recovery procedures

### Best Practices
1. **Non lasciare snapshot** oltre 72h (degrado performance)
2. **Cold snapshot** solo quando necessario (downtime)
3. **Test recovery** da snapshot periodicamente
4. **Document snapshots** in change tickets

## Authors

- Alessio Berti
- ICT Infrastructure Team

## Changelog

### v1.0.0 (2026-01-31)
- Initial release
- Hot snapshot support
- Cold snapshot con power management
- Remove/remove_all/list actions
- Emergency recovery per cold snapshot
- Integration con dynamic inventory vCenter
