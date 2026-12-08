---
tags:
  - seguranca/fundamentos
  - risco
  - ale
  - sle
  - aro
  - nist-rmf
  - iso31000
aliases:
  - Gestão de Riscos
  - Risco e Vulnerabilidades
  - ALE SLE ARO
  - Matriz de Risco
categoria: Governança, Compliance e Operações
modulo_ceh: Módulo 01 - Introduction to Ethical Hacking
fontes_mescladas:
  - 0103__RiscoeVulnerabilidades.md
  - Inbox.md
data: 2026-12-08
---

# ⚠️ Gestão de Riscos: Análise Qualitativa, Quantitativa e Frameworks

> [!abstract] Síntese Executiva
> Estudo completo dos elementos do risco cibernético (**Ativo, Vulnerabilidade, Ameaça, Impacto e Probabilidade**), metodologias de cálculo quantitativo (**SLE, ARO, ALE e ROI de Controles**), matrizes qualitativas e frameworks internacionais (**ISO 31000, ISO 27005, NIST RMF e FAIR**).

---

## 1. Taxonomia Fundamental do Risco

### 1.1 Ativo (*Asset*)
Qualquer elemento que possua **valor** para a organização e necessite de proteção:
- 💾 **Dados:** Informações pessoais de clientes (PII), segredos industriais, propriedade intelectual, bancos de dados.
- 💻 **Hardware:** Servidores físicos, laptops corporativos, switches, roteadores, appliances de segurança.
- 📱 **Software:** Aplicações proprietárias, sistemas operacionais, APIs, hipervisores.
- 👥 **Pessoas:** Colaboradores, executivos, conhecimento tácito e capital intelectual.
- 🏢 **Instalações:** Data centers, escritórios, salas-cofre.
- 🔑 **Intangíveis / Reputação:** Imagem da marca, confiança do mercado e valor de ações.

### 1.2 Vulnerabilidade (*Vulnerability*)
**Fraqueza, brecha ou falha** em um ativo ou controle que pode ser explorada por uma ameaça:
- 🔧 **Técnica:** Software sem patch, buffer overflow, [[SQL_Injection_Teoria_Payloads_e_Mitigacao|SQL Injection]], configuração padrão insegura.
- 👥 **Humana:** Suscetibilidade a [[Fundamentos_de_Ethical_Hacking_e_Metodologias#5. Social Engineering Assessment|engenharia social]], negligência operacional, *insider threat* (ameaça interna).
- 🏢 **Física:** Ausência de controle de acesso por crachá/biometria, falta de câmeras (CCTV) ou perímetro destrancado.
- 🔄 **Processual:** Ausência de políticas de segurança, falta de revisão de acessos ou inexistência de auditoria.

### 1.3 Ameaça (*Threat*)
Causa **potencial** de um incidente indesejado que pode explorar uma vulnerabilidade e resultar em dano:
- 🌐 **Cibernética:** Malware, Ransomware, Phishing, DDoS, APTs (*Advanced Persistent Threats*).
- 🌍 **Natural / Ambiental:** Terremotos, enchentes, incêndios, descargas atmosféricas.
- 👥 **Humana:** Erro operacional involuntário, sabotagem, espionagem corporativa, furto.
- 🔧 **Técnica / Infraestrutura:** Falha mecânica de disco, corrupção de fonte de alimentação, apagão elétrico.

### 1.4 Impacto (*Impact*)
A **consequência negativa** (dano) sofrida pela organização caso o risco se materialize:
- 💰 **Financeiro:** Perda direta de receita, custos de resposta a incidentes, pagamento de resgates ou recuperação.
- 🏢 **Operacional:** Interrupção de serviços críticos (*downtime*), perda de produtividade.
- 🎭 **Reputacional:** Perda de clientes, desgaste público da marca, queda no valor de mercado.
- ⚖️ **Legal e Regulatório:** Multas pesadas (ex.: até 2% do faturamento ou R$ 50 milhões na LGPD; GDPR), processos judiciais e sanções administrativas.

### 1.5 Equação Conceitual do Risco
**Risco** é a probabilidade de um agente de ameaça explorar uma vulnerabilidade específica e gerar impacto ao negócio:

$$\text{Risco} = \text{Ameaça} \times \text{Vulnerabilidade} \times \text{Impacto}$$

De forma simplificada na gestão corporativa:

$$\text{Risco} = \text{Probabilidade} \times \text{Impacto}$$

> **Exemplo:** Ameaça (*Ransomware*) + Vulnerabilidade (*Servidor Windows sem patch MS17-010*) + Impacto (*Parada operacional e perda de dados*) = **Risco Alto/Crítico**.

---

## 2. O Processo de Gestão de Riscos (5 Etapas)

```mermaid
flowchart LR
    A["1. Identificação"] --> B["2. Análise"]
    B --> C["3. Avaliação"]
    C --> D["4. Tratamento"]
    D --> E["5. Monitoramento"]
    E -->|"Ciclo Contínuo"| A
```

### Etapa 1: Identificação de Riscos
Levantamento de cenários de risco por meio de *brainstorming*, entrevistas com donos de processos, análise de histórico de incidentes e *Threat Modeling* (Modelagem de Ameaças). Os resultados compõem o **Risk Register (Registro de Riscos)**:

| ID | Cenário de Risco | Ameaça | Vulnerabilidade Associada | Probabilidade | Impacto |
| :---: | :--- | :--- | :--- | :---: | :---: |
| **R1** | Sequestro de servidores críticos | Ransomware | Patches de segurança atrasados | Alta | Alto |
| **R2** | Comprometimento de credenciais | Phishing | Falta de treinamento de usuários | Média | Médio |

---

### Etapa 2: Análise de Riscos (Qualitativa vs. Quantitativa)

#### A) Análise Qualitativa (Subjetiva / Escalas)
Baseia-se em julgamento especializado e escalas descritivas quando dados financeiros exatos são difíceis de mensurar:

| Nível de Probabilidade | Faixa Estimada | Nível de Impacto | Valor Financeiro de Referência |
| :--- | :---: | :--- | :---: |
| **Muito Baixa** | $< 10\%$ | **Muito Baixo** | $< \text{R\$ } 10\text{k}$ |
| **Baixa** | $10\% \text{ a } 30\%$ | **Baixo** | $\text{R\$ } 10\text{k a R\$ } 50\text{k}$ |
| **Média** | $30\% \text{ a } 50\%$ | **Médio** | $\text{R\$ } 50\text{k a R\$ } 200\text{k}$ |
| **Alta** | $50\% \text{ a } 70\%$ | **Alto** | $\text{R\$ } 200\text{k a R\$ } 1\text{M}$ |
| **Muito Alta** | $> 70\%$ | **Muito Alto** | $> \text{R\$ } 1\text{M}$ |

#### B) Análise Quantitativa (Numérica / Financeira)
Atribui valores monetários diretos aos ativos e às perdas esperadas.

> [!warning] Foco de Prova CEH — Fórmulas Obrigatórias (SLE, ARO e ALE)
> - **AV (*Asset Value*):** Valor total do ativo.
> - **EF (*Exposure Factor*):** Percentual de perda do ativo caso o incidente ocorra ($0\%$ a $100\%$).
> - **SLE (*Single Loss Expectancy*):** Perda financeira esperada em um **único** incidente:
>   $$\text{SLE} = \text{AV} \times \text{EF}$$
> - **ARO (*Annual Rate of Occurrence*):** Frequência estimada com que o incidente ocorre no período de **1 ano** (ex.: $1$ vez a cada $2$ anos $\rightarrow \text{ARO} = 0,5$).
> - **ALE (*Annual Loss Expectancy*):** Perda anual esperada:
>   $$\text{ALE} = \text{SLE} \times \text{ARO}$$

**Exemplo de Cálculo Básico:**
- **Ativo:** Servidor de Banco de Dados.
- **SLE (Perda por incidente):** $\text{R\$ } 200.000$.
- **ARO (Frequência anual):** $0,3$ ($30\%$ de chance ao ano).
- **Cálculo:** $\text{ALE} = \text{R\$ } 200.000 \times 0,3 = \mathbf{\text{R\$ } 60.000/\text{ano}}$.

---

### Etapa 3: Avaliação de Riscos (Matriz de Risco)
Cruzamento entre **Probabilidade** e **Impacto** para priorizar a resposta:

| Probabilidade \ Impacto | Baixo | Médio | Alto |
| :--- | :---: | :---: | :---: |
| **Alta** | 🟡 Médio (Monitorar) | 🟠 Alto (Mitigar) | 🔴 Crítico (Mitigar Urgente) |
| **Média** | 🟢 Baixo (Aceitar) | 🟡 Médio (Monitorar) | 🟠 Alto (Mitigar) |
| **Baixa** | 🟢 Baixo (Aceitar) | 🟢 Baixo (Aceitar) | 🟡 Médio (Monitorar) |

---

### Etapa 4: Estratégias de Tratamento de Riscos

| Estratégia | Definição Prática | Exemplo Real |
| :--- | :--- | :--- |
| 🛡️ **Mitigar (Reduzir)** | Implementar controles de segurança para diminuir a probabilidade e/ou o impacto da ameaça. | Instalar EDR, configurar WAF, aplicar patches de segurança. |
| 🔄 **Transferir (Compartilhar)** | Repassar o impacto financeiro do risco para um terceiro (não elimina a responsabilidade legal/reputacional). | Contratar apólice de **Seguro Cibernético** ou terceirizar infraestrutura em provedor gerenciado. |
| ✅ **Aceitar (Reter)** | Assumir formalmente o risco quando o **custo do controle é superior ao impacto/benefício** esperado. | Não contratar proteção DDoS de R$ 50k para um blog interno cujo impacto de queda é próximo de zero. |
| 🚫 **Evitar (Eliminar)** | Interromper ou cancelar completamente a atividade/processo que dá origem ao risco. | Desativar um servidor legado vulnerável ou decidir não operar em determinado mercado. |

#### Cálculo de ROI (Retorno sobre Investimento) de um Controle
Para justificar financeiramente a mitigação:

$$\text{Benefício do Controle} = \text{ALE}_{\text{antes}} - \text{ALE}_{\text{depois}}$$

$$\text{Valor do Controle (ROI)} = \text{Benefício do Controle} - \text{ACS (Custo Anual do Controle)}$$

- **Exemplo 1:** Se $\text{ALE} = \text{R\$ } 60.000/\text{ano}$ e um controle custa $\text{R\$ } 20.000/\text{ano}$ reduzindo o risco em $80\%$:
  - $\text{Benefício} = \text{R\$ } 60.000 \times 0,8 = \text{R\$ } 48.000$
  - $\text{ROI Líquido} = \text{R\$ } 48.000 - \text{R\$ } 20.000 = \mathbf{+\text{R\$ } 28.000/\text{ano}}$ *(Mitigação viável ✅)*.
- **Exemplo 2 (E-commerce Completo):**
  - **Ativo:** Sistema de pagamento ($\text{R\$ } 5\text{M}/\text{ano}$) vulnerável a [[SQL_Injection_Teoria_Payloads_e_Mitigacao|SQL Injection]] (sem validação de entrada).
  - $\text{SLE} = \text{R\$ } 750.000$ (parada + multa LGPD + reputação) | $\text{ARO} = 0,4$ ($40\%$ ao ano) $\rightarrow \text{ALE}_{\text{inicial}} = \mathbf{\text{R\$ } 300.000/\text{ano}}$.
  - **Pacote de Mitigação:** Pentest ($\text{R\$ } 30.000$) + WAF ($\text{R\$ } 50.000/\text{ano}$) + Refatoração de código ($\text{R\$ } 100.000$) = **Custo Total de $\text{R\$ } 180.000$**.
  - **Redução de risco:** $90\% \rightarrow \text{Novo ALE} = \text{R\$ } 30.000/\text{ano}$ (Economia/Benefício de $\text{R\$ } 270.000$).
  - $\text{ROI no 1º ano} = \text{R\$ } 270.000 - \text{R\$ } 180.000 = \mathbf{+\text{R\$ } 90.000}$ *(Decisão: Mitigar ✅)*.

---

### Etapa 5: Monitoramento Contínuo
Acompanhamento de **KRIs (*Key Risk Indicators*)**, tais como:
- Número de tentativas de phishing reportadas/mês;
- Tempo médio de aplicação de patches críticos (*MTTR / Mean Time to Patch*);
- Quantidade de vulnerabilidades críticas abertas além do SLA;
- Percentual de *uptime* de sistemas críticos.

---

## 3. Frameworks Internacionais de Gestão de Riscos

| Framework | Organização | Foco Principal | Aplicação Típica |
| :--- | :--- | :--- | :--- |
| **ISO 31000** | ISO | Princípios e diretrizes gerais de gestão de riscos corporativos. | Qualquer setor ou tipo de organização. |
| **ISO/IEC 27005** | ISO/IEC | Gestão de riscos especificamente voltada para Segurança da Informação. | Suporte direto à implementação da **ISO/IEC 27001**. |
| **NIST RMF** (SP 800-37 / 800-30) | NIST (EUA) | Ciclo estruturado de engenharia de segurança e privacidade para sistemas de TI. | Órgãos governamentais e grandes corporações. |
| **FAIR** (*Factor Analysis of Information Risk*) | The Open Group | Modelo de **análise quantitativa e financeira** de risco cibernético. | Cálculo probabilístico de perdas financeiras para diretorias/conselhos. |

### As 6 Etapas Clássicas do NIST RMF (Risk Management Framework)
*(Nota: Na revisão mais recente NIST SP 800-37 Rev. 2, foi adicionada a etapa 0 "Prepare", mantendo os 6 passos operacionais clássicos cobrados em provas):*
1. **Categorize (Categorizar):** Classificar o sistema e as informações processadas com base na análise de impacto (FIPS 199).
2. **Select (Selecionar):** Escolher o conjunto inicial de controles de segurança (NIST SP 800-53) e adaptá-los (*tailoring*).
3. **Implement (Implementar):** Aplicar os controles selecionados na arquitetura técnica e documentar como operam.
4. **Assess (Avaliar):** Testar e auditar os controles (NIST SP 800-53A) para verificar

