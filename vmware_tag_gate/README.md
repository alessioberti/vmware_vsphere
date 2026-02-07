# Role: vmware_tag_gate

Role Ansible per gestione tag VMware come **gate di sicurezza** per workflow critici.

Verifica e imposta tag vCenter per controllare accesso a playbook/workflow che richiedono downtime o modifiche critiche.

## Funzionalità

- ✅ **check** - Verifica che tag abbia valore specifico (es. Monitoraggio=0)
- ✅ **set** - Imposta tag a valore specifico (es. Monitoraggio=1)
- ✅ **list** - Mostra tutti i tag assegnati alla VM (utility/debug)

## Use Case

### Problema
Evitare esecuzione accidentale di playbook critici (patching, upgrade, config changes) su sistemi produzione senza esplicita approvazione operatore.

### Soluzione
Tag VMware "Monitoraggio" come gate:
- **Monitoraggio = 0** → Sistema in manutenzione, workflow può procedere
- **Monitoraggio ≠ 0** → Sistema produzione, workflow BLOCCATO

Stesso tag usato da Zabbix per sopprimere alerting durante manutenzione.

## Requisiti

### Prerequisiti vCenter
- vCenter >= 7.0
- Tag Category "Monitoraggio" configurata
- Tag "0", "1", etc. creati nella category
- vCenter credential con permessi tag management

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
| `tag_gate_action` | Action da eseguire | `check`, `set`, `list` |
| `tag_gate_vm_name` | Nome VM in vCenter | `{{ guest_name }}` |
| `tag_gate_datacenter` | Datacenter vCenter | `{{ datacenter }}` |

### Opzionali

| Variabile | Default | Descrizione |
|-----------|---------|-------------|
| `tag_gate_category` | `Monitoraggio` | Category del tag |
| `tag_gate_expected_value` | `0` | Valore atteso (per check) |
| `tag_gate_set_value` | - | Valore da impostare (per set) |
| `tag_gate_debug` | `false` | Debug mode |

### Variabili vCenter (iniettate da AWX)

- `vcenter_hostname`
- `vcenter_username`
- `vcenter_password`
- `vcenter_validate_certs`

## Utilizzo

### Check Gate (Pre-Playbook)

Verifica che VM abbia tag Monitoraggio=0 prima di procedere:

```yaml
---
- name: Oracle Patching
  hosts: oracle_servers
  
  pre_tasks:
    - name: Check maintenance gate
      include_role:
        name: vmware_tag_gate
      vars:
        tag_gate_action: check
        tag_gate_vm_name: "{{ guest_name }}"
        tag_gate_datacenter: "{{ datacenter }}"
        tag_gate_expected_value: "0"
  
  tasks:
    - name: Apply patches
      ...
```

**Comportamento**:
- ✅ Se tag = "0" → Procede
- ❌ Se tag ≠ "0" o mancante → FAIL con istruzioni chiare

### Set Tag (Post-Playbook)

Imposta tag Monitoraggio=1 dopo completamento con successo:

```yaml
post_tasks:
  - name: Reset maintenance tag
    include_role:
      name: vmware_tag_gate
    vars:
      tag_gate_action: set
      tag_gate_vm_name: "{{ guest_name }}"
      tag_gate_datacenter: "{{ datacenter }}"
      tag_gate_set_value: "1"
    when: playbook_success | default(true)
```

**Comportamento**:
- Rimuove tag precedente dalla category (se presente)
- Assegna nuovo tag
- Idempotente (se già corretto, skip)

### List Tags (Debug)

Mostra tutti i tag assegnati a una VM:

```yaml
- name: Debug - Show VM tags
  include_role:
    name: vmware_tag_gate
  vars:
    tag_gate_action: list
    tag_gate_vm_name: "{{ guest_name }}"
    tag_gate_datacenter: "{{ datacenter }}"
```

## Esempi Completi

### Esempio 1: Workflow Completo con Gate

```yaml
---
- name: Kernel Upgrade con Gate di Sicurezza
  hosts: critical_servers
  serial: 1
  
  pre_tasks:
    # 1. Verifica gate
    - include_role:
        name: vmware_tag_gate
      vars:
        tag_gate_action: check
        tag_gate_vm_name: "{{ guest_name }}"
        tag_gate_datacenter: "{{ datacenter }}"
  
  tasks:
    - name: Upgrade kernel
      yum:
        name: kernel
        state: latest
    
    - name: Reboot
      reboot:
  
  post_tasks:
    # 2. Reset gate (solo se success)
    - include_role:
        name: vmware_tag_gate
      vars:
        tag_gate_action: set
        tag_gate_vm_name: "{{ guest_name }}"
        tag_gate_datacenter: "{{ datacenter }}"
        tag_gate_set_value: "1"
```

### Esempio 2: Multi-VM con All-or-Nothing Check

```yaml
---
- name: Patching con Gate Multi-VM
  hosts: production_servers
  
  tasks:
    # Step 1: Verifica gate per TUTTE le VM prima
    - name: Check all VMs have maintenance tag
      include_role:
        name: vmware_tag_gate
      vars:
        tag_gate_action: check
        tag_gate_vm_name: "{{ guest_name }}"
        tag_gate_datacenter: "{{ datacenter }}"
      run_once: false  # Esegui per ogni host
    
    # Step 2: Se tutte OK, procedi
    - name: Apply patches
      yum:
        name: '*'
        state: latest
    
    # Step 3: Reset tag per tutte
    - name: Reset all maintenance tags
      include_role:
        name: vmware_tag_gate
      vars:
        tag_gate_action: set
        tag_gate_vm_name: "{{ guest_name }}"
        tag_gate_datacenter: "{{ datacenter }}"
        tag_gate_set_value: "1"
```

### Esempio 3: Conditional Gate per Ambiente

```yaml
---
- name: Patching con Gate Solo per Produzione
  hosts: all
  
  vars:
    # Gate solo per production
    require_gate: "{{ 'production' in group_names }}"
  
  pre_tasks:
    - include_role:
        name: vmware_tag_gate
      vars:
        tag_gate_action: check
        tag_gate_vm_name: "{{ guest_name }}"
        tag_gate_datacenter: "{{ datacenter }}"
      when: require_gate
```

## Configurazione vCenter

### 1. Crea Tag Category

In vCenter:
1. **Menu → Tags & Custom Attributes**
2. **Tags → Categories → New Category**
   ```
   Name: Monitoraggio
   Associable Object Types: Virtual Machine
   ```

### 2. Crea Tags

Nella category "Monitoraggio", crea tag:
- `0` - Manutenzione
- `1` - Attivo
- `2` - Altro (opzionale)

### 3. Credential AWX

In AWX:
1. **Resources → Credentials → Add**
2. **Credential Type**: VMware vCenter
   ```
   Name: vCenter Production
   vCenter Host: vcenter.iren.local
   Username: svc-ansible@vsphere.local
   Password: ***
   ```

## Troubleshooting

### Errore: "Tag NOT FOUND IN VCENTER"

**Causa**: Tag "0" o "1" non esiste nella category "Monitoraggio"

**Soluzione**:
1. Verifica category esista: vCenter → Tags & Custom Attributes
2. Verifica tag esista nella category
3. Crea tag se mancante

### Errore: "MAINTENANCE GATE BLOCKED"

**Causa**: VM non ha tag Monitoraggio=0

**Soluzione**:
1. Apri vCenter
2. Seleziona VM
3. Tags → Assign → Monitoraggio → 0
4. Rilancia workflow

### VM Non Trovata

**Causa**: Nome VM non matcha o datacenter errato

**Soluzione**:
```yaml
# Verifica nome VM
tag_gate_vm_name: "{{ guest_name }}"  # Dal dynamic inventory
# Oppure debug
tag_gate_debug: true
```

## Security & Compliance

### ISO 27001
- ✅ Manual approval step (operator must set tag)
- ✅ Audit trail (vCenter logs chi/quando modifica tag)
- ✅ Fail-safe (default è BLOCK)

### ITIL Change Management
- ✅ Change control enforcement
- ✅ Prevents unauthorized changes
- ✅ Documented approval process

### Best Practices
1. **Tag Category unica** per Monitoraggio
2. **Nomenclatura chiara**: 0=Manutenzione, 1=Attivo
3. **Stesso tag** per Zabbix + Ansible (consistenza)
4. **Review periodica** tag assignment (audit)
5. **Documentation** in runbook aziendale

## Authors

- Alessio Berti (alessio.berti@gruppoiren.it)
- ICT Infrastructure Team

## Changelog

### v1.0.0 (2026-01-31)
- Initial release
- Support check/set/list actions
- Tag Category + Tag Assignment support
- Integration con dynamic inventory vCenter
- Clear error messages
- Audit logging capability
