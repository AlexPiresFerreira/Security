---
tags:
  - port-scanning
  - tcp-ip
  - hping3
  - nmap
  - reconnaissance
  - pentest
aliases:
  - Port Scanning
  - Varredura de Portas
  - Hping3
  - Flags TCP e Three-Way Handshake
categoria: Redes e Enumeração
modulo_ceh: "03 - Scanning Networks"
fontes_mescladas:
  - "Port-Scanning.md"
data: 2026-12-08
---

# 🚪 Port Scanning e Hping3

Fundamentos de portas TCP/UDP, flags do protocolo TCP, *Three-Way Handshake* e criação/envio de pacotes customizados com **Hping3**.

---

## 1. Portas TCP/UDP (0 a 65.535)

| Categoria | Range | Exemplos Principais |
| :--- | :--- | :--- |
| **Portas Conhecidas** (*Well-known*) | `0 – 1.023` | `21` (FTP), `22` (SSH), `23` (Telnet), `25` (SMTP), `53` (DNS), `80` (HTTP), `110` (POP3), `143` (IMAP), `443` (HTTPS), `445` (SMB), `3306` (MySQL), `3389` (RDP) |
| **Portas Registradas** (*IANA*) | `1.024 – 49.151` | `1433` (MSSQL), `1521` (Oracle), `3000` (Node.js), `5432` (PostgreSQL), `8080` (HTTP alt.), `8443` (HTTPS alt.) |
| **Portas Dinâmicas / Privadas** | `49.152 – 65.535` | Portas efêmeras temporárias usadas por aplicações |

---

## 2. Flags TCP e Three-Way Handshake

| Flag | Nome | Função |
| :--- | :--- | :--- |
| **URG** | *Urgent* | Dados urgentes (processar antes da fila) |
| **ACK** | *Acknowledgment* | Confirma recebimento de pacotes |
| **PSH** | *Push* | Entregar dados imediatamente à aplicação |
| **RST** | *Reset* | Redefinir/interromper conexão |
| **SYN** | *Synchronize* | Iniciar conexão (sincronizar sequências) |
| **FIN** | *Finish* | Encerrar conexão |

```mermaid
sequenceDiagram
    participant C as Cliente
    participant S as Servidor
    C-&gt;&gt;S: SYN
    S-&gt;&gt;C: SYN / ACK
    C-&gt;&gt;S: ACK
    Note over C,S: Conexão TCP Estabelecida

```

---

## 3\. Nmap — Comandos Rápidos de Port Scanning

*(Guia completo e NSE em [[Nmap\_e\_NSE\_Scripting\_Engine]])*

```
nmap -sS 192.168.1.10   # SYN scan (stealth)
nmap -sT 192.168.1.10   # TCP connect scan
nmap -sU 192.168.1.10   # UDP scan
nmap -p- 192.168.1.10   # Todas as 65.535 portas
nmap -F 192.168.1.10    # Scan rápido (top 100 portas)

```

---

## 4\. Hping3 — Pacotes TCP/IP Customizados

Instalação: `sudo apt install hping3`

### 4.1 Flags Principais

| Flag               | Descrição                      |
| ------------------ | ------------------------------ |
| `-1`               | Pacotes ICMP (Ping)            |
| `-2`               | Pacotes UDP                    |
| `-S` / `-A` / `-F` | TCP `SYN` / `ACK` / `FIN`      |
| `-X`               | TCP Xmas (`FIN`, `PSH`, `URG`) |
|                    |                                |