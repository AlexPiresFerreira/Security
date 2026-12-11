---
tags:
  - nuclei
  - cve
  - cvss
  - vpr
  - vulnerability-scanning
  - searchsploit
---

# 🔬 Nuclei, Bases de Vulnerabilidades e Priorização (CVSS / VPR)

## 1. Nuclei (ProjectDiscovery)

Scanner de vulnerabilidades rápido e extensível baseado em **templates YAML**, voltado para aplicações web, infraestrutura e cloud.

### Instalação e Atualização
```bash
sudo apt install golang -y
go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
nuclei -ut   # ou nuclei -update-templates (atualizar antes de cada scan)

```

### Comandos Essenciais

* **Alvo único / lista:** `nuclei -u https://exemplo.com` | `nuclei -l urls.txt`
* **Templates e tags:** `nuclei -u `url&gt; -t cves/` | `nuclei -tl -tags exposure`
* **Severidade:** `nuclei -u `url&gt; -s critical,high` (ou `medium`, `low,info`)
* **Controle de taxa e rede:** `-rl 10` (req/s), `-rlm 100` (req/min), `-timeout 10`, `-proxy [suspicious link removed]`
* **Saída e depuração:** `-o resultados.txt`, `-json -o resultados.json`, `-markdown -o resultados.md`, `-v`, `-debug`

### Principais Tags de Templates

| Tag                                    | Finalidade                          | Exemplos                                           |
| -------------------------------------- | ----------------------------------- | -------------------------------------------------- |
| `cves`                                 | CVEs conhecidas                     | CVE-2021-44228 (Log4Shell)                         |
| `exposure`                             | Arquivos e dados sensíveis expostos | `.git/config`, `.env`, `backup.sql`, `phpinfo.php` |
| `misconfiguration`                     | Erros de configuração               | Directory listing, CORS, headers ausentes          |
| `default-login` / `panel`              | Credenciais padrão e painéis admin  | `admin:admin`, `/wp-admin`, `/phpmyadmin`          |
| `sqli` / `xss` / `rce` / `lfi`         | Vulnerabilidades web críticas       | Injeções e execução remota                         |
| `wordpress` / `apache` / `spring`      | Tecnologias específicas             | Plugins WP, Spring4Shell                           |
| `ssl` / `dns` / `token-spray` / `fuzz` | Infraestrutura, tokens e fuzzing    | Certificados expirados, API keys                   |

### Estrutura de Template YAML Customizado

Composto por `id`, `info` (`name`, `author`, `severity`, `description`, `tags`) e `requests` (`method`, `path` com `{{BaseURL}}`, `matchers-condition` e `matchers` por `status`, palavras ou regex).

---

## 2\. Bancos de Dados Públicos, Feeds e Exploit Search

| Fonte / Ferramenta                            | Descrição                                                                                            |
| --------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **NVD (National Vulnerability Database)**     | Repositório oficial mantido pelo NIST com CVEs, pontuações CVSS e metadados.                         |
| **MITRE (CVE / CWE)**                         | Padrões de identificação de vulnerabilidades específicas (CVE) e fraquezas estruturais (CWE).        |
| **FIRST**                                     | Mantenedor da especificação do **CVSS**.                                                             |
| **Exploit-DB &amp;** **searchsploit**             | Base de exploits públicos; consulta offline via `searchsploit <software> <versão> (-w exibe URL) |
| **SecurityFocus (Bugtraq) &amp; Rapid7 (VulnDB)** | Listas históricas e bases comerciais/comunitárias de advisories e módulos. |
| **Vulners API**                               | Feed e API para correlação automatizada de vulnerabilidades e exploits.    |

---

## 3\. Priorização: CVSS v3 vs. VPR

### CVSS v3 / v3.1 (Escala `0` a `10`)

* **AV (Attack Vector):** `N` (Network), `A` (Adjacent), `L` (Local), `P` (Physical).
* **AC (Attack Complexity):** `L` (Low) ou `H` (High).
* **PR (Privileges Required):** `N` (None), `L` (Low), `H` (High).
* **UI (User Interaction):** `N` (None) ou `R` (Required).
* **S (Scope):** `U` (Unchanged) ou `C` (Changed).
* **Impacto (CIA):** `C` (Confidentiality), `I` (Integrity), `A` (Availability) — `H`, `L` ou `N`.

### VPR (*Vulnerability Priority Rating*)

Complementa o CVSS ao priorizar a remediação com base na **probabilidade real e ativa de exploração** no momento.

### Scanner vs. Pentest e Tratamento

* **Scanner (Autenticado vs. Não Autenticado / Ativo vs. Passivo):** Identifica portas, serviços, patches ausentes e possíveis falhas, mas gera falsos positivos.
* **Pentest:** Exige validação manual no item impactado para comprovar o verdadeiro positivo e o impacto real.
* **Resolver vs. Mitigar:** *Resolver* elimina a falha (ex.: patch); *Mitigar* aplica controle compensatório (ex.: regra de WAF/IPS ou isolamento, especialmente em sistemas **EOL — End of Life**).

---

## 🔗 Conexões

* [[Metasploit\_e\_Exploracao]]
* [[Frameworks\_Seguranca\_CIS\_NIST\_MITRE\_KillChain]]
* [[OWASP\_Top\_10\_e\_Ataques\_Web]]