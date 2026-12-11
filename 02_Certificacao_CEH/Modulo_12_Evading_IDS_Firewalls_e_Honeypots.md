---
tags:
  - ceh
  - modulo-12
  - ids
  - ips
  - firewall
  - honeypot
  - evasao
aliases:
  - Módulo 12 CEH
  - Evading IDS, Firewalls, and Honeypots
categoria: Certificação CEH
modulo_ceh: "12 - Evading IDS, Firewalls, and Honeypots"
fontes_mescladas:
  - "802.1x.md"
  - "🔍Network_Mapper.md"
  - "010.4 - Defesa-em-Profundidade.md"
  - "Aula 7 e 8.md"
data: 2026-12-08
---

# Módulo 12 — Evading IDS, Firewalls, and Honeypots

```mermaid
flowchart TD
    A["Tráfego Malicioso / Sondagem"] --> B{"Controles de Detecção e Bloqueio"}
    B --> C["Firewall<br/>Packet Filter, Stateful, Proxy/Application, NGFW"]
    B --> D["IDS vs. IPS<br/>IDS: Detecta e Alerta<br/>IPS: Em Linha, Bloqueia/Previne"]
    B --> E["Honeypot / Honeynet<br/>Engodo para Atrair, Observar e Retardar"]
```

## **Conteúdo Consolidado**

- **Controles de Acesso, Firewalls e IDS/IPS:** ![[Firewalls_IDS_IPS_DoS_e_Engenharia_Social]]
- **Camadas e Defesa em Profundidade:** ![[Defesa_em_Profundidade_e_Compliance]]
- **Parâmetros de Varredura e Evasão:** ![[Nmap_e_NSE_Scripting_Engine|Nmap]]

> [!warning] Foco de Prova CEH

- **IDS vs. IPS:** _IDS (Intrusion Detection System)_ opera tipicamente fora de linha / em espelho (_SPAN/TAP_) para **detectar e alertar**; _IPS (Intrusion Prevention System)_ opera **em linha (** **inline** **)** e pode **bloquear ou descartar** pacotes maliciosos em tempo real.
- **Signature-based vs. Anomaly-based:** Detecção baseada em assinaturas identifica padrões conhecidos (falha em _zero-days_ ou tráfego muito ofuscado); detecção baseada em anomalia compara com o _baseline_ normal (pode gerar mais _false positives_).
- **Tipos de Firewall:** _Packet filtering_ (cabeçalhos IP/porta), _Stateful inspection_ (acompanha estado da conexão), _Application proxy_ e _NGFW_ (inspeção aprofundada, identidade de usuário/aplicação).
- **Honeypot vs. Honeynet:** _Honeypot_ é um sistema/serviço isca isolado; _Honeynet_ é uma rede simulada/monitorada com múltiplos _honeypots_ para estudar atacantes e desviar atenção de ativos reais.
- **Evasão e Contramedidas:** Técnicas como fragmentação de pacotes, _decoy_ IPs, ajuste de _timing_ ou codificação tentam burlar filtros/assinaturas; a defesa exige regras _default deny_, correlação de eventos, _patch management_ e monitoramento contínuo.

## **🔗 Notas e Laboratórios Relacionados**

- [[00_CEH_Master_Index]]
- [[Modulo_03_Scanning_de_Redes]]
- [[Modulo_10_Denial_of_Service]]
- [[Modulo_20_Threat_Hunting_e_Incident_Response]]