---
tags:
  - ceh
  - modulo-04
  - enumeracao
  - smb
  - snmp
  - netbios
  - ldap
aliases:
  - Módulo 04 CEH
  - Enumeration
categoria: Certificação CEH
modulo_ceh: "04 - Enumeration"
fontes_mescladas:
  - "🤖NSE - Nmap Scripting Engine.md"
  - "Active-Directory.md"
  - "Aula 5.md"
data: 2026-12-08
---

# Módulo 04 — Enumeration
```mermaid
flowchart LR
    A["Portas Abertas Identificadas"] --> B{"Serviço Alvo"}
    B -->|"139 / 445"| C["NetBIOS / SMB<br/>Usuários, Shares, Null Session"]
    B -->|"161 / 162"| D["SNMP<br/>Community Strings public/private, MIB"]
    B -->|"389 / 636"| E["LDAP / LDAPS<br/>Estrutura AD, Objetos, Atributos"]
    B -->|"53"| F["DNS<br/>Registros, Subdomínios, Zone Transfer"]
    B -->|"25 / 110 / 143"| G["SMTP / POP3 / IMAP<br/>VRFY / EXPN / RCPT TO"]
```

## **Conteúdo Consolidado**

- **Scripts NSE e Enumeração de Serviços:** ![[Nmap_e_NSE_Scripting_Engine|Nmap]]
- **Estrutura de Diretório e Controles Active Directory:** ![[Active_Directory_e_Kerberos]]

> [!warning] Foco de Prova CEH

- **Portas de Enumeração Clássicas em Prova:**
    - **NetBIOS / SMB:** TCP `139` e `445` (UDP `137`/`138` para NetBIOS Name/Datagram). Cuidado com _Null Sessions_ e compartilhamentos abertos.
    - **SNMP:** UDP `161` (agente/consultas) e UDP `162` (traps). _Community strings_ padrão fracas: `public` (leitura) e `private` (leitura/escrita). Prefira SNMPv3 com autenticação e criptografia.
    - **LDAP / LDAPS:** TCP/UDP `389` (LDAP) e TCP `636` (LDAPS).
    - **NTP:** UDP `123` (informações de tempo, peers e sistema).
    - **SMTP:** TCP `25` (comandos `VRFY`, `EXPN` e `RCPT TO` podem revelar usuários válidos).
- **Diferença em Relação ao Scanning:** Scanning identifica hosts ativos, portas abertas e serviços/versões; **Enumeration** estabelece conexões/consultas mais direcionadas para extrair usuários, grupos, compartilhamentos, nomes de máquinas, políticas e informações de sistema.
- **Contramedidas:** Desabilitar _Null Sessions_ e protocolos legados/inseguros (como SMBv1 e SNMPv1/v2c), trocar _community strings_ padrão, exigir autenticação forte/LDAPS e auditar acessos.

## **🔗 Notas e Laboratórios Relacionados**

- [[00_CEH_Master_Index]]
- [[Modulo_03_Scanning_de_Redes]]
- [[Modulo_05_Analise_de_Vulnerabilidades]]