---
tags:
  - ceh
  - modulo-17
  - iot
  - ot
  - scada
  - ics
aliases:
  - Módulo 17 CEH
  - Hacking IoT and OT
categoria: Certificação CEH
modulo_ceh: "17 - Hacking IoT and OT"
fontes_mescladas:
  - "010.4 - Defesa-em-Profundidade.md"
  - "011.2 - Ataques-por-Camada.md"
  - "Aula 10.md"
data: 2026-12-08
---

# Módulo 17 — Hacking IoT and OT

```mermaid
flowchart TD
    A[Ecossistema IoT e OT / ICS] --&gt; B[IoT<br />Sensores, Cameras, Wearables, Firmware, RF/BLE/Zigbee]
    A --&gt; C[OT / ICS / SCADA<br />PLC, RTU, HMI, Modbus, DNP3, Profinet]
    B --&gt; D[Desafios Comuns<br />Recursos Limitados, Dificuldade de Patch, Impacto Fisico/Seguranca]
    C --&gt; E[Segmentacao e Controles<br />DMZ Industrial, Firewall, Monitoramento Passivo]

````

## **Conteúdo Consolidado**

- **Dispositivos Móveis, IoT e Sistemas Industriais:** ![[Dispositivos_Moveis_IoT_e_OT]]

> [!warning] Foco de Prova CEH

- **IoT (** **Internet of Things** **):** Dispositivos conectados frequentemente possuem CPU/memória limitadas, _firmware_ desatualizado, credenciais padrão difíceis de alterar ou interfaces físicas/sem fio (_UART, JTAG, BLE, Zigbee, Wi-Fi_) expostas.
- **OT / ICS / SCADA:** _Operational Technology_ / _Industrial Control Systems_ / _Supervisory Control and Data Acquisition_ envolvem _PLCs (Programmable Logic Controllers)_, _RTUs (Remote Terminal Units)_, _HMIs (Human-Machine Interfaces)_ e protocolos industriais (como _Modbus_ e _DNP3_), onde **segurança física e disponibilidade/continuidade** têm prioridade crítica e scans agressivos podem derrubar processos.
- **Contramedidas:** Segmentar fortemente redes IoT e OT da rede corporativa (usando _DMZ industrial_ / _firewalls_ entre TI e OT), alterar credenciais padrão, aplicar _firmware updates_ testados, desabilitar serviços/portas não utilizados e usar monitoramento passivo em ambientes OT sensíveis.

## **🔗 Notas e Laboratórios Relacionados**

- [[00_CEH_Master_Index]]
- [[Modulo_16_Hacking_Mobile_Platforms]]
- [[Modulo_12_Evading_IDS_Firewalls_e_Honeypots]]
- [[Modulo_20_Threat_Hunting_e_Incident_Response]]