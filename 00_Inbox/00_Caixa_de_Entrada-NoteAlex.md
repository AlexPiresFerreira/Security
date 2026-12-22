---
tags:
  - inbox
  - wip
aliases:
  - Inbox
  - Caixa de Entrada
categoria: Fluxo de Trabalho
data: 2026-12-08
TQ_explain:
TQ_extra_instructions:
TQ_short_mode: false
TQ_show_backlink: false
TQ_show_cancelled_date:
TQ_show_created_date:
TQ_show_depends_on:
TQ_show_done_date:
TQ_show_due_date:
TQ_show_edit_button:
TQ_show_id:
TQ_show_on_completion:
TQ_show_postpone_button:
TQ_show_priority:
TQ_show_recurrence_rule:
TQ_show_scheduled_date:
TQ_show_start_date:
TQ_show_tags:
TQ_show_task_count:
TQ_show_tree:
TQ_show_urgency:
---

# 📥 00. Caixa de Entrada (Inbox)

> [!info] Propósito desta Pasta
> Esta pasta recebe anotações rápidas de aulas, dumps temporários de comandos durante laboratórios e recortes ainda não processados.
> **Status atual:** ✅ Todas as notas anteriores (`Inbox.md`, `Geral.md`, resumos `0101` a `0107` e notas soltas) já foram 100% processadas, desduplicadas e integradas nas pastas temáticas permanentes!

https://www.hacksplaining.com/app/home
https://revistaes.com.br/
https://thehackernews.com/
https://cryptohack.org/courses/
https://www.cisoadvisor.com.br/
https://protocol-explorer-alpha.vercel.app/
https://www.youtube.com/playlist?list=PLsa3hBEdOOQVoVT6YC7LImvoi5Sq_AQtF
https://www.exploit-db.com/google-hacking-database
https://captainverify.com/pt/mail-tester.html
https://capec.mitre.org/

john output.hash --wordlist=/usr/share/wordlists/rockyou.txt

=================================
# EHE


### Shell reverso 

- REVERse shell powershell oneline
	- nc -vnlp <porta>
- cert
- testphp.vulnweb.com

[PERITOCIBERNETICO.COM.BR](https://peritocibernetico.com.br/)
[capec.mitre.com](https://capec.mitre.org/)
https://www.mscs.dal.ca/~selinger/md5collision/
[lolbas-project](https://lolbas-project.github.io/)

# Tecnicas 

RFI
../ --> directory traversal ou payh traversal 
Parameter Tamperin ou IDOR
ataque de repei 

low-hang-fruint

responder 
john 

grep $(echo -n <user> | md5sum |  cut -d " " -f1) <arquivo>

www.offsec.com/metasploit-unleashed
horusec.io/site
owasp.org
pentest-standard.org

apkpure.com
mobsf.live
phoneSploit
adb

-------------------------------------

# Modulo 1

- Pilar da segurança
	- https://segura.security/pt-br/post/os-pilares-da-seguranca-da-informacao/
- ![[Pasted image 20261220075937.png]]
- ![[Pasted image 20261220075956.png]]
- ![[Pasted image 20261220080044.png]]
- Kill Chain
- TTPs
- Mitre Att&ck
- Diamond Model of intrusion Analysis
- Classi do harcker
	- ![[Pasted image 20261220080729.png]]
	- ![[Pasted image 20261220081036.png]]
- Hacking
- Ethical Hacking
	- Scope
	- Limitations
- ![[Pasted image 20261220082624.png]]
- Defesa em profundidade
- Risk
	- ![[Pasted image 20261220082757.png]]
	- ![[Pasted image 20261220082817.png]]
- Cyber Threat Intelligence
	- Strategic
	- Tactical
	- Operational
	- Technical
	- ![[Pasted image 20261220083010.png]]
	- ![[Pasted image 20261220083047.png]]
- Incident 
	- ![[Pasted image 20261220083111.png]]
- ![[Pasted image 20261220083137.png]]
- PCI DSS
	- ![[Pasted image 20261220083314.png]]
- ISO/IEC 27001:2013
- HIPAA
- SOX(Sarbanes Oxley Act)
- DMCA
- FISMA
- GDPR
- DPA
- ![[Pasted image 20261220083709.png]]
- ![[Pasted image 20261220083719.png]]

# Modulo 2

- Footprinting
	- Passive
	- Active
- ![[Pasted image 20261220084021.png]]
- **Google Dorking** (ou **Google Hacking**)
	- ![[Pasted image 20261220085229.png]]
	- ![[Pasted image 20261220085342.png]]
- ![[Pasted image 20261220085406.png]]
- sitereport.netcraft.com
- ![[Pasted image 20261220085910.png]]
- archive.org
- RDAP
- ![[Pasted image 20261220091130.png]]
- Maltego
- Recon-ng
- FOCA
- OSRFramework
- OSINTFramework

# Modulo 3

- Scanning
	- Hosts ativos 
	- Serviços
- TCP
	- TCP Flags
	- ![[Pasted image 20261220093542.png]]
- Nmap
- Hping3
	- ![[Pasted image 20261220093857.png]]
- Metasploit
- PRTG
- ![[Pasted image 20261220094016.png]]
- ![[Pasted image 20261220100236.png]]
- Unicornscan
- ![[Pasted image 20261220101411.png]]

# Modulo 4

- Enumeração
- NetBIOS
- ![[Pasted image 20261220103219.png]]
- SNMP
- LDAP
- NTP
- NFS
- SMTP
	- ![[Pasted image 20261220104638.png]]
	- ![[Pasted image 20261220104702.png]]
	- ![[Pasted image 20261220104738.png]]
- DNS (Transferencia de zona)
	- ![[Pasted image 20261220104935.png]]
	- ![[Pasted image 20261220105027.png]]
	- ![[Pasted image 20261220105045.png]]
	- ![[Pasted image 20261220105058.png]]
- IPsec, VoIP, RPC, Unix/Linux, Telnet, FTP, TFTP, SMB, IPv6 e BGP

# Modulo 5

- Avaliação de Vulnerabilidade
- CVE Details
- NIST
- ![[Pasted image 20261220110900.png]]
- ![[Pasted image 20261220110942.png]]
- ![[Pasted image 20261220111150.png]]
- ![[Pasted image 20261220111227.png]]
- ![[Pasted image 20261220111615.png]]

# Modulo 6

- Ferramentas 
- Microsoft Auth
	- SAM
		- ![[Pasted image 20261220130050.png]]
	- NTLM
		- ![[Pasted image 20261220130104.png]]
	- Kerberos
		- ![[Pasted image 20261220130136.png]]
	- Password Chacking
		- ![[Pasted image 20261220130322.png]]
		- ![[Pasted image 20261220130408.png]]
		- ![[Pasted image 20261220130441.png]]
		- ![[Pasted image 20261220130558.png]]
		- ![[Pasted image 20261220130610.png]]
		- ![[Pasted image 20261220130820.png]]
		- ![[Pasted image 20261220131057.png]]
		- ![[Pasted image 20261220131128.png]]
		- ![[Pasted image 20261220131223.png]]
		- ![[Pasted image 20261220131240.png]]
		- ![[Pasted image 20261220131253.png]]
		- ![[Pasted image 20261220131351.png]]
		- ![[Pasted image 20261220131426.png]]
		- ![[Pasted image 20261220131447.png]]
		- ![[Pasted image 20261220131458.png]]
		- ![[Pasted image 20261220131508.png]]
		- ![[Pasted image 20261220131523.png]]
		- ![[Pasted image 20261220131534.png]]
			- ophcrack.source
		- ![[Pasted image 20261220131605.png]]
		- ![[Pasted image 20261220132238.png]]
		- ![[Pasted image 20261220132504.png]]
		- ![[Pasted image 20261220133405.png]]
		- ![[Pasted image 20261220133418.png]]
		- ![[Pasted image 20261220133441.png]]
	- Técnicas de Escalonamento de Privilégios
		- ![[Pasted image 20261220152436.png]]
		- ![[Pasted image 20261220152502.png]]
		- ![[Pasted image 20261220152523.png]]
		- ![[Pasted image 20261220152538.png]]
		- ![[Pasted image 20261220152546.png]]
		- ![[Pasted image 20261220152614.png]]
		- ![[Pasted image 20261220152640.png]]
		- ![[Pasted image 20261220152732.png]]
		- ![[Pasted image 20261220152747.png]]
		- ![[Pasted image 20261220152757.png]]
		- ![[Pasted image 20261220152831.png]]
		- ![[Pasted image 20261220152900.png]]
		- ![[Pasted image 20261220152917.png]]
		- ![[Pasted image 20261220153038.png]]
		- ![[Pasted image 20261220153056.png]]
		- ![[Pasted image 20261220153104.png]]
		- ![[Pasted image 20261220153143.png]]
		- ![[Pasted image 20261220153210.png]]
		- ![[Pasted image 20261220153237.png]]
		- ![[Pasted image 20261220153444.png]]
		- hostnamectl
		- lsb_release -a
		- sudo --version
		- env
		- find /etc/ -perm -2 -type f 2>/dev/null
		- ![[Pasted image 20261220153952.png]]
		- ![[Pasted image 20261220154119.png]]
		- ![[Pasted image 20261220154236.png]]
		- ![[Pasted image 20261220154248.png]]
	- Ocultar programas maliciosos
		- ![[Pasted image 20261220154413.png]]
		- Spyware
		- Rootkits
		- NTFS Data Stream
		- Steganography
			- ![[Pasted image 20261220155810.png]]
			- steganalysis
				- ![[Pasted image 20261220155951.png]]
	- Manter persistência
		- ![[Pasted image 20261220160520.png]]
		- ![[Pasted image 20261220160844.png]]
		- ![[Pasted image 20261220160912.png]]

# Modulo 7

- Malware
- ![[Pasted image 20261221065551.png]]
- ![[Pasted image 20261221065711.png]]
- ![[Pasted image 20261221065827.png]]
- ![[Pasted image 20261221065931.png]]
- Adware
- APT
	- ![[Pasted image 20261221070248.png]]
- Trojan
	- ![[Pasted image 20261221070559.png]]
- Virus
	- ![[Pasted image 20261221071212.png]]
	- ![[Pasted image 20261221071335.png]]
	- Ransomware
		- ![[Pasted image 20261221071440.png]]
		- ![[Pasted image 20261221071449.png]]
	- Worms
- Malware Fileless
	- ![[Pasted image 20261221071749.png]]
	- ![[Pasted image 20261221072514.png]]
- Análise de Malware
	- ![[Pasted image 20261221072647.png]]
	- ![[Pasted image 20261221073604.png]]

# Modulo 8

- Sniffing
- ![[Pasted image 20261221075639.png]]
- Wiretapping
- MAC Flooding
	- macof
- DHCP Starvation Attack
	- Yersinia
- Rogue DHCP Server
- DHCP snooping
- ARP Spoofing Attack
- ARP Poisoning
- MAC Spoofing Attack
- IRDP  Spoofing
- VLAN Hopping
- STP Attack
- DNS Poisoning
- DNS Spoofing
- DNS cache Poisoning

# Modulo 9

- Engenharia Social
	- Humana 
		- Impersonation
		- Vishing
		- Eavesdropping
		- Shoulder Surfing
		- Dumpster Diving
		- Reserse Social Engineering
		- Piggybacking
		- Tailgating
		- Diversion Theft
		- Honey Trap
		- Baiting
		- Quid Pro Quo
		- Elicitation
	- Computador
		- Pop-Up Windows
		- Hoax Letters
		- Chain Letters
		- Instant Chat Messenger
		- Spam E-mail
		- Scareware
		- Spear Phishing
		- Whaling
		- Pharming
		- Spemming
		- Smishing
		- zphisher (GIT)
		- setoolkit (Ferramenta)
	- Insider attack
		- Malicious
		- Negligent
		- Profissional
		- Comprometido 
		- Accidental

# Modulo 10

- DoS/DDoS
- Botnets
	- ![[Pasted image 20261221092200.png]]
	- ![[Pasted image 20261221092233.png]]
- ![[Pasted image 20261221092325.png]]
- UDP Flood Attack
- ICMP Flood Attack
- Ping of Death 
- Smurf Attack
- Pulse Wave 
- Zero-Day DDoS Attack
- SYN Flood Attack
- Fragmentation Flood
- Spoofed Session Flood Attack
- HTTP GET/POST
- Slowloris Attacks
- UDP Application Layer Flood
- Multi-Vector Attack
- Peer-to-Peer 
- Permanent Denial-of-Service Attack
- TCP SACK Panic Attack
- Distributed Reflection DoS(DRDoS) Attack

# Modulo 11

- Session Hijacking
- ![[Pasted image 20261221094745.png]]
- ![[Pasted image 20261221094927.png]]
- ![[Pasted image 20261221095705.png]]
- bettercap (ferramenta)
- ![[Pasted image 20261221100945.png]]
- ![[Pasted image 20261221101219.png]]
- ![[Pasted image 20261221101358.png]]
-

# Modulo 12

- IDS
	- ![[Pasted image 20261221101808.png]]
	- Snort
	- ![[Pasted image 20261221102510.png]]
- IPS
	- 
- Firewall
	- ![[Pasted image 20261221101941.png]]
	- ![[Pasted image 20261221103807.png]]
- Honeypot
	- t-pot
- YARA Rules
- ![[Pasted image 20261221104616.png]]

# Modulo 13

- Servidor Web
- ![[Pasted image 20261221111721.png]]
- ![[Pasted image 20261221111818.png]]
- DNS server Hijacking
- DNS Amplification Attack
- Directory Traversal Attack
- Website Defacement
- Web Server Misconfiguration
- HTTP Response-Spliting Attack
- Web Cache Poisoning Attack
- SSH Brute Force 
- Web Server Password Cracking
- Other Web Server Attack
	- ![[Pasted image 20261221112542.png]]
- ![[Pasted image 20261221112619.png]]
- robots.txt
- sitemap.xml
- ![[Pasted image 20261221112933.png]]
- nikto (Ferramenta)
- dirb (Ferramenta)
- CURL -I <site> (Ferramenta)
- GET /HTTP/1.0
- nc <site> 
- whatweb
- OWASP ZAP
- lbd
- wafwoff
- ![[Pasted image 20261221115228.png]]

# Modulo 14

- Web Applications
- SOAP, UDDI, WSDL e REST
- ![[Pasted image 20261221134204.png]]
- ![[Pasted image 20261221135456.png]]
- Watering Hole Attack
- CSRF Attack
- Cookie/Session Poisoning
- Web Service attack
- Web Service Footprinting Attack
- Web Service XML Poisoning
- Hidden Field Manipulation
- Web-based Timing Attack
- MarioNet Attack
- Clickjacking Attack
- DNS Rebinding Attack
- Same-site attack
- Pass-the-cookie Attack
- msfvenom
- ![[Pasted image 20261221142244.png]]
- ![[Pasted image 20261221142303.png]]
- ![[Pasted image 20261221142318.png]]
- dig
- ![[Pasted image 20261221142452.png]]
- Estenxão - Wappalyzert
- ![[Pasted image 20261221142937.png]]
- ![[Pasted image 20261221143249.png]]
- ![[Pasted image 20261221144748.png]]
- API
	- ![[Pasted image 20261221144910.png]]
	- ![[Pasted image 20261221145228.png]]
	- ![[Pasted image 20261221145506.png]]
- Webhooks
	- ![[Pasted image 20261221145006.png]]
- ![[Pasted image 20261221150934.png]]

# Modulo 15

- SQL Injection
- ![[Pasted image 20261221155124.png]]
- ![[Pasted image 20261221155404.png]]
- ![[Pasted image 20261221155920.png]]
- ![[Pasted image 20261221160319.png]]
- ![[Pasted image 20261221160612.png]]
- ![[Pasted image 20261221160728.png]]
- ![[Pasted image 20261221160742.png]]
- ![[Pasted image 20261221160840.png]]
- ![[Pasted image 20261221160946.png]]
- ![[Pasted image 20261221161019.png]]
- ![[Pasted image 20261221161051.png]]
- ![[Pasted image 20261221161111.png]]
- ![[Pasted image 20261221161120.png]]
- ![[Pasted image 20261221161135.png]]
- ![[Pasted image 20261221162408.png]]
- ![[Pasted image 20261221162422.png]]
- ![[Pasted image 20261221162516.png]]
- ![[Pasted image 20261221162559.png]]
- ![[Pasted image 20261221162637.png]]
- ![[Pasted image 20261221162742.png]]
- ![[Pasted image 20261221162827.png]]
- ![[Pasted image 20261221162846.png]]
- ![[Pasted image 20261221162922.png]]
- ![[Pasted image 20261221162939.png]]
- ![[Pasted image 20261221162955.png]]
- ![[Pasted image 20261221173709.png]]
- ![[Pasted image 20261221163035.png]]
- ![[Pasted image 20261221163052.png]]
- ![[Pasted image 20261221163142.png]]
- sqlmap
- ![[Pasted image 20261221172328.png]]
- ![[Pasted image 20261221172727.png]]
- ![[Pasted image 20261221172815.png]]
- ![[Pasted image 20261221172916.png]]
- ![[Pasted image 20261221173038.png]]
- ![[Pasted image 20261221173045.png]]
- ![[Pasted image 20261221173253.png]]
- ![[Pasted image 20261221173304.png]]
- ![[Pasted image 20261221173342.png]]
- ![[Pasted image 20261221173356.png]]
- ![[Pasted image 20261221173506.png]]
- ![[Pasted image 20261221173539.png]]
- ![[Pasted image 20261221173619.png]]
- ![[Pasted image 20261221173630.png]]
- ![[Pasted image 20261221173645.png]]
- ![[Pasted image 20261221173709.png]]

# Modulo 16