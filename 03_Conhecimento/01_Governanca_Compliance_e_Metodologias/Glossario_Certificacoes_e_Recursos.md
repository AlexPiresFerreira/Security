---
tags:
  - glossario
  - siglas
  - certificacoes
  - cursos
  - sites-uteis
  - carreira
aliases:
  - Glossário de Siglas
  - Certificações Recomendadas
  - Cursos e Recursos
  - Roadmap Cibersegurança
categoria: Governança, Compliance e Metodologias
modulo_ceh: "01 - Introduction to Ethical Hacking"
fontes_mescladas:
  - "011.1 - Glossario-Siglas.md"
  - "05.1. Certificacoes-Recomendadas.md"
  - "Cursos-Recomendados.md"
  - "Sites-Uteis.md"
data: 2026-12-08
---

# 📖 Glossário, Certificações e Recursos de Cibersegurança

Referência rápida de siglas do exame CEH, guia de certificações por nível, cursos e sites essenciais para prática e Threat Intelligence.

---

## 1. Glossário de Siglas e Termos

| Sigla | Significado | Sigla | Significado |
| :--- | :--- | :--- | :--- |
| **ACL** | *Access Control List* | **MFA** | *Multi-Factor Authentication* |
| **AES** | *Advanced Encryption Standard* | **MITM** | *Man-in-the-Middle Attack* |
| **CBSP** | *Cloud-based Security Providers* | **OWASP** | *Open Web Application Security Project* |
| **CORS** | *Cross-Origin Resource Sharing* | **PCI DSS** | *Payment Card Industry Data Security Standard* |
| **CSP** | *Content Security Policy* | **RAT** | *Remote Administration Tool* |
| **CSRF** | *Cross-Site Request Forgery* | **SAST** | *Static Application Security Testing* |
| **CVSS** | *Common Vulnerability Scoring System* | **SCD** | *Source Code Disclosure* |
| **DAST** | *Dynamic Application Security Testing* | **SPF** | *Sender Policy Framework* |
| **DDoS** | *Distributed Denial of Service* | **SQLi** | *SQL Injection* |
| **DES** | *Data Encryption Standard* | **SSE** | *Server Side Encryption* |
| **DoS** | *Denial of Service* | **SSL** | *Secure Socket Layer* |
| **DSA** | *Digital Signature Algorithm* | **STS** | *Security Token Service* |
| **IAM** | *Identity &amp; Access Management* | **TLS** | *Transport Layer Security* |
| **IPSec** | *Internet Protocol Security* | **WAF** | *Web Application Firewall* |
| **WAP** | *Web Application Protection* | **XSS** | *Cross-Site Scripting* |

- **Sanitização:** Processo de limpeza e validação do tráfego/entradas para garantir que apenas dados legítimos e seguros atravessem a barreira de proteção.

---

## 2. Certificações Recomendadas

| Certificação | Organização | Nível | Formato / Duração | Aprovação / Custo Ref. |
| :--- | :--- | :--- | :--- | :--- |
| **CompTIA Security+** | CompTIA | Iniciante | 90 questões (90 min) — 3 anos | 750/900 \| ~$370 USD |
| **CEH (ANSI)** | EC-Council | Iniciante–Interm. | 125 questões MCQ (4h) — 3 anos (120 ECE) | 60–85% \| $950–$1,199 USD (+ $100 taxa sem ATC) |
| **CEH (Practical)** | EC-Council | Prático (*Open Book*) | 20 desafios (6h) — iLabs / Proctor com espelho | 70% (14/20) \| $550 USD *(ANSI + Practical = CEH Master)* |
| **eJPT** | INE Security | Iniciante–Interm. | Prático 48h (20 questões) | 70% \| $249 USD (curso + exame) |
| **PNPT** | TCM Security | Intermediário | 5 dias pentest AD + 2 dias relatório | — \| $399 USD (curso + exame) |
| **OSCP** | Offensive Security | Interm.–Avançado | **23h45min** prático (3 standalone + 1 AD) + relatório 24h | 70/100 pts \| $1,649 USD (PEN-200) |
| **OSEP / OSWE** | Offensive Security | Avançado | 48h prático + relatório 24h | $1,649 USD |
| **GPEN / GCIH / GCIA** | SANS / GIAC | Interm.–Avançado | Cursos SEC401 / SEC504 / SEC560 | $7,000–$9,000 USD |

---

## 3. Roadmap, Cursos e Livros

- **Nível 1 (0–3m):** CompTIA Security+ (Professor Messer — YouTube), TryHackMe (*Complete Beginner / Pre Security*), Linux e Redes (NetworkChuck).
- **Nível 2 (3–6m):** TryHackMe (*Offensive Pentesting*), Hack The Box (Easy), PortSwigger Web Security Academy, *Practical Ethical Hacking* (TCM Security — $30).
- **Nível 3 (6–12m):** eJPT (INE), HTB (Medium), Bug Bounty (HackerOne, Bugcrowd).
- **Nível 4 (12m+):** OSCP (PEN-200), HTB (Hard/Insane), PNPT, CTFs (DEF CON, Google CTF).
- **Plataformas:** TryHackMe, Hack The Box / HTB Academy, Cybrary, OWASP WebGoat (`docker run -p 8080:8080 -p 9090:9090 webgoat/webgoat`), PortSwigger Academy, PentesterLab, Udemy (promoções $10–15).
- **YouTube:** IppSec (HTB), John Hammond (CTFs/Malware), LiveOverflow (Binary/CTF), HackerSploit (Kali/Pentest), David Bombal (Redes).
- **Livros:** *The Web Application Hacker's Handbook*, *Hacking: The Art of Exploitation*, *Penetration Testing* (Georgia Weidman), *The Hacker Playbook 3*, *RTFM*, *Black Hat Python*, *Practical Malware Analysis*.

---

## 4. Sites Úteis por Categoria

| Categoria | Recursos |
| :--- | :--- |
| **Threat Intelligence** | `virustotal.com`, `abuseipdb.com`, `otx.alienvault.com`, `greynoise.io` |
| **Vulnerabilidades &amp; Exploits** | `exploit-db.com`, `nvd.nist.gov`, `cvedetails.com`, `packetstormsecurity.com` |
| **OSINT** | `shodan.io`, `censys.io`, `haveibeenpwned.com`, `hunter.io`, `osintframework.com` |
| **Senhas &amp; Hashes** | `crackstation.net`, `hashes.com` |
| **Phishing &amp; URLs** | `phishtank.org`, `urlscan.io` |
| **CTFs &amp; Labs** | `ctftime.org`, `picoctf.org`, `overthewire.org/wargames`, `root-me.org`, `vulnhub.com`, `dvwa.co.uk`, Metasploitable |
| **Decodificação &amp; Regex** | `gchq.github.io/CyberChef`, `dcode.fr`, `regex101.com`, `cryptii.com` |
| **Notícias &amp; Blogs** | `thehackernews.com`, `krebsonsecurity.com`, `bleepingcomputer.com`, `darkreading.com`, PortSwigger Research, Google Project Zero, Talos Intelligence |

---

## 🔗 Notas e Laboratórios Relacionados
- [[00_CEH_Master_Index]]
- [[Modulo_01_Introducao_ao_Ethical_Hacking]]
- [[Metodologias_Pentest_e_Ethical_Hacking]]
- [[Labs_CTF_e_Plataformas_de_Treinamento]]
