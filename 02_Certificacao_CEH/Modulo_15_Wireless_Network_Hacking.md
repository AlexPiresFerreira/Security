---
tags:
  - ceh
  - modulo-15
  - wireless
  - wifi
  - wpa2
  - wpa3
  - 802-1x
aliases:
  - Módulo 15 CEH
  - Wireless Network Hacking
categoria: Certificação CEH
modulo_ceh: "15 - Wireless Network Hacking"
fontes_mescladas:
  - "Aula 9.md"
  - "802.1x.md"
  - "Inbox.md"
data: 2026-12-08
---

# Módulo 15 — Wireless Network Hacking

```mermaid
flowchart LR
    A[Reconhecimento 802.11<br />SSID, BSSID, Canal, Criptografia, Clientes] --&gt; B[Ataques Comuns Wi-Fi<br />Rogue AP / Evil Twin, Deauth, Captura Handshake / PMKID]
    B --&gt; C[Cracking e Exploracao<br />Dicionario / Brute Force Offline]
    C --&gt; D[Defesa Sem Fio<br />WPA3, 802.1X / EAP, WIDS/WIPS, Isolamento de Rede]

````

## **Conteúdo Consolidado**

- **Segurança em Redes Sem Fio e Ataques 802.11:** ![[Seguranca_Wireless_WiFi]]
- **Autenticação de Rede e Controle de Acesso (802.1X):** ![[Firewalls_IDS_IPS_DoS_e_Engenharia_Social]]

> [!warning] Foco de Prova CEH

- **Padrões e Criptografia Wi-Fi:** _WEP_ (RC4 com IV curto — obsoleto e facilmente quebrável), _WPA_ (TKIP), _WPA2_ (AES-CCMP — vulnerável a _dictionary/brute force_ sobre _4-way handshake_ ou _PMKID_ e ataques como _KRACK_ se não corrigido), _WPA3_ (_SAE — Simultaneous Authentication of Equals_, mais resistente a ataques offline de dicionário e com _Forward Secrecy_).
- **Ataques Clássicos:** _Rogue Access Point_ (AP não autorizado conectado à rede), _Evil Twin_ (AP falso imitando SSID legítimo), _Deauthentication flood_ (desconecta clientes para forçar reconexão e capturar _handshake_), _WPS_ vulnerável a _PIN brute force_ e _KRACK_.
- **802.1X / RADIUS:** Separa _Supplicant_ (cliente), _Authenticator_ (AP/switch) e _Authentication Server_ (RADIUS) para autenticação corporativa.
- **Contramedidas:** Adotar _WPA3_ (ou _WPA2-AES_ forte com senhas robustas e _WPA2/WPA3-Enterprise_ via 802.1X), desabilitar _WPS_ e _WEP_, monitorar com _WIDS/WIPS_ e segregar redes corporativas de redes de visitantes.

## **🔗 Notas e Laboratórios Relacionados**

- [[00_CEH_Master_Index]]
- [[Modulo_08_Sniffing]]
- [[Modulo_12_Evading_IDS_Firewalls_e_Honeypots]]
- [[Modulo_18_Criptografia]]