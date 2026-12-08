---
tags:
  - ceh
  - modulo-10
  - dos
  - ddos
  - disponibilidade
aliases:
  - Módulo 10 CEH
  - Denial of Service
categoria: Certificação CEH
modulo_ceh: "10 - Denial of Service"
fontes_mescladas:
  - "010.1 - CIA-Triad.md"
  - "Tipos-de-Ataques.md"
  - "Tcpdump.md"
  - "Aula 6.md"
data: 2026-12-08
---

# Módulo 10 — Denial of Service

```mermaid
flowchart TD
    A[DoS vs. DDoS] --&gt; B[DoS: Uma Origem<br />Exaustao de CPU, Memoria, Conexoes ou Banda]
    A --&gt; C[DDoS: Multiplas Origens / Botnet<br />Volumetrico, Protocolo, Aplicacao]
    C --&gt; D[Amplificacao e Reflexao<br />DNS, NTP, SSDP, Memcached com IP Spoofado]

````

## **Conteúdo Consolidado**

- **Disponibilidade e Ataques de Negação de Serviço:** ![[Firewalls_IDS_IPS_DoS_e_Engenharia_Social]]
- **Inspeção de Pacotes e Conexões:** ![[Sniffing_Tcpdump_Netstat_e_Ataques_OSI]]

> [!warning] Foco de Prova CEH

- **DoS vs. DDoS:** _Denial of Service_ parte de uma única fonte; _Distributed Denial of Service_ coordena múltiplas máquinas (_botnet_ / zumbis) para indisponibilizar recursos ou serviços (impactando diretamente a **Disponibilidade** da tríade CIA).
- **Categorias Clássicas:**
    - **Volumétricos / Banda:** _UDP Flood_, _ICMP Flood_, amplificação/reflexão (DNS, NTP, SSDP, Memcached).
    - **Protocolo / Estado:** _SYN Flood_ (deixa conexões _half-open_ esgotando a fila do servidor), _Smurf / Fraggle_.
    - **Aplicação (Camada 7):** _HTTP GET/POST Flood_, _Slowloris_ (mantém conexões HTTP abertas enviando cabeçalhos lentos e incompletos).
- **Contramedidas:** _SYN cookies_, _rate limiting_ e _throttling_, _WAF_ (para Camada 7), mitigação em nuvem / _anycast_ / _scrubbing centers_, bloqueio de _IP spoofing_ (_BCP 38 / uRPF_) e redundância de capacidade.

## **🔗 Notas e Laboratórios Relacionados**

- [[00_CEH_Master_Index]]
- [[Modulo_08_Sniffing]]
- [[Modulo_12_Evading_IDS_Firewalls_e_Honeypots]]