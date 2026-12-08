---
tags:
  - index
  - moc
  - seguranca
  - arquitetura
aliases:
  - Mapa Central
  - Home
  - Index Principal
categoria: Índice Central
data: 2026-12-08
---

# 🗺️ Mapa Central — Engenharia de Segurança da Informação & Pentest

> [!abstract] Visão Geral do Segundo Cérebro
> Base de conhecimento unificada, desduplicada e interconectada cobrindo **Segurança Ofensiva (Red Team / Pentest Web & Infra)**, **Segurança Defensiva (Blue Team / SOC / Hardening)**, **Governança (GRC / Compliance)** e o **Centro Oficial de Preparação para a Certificação [[00_CEH_Master_Index|CEH (EC-Council)]]**.

---

## 📥 Gestão de Fluxo de Notas

| Diretório | Nota de Controle | Propósito |
| :--- | :--- | :--- |
| **00_Inbox** | [[00_Caixa_de_Entrada]] | Captura rápida de rascunhos, anotações de aulas em andamento e links temporários antes da consolidação. |
| **00_Archive** | [[00_Arquivo_Morto_Notas_Brutas]] | Histórico de notas brutas já processadas e fundidas nas notas permanentes. |

---

## 🎯 Hub Exclusivo de Certificação

- 🏆 **[[00_CEH_Master_Index|Centro de Estudos — Certified Ethical Hacker (CEH v12/v13)]]**
  - Filtro estrito dos 20 módulos oficiais da EC-Council conectado diretamente às notas técnicas permanentes.

---

## 🏛️ 01. Governança, Compliance e Metodologias

| Nota Permanente | Temas Consolidados |
| :--- | :--- |
| [[GSI_GRC_Compliance_e_Operacoes_SOC]] | Tríade CIA, IAAA, Pessoas/Processos/Tecnologia, 3 Linhas do IIA, Políticas/Padrões/Procedimentos, KPI/KRI/KCI, Auditoria de Dashboards, Caso Prático de Acesso Privilegiado e 5W do SOC. |
| [[Gestao_de_Riscos_Quantitativa_e_Qualitativa]] | Ativos, Ameaças, Vulnerabilidades, Impacto, Fórmulas **ALE = SLE × ARO**, ROI de Controles, Matriz de Riscos, Tratamento (Mitigar, Transferir, Aceitar, Evitar) e Frameworks (ISO 31000, NIST RMF, FAIR, ISO 27005). |
| [[Defesa_em_Profundidade_e_Hardening]] | Os 3 Pilares do Hardening (Simplificação, Restrição, Blindagem), As 7 Camadas de Defesa, Firewalls por Camada OSI, Arquitetura CAN, DMZ, VLANs, NAC, 802.1X, EDR, WAF, DLP, Backup 3-2-1 e Fail Secure. |
| [[Gestao_de_Vulnerabilidades_CVE_CWE_CVSS]] | Diferença CWE vs CVE, CWE Top 25, Anatomia e Cálculo do **CVSS v3.1**, CVEs Clássicos (**Log4Shell, EternalBlue, Heartbleed, Shellshock**), Feeds (NVD, Exploit-DB, CISA KEV, Vulners) e Workflow de Gestão. |
| [[Fundamentos_de_Ethical_Hacking_e_Metodologias]] | Hacker Ético vs Agente Malicioso, Golpe vs Fraude, APT, Supply-Chain, Black/Grey/White Box, 5 Fases do Pentest, Ciclo Técnico (Hipótese → Evidência) e Escopos de Avaliação (Web, Rede, AD, Cloud, Social, Mobile). |

---

## 🌐 02. Redes, Protocolos e Reconhecimento

| Nota Permanente | Temas Consolidados |
| :--- | :--- |
| [[Arquitetura_TCP_IP_DNS_e_Diagnostico_de_Rede]] | Three-Way Handshake TCP, Resolução DNS (`/etc/resolv.conf`, `dig`, `host`, `nslookup`, registros A/CNAME/TXT), Diagnóstico (`ip route`, `ip neighbor`, `mtr`, `nc`, `whois`, `getent`) e Estados de Porta. |
| [[Arquitetura_Web_URI_HTTP_e_Status_Codes]] | Estrutura completa de URI/URL/URN, Evolução **HTTP/1.1 vs HTTP/2 vs HTTP/3 (QUIC)**, Verbos HTTP (`GET` a `TRACE`/`CONNECT`), Tabela RFC 9110 de **HTTP Status Codes (1xx a 5xx)**, Análise de Logs com `awk` e Custom Error Pages. |

---

## ⚔️ 03. Segurança Ofensiva Web & AppSec

| Nota Permanente | Temas Consolidados |
| :--- | :--- |
| [[Ferramentas_de_Pentest_Web_Burp_FFUF_Gobuster]] | Arquitetura de Proxy (FoxyProxy + Burp Suite Repeater/Intruder/Comparer/Decoder), Fuzzing com `ffuf`, Brute-force de diretórios com `Gobuster`, `SecLists`, `Nuclei` e `Semgrep` (SAST). |
| [[Client_Side_Attacks_XSS_Prototype_Pollution_e_CSTI]] | Cross-Site Scripting (Reflected, Stored, DOM, Polyglot, 6 Golden Rules), Prototype Pollution (`__proto__`), Server-Side JS Injection, Arquitetura MVC e Client-Side Template Injection (VueJS/AngularJS). |
| [[Controle_de_Acesso_SOP_CORS_CSRF_e_IDOR]] | Same-Origin Policy (SOP), Vetores de CORS Permissivo, Cookies `SameSite` (`Strict`, `Lax`, `None`), CSRF e 4 Bypasses de Token, Broken Access Control (IDOR) e estrutura de **UUID (128 bits)**. |
| [[SQL_Injection_Teoria_Payloads_e_Mitigacao]] | Subconjuntos SQL (DDL, DQL, DML), Classificação de SQLi (In-Band, Blind Boolean/Time-Based, Out-of-Band), Cheatsheet Multi-SGBD, Extração via `SUBSTRING`, `sqlmap` e Prevenção (Prepared Statements, ORM, Type Casting). |
| [[SSRF_PHP_Wrappers_Type_Juggling_e_XXE]] | SSRF (Bypasses de Loopback/IPv6, `file://`, `gopher://`, Cloud Metadata AWS/GCP), PHP Type Juggling (`==` vs `===`, Magic Hashes `0e`), PHP Wrappers (`php://filter`, `zip://`, `expect://`, `phar://`) e XXE (DTD, `UTF-7`, Java vs PHP). |
| [[Autenticacao_JWT_Ataques_e_Bypasses]] | Estrutura RFC 7519 (Header, Payload/Claims, Signature), Falhas de Implementação em PHP, Ataque `alg: none`, Brute-force HMAC (`hashcat -m 16500`), Injeção em `kid` (Path Traversal / SQLi) e Algorithm Confusion (`RS256` → `HS256`). |
| [[OS_Command_Injection_e_Bypasses]] | Comandos Universais (`whoami`, `ping`, `nslookup`, `echo`), Operadores de Encadeamento, Bypasses de Filtro (`${IFS}`, Caret `^`, Variáveis Encadeadas), Automação em Python (`requests`) e Mitigação. |

---

## 🖥️ 04. Infraestrutura, Sistemas e Cloud

| Nota Permanente | Temas Consolidados |
| :--- | :--- |
| [[Virtualizacao_Hypervisors_KVM_e_VirtualBox]] | Hypervisors Type 1 (Bare Metal: ESXi, Hyper-V, KVM/Proxmox) vs Type 2 (Hosted: VirtualBox, VMware), CLI (`vboxmanage`, `virsh`, `virt-install`), Modos de Rede (NAT, Bridged, Host-Only, Internal), Snapshots e Hyperjacking. |
| [[Sistemas_Linux_Bash_e_Fork_Bomb]] | Diagnóstico de Sistemas, Filtro avançado com `grep` (`-v`, `-i`, `-A`, `-B`) e Anatomia Completa da **Fork Bomb em Bash** (`:(){ :|: & };:`). |
| [[Active_Directory_LDAP_Kerberos_e_Windows]] | Estrutura AD (Domínio, Floresta, OU, DC, GPO, Trusts), Kerberos vs NTLM, Enumeração com `ldapsearch`, `BloodHound CE`, `Impacket`, `NetExec`, `WinPEAS`/`LinPEAS`. |
| [[Seguranca_em_Cloud_Containers_e_DevSecOps]] | Responsabilidade Compartilhada, IAM/RBAC, Exposição de Buckets S3, Ferramentas (`Prowler`, `ScoutSuite`, `Steampipe`, `Trivy`), SCA (`requirements.txt`, `package.json`) e Hardening de Dockerfiles/IaC. |

---

## 📡 05. Wireless, Mobile e Criptografia

| Nota Permanente | Temas Consolidados |
| :--- | :--- |
| [[Auditoria_e_Ataques_em_Redes_WiFi]] | Distros de Auditoria, Roteador vs Adaptador (`Alfa AWUS036ACHM`), **dBm vs dBi**, Modo Monitor e Injeção, Comandos (`iwconfig`, `nmcli`), Defesas Fracas (SSID oculto, MAC Filter), Captive Portal, Evil Twin/Portal, WarDriving, WEP/WPS/WPA2/WPA3. |
| [[Pentest_Mobile_Android_iOS_e_MDM]] | Arquitetura Mobile (Sandbox, Permissões, TLS Pinning), Riscos de BYOD/Rooting/Jailbreaking, MDM/UEM e Ferramentas (`MobSF`, `ADB`, `JADX`, `Frida`, `Objection`). |
| [[Criptografia_Hashing_PKI_IPSec_e_Esteganografia]] | Criptografia Simétrica (`AES`) vs Assimétrica (`RSA`, `SSL/TLS`, `SSH`), Hashing (`bcrypt`, `MD5`, `SHA`), IPSec, Validação de Certificados (`openssl s_client`, `badssl.com`) e Esteganografia (`steghide`, `binwalk`, `strings`). |

---

## 🧪 06. Laboratórios, Práticas e Recursos

| Nota Permanente | Temas Consolidados |
| :--- | :--- |
| [[Guia_Definitivo_de_CTFs_Plataformas_e_Metodologia]] | Modalidades (Jeopardy, Attack-Defense, King of the Hill, Boot-to-Root), Metodologia de 5 Passos para CTFs, Ferramentas por Categoria e Plataformas (TryHackMe, HTB, PicoCTF, OverTheWire, Root-Me, VulnHub). |
| [[Catalogo_de_Labs_PortSwigger_Web_Security_Academy]] | Índice estruturado de todos os laboratórios práticos de Information Disclosure, Fuzzing, XSS, Prototype Pollution, CSTI, CORS, CSRF, IDOR, SQLi, JWT e Command Injection. |
| [[Labs_Infraestrutura_Nmap_LDAP_Cloud_S3_e_VMs]] | Passo a passo dos Labs de Reconhecimento Web (`pentest-ground.com:7001`), Nmap (`scanme.nmap.org`), Enumeração LDAP (`ldap.forumsys.com`), Cloud S3 (`flaws.cloud`), SPF/DMARC e VMs (`Metasploitable 2/3`, `slmgr /rearm`). |
| [[Recursos_Sites_Uteis_Cursos_e_Roadmap_Carreira]] | Inteligência de Ameaças (VirusTotal, AbuseIPDB, OTX, GreyNoise), OSINT (Shodan, Censys, HIBP, Hunter.io), Hashes, Cursos Gratuitos/Pagos, Livros, Canais do YouTube e Roadmap de Estudos (0 a 12+ meses). |