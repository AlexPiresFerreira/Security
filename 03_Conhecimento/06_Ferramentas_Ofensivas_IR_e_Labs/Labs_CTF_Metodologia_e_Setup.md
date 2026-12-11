---
tags:
  - ctf
  - labs
  - tryhackme
  - hackthebox
  - setup-servicos
  - walkthrough
---

# 🎮 Labs, CTF, Metodologia Prática e Setup de Serviços

## 1. Formatos e Plataformas de CTF

### Modalidades de Competição
- **Jeopardy Style:** Desafios independentes por categoria (*Web, Crypto, Forensics, Reverse Engineering, Pwn/Binary Exploitation, OSINT, Misc*). Ex.: PicoCTF, Google CTF.
- **Attack-Defense:** Equipes defendem servidores vulneráveis próprios enquanto atacam os adversários. Ex.: DEF CON CTF Finals, RuCTF.
- **King of the Hill:** Competição pelo controle root e manutenção de acesso em uma máquina alvo. Ex.: TryHackMe KotH.

### Principais Plataformas e Recursos
| Plataforma | Foco e Nível | Destaques |
| :--- | :--- | :--- |
| **TryHackMe** | Iniciante a Avançado (guiado) | Paths (*Complete Beginner, Offensive Pentesting, SOC Level 1*) e rooms (*Blue, Ice, OWASP Top 10*). |
| **Hack The Box** | Intermediário a Avançado | *Active/Retired Machines* (*Lame, Legacy, Blue, Netmon, Jerry*), *Challenges* e *Pro Labs* (AD). |
| **PortSwigger Academy** | Web Security (Gratuito) | Labs interativos com Burp Suite (SQLi, XSS, SSRF, XXE, CORS, Business Logic). |
| **OverTheWire** | Wargames via SSH | *Bandit* (Linux básico), *Natas* (Web), *Leviathan* (Binários), *Krypton* (Crypto). |
| **PicoCTF / Root-Me / VulnHub** | Educacional, 400+ challenges e VMs locais | VMs clássicas: *Mr-Robot: 1*, *Basic Pentesting: 1*, *Kioptrix*. |
| **CTFtime** | Calendário e rankings | Agenda de CTFs futuros e repositório de writeups. |

### Metodologia Padrão de Resolução e Toolkit
1. **Reconhecimento:** `nmap -sC -sV`, `gobuster dir`, `nikto`, inspeção de código-fonte.
2. **Enumeração:** Versões de serviços, `searchsploit`, usuários e diretórios.
3. **Exploração:** Burp Suite, `sqlmap`, `xsstrike`, Metasploit.
4. **Privilege Escalation:** `linpeas.sh`, `winPEASx64.exe`, SUID, `sudo -l`, tarefas agendadas.
5. **Ferramentas de Apoio:** CyberChef, John/Hashcat, `steghide`, `binwalk`, `strings`, Volatility, Wireshark, Autopsy e wordlists (`SecLists`, `rockyou.txt`, `dirb/common.txt`).

---

## 2. Walkthroughs de Laboratório (Aulas 03 e 04)

### Lab 01: Máquina `DC-1` (Drupal 7)
1. **Descoberta:** `nmap -sn 192.168.1.1/24` e `nmap -sS -p-` + `-sV -sC --script vuln`.
2. **Fuzzing Web:** `wfuzz -w wordlist.txt --hc 404 http://<ip>/FUZZ`.
3. **Exploração:** `searchsploit drupal 7` → exploit em Python para criar usuário admin no Drupal → inserção de PHP Reverse Shell capturada via `nc -nlvp 443`.
4. **Escalação e Cracking:** `find` com bit **SUID** (`-exec /bin/sh \;` via GTFOBins) → `unshadow` + `john --wordlist=rockyou.txt`.

### Lab 02: Máquina `DC-2` (WordPress + SSH em Porta Alta)
1. **Identificação de serviço oculto:** `nmap -p- -Pn -sS` revelou porta `7744`; `nmap -sV -sC` identificou OpenSSH rodando nela (evasão de porta padrão). Ajuste de `/etc/hosts` para `dc-2`.
2. **Enumeração e Brute Force:** `wpscan --url http://dc-2 -e vp,vt,tt,cb,dbe,u,m --force` + wordlist gerada com **CeWL** revelando credenciais de `tom` e `jerry`.
3. **Acesso e Root:** `ssh tom@dc-2 -p 7744` → escape de `rbash` via `vi` → movimentação lateral (`su jerry`) → escalação via `sudo git -p help` (`!/bin/bash`).

---

## 3. Setup Rápido e Hardening de Serviços (Linux)

- **Apache (`apache2`):** Virtual Hosts em `/etc/apache2/sites-available/`, ativação com `a2ensite`, módulos (`a2enmod rewrite ssl headers`) e HTTPS com `certbot --apache`.
- **Nginx (`nginx`):** Server Blocks em `/etc/nginx/sites-available/` com link simbólico para `sites-enabled/`, validação via `nginx -t`.
- **MariaDB / MySQL:** `mysql_secure_installation`, criação de bancos/usuários com `GRANT ALL PRIVILEGES` e backup/restore via `mysqldump`.
- **PostgreSQL:** Usuário `postgres` + `psql` (`CREATE USER`, `CREATE DATABASE ... OWNER`, `GRANT ALL`).
- **OpenSSH Server (`sshd_config`):** `PermitRootLogin no`, `PasswordAuthentication no`, `PubkeyAuthentication yes`, alteração de `Port`, `AllowUsers`, `X11Forwarding no`, `ClientAliveInterval 300`.

---

## 🔗 Conexões
- [[Metasploit_e_Exploracao]]
- [[Nuclei_e_Bases_de_Vulnerabilidades]]
- [[Ambientes_Docker_VM_e_Recursos]]
- [[Glossario_Certificacoes_e_Recursos]]
