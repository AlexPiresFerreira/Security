---
tags: [wireless, mobile, iot, ot, scada, cloud, seguranca]
origem: [Modulo_15_Wireless_Network_Hacking.md, Modulo_16_Hacking_Mobile_Platforms.md, Modulo_17_Hacking_IoT_e_OT.md, Modulo_19_Cloud_Computing.md]
---

# Wireless, Mobile, IoT/OT e Cloud Computing

## 1. Redes Sem Fio (Wireless - 802.11)
- **Evolução de protocolos:**
  - **WEP:** RC4 com IV curto (quebrado e inseguro).
  - **WPA:** TKIP (transição).
  - **WPA2:** AES-CCMP; suscetível a captura de *4-way handshake*/PMKID para ataque de dicionário e à vulnerabilidade **KRACK**.
  - **WPA3:** Autenticação **SAE** (*Simultaneous Authentication of Equals*) com *Forward Secrecy*.
- **Ataques comuns:** *Rogue AP*, *Evil Twin*, *Deauthentication flood* e força bruta em **WPS PIN**.
- **Defesas:** Adotar WPA3 ou WPA2-Enterprise (**802.1X / RADIUS**), desabilitar WEP e WPS, usar **WIDS/WIPS** e isolar redes de visitantes (*guest isolation*).

## 2. Plataformas Móveis (Mobile)
- **Arquitetura:** Isolamento por *sandboxing* e modelo de permissões no Android e iOS.
- **Riscos principais:** *Rooting*/*Jailbreak* (remoção de restrições do sistema), *sideloading* de apps, armazenamento local sem criptografia, tráfego HTTP sem proteção ou ausência de *SSL/TLS pinning*, vazamento via backups/logs e uso de Wi-Fi público.
- **Controles:** Modelos **BYOD** vs **COPE**, soluções **MDM/MAM**, *remote wipe*, criptografia de disco e restrição a lojas oficiais.

## 3. IoT e OT / ICS / SCADA
- **IoT:** Dispositivos com CPU/RAM limitadas, firmware desatualizado, credenciais padrão e superfícies físicas/rádio como **UART**, **JTAG**, **BLE**, **Zigbee** e **Wi-Fi**.
- **OT / ICS / SCADA:** Ambientes com **PLCs**, **RTUs**, **HMIs** e protocolos como **Modbus** e **DNP3**. Segurança física e disponibilidade são críticas — varreduras agressivas podem travar processos industriais.
- **Defesas:** Segmentação com **DMZ Industrial** e firewalls entre redes IT e OT, monitoramento passivo e aplicação de atualizações de firmware previamente testadas.

## 4. Cloud Computing
- **Modelos de serviço e implantação:** **IaaS**, **PaaS**, **SaaS**; nuvem Pública, Privada, Híbrida e Comunitária.
- **Modelo de Responsabilidade Compartilhada:** Independentemente do modelo, o cliente permanece responsável por seus dados, controle de acesso e configurações.
- **Riscos críticos:** Má configuração (*buckets* públicos, *Security Groups* permissivos, permissões IAM excessivas), APIs inseguras, sequestro de contas, riscos de *multi-tenancy* e *Shadow IT*.
- **Controles:** IAM com menor privilégio e **MFA**, ferramentas **CSPM**, criptografia em repouso e trânsito, segmentação de **VPC**, logging centralizado em **SIEM** e backups.
