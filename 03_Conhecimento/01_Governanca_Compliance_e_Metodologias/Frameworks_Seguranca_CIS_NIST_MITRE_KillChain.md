---
tags:
  - framework
  - cis-controls
  - nist-csf
  - mitre-attck
  - cyber-kill-chain
  - threat-intelligence
aliases:
  - CIS Controls v8
  - NIST CSF 2.0
  - MITRE ATT&amp;CK
  - Cyber Kill Chain
  - Frameworks de Segurança
categoria: Governança, Compliance e Metodologias
modulo_ceh: "01 - Introduction to Ethical Hacking / 20 - Incident Handling and Response"
fontes_mescladas:
  - "012.1 - CIS-Controls.md"
  - "012.2 - Cyber-Kill-Chain.md"
  - "012.3 - MITRE-ATT&amp;CK.md"
  - "012.4 - NIST-Cybersecurity-Framework(CSF).md"
  - "Aula 2.md"
data: 2026-12-08
---

# 🏛️ Frameworks de Segurança: CIS Controls, NIST CSF, MITRE ATT&amp;CK e Cyber Kill Chain

Consolidação dos principais referenciais de defesa, gestão de risco e inteligência de ameaças utilizados em programas de segurança, operações de [[SOC]] e testes ofensivos.

```mermaid
flowchart LR
    A[Governança &amp; Risco<br />NIST CSF 2.0] --&gt; B[Salvaguardas Práticas<br />CIS Controls v8]
    B --&gt; C[Modelo Linear de Intrusão<br />Cyber Kill Chain]
    C --&gt; D[Comportamento Granular TTPs<br />MITRE ATT&amp;CK]

```

---

## 1\. CIS Critical Security Controls (v8)

Conjunto priorizado de **18 controles** e salvaguardas para reduzir riscos cibernéticos, cobrindo gestão de ativos, proteção, monitoramento, resposta a incidentes e testes de segurança. *(Nota: Não confundir* **CIS Controls** *com* **CIS Benchmarks** *, que trazem recomendações de configuração segura para tecnologias específicas).*

### 1.1 Os 18 Controles do CIS v8

1. **Inventory and Control of Enterprise Assets** — inventariar e controlar ativos corporativos.
2. **Inventory and Control of Software Assets** — inventariar e controlar ativos de software.
3. **Data Protection** — proteger dados durante seu ciclo de vida.
4. **Secure Configuration of Enterprise Assets and Software** — aplicar configurações seguras.
5. **Account Management** — gerenciar contas e identidades.
6. **Access Control Management** — controlar acessos e permissões.
7. **Continuous Vulnerability Management** — identificar, priorizar e corrigir vulnerabilidades continuamente.
8. **Audit Log Management** — coletar, proteger e revisar logs de auditoria.
9. **Email and Web Browser Protections** — reduzir riscos relacionados a e-mail e navegadores.
10. **Malware Defenses** — prevenir, detectar e responder a malware.
11. **Data Recovery** — manter e testar recursos de recuperação de dados.
12. **Network Infrastructure Management** — gerenciar e proteger a infraestrutura de rede.
13. **Network Monitoring and Defense** — monitorar e defender redes.
14. **Security Awareness and Skills Training** — desenvolver conscientização e habilidades de segurança.
15. **Service Provider Management** — avaliar e acompanhar provedores de serviços.
16. **Application Software Security** — proteger o software durante seu ciclo de vida.
17. **Incident Response Management** — preparar e manter a capacidade de resposta a incidentes.
18. **Penetration Testing** — testar a eficácia das defesas por meio de avaliações autorizadas.

### 1.2 Implementation Groups (IGs)

| Grupo   | Perfil                | Foco                                                                               |
| ------- | --------------------- | ---------------------------------------------------------------------------------- |
| **IG1** | *Basic Cyber Hygiene* | Organizações com recursos limitados ou menor complexidade; salvaguardas essenciais |
| **IG2** | *Intermediate*        | Maior complexidade, exposição ou necessidades regulatórias                         |
| **IG3** | *Advanced*            | Organizações com maior maturidade, recursos e requisitos avançados                 |

### 1.3 Exemplos Práticos de Implementação (Controles 13 a 18)

* **Controle 13 (Network Monitoring) — Análise com Zeek:**

```
sudo apt install zeek
sudo zeek -i eth0 local
cat /opt/zeek/logs/current/conn.log

```

* **Controle 14 (Awareness):** Geral (phishing, credenciais, segurança física, mobile, trabalho remoto); Desenvolvedores (dev seguro, code review, SAST/DAST); Administradores (hardening, patches, IR); Usuários finais (phishing, proteção de dados, políticas).
* **Controle 15 (Service Provider Management):** Avaliar certificações (ISO 27001, SOC 2), políticas, IR, backup, cláusulas contratuais, direitos de auditoria e subcontratados.
* **Controle 16 (Application Software Security):** Treinamento → Requisitos → Modelagem de ameaças → Codificação segura → Revisão → SAST → DAST → Pentest → Correção.

```
python -m pip install pip-audit &amp;&amp; pip-audit
npm audit
bandit -r . -f json -o report.json

```

* **Controle 17 (Incident Response):** Papéis (coordenação, analistas, sysadmins, forense, comunicação, jurídico/privacidade) e ciclo (`Preparação → Identificação/Análise → Contenção → Erradicação → Recuperação → Lições aprendidas`).
* **Controle 18 (Penetration Testing):** Escopos (rede externa/interna, web, mobile, wireless, engenharia social autorizada); definir escopo, RoE e contatos de emergência; evitar alvos fora de escopo; fazer reteste. Referências: **PTES** e **OWASP WSTG**.

---

## 2\. NIST Cybersecurity Framework (CSF 2.0 — 2024)

Framework voluntário para compreender, avaliar, priorizar e comunicar riscos de cibersegurança. Composto por **CSF Core** (funções, categorias e subcategorias), **Organizational Profiles** (estado atual vs. desejado e lacunas) e **Tiers** (níveis de rigor: `Tier 1 Partial`, `Tier 2 Risk Informed`, `Tier 3 Repeatable`, `Tier 4 Adaptive`).

### 2.1 As 6 Funções do CSF 2.0

| Função            | Propósito                                                 | Categorias                                           |
| ----------------- | --------------------------------------------------------- | ---------------------------------------------------- |
| **Govern (GV)**   | Estratégia, expectativas, políticas e supervisão de risco | `GV.OC`, `GV.RM`, `GV.RR`, `GV.PO`, `GV.OV`, `GV.SC` |
| **Identify (ID)** | Compreender ativos, dependências e riscos                 | `ID.AM`, `ID.RA`, `ID.IM`                            |
| **Protect (PR)**  | Implementar salvaguardas preventivas e de resiliência     | `PR.AA`, `PR.AT`, `PR.DS`, `PR.PS`, `PR.IR`          |
| **Detect (DE)**   | Monitoramento contínuo e análise de eventos adversos      | `DE.CM`, `DE.AE`                                     |
| **Respond (RS)**  | Gestão, análise, comunicação e mitigação de incidentes    | `RS.MA`, `RS.AN`, `RS.CO`, `RS.MI`                   |
| **Recover (RC)**  | Execução do plano de recuperação e comunicação            | `RC.RP`, `RC.CO`                                     |

### 2.2 Contexto Histórico — NIST CSF 1.1

O CSF 1.1 possuía 5 funções (`Identify`, `Protect`, `Detect`, `Respond`, `Recover`) sem a função **Govern**. Códigos como `PR.AC`, `PR.IP`, `RS.RP` pertencem à versão 1.1 e não devem ser confundidos com os identificadores atuais do CSF 2.0.

---

## 3\. Cyber Kill Chain (Lockheed Martin)

Modelo conceitual de **7 fases** para estruturar a análise de uma intrusão cibernética e identificar pontos de prevenção, detecção e resposta (na prática, ataques reais podem não seguir ordem linear).

```
flowchart LR
    F1[1. Reconnaissance] --&gt; F2[2. Weaponization]
    F2 --&gt; F3[3. Delivery]
    F3 --&gt; F4[4. Exploitation]
    F4 --&gt; F5[5. Installation]
    F5 --&gt; F6[6. Command &amp; Control C2]
    F6 --&gt; F7[7. Actions on Objectives]

```

| Fase                           | Descrição Ofensiva                                             | Perspectiva Defensiva                                                                          |
| ------------------------------ | -------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| **1\. Reconnaissance**         | Coleta de info sobre tecnologias, serviços, pessoas e domínios | Reduzir exposição pública, monitorar alertas, treinar contra engenharia social                 |
| **2\. Weaponization**          | Combinação de capacidade de ataque com meio de entrega         | Proteção de endpoint atualizada, controle de anexos/conteúdo ativo, gestão de vulnerabilidades |
| **3\. Delivery**               | Envio do recurso ao alvo (e-mail, serviços expostos, USB)      | Filtragem de mensagens/links, MFA, restringir exposição de serviços                            |
| **4\. Exploitation**           | Aproveitamento de falha ou interação do usuário para execução  | Priorizar patches, validação de entrada, restringir conteúdo não confiável                     |
| **5\. Installation**           | Estabelecimento de presença ou persistência no sistema         | Monitorar contas/serviços/inicialização, restringir privilégios admin, integridade             |
| **6\. Command &amp; Control (C2)** | Comunicação com infraestrutura controlada pelo adversário      | Monitorar conexões de saída, filtragem DNS/proxy/firewall, correlacionar telemetria            |
| **7\. Actions on Objectives**  | Exfiltração de dados, impacto operacional, fraude ou sabotagem | Controle de acesso, segmentação, monitorar dados sensíveis, backups e IR                       |

---

## 4\. MITRE ATT&amp;CK

Base de conhecimento global de **táticas, técnicas e procedimentos (TTPs)** observados no mundo real.

* **Matrizes:** **Enterprise** (corporativo/nuvem), **Mobile** (dispositivos móveis) e **ICS** (sistemas industriais/OT).
* **Estrutura:** **Tática** (objetivo — "por quê") → **Técnica** (método — "como") → **Subtécnica** (detalhamento) → **Procedimento** (implementação concreta por grupo/software).

### 4.1 As 15 Táticas da Matriz Enterprise Atual

*(Nota: Versões anteriores listavam 14 táticas; a matriz atual inclui* **Stealth** *como tática distinta de Defense Evasion).*

1. **Reconnaissance:** `T1595` (*Active Scanning*), `T1592` (*Gather Victim Host Info*), `T1589` (*Gather Victim Identity Info*)
2. **Resource Development:** `T1583` (*Acquire Infrastructure*), `T1587` (*Develop Capabilities*)
3. **Initial Access:** `T1566` (*Phishing*), `T1190` (*Exploit Public-Facing Application*), `T1133` (*External Remote Services*)
4. **Execution:** `T1059` (*Command and Scripting Interpreter*), `T1203` (*Exploitation for Client Execution*)
5. **Persistence:** `T1547` (*Boot or Logon Autostart*), `T1053` (*Scheduled Task/Job*), `T1136` (*Create Account*)
6. **Privilege Escalation:** `T1068` (*Exploitation for PrivEsc*), `T1078` (*Valid Accounts*)
7. **Stealth:** Ocultação operacional
8. **Defense Evasion:** `T1070` (*Indicator Removal*), `T1027` (*Obfuscated Files/Info*), `T1562` (*Impair Defenses*)
9. **Credential Access:** `T1003` (*OS Credential Dumping*), `T1110` (*Brute Force*), `T1555` (*Credentials from Password Stores*)
10. **Discovery:** `T1087` (*Account Discovery*), `T1018` (*Remote System Discovery*), `T1082` (*System Information Discovery*)
11. **Lateral Movement:** `T1021` (*Remote Services*), `T1550` (*Use Alternate Authentication Material*)
12. **Collection:** `T1560` (*Archive Collected Data*), `T1113` (*Screen Capture*), `T1005` (*Data from Local System*)
13. **Command and Control:** `T1071` (*Application Layer Protocol*), `T1573` (*Encrypted Channel*), `T1568` (*Dynamic Resolution*)
14. **Exfiltration:** `T1041` (*Exfiltration Over C2 Channel*), `T1567` (*Exfiltration Over Web Service*), `T1048` (*Exfiltration Over Alternative Protocol*)
15. **Impact:** `T1486` (*Data Encrypted for Impact*), `T1485` (*Data Destruction*), `T1490` (*Inhibit System Recovery*)

### 4.2 Caso Prático (Aula 02): Mitigação de Brute Force (`T1110`)

* **Account Use Policies:** Bloqueio após **3 a 5 tentativas** inválidas por **15 minutos** (reduz chamados manuais no Help Desk).
* **Logon Hours:** Restringir horário de login (ex.: `08h às 18h`).
* **Session Timeout:** Bloqueio após **10 a 15 minutos** de inatividade.
* **Password Policies:** Troca periódica (ex.: 90 dias em modelos tradicionais ou 12+ chars anual/bianual) + **MFA** (sabe, tem, é).

### 4.3 Ferramentas de Emulação e Visualização

* **ATT&amp;CK Navigator:** Visualizar cobertura defensiva e mapas de calor.
* **Atomic Red Team** e **MITRE CALDERA:** Simulação controlada de técnicas ATT&amp;CK em laboratório autorizado.

---

## 🔗 Notas e Laboratórios Relacionados

* [[Modulo\_01\_Introducao\_ao\_Ethical\_Hacking]]
* [[Modulo\_20\_Threat\_Hunting\_e\_Incident\_Response]]
* [[Defesa\_em\_Profundidade\_e\_Compliance]]
* [[Metodologias\_Pentest\_e\_Ethical\_Hacking]]
* [[Risco\_Vulnerabilidades\_CWE\_e\_CVE]]
* [[Windows\_Hardening\_e\_Analise\_de\_Logs]]