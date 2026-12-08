---
tags:
  - ceh
  - modulo-01
  - ethical-hacking
  - governanca
  - compliance
aliases:
  - Módulo 01 CEH
  - Introduction to Ethical Hacking
categoria: Certificação CEH
modulo_ceh: "01 - Introduction to Ethical Hacking"
fontes_mescladas:
  - "010.1 a 010.7"
  - "012.1 a 012.5"
  - "013.1 a 013.3"
  - "Aula 1.md"
data: 2026-12-08
---

# Módulo 01 — Introduction to Ethical Hacking

```mermaid
flowchart TD
    A[Autorizacao Formal / RoE / Escopo] --&gt; B[Tríade CIA + IAAA]
    B --&gt; C[Gestao de Risco, Ameaças e Vulnerabilidades]
    C --&gt; D[Defesa em Profundidade + Frameworks<br />CIS, NIST CSF, MITRE ATT&amp;CK, Kill Chain]
    D --&gt; E[Conformidade Legal e Normativa<br />LGPD, Crimes Cibernéticos, PCI-DSS, SOX]

````

## **Conteúdo Consolidado**

- **Fundamentos de Segurança e Identidade:** ![[Triade_CIA_e_IAAA]]
- **Risco, Vulnerabilidades e CWE/CVE:** ![[Risco_Vulnerabilidades_CWE_e_CVE]]
- **Camadas Defensivas e Compliance:** ![[Defesa_em_Profundidade_e_Compliance]]
- **Frameworks e Modelos de Ataque/Defesa:** ![[Frameworks_Seguranca_CIS_NIST_MITRE_KillChain]]
- **Regras de Engajamento, Escopo e Relatórios:** ![[Metodologias_Pentest_e_Ethical_Hacking]]
- **Legislação Brasileira e Direito Digital:** ![[Legislacao_e_Direito_Digital_Brasil]]

> [!warning] Foco de Prova CEH

- **Hackers & Atores:** _White Hat_ (autorizado/defensivo), _Black Hat_ (malicioso/não autorizado), _Grey Hat_ (híbrido), _Script Kiddie_ (usa ferramentas prontas sem compreender o fundo técnico), _Hacktivist_ (motivação política/social), _APT_ (_Advanced Persistent Threat_ — persistente, furtivo e com recursos avançados).
- **Fases do Ethical Hacking (EC-Council):** _Reconnaissance_ -> _Scanning_ -> _Gaining Access_ -> _Maintaining Access_ -> _Clearing Tracks_.
- **Conceitos-chave:** _Vulnerability_ (falha/fraqueza), _Threat_ (potencial de explorar a falha), _Exploit_ (mecanismo/código que explora a vulnerabilidade), _Risk_ (probabilidade × impacto), _RoE (Rules of Engagement)_ define limites legais e operacionais antes do teste.
- **Contramedidas:** Exigir autorização por escrito/MSA/RoE, segregar ambientes de teste/produção, manter _change control_, aplicar _Defense in Depth_ (controles físicos, técnicos e administrativos) e seguir normas como ISO/IEC 27001, NIST, PCI-DSS e LGPD.

## **🔗 Notas e Laboratórios Relacionados**

- [[00_CEH_Master_Index]]
- [[Glossario_Certificacoes_e_Recursos]]
- [[Labs_MTIA_DC1_DC2_DC3_e_Tomcat]]