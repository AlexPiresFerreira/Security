---
tags: [docker, virtualizacao, virtualbox, laboratorio, metasploitable, containers]
origem: [Docker.md, Virtualizacao.md, 1.1. VM.md]
---

# Ambientes Docker, Máquinas Virtuais e Laboratórios

## Docker: Containers vs. Máquinas Virtuais
- **Containers:** Isolamento em nível de processo via *Docker Engine*, tamanho em MB e inicialização em segundos.
- **VMs:** Isolamento completo de sistema operacional via *Hypervisor*, tamanho em GB e inicialização em minutos.

### Comandos Essenciais do Docker
- **Imagens:** `docker search`, `docker pull`, `docker images`, `docker rmi`, `docker image prune`.
- **Containers:** `docker run -it/-d/--name/-p`, `docker ps -a`, `docker stop/start/restart/rm -f`, `docker container prune`.
- **Inspeção e Execução:** `docker logs -f`, `docker inspect`, `docker top`, `docker stats`, `docker exec -it/-u root`.
- **Build, Dados e Orquestração:** `docker build -t` (a partir de `Dockerfile`, ex.: app Python Flask), `docker volume`, `docker network`, `docker-compose up -d / logs -f / stop / down -v`.

### Imagens de Segurança e Labs em Container
- **Alvos vulneráveis:** `vulnerables/web-dvwa`, `tleemcjr/metasploitable2`.
- **Ferramentas e Defesa:** `kalilinux/kali-rolling`, `owasp/zap2docker-stable`, `remnux/remnux-distro`, `wazuh/wazuh`.

---

## Virtualização e VirtualBox
- **Tipos de Hypervisor:**
  - **Tipo 1 (Bare Metal):** ESXi, Hyper-V, XenServer, KVM, Proxmox VE.
  - **Tipo 2 (Hosted):** VirtualBox, VMware Workstation/Player, Parallels, QEMU.
- **Modos de Rede:** *NAT*, *Bridged*, *Host-Only* e *Internal Network*.
- **Recursos:** *Snapshots* (restauração de estado) e *Guest Additions*.
- **VirtualBox CLI (`vboxmanage`):**
  - `vboxmanage createvm`, `modifyvm`, `createhd`, `storagectl`, `storageattach`, `startvm`.
  - Gerenciamento de snapshots: `vboxmanage snapshot <vm> take|list|restore|delete\`.
  
## Notas de Máquinas Virtuais de Laboratório
- **Metasploitable3-win2k8:** Credenciais padrão `vagrant` / `vagrant`. Para resetar o temporizador da licença Windows, utilizar `slmgr /rearm`.
- **Metasploitable (Linux):** Credenciais padrão `msfadmin` / `msfadmin`.


