---
tags:
  - ceh
  - modulo-05
  - vulnerability-analysis
  - cve
  - cwe
  - cvss
aliases:
  - Módulo 05 CEH
  - Vulnerability Analysis
categoria: Certificação CEH
modulo_ceh: "05 - Vulnerability Analysis"
fontes_mescladas:
  - "010.3 - Risco-e-Vulnerabilidades.md"
  - "010.5 - CWE-CVE.md"
  - "Nuclei.md"
  - "Aula 6.md"
data: 2026-12-08
---

# Módulo 05 — Vulnerability Analysis

```mermaid
flowchart TD
    A[Identificacao de Ativos e Versoes] --&gt; B[Varredura e Deteccao de Falhas<br />Vulnerability Scanners / Templates / Nuclei]
    B --&gt; C[Classificacao e Priorizacao<br />CWE, CVE, CVSS, Criticidade do Ativo, Falsos Positivos]
    C --&gt; D[Remediacao / Patch / Mitigacao<br />Reavaliacao e Verificacao Pos-Correcao]

````

## **Conteúdo Consolidado**

- **Vulnerabilidades, Risco, CWE, CVE e CVSS:** ![[Risco_Vulnerabilidades_CWE_e_CVE]]
- **Automação de Verificação com Templates e Exploração:** ![[Ferramentas_Ofensivas_Metasploit_Nuclei_e_Hydra]]

> [!warning] Foco de Prova CEH

- **Padrões e Identificadores:**
    - **CWE (** **Common Weakness Enumeration** **):** Categoriza tipos genéricos de falhas de software/arquitetura (ex.: SQL injection, buffer overflow, validação ausente).
    - **CVE (** **Common Vulnerabilities and Exposures** **):** Identifica vulnerabilidades específicas divulgadas publicamente (`CVE-AAAA-NNNNN`).
    - **CVSS (** **Common Vulnerability Scoring System** **):** Avalia severidade (escala de `0.0` a `10.0`) considerando métricas _Base_, _Temporal_ e _Environmental_.
- **Tipos de Varredura:** _Credentialed / Authenticated scan_ (com credenciais — reduz falsos negativos e inspeciona patches internos) vs. _Non-credentialed / Unauthenticated scan_ (visão externa/de rede — mais propensa a falsos positivos/negativos por falta de acesso interno).
- **Zero-Day:** Vulnerabilidade desconhecida pelo fornecedor/comunidade (sem patch disponível no momento da exploração).
- **Contramedidas:** Manter inventário atualizado de ativos, priorizar correções pelo risco real (CVSS + exposição + criticidade do negócio), aplicar _patch management_ contínuo e validar _false positives_ antes de atuar.

## **🔗 Notas e Laboratórios Relacionados**

- [[00_CEH_Master_Index]]
- [[Modulo_04_Enumeracao]]
- [[Modulo_06_System_Hacking]]