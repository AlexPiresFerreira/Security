---
tags:
  - ceh
  - modulo-06
  - system-hacking
  - privilege-escalation
  - hashes
  - clearing-tracks
aliases:
  - Módulo 06 CEH
  - System Hacking
categoria: Certificação CEH
modulo_ceh: "06 - System Hacking"
fontes_mescladas:
  - "🔐 015.2. Hash e Funções de Hash Criptográfico.md"
  - "Windows-Hardening.md"
  - "Analise-de-Logs.md"
  - "Metasploit.md"
  - "Metasploit 1.md"
  - "Aula 7 e 8.md"
data: 2026-12-08
---

# Módulo 06 — System Hacking

```mermaid
flowchart TD
    A[Gaining Access<br />Exploitacao / Quebra de Credenciais] --&gt; B[Escalating Privileges<br />PrivEsc Local / Dominio]
    B --&gt; C[Maintaining Access<br />Backdoors / Rootkits / Persistencia]
    C --&gt; D[Clearing Tracks<br />Limpeza de Logs / Timestomping / Artefatos]

````

## **Conteúdo Consolidado**

- **Funções de Hash, Senhas e Cracked:** ![[Fundamentos_Criptografia_e_Hashing]]
- **Controles de Sistema e Auditoria de Eventos:** ![[Windows_Hardening_e_Analise_de_Logs]]
- **Exploração e Pós-Exploração:** ![[Ferramentas_Ofensivas_Metasploit_Nuclei_e_Hydra]]

> [!warning] Foco de Prova CEH

- **Etapas Clássicas do System Hacking:** _Gaining Access_ -> _Privilege Escalation_ -> _Maintaining Access_ -> _Clearing Tracks_.
- **Quebra de Senhas e Hashes:** Diferencie _Brute Force_ (testa combinações possíveis), _Dictionary Attack_ (usa lista de palavras/regras), _Rainbow Tables_ (tabelas pré-computadas — mitigadas com _Salt_) e _Password Spraying_ (poucas senhas comuns em muitas contas para evitar _account lockout_).
- **Escalamento de Privilégios e Persistência:** _Vertical Privilege Escalation_ (usuário comum -> `SYSTEM`/`root`) vs. _Horizontal_ (entre contas do mesmo nível). Mecanismos de persistência incluem serviços, tarefas agendadas, chaves _Run/RunOnce_ e _backdoors_.
- **Clearing Tracks:** Limpeza de logs (`Event Viewer` / `/var/log`), ocultação de arquivos/fluxos alternativos (_ADS — Alternate Data Streams_ no NTFS) e alteração de carimbos de data/hora (_timestomping_).
- **Contramedidas:** Exigir MFA e senhas complexas com _salt_, aplicar _least privilege_ e _patch management_, centralizar logs em SIEM fora do host comprometido e proteger arquivos de log contra alteração.

## **🔗 Notas e Laboratórios Relacionados**

- [[00_CEH_Master_Index]]
- [[Modulo_05_Analise_de_Vulnerabilidades]]
- [[Modulo_07_Malware_Threats]]
- [[Labs_MTIA_DC1_DC2_DC3_e_Tomcat]]