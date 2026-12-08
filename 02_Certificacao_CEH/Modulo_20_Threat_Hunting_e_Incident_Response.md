---
tags:
  - ceh
  - modulo-20
  - incident-response
  - threat-hunting
  - forense
  - logs
aliases:
  - Módulo 20 CEH
  - Threat Hunting and Incident Response
categoria: Certificação CEH
modulo_ceh: "20 - Incident Handling and Response"
fontes_mescladas:
  - "Analise-de-Logs.md"
  - "012.3 - MITRE-ATT&amp;CK.md"
  - "012.4 - NIST-Cybersecurity-Framework(CSF).md"
  - "Aula 11.md"
data: 2026-12-08
---

# Módulo 20 — Incident Handling and Response

```mermaid
flowchart LR
    A[Preparation<br />Politicas, Playbooks, SIEM, EDR, Equipe] --&gt; B[Detection &amp; Analysis<br />Triagem, Logs, IOCs, Escopo]
    B --&gt; C[Containment, Eradication &amp; Recovery<br />Isolar, Remover Persistencia, Restaurar e Validar]
    C --&gt; D[Post-Incident / Lessons Learned<br />Relatorio, Root Cause, Melhorias]

````

## **Conteúdo Consolidado**

- **Análise de Logs, Monitoramento e Evidências:** ![[Windows_Hardening_e_Analise_de_Logs]]
- **Modelos de Ameaça, TTPs e Resposta:** ![[Frameworks_Seguranca_CIS_NIST_MITRE_KillChain]]

> [!warning] Foco de Prova CEH

- **Ciclo de Resposta a Incidentes:** _Preparation_ -> _Detection & Analysis_ -> _Containment, Eradication & Recovery_ -> _Post-Incident Activity (Lessons Learned)_. Em _Containment_, avalie _short-term_ (contenção imediata) vs. _long-term_ (contenção temporária controlada para manter operação/coleta).
- **Threat Hunting:** Busca proativa e iterativa por ameaças que contornaram controles preventivos/alertas automáticos, guiada por hipóteses, _TTPs (Tactics, Techniques, and Procedures)_ do _MITRE ATT&CK_ e _IOCs (Indicators of Compromise)_.
- **Ordem de Volatilidade (RFC 3227) e Cadeia de Custódia:** Na coleta forense em resposta a incidentes, colete primeiro os dados **mais voláteis** (registradores/cache de CPU, memória RAM, conexões de rede/processos ativos, disco, backups/arquivos de log remotos). Preserve a **Chain of Custody** (quem coletou, quando, como, _hash_ da evidência e armazenamento seguro) para validade técnica e legal.
- **Contramedidas:** Manter _playbooks_ testados, SIEM/EDR com retenção adequada de _logs_ sincronizados via _NTP_, isolamento rápido de hosts comprometidos, _credential rotation_ e revisão pós-incidente.

## **🔗 Notas e Laboratórios Relacionados**

- [[00_CEH_Master_Index]]
- [[Modulo_01_Introducao_ao_Ethical_Hacking]]
- [[Modulo_06_System_Hacking]]
- [[Modulo_07_Malware_Threats]]