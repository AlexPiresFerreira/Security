---
tags:
  - seguranca/fundamentos
  - cia-triad
  - iaaa
  - controle-de-acesso
  - auditoria
aliases:
  - Tríade CIA
  - CIA Triad
  - IAAA
  - Confidencialidade, Integridade e Disponibilidade
  - Identificação, Autenticação, Autorização e Auditoria
categoria: Governança, Compliance e Metodologias
modulo_ceh: "01 - Introduction to Ethical Hacking"
fontes_mescladas:
  - "010.1 - CIA-Triad.md"
  - "010.2 - IAAA.md"
data: 2026-12-08
---

# 🔐 Tríade CIA e IAAA

Pilares fundamentais da Segurança da Informação ([[Tríade CIA]]) e os quatro processos sequenciais de segurança no acesso a sistemas ([[IAAA]]).

---

## 1. Tríade CIA

A **Tríade CIA** garante a proteção de dados em três dimensões principais: **Confidencialidade**, **Integridade** e **Disponibilidade**.

```mermaid
flowchart TD
    CIA[Tríade CIA] --&gt; C[Confidencialidade<br />Repouso, Processo, Movimento]
    CIA --&gt; I[Integridade<br />Não alteração sem autorização]
    CIA --&gt; A[Disponibilidade<br />Acesso contínuo quando necessário]

```

### 1.1 🔒 Confidencialidade (*Confidentiality*)

* **Definição:** Garantir que **apenas pessoas autorizadas** tenham acesso às informações.
* **Estados de Proteção:**
  * **Repouso** — dados armazenados.
  * **Processo** — dados sendo processados.
  * **Movimento** — dados em trânsito.
* **Características:** Sensibilidade, Discrição, Criticidade, Sigilo, Privacidade, Reclusão, Isolamento.
* **Ferramentas e Técnicas:**
  * Autenticação e Autorização → Seção 2 ([[IAAA]])
  * Criptografia → [[Fundamentos\_Criptografia\_e\_Hashing]]
  * VPN → [[Esteganografia\_e\_Privacidade\_Digital]]
  * Controle de Acesso (ACL, RBAC)
  * Segmentação de Rede → [[Defesa\_em\_Profundidade\_e\_Compliance]]

### 1.2 🔍 Integridade (*Integrity*)

* **Definição:** Garantir que os dados **não foram modificados** sem autorização.
* **Características:** Precisão, Veracidade, Autenticidade, Validade, Não repúdio, Responsabilidade.
* **Ferramentas e Técnicas:**
  * Assinaturas Digitais (PKI) → [[PKI\_Certificados\_SSL\_TLS\_e\_IPSec]]
  * Hashing (`MD5`, `SHA-256`, `SHA-512`) → [[Fundamentos\_Criptografia\_e\_Hashing]]
  * Auditoria e Monitoramento → Seção 2.4 (Auditoria)
  * Backup e Versionamento
  * Checksums

### 1.3 ⚡ Disponibilidade (*Availability*)

* **Definição:** Garantir que sistemas e dados estejam **acessíveis quando necessário**.
* **Características:** Usabilidade, Acessibilidade, Continuidade de negócio.
* **Ferramentas e Técnicas:**
  * Redundância (RAID, servidores duplicados)
  * Balanceamento de Carga
  * Monitoramento de Desempenho
  * Planos de Recuperação (DRP)
  * Proteção contra DDoS → [[Defesa\_em\_Profundidade\_e\_Compliance]]
  * Backup Regular

### 1.4 Tabela: Ataques vs. Pilar Afetado

| Ataque        | Pilar Afetado                       |
| ------------- | ----------------------------------- |
| DDoS          | Disponibilidade                     |
| Ransomware    | Disponibilidade + Confidencialidade |
| SQL Injection | Confidencialidade + Integridade     |
| MITM          | Confidencialidade + Integridade     |
| Tampering     | Integridade                         |

---

## 2\. IAAA — Identificação, Autenticação, Autorização e Auditoria

Conjunto de quatro etapas que trabalham em sequência para proteger recursos e sistemas:

```
Identificação → Autenticação → Autorização → Auditoria

```

### 2.1 Identificação

* **Definição:** Processo de **declarar quem você é** no sistema.
* **Exemplos:**

| Tipo              | Exemplo            |
| ----------------- | ------------------ |
| Nome de usuário   | `joao.silva`       |
| E-mail            | `joao@empresa.com` |
| CPF               | `123.456.789-00`   |
| ID de funcionário | `EMP-0042`         |

&gt; [!warning] Atenção Identificação apenas **declara** — não prova nada! A prova vem na etapa de Autenticação.

### 2.2 Autenticação

* **Definição:** Processo de **provar que você é quem diz ser**.
* **Fatores de Autenticação:**

| Fator        | Nome                   | Exemplos                     |
| ------------ | ---------------------- | ---------------------------- |
| Conhecimento | Algo que você **SABE** | Senha, PIN, resposta secreta |
| Posse        | Algo que você **TEM**  | Token, smartphone, cartão    |
| Inerência    | Algo que você **É**    | Biometria, voz, íris         |

* **MFA (** **Multi-Factor Authentication** **):** Combinação de **dois ou mais fatores** distintos.
  * Exemplo: `Fator 1: Senha (algo que sei) + Fator 2: Token SMS (algo que tenho) = MFA ativo`.
  * **2FA vs. MFA:** 2FA é um tipo de MFA que usa exatamente 2 fatores; MFA pode usar 3 ou mais.

### 2.3 Autorização

* **Definição:** Processo de **definir o que você pode fazer** após a autenticação.
* **Modelos de Controle de Acesso:**

| Modelo                         | Sigla    | Como funciona                          |
| ------------------------------ | -------- | -------------------------------------- |
| Access Control List            | **ACL**  | Lista de permissões por recurso        |
| Role-Based Access Control      | **RBAC** | Permissões baseadas em função/cargo    |
| Attribute-Based Access Control | **ABAC** | Permissões baseadas em atributos       |
| Mandatory Access Control       | **MAC**  | Classificação de segurança obrigatória |
| Discretionary Access Control   | **DAC**  | Dono do recurso define permissões      |

* **Princípio do Menor Privilégio (** **Least Privilege** **):** Usuário tem apenas os acessos **mínimos necessários** para realizar seu trabalho.
  * Exemplo RBAC (`Usuário: João Silva | Função: Analista de Suporte`): ✅ Ler tickets, ✅ Responder tickets, ❌ Deletar tickets, ❌ Acessar configurações do sistema.

### 2.4 Auditoria

* **Definição:** Processo de **registrar e monitorar** todas as ações no sistema.
* **Princípio:** *"No Logs, No Crime"* — sem logs não há investigação possível.
* **As 5 Perguntas do Log:**

| Pergunta | Inglês  | O que registrar             |
| -------- | ------- | --------------------------- |
| Quem?    | *Who*   | Usuário que agiu            |
| O quê?   | *What*  | Ação realizada              |
| Quando?  | *When*  | Data e hora exata           |
| Onde?    | *Where* | Sistema/recurso acessado    |
| Por quê? | *Why*   | Contexto (quando aplicável) |

* **Exemplo de Log:**

```
[2026-10-20 10:45:23] USER: joao.silva ACTION: DELETE RESOURCE: /config/firewall.conf STATUS: DENIED IP: 192.168.1.50

```

* **Ferramentas de Auditoria:**

| Ferramenta           | Tipo             | Uso                   |
| -------------------- | ---------------- | --------------------- |
| Splunk               | SIEM             | Correlação de eventos |
| Wazuh                | SIEM open source | Monitoramento         |
| ELK Stack            | SIEM open source | Análise de logs       |
| Windows Event Viewer | OS               | Logs Windows          |
| Syslog               | OS               | Logs Linux/Unix       |

---

## 3\. Dicas de Prova CEH

* **"Qual pilar da CIA é afetado por um ataque DDoS?"** → **Disponibilidade**.
* **"Qual etapa do IAAA define O QUE o usuário pode fazer?"** → **Autorização**.
* **"Qual etapa PROVA a identidade do usuário?"** → **Autenticação**.
* **"Qual fator de autenticação é uma impressão digital?"** → **Algo que você É** (biometria).
* **Confusões comuns:**
  * Identificação = só declara (não prova).
  * Autenticação = só prova (não define permissão).
  * Autorização = define acesso (não gera log).

---

## 📚 Referências Normativas

* NIST Cybersecurity Framework
* NIST SP 800-63 (*Digital Identity Guidelines*)
* ISO/IEC 27001 / 27002

## 🔗 Notas e Laboratórios Relacionados

* [[Modulo\_01\_Introducao\_ao\_Ethical\_Hacking]]
* [[Modulo\_10\_Denial\_of\_Service]]
* [[Risco\_Vulnerabilidades\_CWE\_e\_CVE]]
* [[Defesa\_em\_Profundidade\_e\_Compliance]]
* [[Fundamentos\_Criptografia\_e\_Hashing]]
* [[Windows\_Hardening\_e\_Analise\_de\_Logs]]