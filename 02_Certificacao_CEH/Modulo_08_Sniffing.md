---
tags:
  - ceh
  - modulo-08
  - sniffing
  - arp-spoofing
  - mitm
  - tcpdump
aliases:
  - Módulo 08 CEH
  - Sniffing
categoria: Certificação CEH
modulo_ceh: "08 - Sniffing"
fontes_mescladas:
  - "Tcpdump.md"
  - "Netstat.md"
  - "011.2 - Ataques-por-Camada.md"
  - "Aula 5.md"
data: 2026-12-08
---

# Módulo 08 — Sniffing

```mermaid
flowchart TD
    A[Modo da Interface de Rede] --&gt; B[Non-promiscuous<br />Aceita apenas frames do proprio MAC / broadcast / multicast]
    A --&gt; C[Promiscuous Mode<br />Captura todos os frames recebidos no segmento de rede]
    C --&gt; D[Ataques em Rede Comutada<br />ARP Spoofing / Poisoning, MAC Flooding, DHCP Spoofing]
    D --&gt; E[Man-in-the-Middle MITM<br />Interceptacao ou Alteracao de Trafego]

````

## **Conteúdo Consolidado**

- **Captura de Pacotes, Conexões e Análise de Rede:** ![[Sniffing_Tcpdump_Netstat_e_Ataques_OSI]]

> [!warning] Foco de Prova CEH

- **Passivo vs. Ativo:** _Passive sniffing_ apenas observa tráfego acessível (ex.: hub ou porta espelhada); _active sniffing_ injeta pacotes na rede para redirecionar ou forçar tráfego até o atacante (ex.: **ARP Poisoning / Spoofing**, **MAC Flooding** para transformar switch em comportamento próximo a hub, ou **DHCP Spoofing**).
- **Protocolos Vulneráveis em Texto Claro:** HTTP, FTP, Telnet, SNMPv1/v2c e POP3/IMAP sem TLS expõem credenciais e dados legíveis no fio.
- **Ferramentas Comuns:** `tcpdump`, `Wireshark`, `tshark`, `ettercap` e `netstat`/`ss`.
- **Contramedidas:** Usar criptografia ponta a ponta (HTTPS/TLS, SSH, SFTP, SNMPv3, IPSec), ativar **Dynamic ARP Inspection (DAI)**, **DHCP Snooping** e **Port Security** nos switches, além de usar VLANs e detecção de anomalias ARP.

## **🔗 Notas e Laboratórios Relacionados**

- [[00_CEH_Master_Index]]
- [[Modulo_11_Session_Hijacking]]
- [[Modulo_12_Evading_IDS_Firewalls_e_Honeypots]]
- [[Modulo_18_Criptografia]]