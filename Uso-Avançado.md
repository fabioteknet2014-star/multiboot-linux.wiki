### Secure Boot

- Compatível usando `shim-signed` e `grub-efi-amd64-signed`
- Detecta UEFI e BIOS

### Persistência

- Cria partição `PERSIST` opcional
- Mantém dados entre boots

### Rollback

- Antes de alterações críticas, cria backup
- Restauração segura com comando:

```bash
multiboot rollback /dev/sdX

---
