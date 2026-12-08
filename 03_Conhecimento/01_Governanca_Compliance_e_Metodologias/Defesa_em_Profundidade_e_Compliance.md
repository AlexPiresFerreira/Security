---
tags:
  - seguranca/fundamentos
  - defense-in-depth
  - compliance
  - sgsi
  - iso27001
  - cobit
  - pci-dss
  - auditoria
aliases:
  - Defesa em Profundidade
  - Defense in Depth
  - Compliance
  - ISO 27001
  - COBIT 2019
  - PCI-DSS
categoria: Governança, Compliance e Metodologias
modulo_ceh: "01 - Introduction to Ethical Hacking / 12 - Evading IDS, Firewalls, and Honeypots"
fontes_mescladas:
  - "010.4 - Defesa-em-Profundidade.md"
  - "010.7 - Compliance.md"
  - "Aula 2.md"
  - "Aula 9.md"
data: 2026-12-08
---

# 🛡️ Defesa em Profundidade e Compliance

Estratégia de segurança em múltiplas camadas (*Defense in Depth*) integrada à governança, conformidade normativa (*Compliance*), frameworks de controle e auditoria.

---

## 1. Defesa em Profundidade (*Defense in Depth*)

Usa **múltiplas camadas** de controles: se uma camada falhar, as demais continuam protegendo.

```text
1. Políticas e Awareness
2. Segurança Física
3. Perímetro de Rede
4. Rede Interna
5. Host / Endpoint
6. Aplicação
7. Dados

```

### 1.1 As 7 Camadas de Defesa

1. **Políticas, Procedimentos e Awareness (Pessoas e Processos):**
  * Políticas: Senhas (mínimo 12 chars, MFA obrigatório), Uso Aceitável (AUP), Classificação de Dados, Acesso Remoto, BYOD.
  * *Security Awareness*: Onboarding, treinamento anual, simulações de phishing.
  * Procedimentos: IRP (*Incident Response Plan*), DRP (*Disaster Recovery Plan*), BCP (*Business Continuity Plan*), *Change Management*.
2. **Segurança Física:** Controle de acesso (catracas, RFID, biometria), vigilância (CCTV 24/7, alarmes), proteção de equipamentos (salas trancadas, racks, *cable locks*), infraestrutura (UPS, geradores, ar-condicionado redundante).
3. **Perímetro de Rede:**
  * **Firewalls:** *Stateful*, NGFW, WAF. Regra básica *Default Deny*:

```
deny all
allow tcp any -&gt; 80,443   # web
allow tcp any -&gt; 25       # smtp
allow udp any -&gt; 53       # dns

```

1. **IDS/IPS:** IDS detecta e alerta; IPS detecta e bloqueia (*inline*). Ferramentas: Suricata, Snort, Zeek.
2. **DMZ (** **Demilitarized Zone** **):** `Internet → [Firewall Externo] → [DMZ: Web, Email, DNS públicos] → [Firewall Interno] → [Rede Interna]`.
3. **VPN:** *Site-to-Site* / *Remote Access* (IPSec, OpenVPN, WireGuard).
4. **Proteção DDoS:** *Rate limiting*, CDN (Cloudflare, Akamai), *Scrubbing centers*.
5. **Rede Interna:**
  * **Segmentação por VLANs:** VLAN 10 Servidores (`192.168.10.0/24`), VLAN 20 Workstations (`192.168.20.0/24`), VLAN 30 Convidados (`192.168.30.0/24`), VLAN 40 IoT (`192.168.40.0/24`), VLAN 50 Gerência (`192.168.50.0/24`). Convidados e IoT nunca acessam a rede interna.
  * **NAC (** **Network Access Control** **) &amp; 802.1X:** Valida dispositivo, AV, SO e certificado via `Dispositivo → Switch → RADIUS Server (EAP)`.
  * **Network Monitoring:** SIEM, NetFlow/sFlow, detecção de anomalias.
6. **Host / Endpoint:** Antivírus (Defender, Kaspersky, Bitdefender), EDR/XDR (CrowdStrike, SentinelOne, MS Defender), Host Firewall (Windows Firewall, `iptables`, `pf`), *Disk Encryption* (BitLocker, FileVault, LUKS), *Patch Management* (WSUS, SCCM, Ansible), *App Whitelisting* (AppLocker, SELinux), *Hardening* (CIS Benchmarks, STIG).
7. **Aplicação:**
  * *Secure Coding*: Input validation, output encoding, prepared statements, *least privilege*, error handling seguro.
  * *Security Testing*: **SAST** (SonarQube, Checkmarx), **DAST** (Burp Suite, OWASP ZAP), **Pentest manual** (Metasploit).
  * **WAF:** Protege contra SQLi, XSS, CSRF, File Inclusion, DDoS L7 (ModSecurity, Cloudflare WAF, AWS WAF).
  * Autenticação forte: MFA, OAuth 2.0 / OIDC, gerenciamento seguro de sessão.
8. **Dados:**
  * Criptografia por estado: *At rest* (BitLocker, LUKS, TDE), *In transit* (TLS/HTTPS, VPN, SSH), *In use* (*Secure enclaves* — Intel SGX).
  * Classificação: Público, Interno (TLS), Confidencial (MFA + criptografia + auditoria), Secreto (aprovação + criptografia forte + DLP).
  * **DLP (** **Data Loss Prevention** **):** Bloqueia envio por email, upload para cloud não autorizada e cópia para USB.
  * **Backup 3-2-1:** 3 cópias dos dados, 2 tipos de mídia diferentes, 1 cópia *offsite*.

### 1.2 Princípios Complementares e Mitigação de Ransomware

* **Princípios:** *Least Privilege*, *Separation of Duties*, *Fail Secure* (em falha, negar acesso), *Defense by Obscurity* (não é defesa real, apenas adiciona fricção).
* **Exemplo contra Ransomware:** (1) Treinamento anti-phishing → (2) Backup offsite em cofre → (3) IPS bloqueia C2 → (4) Segmentação impede *lateral movement* → (5) EDR bloqueia executável → (6) *App whitelisting* impede execução → (7) Backup restaura dados.

---

## 2\. Compliance em Segurança da Informação

Compliance é a capacidade de **identificar obrigações, implementar controles verificáveis e demonstrar evidências** de cumprimento a partir de um **critério aplicável**.

### 2.1 Tripé Fundamental e Integridade

| Fonte                | Exemplo de exigência                              | Evidência esperada                                               |
| -------------------- | ------------------------------------------------- | ---------------------------------------------------------------- |
| **Lei/Regulação**    | LGPD art. 46 — medidas técnicas e administrativas | Avaliação de risco, controles e resultados de testes             |
| **Contrato**         | Acesso do prestador limitado à janela aprovada    | Cláusula, chamado de autorização e horário de revogação          |
| **Política interna** | Identidade nominal e MFA                          | Configuração do provedor de identidade e eventos de autenticação |

* **Integridade da informação** (proteção contra alteração/destruição) vs. **Integridade organizacional** (coerência entre compromissos declarados e decisões reais).
* **Teste de consistência:** Reconciliar chamados, concessões no sistema e exceções registradas; buscar eventos sem autorização correspondente.

### 2.2 Governança, Gestão e *Accountability*

| Nível / Papel              | Responsabilidade / Atuação                            | Registro esperado                          |
| -------------------------- | ----------------------------------------------------- | ------------------------------------------ |
| **Órgão de Governança**    | Avalia exposições materiais, orienta e monitora       | Decisão estratégica, tolerância a risco    |
| **Gestão**                 | Aloca recursos, implementa controles, resolve desvios | Execução operacional                       |
| **Supervisão**             | Recebe indicadores com denominador e evidência        | Escalonamento e acompanhamento             |
| **Dono do risco**          | Aceita risco residual dentro de sua alçada            | Aceite identificado, prazo e condições     |
| **CISO / Segurança**       | Avalia salvaguardas e monitora risco técnico          | Parecer, alertas e trilha de monitoramento |
| **Jurídico / Encarregado** | Analisa obrigações e dados pessoais                   | Parecer ou orientação                      |
| **Operação**               | Executa controles                                     | Logs de execução                           |
| **Auditoria interna**      | Avalia com independência                              | Papéis de trabalho                         |

---

## 3\. Normas e Frameworks Regulatórios

### 3.1 PCI-DSS, SOX e HIPAA (e Perfis em Scanners)

Scanners corporativos (**Nessus/Tenable**, **Acunetix**, **OpenVAS**) possuem perfis regulatórios específicos:

* **PCI-DSS (** **Payment Card Industry Data Security Standard** **):** Criado por **Mastercard, Visa, American Express, Discover e JCB** para quem processa, armazena ou transmite dados de cartões.
  * **6 Objetivos Principais:** (1) Construir e manter rede e sistemas seguros; (2) Proteger dados do titular (*Cardholder Data*); (3) Manter programa de gerenciamento de vulnerabilidades; (4) Implementar medidas fortes de controle de acesso; (5) Monitorar e testar redes regularmente; (6) Manter política de Segurança da Informação.
  * Mitiga: Malware, phishing, falhas de acesso remoto/autenticação, senhas fracas e roubo de dados de cartões.
* **SOX (** **Sarbanes-Oxley** **):** Empresas de capital aberto listadas na bolsa de valores.
* **HIPAA:** Organizações da área de saúde.
* **GDPR / LGPD:** Proteção de dados pessoais.

### 3.2 ISO/IEC 27001:2022, ISO/IEC 27002:2022 e ISO/IEC 27701:2025

* **ISO/IEC 27001:2022 (SGSI):** Cláusulas 4–6 (Contexto, Liderança, Planejamento), 7–8 (Suporte, Operação), 9–10 (Avaliação, Melhoria). *(Nota: ISO 9001 foca em Qualidade; família 27000 foca em Segurança da Informação)*.
* **Anexo A / ISO 27002 (93 controles em 4 categorias):** **37** Organizacionais, **8** de Pessoas, **14** Físicos, **34** Tecnológicos.
  * Controles-chave: `5.15 / 5.16` (acesso e ciclo de vida de identidades), `5.18 / 8.2` (revisão e revogação de direitos privilegiados), `8.15 / 8.16` (registro de eventos e monitoramento).
* **SoA (** **Declaração de Aplicabilidade** **):** Liga seleção de controles ao tratamento de riscos (justificativa de inclusão, estado e exclusões).
* **Fluxo de Não Conformidade:** `Correção imediata (revogar acesso) → Análise de causa → Ação corretiva e teste de recorrência`.
* **ISO/IEC 27701:2025 (PIMS):** Sistema de gestão de informações de privacidade (controladora vs. operadora).

### 3.3 COBIT 2019 e Crosswalk

**40 objetivos em 5 domínios:** **EDM** (Governança: Avaliar, Direcionar, Monitorar) e Gestão (**APO**, **BAI**, **DSS**, **MEA**).

* Objetivos-chave: `EDM03`, `APO12`, `APO13`, `DSS05`, `MEA03`, `MEA04`.
* **7 Componentes do sistema de governança:** Processos/estruturas, Políticas, Informação, Cultura, Pessoas, Tecnologia e Serviços/infraestrutura/aplicações.

| Pergunta                 | NIST CSF 2.0      | ISO/IEC 27001/27002 | COBIT 2019        |
| ------------------------ | ----------------- | ------------------- | ----------------- |
| Quem decide?             | `GV.RR` e `GV.RM` | Cl. 5.3 e 6.1       | `EDM03` e `APO12` |
| Como tratar privilégios? | `PR.AA-05`        | `A.5.18` e `A.8.2`  | `APO13` e `DSS05` |
| Como avaliar?            | `GV.OV`           | Cl. 9.1 e 9.2       | `MEA03`           |

---

## 4\. Auditoria, Indicadores e Programa de Compliance

* **Três Linhas (IIA 2020):** 1ª Linha (Operação) → 2ª Linha (Gestão de Risco/Conformidade) → 3ª Linha (Auditoria Interna independente).
* **Tipos de Teste (NIST SP 800-53A):** Exame (documentos/configs), Entrevista, Teste (reexecução).
* **Seleção:** Censo, Amostra direcionada, Amostra probabilística.
* **Qualidade da Evidência:** Relevância, Confiabilidade, Suficiência.
* **Ferramentas por Camada:** Governança (GRC, ITSM, repositório), Execução (IAM, PAM, SIEM, CMDB), Análise (SQL, Power Query, Python, BI).
* **Indicadores:** **KPI** (desempenho da execução), **KRI** (sinal de risco/exposição), **KCI** (funcionamento de controle). Atenção: *Taxa de conformidade ≠ cobertura* e *Campo vazio ≠ desvio confirmado*.
* **Política × Padrão × Procedimento:** Política (princípios/alcance/exceções) → Padrão (requisitos verificáveis: MFA, prazo máximo) → Procedimento (passos, sistema, contingência, evidência).
* **Mudanças Normativas:** `1. Captura → 2. Impacto → 3. Validação`.

---

## 5\. Dicas de Prova CEH

* **Múltiplas camadas de controles:** **Defense in Depth**.
* **Falha do sistema deve negar acesso:** **Fail Secure**.
* **Zona entre internet e rede interna:** **DMZ**.
* **Resolução ANPD nº 15/2024 (LGPD Art. 48):** Prazo geral de **3 dias úteis** para comunicação de incidente com risco ou dano relevante aos titulares.

---

## 🔗 Notas e Laboratórios Relacionados

* [[Modulo\_01\_Introducao\_ao\_Ethical\_Hacking]]
* [[Modulo\_12\_Evading\_IDS\_Firewalls\_e\_Honeypots]]
* [[Modulo\_19\_Cloud\_Computing]]
* [[Triade\_CIA\_e\_IAAA]]
* [[Risco\_Vulnerabilidades\_CWE\_e\_CVE]]
* [[Frameworks\_Seguranca\_CIS\_NIST\_MITRE\_KillChain]]
* [[Legislacao\_e\_Direito\_Digital\_Brasil]]
* [[Firewalls\_IDS\_IPS\_DoS\_e\_Engenharia\_Social]]