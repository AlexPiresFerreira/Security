---
tags:
  - ceh
  - modulo-03
  - scanning
  - nmap
  - port-scanning
aliases:
  - Módulo 03 CEH
  - Scanning Networks
categoria: Certificação CEH
modulo_ceh: "03 - Scanning Networks"
fontes_mescladas:
  - "🔍Network_Mapper.md"
  - "Port-Scanning.md"
  - "Aula 3 e 4.md"
data: 2026-12-08
---

# Módulo 03 — Scanning Networks

```mermaid
flowchart TD
    A[Host Discovery / Ping Sweep<br />ICMP Echo, TCP SYN/ACK, ARP Scan] --&gt; B[Port Scanning<br />TCP Connect, SYN Stealth, FIN/XMAS/NULL, UDP]
    B --&gt; C[Service &amp; Version Detection<br />Banners e Fingerprinting de Aplicacao]
    C --&gt; D[OS Fingerprinting<br />TTL, Window Size, TCP/IP Stack]
    D --&gt; E[Network Topology Mapping<br />Traceroute ICMP / TCP / UDP]

````

## **Conteúdo Consolidado**

- **Descoberta de Hosts, Tipos de Scan, Nmap e NSE:** ![[Port_Scanning_Nmap_e_NSE]]

> [!warning] Foco de Prova CEH

- **Estados de Porta no Nmap:** `open` (aceita conexões), `closed` (responde `RST` em TCP ou ICMP _Port Unreachable_ tipo 3 código 3 em UDP), `filtered` (sem resposta ou erro ICMP de bloqueio — firewall/filtro), `unfiltered` (acessível em ACK scan, mas estado open/closed indeterminado).
- **Flags TCP Clássicas:**
    - **SYN Scan (** **-sS** **):** _Half-open_ / _Stealth_ — envia `SYN`, `SYN-ACK` = aberta, `RST` = fechada; não completa o _3-way handshake_ (menos registrado em logs de aplicação).
    - **TCP Connect (** **-sT** **):** Completa o _3-way handshake_ (`SYN` -> `SYN-ACK` -> `ACK`); exige menos privilégios, mais ruidoso.
    - **FIN (** **-sF** **), XMAS (** **-sX** **— flags** **FIN, PSH, URG** **acesas) e NULL (** **-sN** **— nenhuma flag):** Em pilhas RFC 793 (tipicamente Unix/Linux), porta fechada retorna `RST`, enquanto porta aberta/filtrada não responde. **Windows tende a responder** **RST** **para todas** devido à implementação da pilha TCP/IP.
    - **ACK Scan (** **-sA** **):** Mapeia regras de firewall (_unfiltered_ vs. _filtered_), não determina se a porta está aberta.
- **TTL e OS Fingerprinting:** Valores iniciais comuns de TTL: Linux/Unix = `64`, Windows = `128`, Cisco/dispositivos de rede = `255` (reduzidos a cada hop).
- **Contramedidas:** Configurar _stateful firewalls_, bloquear ICMP/portas desnecessárias na borda, ativar _SYN cookies_, usar _port knocking_ ou segmentação de rede e detectar varreduras com IDS/IPS.

## **🔗 Notas e Laboratórios Relacionados**

- [[00_CEH_Master_Index]]
- [[Modulo_02_Footprinting_e_Reconhecimento]]
- [[Modulo_04_Enumeracao]]
- [[Modulo_12_Evading_IDS_Firewalls_e_Honeypots]]