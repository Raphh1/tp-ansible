# TP Ansible - Exercice 1

## 1. Créer le répertoire /opt/monapplication

```bash
ansible dev -m file -a "path=/opt/monapplication state=directory" --become
```

```
sandbox-1 | CHANGED => {
    "changed": true,
    "gid": 0,
    "group": "root",
    "mode": "0755",
    "owner": "root",
    "path": "/opt/monapplication",
    "size": 4096,
    "state": "directory"
}
```

## 2. Installer Apache

```bash
ansible dev -m apt -a "name=apache2 state=present update_cache=yes" --become
```

```
sandbox-1 | CHANGED => {
    "changed": true,
    "cache_updated": true,
    "stdout": "...",
    "stderr": ""
}
```
