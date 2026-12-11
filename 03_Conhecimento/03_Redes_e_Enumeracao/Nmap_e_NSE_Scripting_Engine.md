---
tags:
  - nmap
  - nse
  - lua
  - port-scanning
  - fingerprinting
  - evasion
  - siem
aliases:
  - Nmap
  - Network Mapper
  - NSE - Nmap Scripting Engine
  - Evasão Nmap
categoria: Redes e Enumeração
modulo_ceh: "03 - Scanning Networks / 04 - Enumeration"
fontes_mescladas:
  - "🔍Network_Mapper.md"
  - "🤖NSE - Nmap Scripting Engine.md"
data: 2026-12-08
---

# 🗺️ Nmap e NSE (Nmap Scripting Engine)

Guia completo do **Nmap** (criado por Gordon Lyon / *Fyodor* em 1997) e do motor de scripts **NSE** em Lua (`/usr/share/nmap/scripts/`, `script.db`).

---

## 1. Instalação, Debug e Estados de Porta

```bash
sudo apt update &amp;&amp; sudo apt install nmap -y   # Debian/Ubuntu
sudo dnf install nmap -y                      # RHEL/Fedora
sudo pacman -S nmap                           # Arch
nmap --version

```

**Opções de Debug e Listas:** `--packet-trace`, `--version-trace`, `-V`, `--iflist`, `-v`/`-vv`, `-d`, `--script-help=<script>, -iL <arquivo>, --excludefile <arquivo> 

|Estado|Resposta TCP|Resposta UDP|Causa|
|---|---|---|---|
|**open**|`SYN-ACK`|Dados válidos|Serviço ativo|
|**closed**|`RST`|ICMP Unreachable|Host ativo, sem serviço|
|**filtered**|Nenhuma / ICMP|Nenhuma|Firewall bloqueando|
|**open\|filtered**|Nenhuma|Nenhuma|UDP ou scan especial|
|**closed\|filtered**|Ambíguo|Ambíguo|Scan _idle_ (raro)|
|**unfiltered**|`RST`|N/A|ACK scan (porta acessível, estado incerto)|

---

## **2. Discovery, Tipos de Varredura e Fingerprinting**

### **2.1 Host Discovery e Traceroute**

```
# Rede Local (Layer 2 — ARP, não bloqueável por firewall)
nmap -sn 192.168.1.0/24

# Rede Remota (Layer 3 — máxima cobertura)
nmap -sn -PE -PS21,22,23,25,80,443 -PA80,443 -PU53,161 10.0.0.0/24

# Forçar scan sem ping (quando ICMP é bloqueado)
nmap -Pn -p 22,80,443 192.168.1.1

# DNS e Traceroute com geolocalização
nmap -n --dns-server 8.8.8.8 192.168.1.0/24
nmap --traceroute --script traceroute-geolocation 8.8.8.8

```

### **2.2 Tipos de Scan e Seleção de Portas**

- **-sS** **(SYN Stealth / Half-Open):** Envia `SYN` → recebe `SYN-ACK` → envia `RST` (requer root; evita logs de aplicação).
- **-sT** **(TCP Connect):** Completa 3WHS via `connect()` (não exige root; gera logs).
- **-sU** **(UDP Scan):** Lento devido a _rate limiting_ ICMP; portas críticas: `53` (DNS), `67` (DHCP), `69` (TFTP), `123` (NTP), `161/162` (SNMP), `500` (IKE). Otimização: `nmap -sU --top-ports 100 192.168.1.0/24`.
- **-sO** **(IP Protocol Scan):** Detecta protocolos IP suportados (`TCP=6`, `UDP=17`, `ICMP=1`, `IGMP=2`, `GRE=47`, `ESP=50`, `AH=51`).
- **Portas:** `-p 22,80,443`, `-p 1-1024`, `-p-` (65.535), `-F` (top 100), `-p T:80,443,U:53,161`, `--exclude-ports 80,443`, `-r` (sequencial).

### **2.3 Fingerprinting (`-sV`, `-O`, `-A`)**

```
# Versão de serviços (nmap-service-probes)
nmap -sV --version-intensity 9 192.168.1.1
nmap -sV --version-all --version-trace 192.168.1.1

# Sistema Operacional (TTL padrão: Windows=128, Linux=64, Cisco/Unix=255)
sudo nmap -O --osscan-guess --max-os-tries 2 192.168.1.1

# Scan Agressivo (-O + -sV + --script=default + --traceroute)
nmap -A 192.168.1.1

```

---

## **3. Evasão, Stealth e Timing**

- **Fragmentação & MTU:** `nmap -f` (8 bytes) ou `nmap --mtu 16` / `--mtu 24` (múltiplo de 8).
- **Decoys & IP Spoofing:** `nmap -D RND:10 192.168.1.1` ou `nmap -D IP1,IP2,ME,IP3 192.168.1.1`; `nmap -S <IP_Falso> -e eth0 -Pn <alvo>
- **Source Port & MAC Spoofing:** `nmap -g 53` (`--source-port 53`); `nmap --spoof-mac Cisco` (ou `Dell`, `Apple`, `0` para aleatório).
- **Flags TCP:** `-sX` (Xmas: `FIN/PSH/URG`), `-sF` (FIN), `-sN` (NULL), `--scanflags URGACKPSHRSTSYNFIN`.
- **Dados & TTL:** `--data-length 25`, `--ttl 64`.
- **Timing (** **-T0** **a** **-T5** **):** `T0` Paranoid (5 min), `T1` Sneaky (15s), `T2` Polite (0.4s), `T3` Normal, `T4` Aggressive, `T5` Insane.
- **Controle Fino:** `--scan-delay 1000ms`, `--min-rate` / `--max-rate`, `--min-parallelism` / `--max-parallelism`, `--min-hostgroup` / `--max-hostgroup`, `--host-timeout 30m`.

**Combo Stealth Máximo:**

```
sudo nmap -sS -Pn -f --mtu 24 --data-length 25 --scan-delay 2000ms --max-rate 5 \
  -D RND:5 --spoof-mac Cisco -p 22,80,443 -T1 --script=banner 192.168.1.1

```

---

## **4. Logging, Parsing e Integração SIEM**

```
nmap -oN relatorio.txt 192.168.1.0/24      # Normal
nmap -oX relatorio.xml 192.168.1.0/24      # XML (SIEM / Metasploit / xsltproc)
nmap -oG relatorio.gnmap 192.168.1.0/24    # Grepable
nmap -oJ relatorio.json 192.168.1.0/24     # JSON
nmap -oA relatorio 192.168.1.0/24          # Todos (.nmap, .gnmap, .xml)

# Parsing rápido via CLI
grep "22/open" relatorio.gnmap | awk '{print $2}'
cat hosts.txt | grep "Host" | cut -d " " -f2 &gt; alvos.txt

```

_(Suporte programático em Python via_ _libnmap.parser.NmapParser_ _ou_ _xml.etree.ElementTree_ _, envio para Splunk HEC via_ _curl_ _XML e Elasticsearch)._

---

## **5. NSE — Nmap Scripting Engine**

### **5.1 Fases de Execução (Rules) e Categorias**

- **Rules:** `prerule` (antes do scan), `hostrule` (por host ativo), `portrule` (por porta aberta — mais comum), `postrule` (após o scan).
- **Categorias:** `safe`, `intrusive`, `vuln`, `exploit`, `brute`, `discovery`, `auth`, `dos`, `malware`, `version`, `default`, `broadcast`, `external`, `fuzzer`.

```
sudo nmap --script-updatedb
nmap --script "vuln and not dos" 192.168.1.1
nmap --script ssh-brute --script-args userdb=users.txt,passdb=pass.txt 192.168.1.1

```

### **5.2 Principais Scripts por Serviço**

|Serviço / Porta|Scripts NSE Úteis|
|---|---|
|**FTP (** **21** **)**|`ftp-anon`, `ftp-bounce`, `ftp-syst`, `ftp-brute`, `ftp-vsftpd-backdoor` (CVE-2011-2523)|
|**SSH (** **22** **)**|`ssh-hostkey`, `ssh-auth-methods`, `ssh2-enum-algos`, `ssh-brute`, `ssh-run`|
|**SMTP (** **25** **)**|`smtp-commands`, `smtp-open-relay`, `smtp-enum-users` (`VRFY`/`EXPN`), `smtp-vuln-*`|
|**DNS (** **53** **)**|`dns-brute`, `dns-zone-transfer` (AXFR), `dns-recursion`, `dns-cache-snoop`, `dns-nsec-enum`|
|**DHCP (** **67/UDP** **)**|`dhcp-discover` (`sudo nmap -sU -p 67 --script dhcp-discover 192.168.1.0/24`)|
|**HTTP (** **80/443** **)**|`http-headers`, `http-title`, `http-methods`, `http-robots.txt`, `http-enum`, `http-backup-finder`, `http-git`, `http-sql-injection`, `http-stored-xss`, `http-csrf`, `http-shellshock`, `http-security-headers`, `http-wordpress-enum`, `http-tomcat-manager-brute`|
|**SSL/TLS (** **443** **)**|`ssl-cert`, `ssl-enum-ciphers` (grading A–F), `ssl-heartbleed`, `ssl-poodle`, `ssl-drown`, `ssl-ccs-injection`|
|**SNMP (** **161/UDP** **)**|`snmp-info`, `snmp-brute` (`public`, `private`, `admin`), `snmp-processes`, `snmp-interfaces`, `snmp-win32-users`, `snmp-win32-software`|
|**SMB (** **139/445** **)**|`smb-os-discovery`, `smb-enum-shares`, `smb-enum-users`, `smb-enum-domains`, `smb-security-mode`, `smb-vuln-ms17-010` (EternalBlue), `smb-vuln-ms08-067`, `smb-vuln-*`|
|**MySQL (** **3306** **)**|`mysql-info`, `mysql-brute`, `mysql-empty-password`, `mysql-databases`, `mysql-users`, `mysql-audit`|
|**IPv6 (** **-6** **)**|`ipv6-node-info`, `ipv6-ra-flood`, `ipv6-multicast-slaac`, `dns-ip6-arpa-scan`|

### **5.3 Estrutura de um Script NSE Customizado (Lua)**

```
local http = require "http"
local shortport = require "shortport"
local stdnse = require "stdnse"

description = [[Coleta banner HTTP e checa headers de seguranca]]
author = "Analista"
license = "Same as Nmap"
categories = {"safe", "discovery"}

portrule = shortport.http

action = function(host, port)
    local res = http.get(host, port, "/")
    if not res or not res.status then return "Falha ao conectar" end
    local out = {"Status: " .. res.status}
    if res.header.server then table.insert(out, "Server: " .. res.header.server) end
    if not res.header["x-frame-options"] then table.insert(out, "X-Frame-Options ausente") end
    return stdnse.format_output(true, out)
end

```

---

## **🔗 Notas e Laboratórios Relacionados**

- [[Modulo_03_Scanning_de_Redes]]
- [[Modulo_04_Enumeracao]]
- [[Modulo_05_Analise_de_Vulnerabilidades]]
- [[Port_Scanning_e_Hping3]]
- [[Sniffing_Tcpdump_Netstat_e_Ataques_OSI]]