---
tags:
  - seguranca/governanca
  - grc
  - compliance
  - soc
  - cia-triad
  - iaaa
aliases:
  - GSI
  - GRC
  - Compliance
  - CIA Triad
  - IAAA
  - 5W do SOC
  - KPI KRI KCI
categoria: Governança, Compliance e Operações
modulo_ceh: Módulo 01 - Introduction to Ethical Hacking
fontes_mescladas:
  - Inbox.md
  - 0101__CIATriad.md
  - 0102__IAAA.md
  - 0107__Compliance.md
  - Geral.md (SOC)
data: 2026-12-08
---

# 🏛️ Gestão da Segurança da Informação (GSI), GRC, Compliance e Operações de SOC

> [!abstract] Síntese Executiva
> Consolidação dos pilares fundamentais da Segurança da Informação (**Tríade CIA**, **IAAA** e **Pessoas, Processos e Tecnologias**), estrutura de um programa corporativo de **Governança, Risco e Compliance (GRC)**, auditoria de indicadores (**KPI, KRI, KCI**) e triagem analítica em operações de **SOC (5W e Playbooks)**.

---

## 1. Fundamentos de GSI: Tríade Base, CIA Triad e IAAA

### 1.1 A Tríade Base Organizacional
Toda estratégia de Segurança da Informação sustenta-se sobre três elementos interdependentes:
1. **Pessoas:** Conscientização (*Security Awareness*), cultura organizacional, treinamento contínuo e prevenção contra [[Fundamentos_de_Ethical_Hacking_e_Metodologias#5. Social Engineering Assessment|Engenharia Social]].
2. **Processos:** Políticas, normas, procedimentos operacionais, gestão de mudanças e fluxos de aprovação.
3. **Tecnologias:** Controles técnicos (Firewalls, EDR, SIEM, Criptografia, IAM) que automatizam e impõem as diretrizes definidas nos processos.

### 1.2 Tríade CIA (Confidencialidade, Integridade e Disponibilidade)
| Pilar | Conceito Fundamental | Mecanismos de Proteção | Ameaças Diretas |
| :--- | :--- | :--- | :--- |
| **Confidencialidade** (*Confidentiality*) | Garantir que a informação seja acessível **apenas** por entidades autorizadas. | [[Criptografia_Hashing_PKI_IPSec_e_Esteganografia\|Criptografia]] (`AES`, `TLS`), Controle de Acesso, MFA, Classificação de Dados, DLP. | Sniffing, Espionagem, Vazamento de Dados (*Data Breach*), [[Controle_de_Acesso_SOP_CORS_CSRF_e_IDOR#Broken Access Control: IDOR\|IDOR]]. |
| **Integridade** (*Integrity*) | Garantir a exatidão, completude e confiabilidade dos dados contra alterações não autorizadas. | Funções de [[Criptografia_Hashing_PKI_IPSec_e_Esteganografia\|Hashing]] (`SHA-256`, `bcrypt`), Assinaturas Digitais, Controle de Versão, Checksums. | Man-in-the-Middle (MitM), Adulteração de logs, [[SQL_Injection_Teoria_Payloads_e_Mitigacao\|SQL Injection]] (`UPDATE`/`DELETE`). |
| **Disponibilidade** (*Availability*) | Garantir que sistemas e dados estejam acessíveis para usuários autorizados sempre que necessário. | Redundância (RAID, Clusters, Load Balancers), Backups (3-2-1), UPS/Geradores, Mitigação DDoS (CDN/Scrubbing). | Ataques DoS/DDoS, [[Sistemas_Linux_Bash_e_Fork_Bomb\|Fork Bomb]], Ransomware, Falhas físicas/elétricas. |

### 1.3 O Modelo IAAA (Identificação, Autenticação, Autorização e Auditoria)
1. **Identificação (*Identification*):** O ato de declarar uma identidade perante o sistema (ex.: informar `username`, e-mail ou matrícula).
2. **Autenticação (*Authentication*):** Comprovar que a identidade declarada é verdadeira por meio de fatores:
   - *Algo que você sabe:* Senha, PIN.
   - *Algo que você tem:* Token físico, Smartcard, app Authenticator (TOTP).
   - *Algo que você é:* Biometria (impressão digital, reconhecimento facial/íris).
   - **MFA (Multi-Factor Authentication):** Combinação de **dois ou mais fatores de categorias diferentes**.
3. **Autorização (*Authorization*):** Determinar **o que** o usuário autenticado tem permissão para acessar ou executar (implementado via ACLs, RBAC, ABAC e Princípio do Menor Privilégio).
4. **Auditoria e Responsabilização (*Accountability / Auditing*):** Rastreabilidade completa das ações realizadas (trilhas de auditoria, logs de eventos e não-repúdio), vinculando cada evento a uma identidade única.

---

## 2. Estrutura de um Programa de Compliance e GRC

**GRC** integra **Governança** (direcionamento estratégico e responsabilidade), **Risco** ([[Gestao_de_Riscos_Quantitativa_e_Qualitativa|identificação e tratamento de incertezas]]) e **Compliance** (conformidade com leis, regulamentos como LGPD/ISO 27001 e políticas internas).

### 2.1 Hierarquia Normativa: Política × Padrão × Procedimento

| Nível Documental | Conteúdo e Escopo | Exemplo Prático |
| :--- | :--- | :--- |
| **Política** (*Policy*) | Princípios gerais, alcance organizacional, autoridade de aprovação e diretrizes para tratamento de exceções. | *"Todo acesso remoto de terceiros a sistemas críticos deve ser autenticado e temporário."* |
| **Padrão** (*Standard*) | Requisitos técnicos e operacionais **verificáveis e obrigatórios**. | *"Uso obrigatório de MFA, identidade nominal individual e expiração máxima em 48 horas."* |
| **Procedimento** (*Procedure*) | Passo a passo operacional, sistema de registro, responsável pela execução, plano de contingência e evidência de encerramento. | *"1. Abrir chamado no ITSM; 2. Anexar aprovação do gestor; 3. Habilitar conta no AD com data de expiração; 4. Exportar log ao encerrar."* |

### 2.2 Ciclo de Vida do Programa de Compliance

```mermaid
flowchart LR
    A["1. Estabelecer"] -->|"Definir escopo, critérios e patrocinador"| B["2. Operar"]
    B -->|"Matriz de obrigações, exceções, trilhas e datas"| C["3. Supervisionar"]
    C -->|"Revisar mudanças, indicadores e achados com responsáveis"| A
```

### 2.3 Gestão de Mudanças Normativas (3 Etapas)
1. **Captura:** Monitorar fontes regulatórias oficiais (ex.: ANPD, BACEN, NIST); documentar a entidade afetada, data de vigência e interpretação jurídica/técnica.
2. **Impacto:** Mapear quais processos internos, contratos com terceiros, controles técnicos e evidências de auditoria precisam ser criados ou alterados.
3. **Validação:** Testar a implementação prática do novo controle, tratar lacunas identificadas e reportar o risco residual ao dono do risco (*Risk Owner*) competente.

---

## 3. Indicadores de Segurança e Auditoria de Dashboards

### 3.1 Tipos de Indicadores (KPI vs. KRI vs. KCI)

| Sigla | Nome Completo | O que Mede | Exemplo Prático em Segurança |
| :--- | :--- | :--- | :--- |
| **KPI** | *Key Performance Indicator* | **Desempenho da execução** de um processo ou equipe. | % de revisões de acesso concluídas dentro do prazo estipulado. |
| **KRI** | *Key Risk Indicator* | **Exposição ou sinal de alerta de risco** crescente. | Nº de privilégios administrativos ativos além da janela autorizada em serviços críticos. |
| **KCI** | *Key Control Indicator* | **Eficácia e funcionamento real de um controle** implementado. | % de concessões de acesso com aprovação prévia formalmente confirmada. |

### 3.2 Ficha Técnica de Construção de Indicador
Para que um indicador seja auditável e livre de distorções, sua ficha técnica deve explicitar:

| Campo | Definição Técnica |
| :--- | :--- |
| **Numerador** | Concessões avaliáveis com aprovação prévia confirmada. |
| **Denominador** | Total de concessões avaliáveis dentro do escopo e período (deve exibir separadamente as concessões *elegíveis* e as *excluídas/inconclusivas*). |
| **Limiar (*Threshold*) e Ação** | Se o índice cair **abaixo de 98%** → abrir investigação formal; acionar o responsável em até **1 dia útil**. |

> [!danger] Armadilhas Críticas em Dashboards de Compliance
> 1. **Taxa de Conformidade ≠ Cobertura:** Se a conformidade reportada é de **97%**, mas a cobertura da medição é de apenas **74%** dos ativos, um painel "verde" esconde uma exposição severa nos 26% não monitorados.
> 2. **Campo Vazio ≠ Desvio Confirmado:** Um campo em branco no banco de dados ou SIEM gera **inconclusão** até ser investigado sob três hipóteses:
>    - *(1) Omissão real de registro operacional;*
>    - *(2) Falha de integração/ingestão de logs (ETL);*
>    - *(3) Uso de chave ou fluxo alternativo válido.*

### 3.3 Como Auditar o Próprio Dashboard
- **Origem:** Reconciliar os números totais do painel diretamente com os sistemas de origem (AD, IAM, ITSM).
- **Cálculo:** Reexecutar a fórmula do indicador usando os dados brutos; testar especificamente o comportamento diante de valores nulos (`NULL`) e fronteiras de data/hora (fuso horário, virada de mês).
- **Publicação:** Validar se os filtros visuais, permissões de visualização e histórico de mudanças da regra de negócio estão íntegros.

---

## 4. Caso Prático de Auditoria — Acesso Privilegiado de Terceiros

> [!example] Cenário Hospitalar (Auditoria de Controles de Acesso)
> **Contexto:** Um prestador de suporte hospitalar precisa de acesso privilegiado por **48h** durante o fim de semana.
> **Regras da Política/Padrão:**
> - Aprovação prévia nominal obrigatória;
> - MFA obrigatório;
> - Expiração automática em até **48 horas**;
> - Trilha de sessão registrada.

### Avaliação da Amostra de Teste
*(Nota: No estudo de caso original, analisa-se a conformidade da aprovação e do prazo/registro de revogação):*

| ID do Registro | Status da Aprovação | Tempo / Registro de Revogação | Classificação de Auditoria |
| :---: | :--- | :--- | :--- |
| **A** | Prévia | 21h | ✅ **Atende** (Conformidade total) |
| **B** | Posterior ao acesso | 30h | ❌ **Desvio** (Violação de aprovação prévia) |
| **C** | Prévia | 60h | ❌ **Desvio** (Excedeu o limite de 48h) |
| **D** | Prévia | 32h *(ou fora da janela contratada)* | ❌ **Desvio** (Prazo/Janela violada conforme matriz) |
| **E** | Sem horário no extrato | 17h | ⚠️ **Inconclusivo** (Evidência insuficiente de horário) |
| **F** | Prévia | Evento de revogação ausente | ⚠️ **Inconclusivo** (Falta log de encerramento) |

### Redação Técnica de Achado de Auditoria (Modelo Padrão)
> *"A política exige aprovação prévia e expiração em 48h. Em **430 registros avaliáveis** (de **480 totais**), **24 apresentaram desvios confirmados (5,6%)**. Para **50 concessões**, a evidência é insuficiente para concluir. **Recomenda-se:** corrigir o bloqueio e a expiração automática no sistema de identidade, recuperar a evidência dos 50 registros inconclusivos e atribuir responsável, prazo de correção e data de reteste."*

---

## 5. Operações de SOC (Security Operations Center) e Triagem de Alertas

### 5.1 Os 5W da Investigação de Incidentes
Durante a análise de um alerta no SIEM/EDR, o analista de SOC deve responder obrigatoriamente aos **5W**:
- **Quem (*Who*):** Qual usuário, conta de serviço ou identidade realizou o login, executou o comando ou baixou o arquivo?
- **O quê (*What*):** Qual ação exata, comando, processo ou sequência de eventos foi realizada?
- **Quando (*When*):** Qual o *timestamp* exato (em UTC) em que a atividade suspeita começou e terminou?
- **Onde (*Where*):** Qual dispositivo (hostname), endereço IP (origem/destino), segmento de rede ou URL estava envolvido no alerta?
- **Por quê (*Why*):** **O "W" mais importante** — qual a motivação técnica/contexto e o raciocínio analítico que fundamenta o seu veredicto final?

### 5.2 Classificação de Alertas e Documentação Operacional (SOC Workbook)
- **Classificação do Alerta:**
  - **True Positive (TP):** Alerta legítimo que confirma uma atividade maliciosa ou violação real de segurança.
  - **False Positive (FP):** Alerta disparado por atividade benigna/legítima (ex.: script de administração autorizado), exigindo ajuste (*tuning*) da regra de detecção.
- **SOC Workbook (Tríade Operacional):**
  - **Playbook:** Guia estratégico/tático que define a cadeia de decisão e responsabilidades diante de uma categoria de incidente (ex.: Playbook de Phishing ou Ransomware).
  - **Runbook:** Sequência técnica detalhada de comandos e cliques para executar uma tarefa específica (ex.: isolar host no EDR, bloquear IP no firewall).
  - **Workflow:** Fluxo automatizado ou orquestrado (via SOAR/ITSM) que conduz o chamado desde a detecção até o encerramento e *lessons learned*.

---

## 📚 Referências Normativas Oficiais
- **NIST SP 800-12 Rev. 1** — *An Introduction to Information Security*
- **NIST CSWP 29 (2024)** — *NIST Cybersecurity Framework (CSF) 2.0*
- **NIST SP 800-53 Rev. 5 & 800-53A Rev. 5** — *Security and Privacy Controls & Assessment*
- **ISO/IEC 27001:2022 & 27002:2022** — *Information Security Management Systems & Controls*
- **ISO/IEC 27701:2025** — *Privacy Information Management*
- **ISACA COBIT 2019 Framework** & **IIA Three Lines Model (2020)**
- **BRASIL — Lei nº 13.709/2018 (LGPD)** & **Resolução CD/ANPD nº 15/2024** (Comunicação de Incidentes)
- **CaseWare IDEA (2019)** — *Complete Guide to Auditing with Data Analytics Tools*
- **IRS Criminal Investigation (2017)** — *Cybersecurity Dashboard on a Shoestring Budget*

---

## 🔗 Notas e Laboratórios Relacionados
- [[Gestao_de_Riscos_Quantitativa_e_Qualitativa]]
- [[Defesa_em_Profundidade_e_Hardening]]
- [[Gestao_de_Vulnerabilidades_CVE_CWE_CVSS]]
- [[Fundamentos_de_Ethical_Hacking_e_Metodologias]]
- [[00_CEH_Master_Index]]