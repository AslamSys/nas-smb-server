# 📁 SMB/Samba Server

## 🔗 Navegação

**[🏠 AslamSys](https://github.com/AslamSys)** → **[📚 _system](https://github.com/AslamSys/_system)** → **[📂 NAS (RPi 5 8GB)](https://github.com/AslamSys/_system/blob/main/hardware/nas/README.md)** → **nas-smb-server**

### Containers Relacionados (nas)
- [nas-brain](https://github.com/AslamSys/nas-brain)
- [nas-file-sync](https://github.com/AslamSys/nas-file-sync)
- [nas-photo-backup](https://github.com/AslamSys/nas-photo-backup)
- [nas-object-storage](https://github.com/AslamSys/nas-object-storage)
- [nas-deduplication](https://github.com/AslamSys/nas-deduplication)
- [nas-backup-manager](https://github.com/AslamSys/nas-backup-manager)
- [nas-media-indexer](https://github.com/AslamSys/nas-media-indexer)

---

**Container:** `smb-server`  
**Stack:** Samba  
**Propósito:** Compartilhamento de arquivos Windows/macOS

---

## 📋 Propósito

Shares SMB/CIFS para acesso de rede. Windows Explorer, macOS Finder, Linux mount.

---

## 🎯 Features

- ✅ SMB 3.0 (criptografado)
- ✅ Multi-user access control
- ✅ Guest access (opcional)
- ✅ Time Machine support (macOS backup)
- ✅ Recycle bin (arquivos deletados preservados)

---

## 🚀 Docker Compose

```yaml
smb-server:
  image: dperson/samba:latest
  ports:
    - "139:139"
    - "445:445"
  environment:
    - USERID=1000
    - GROUPID=1000
    - SHARE=photos;/photos;yes;no;no;renan
    - SHARE2=documents;/documents;yes;no;no;renan
    - USER=renan;${SMB_PASSWORD}
  volumes:
    - /hot-storage/photos:/photos
    - /hot-storage/documents:/documents
  deploy:
    resources:
      limits:
        cpus: '0.3'
        memory: 384M
```

---

## 🖥️ Cliente Windows

```powershell
# Map network drive

## 🔗 Navegação

**[🏠 AslamSys](https://github.com/AslamSys)** → **[📚 _system](https://github.com/AslamSys/_system)** → **[📂 NAS (RPi 5 8GB)](https://github.com/AslamSys/_system/blob/main/hardware/nas/README.md)** → **nas-smb-server**

### Containers Relacionados (nas)
- [nas-brain](https://github.com/AslamSys/nas-brain)
- [nas-file-sync](https://github.com/AslamSys/nas-file-sync)
- [nas-photo-backup](https://github.com/AslamSys/nas-photo-backup)
- [nas-object-storage](https://github.com/AslamSys/nas-object-storage)
- [nas-deduplication](https://github.com/AslamSys/nas-deduplication)
- [nas-backup-manager](https://github.com/AslamSys/nas-backup-manager)
- [nas-media-indexer](https://github.com/AslamSys/nas-media-indexer)

---
net use Z: \\nas.local\photos /user:renan password

# Ou via GUI

## 🔗 Navegação

**[🏠 AslamSys](https://github.com/AslamSys)** → **[📚 _system](https://github.com/AslamSys/_system)** → **[📂 NAS (RPi 5 8GB)](https://github.com/AslamSys/_system/blob/main/hardware/nas/README.md)** → **nas-smb-server**

### Containers Relacionados (nas)
- [nas-brain](https://github.com/AslamSys/nas-brain)
- [nas-file-sync](https://github.com/AslamSys/nas-file-sync)
- [nas-photo-backup](https://github.com/AslamSys/nas-photo-backup)
- [nas-object-storage](https://github.com/AslamSys/nas-object-storage)
- [nas-deduplication](https://github.com/AslamSys/nas-deduplication)
- [nas-backup-manager](https://github.com/AslamSys/nas-backup-manager)
- [nas-media-indexer](https://github.com/AslamSys/nas-media-indexer)

---
# Windows Explorer → This PC → Map Network Drive

## 🔗 Navegação

**[🏠 AslamSys](https://github.com/AslamSys)** → **[📚 _system](https://github.com/AslamSys/_system)** → **[📂 NAS (RPi 5 8GB)](https://github.com/AslamSys/_system/blob/main/hardware/nas/README.md)** → **nas-smb-server**

### Containers Relacionados (nas)
- [nas-brain](https://github.com/AslamSys/nas-brain)
- [nas-file-sync](https://github.com/AslamSys/nas-file-sync)
- [nas-photo-backup](https://github.com/AslamSys/nas-photo-backup)
- [nas-object-storage](https://github.com/AslamSys/nas-object-storage)
- [nas-deduplication](https://github.com/AslamSys/nas-deduplication)
- [nas-backup-manager](https://github.com/AslamSys/nas-backup-manager)
- [nas-media-indexer](https://github.com/AslamSys/nas-media-indexer)

---
# \\nas.local\photos

## 🔗 Navegação

**[🏠 AslamSys](https://github.com/AslamSys)** → **[📚 _system](https://github.com/AslamSys/_system)** → **[📂 NAS (RPi 5 8GB)](https://github.com/AslamSys/_system/blob/main/hardware/nas/README.md)** → **nas-smb-server**

### Containers Relacionados (nas)
- [nas-brain](https://github.com/AslamSys/nas-brain)
- [nas-file-sync](https://github.com/AslamSys/nas-file-sync)
- [nas-photo-backup](https://github.com/AslamSys/nas-photo-backup)
- [nas-object-storage](https://github.com/AslamSys/nas-object-storage)
- [nas-deduplication](https://github.com/AslamSys/nas-deduplication)
- [nas-backup-manager](https://github.com/AslamSys/nas-backup-manager)
- [nas-media-indexer](https://github.com/AslamSys/nas-media-indexer)

---
```

---

## 🍎 Cliente macOS

```bash
# Finder → Go → Connect to Server

## 🔗 Navegação

**[🏠 AslamSys](https://github.com/AslamSys)** → **[📚 _system](https://github.com/AslamSys/_system)** → **[📂 NAS (RPi 5 8GB)](https://github.com/AslamSys/_system/blob/main/hardware/nas/README.md)** → **nas-smb-server**

### Containers Relacionados (nas)
- [nas-brain](https://github.com/AslamSys/nas-brain)
- [nas-file-sync](https://github.com/AslamSys/nas-file-sync)
- [nas-photo-backup](https://github.com/AslamSys/nas-photo-backup)
- [nas-object-storage](https://github.com/AslamSys/nas-object-storage)
- [nas-deduplication](https://github.com/AslamSys/nas-deduplication)
- [nas-backup-manager](https://github.com/AslamSys/nas-backup-manager)
- [nas-media-indexer](https://github.com/AslamSys/nas-media-indexer)

---
# smb://nas.local/photos

## 🔗 Navegação

**[🏠 AslamSys](https://github.com/AslamSys)** → **[📚 _system](https://github.com/AslamSys/_system)** → **[📂 NAS (RPi 5 8GB)](https://github.com/AslamSys/_system/blob/main/hardware/nas/README.md)** → **nas-smb-server**

### Containers Relacionados (nas)
- [nas-brain](https://github.com/AslamSys/nas-brain)
- [nas-file-sync](https://github.com/AslamSys/nas-file-sync)
- [nas-photo-backup](https://github.com/AslamSys/nas-photo-backup)
- [nas-object-storage](https://github.com/AslamSys/nas-object-storage)
- [nas-deduplication](https://github.com/AslamSys/nas-deduplication)
- [nas-backup-manager](https://github.com/AslamSys/nas-backup-manager)
- [nas-media-indexer](https://github.com/AslamSys/nas-media-indexer)

---

# Time Machine backup

## 🔗 Navegação

**[🏠 AslamSys](https://github.com/AslamSys)** → **[📚 _system](https://github.com/AslamSys/_system)** → **[📂 NAS (RPi 5 8GB)](https://github.com/AslamSys/_system/blob/main/hardware/nas/README.md)** → **nas-smb-server**

### Containers Relacionados (nas)
- [nas-brain](https://github.com/AslamSys/nas-brain)
- [nas-file-sync](https://github.com/AslamSys/nas-file-sync)
- [nas-photo-backup](https://github.com/AslamSys/nas-photo-backup)
- [nas-object-storage](https://github.com/AslamSys/nas-object-storage)
- [nas-deduplication](https://github.com/AslamSys/nas-deduplication)
- [nas-backup-manager](https://github.com/AslamSys/nas-backup-manager)
- [nas-media-indexer](https://github.com/AslamSys/nas-media-indexer)

---
# System Preferences → Time Machine → Select Disk

## 🔗 Navegação

**[🏠 AslamSys](https://github.com/AslamSys)** → **[📚 _system](https://github.com/AslamSys/_system)** → **[📂 NAS (RPi 5 8GB)](https://github.com/AslamSys/_system/blob/main/hardware/nas/README.md)** → **nas-smb-server**

### Containers Relacionados (nas)
- [nas-brain](https://github.com/AslamSys/nas-brain)
- [nas-file-sync](https://github.com/AslamSys/nas-file-sync)
- [nas-photo-backup](https://github.com/AslamSys/nas-photo-backup)
- [nas-object-storage](https://github.com/AslamSys/nas-object-storage)
- [nas-deduplication](https://github.com/AslamSys/nas-deduplication)
- [nas-backup-manager](https://github.com/AslamSys/nas-backup-manager)
- [nas-media-indexer](https://github.com/AslamSys/nas-media-indexer)

---
# \\nas.local\timemachine

## 🔗 Navegação

**[🏠 AslamSys](https://github.com/AslamSys)** → **[📚 _system](https://github.com/AslamSys/_system)** → **[📂 NAS (RPi 5 8GB)](https://github.com/AslamSys/_system/blob/main/hardware/nas/README.md)** → **nas-smb-server**

### Containers Relacionados (nas)
- [nas-brain](https://github.com/AslamSys/nas-brain)
- [nas-file-sync](https://github.com/AslamSys/nas-file-sync)
- [nas-photo-backup](https://github.com/AslamSys/nas-photo-backup)
- [nas-object-storage](https://github.com/AslamSys/nas-object-storage)
- [nas-deduplication](https://github.com/AslamSys/nas-deduplication)
- [nas-backup-manager](https://github.com/AslamSys/nas-backup-manager)
- [nas-media-indexer](https://github.com/AslamSys/nas-media-indexer)

---
```

---

## 🔄 Changelog

### v1.0.0
- ✅ Samba 4.x
- ✅ SMB 3.0 encrypted
- ✅ Multi-user ACLs
- ✅ Time Machine support
