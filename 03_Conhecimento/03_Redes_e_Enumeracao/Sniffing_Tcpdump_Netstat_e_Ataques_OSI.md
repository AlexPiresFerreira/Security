---
tags:
  - sniffing
  - tcpdump
  - netstat
  - wireshark
  - modelo-osi
  - network-security
aliases:
  - Tcpdump
  - Netstat
  - Ataques por Camada OSI
  - Análise de Tráfego
categoria: Redes e Enumeração
modulo_ceh: "08 - Sniffing"
fontes_mescladas:
  - "Tcpdump.md"
  - "Netstat.md"
  - "011.2 - Ataques-por-Camada.md"
data: 2026-12-08
---

# 📡 Sniffing, Tcpdump, Netstat e Ataques por Camada OSI

Guia prático de captura de pacotes com **Tcpdump**, monitoramento de conexões e portas com **Netstat** e mapeamento de **ataques por camada do modelo OSI**.

---

## 1. Tcpdump — Captura e Análise de Pacotes

Instalação: `sudo apt install tcpdump` (compatível com arquivos `.pcap` do Wireshark).

### 1.1 Opções Principais e Filtros

| Opção | Função | Operadores Lógicos |
| :--- | :--- | :--- |
| \`-i <iface>` / `-D` | Interface (`eth0`, `any`) / listar interfaces | `and` (`&&`) |
| \`-n\` / \`-nn\` | Não resolver DNS / nem portas | \`or\` (\`\\|\\|\`) |
| \`-v\`, \`-vv\`, \`-vvv\` | Nível de verbosidade | \`not\` (\`!\`) |
| \`-X\` / \`-A\` | Exibir payload em Hex+ASCII / apenas ASCII | |
| \`-w <arq>` / `-r <arq>` | Gravar / ler arquivo `.pcap` (`-C 100 -W 5` rotaciona 100MB) | |
| \`-c <N>` / `-tttt` | Capturar `N` pacotes / timestamp legível | |

```bash
# Filtros básicos por protocolo, host, rede e porta
sudo tcpdump -i eth0 icmp
sudo tcpdump -i eth0 -n host 192.168.1.10
sudo tcpdump -i eth0 -n src 192.168.1.10
sudo tcpdump net 192.168.1.0/24
sudo tcpdump port 80 or port 443
sudo tcpdump 'tcp and src net 192.168.1.0/24 and not port 22'

```

### 1.2 Flags TCP no Tcpdump e Fluxo 3WHS

No Tcpdump: `SYN = [S]`, `ACK = [.]`, `PSH = [P]`, `RST = [R]`, `FIN = [F]`, `URG = [U]`, `SYN+ACK = [S.]`, `PSH+ACK = [P.]`, `FIN+ACK = [F.]`.

```
sudo tcpdump 'tcp[tcpflags] == tcp-syn'
sudo tcpdump 'tcp[tcpflags] &amp; (tcp-syn|tcp-ack) == (tcp-syn|tcp-ack)'
sudo tcpdump 'tcp[tcpflags] == tcp-rst'

```

### 1.3 Casos de Uso em Segurança (Tcpdump)

```
# 1. Detectar Port Scanning (múltiplos SYN)
sudo tcpdump -i eth0 'tcp[tcpflags] == tcp-syn' | awk '{print $3}' | cut -d. -f1-4 | sort | uniq -c | sort -nr

# 2. Capturar requisições HTTP GET
sudo tcpdump -i eth0 -A 'tcp port 80 and (tcp[((tcp[12:1] &amp; 0xf0) &gt;&gt; 2):4] = 0x47455420)'

# 3. Apenas queries DNS (não respostas) e Handshake TLS
sudo tcpdump -i eth0 -n 'udp port 53 and udp[10] &amp; 0x80 = 0'
sudo tcpdump -i eth0 'tcp port 443 and (tcp[((tcp[12:1] &amp; 0xf0) &gt;&gt; 2):1] = 0x16)'

# 4. Exfiltração em portas altas e análise de retransmissões
sudo tcpdump -i eth0 'tcp and dst portrange 10000-65535'
sudo tcpdump -i eth0 -n 'tcp[tcpflags] &amp; (tcp-syn|tcp-fin) != 0'

```

* **Padrão de retransmissão (ex.: bloqueio):** Flag `SYN` sem `ACK`, mesmo *sequence number*, mesmos sockets e intervalo dobrando (`1s → 2s → 4s → 8s`).

---

## 2\. Netstat — Monitoramento de Conexões e Portas

### 2.1 Opções Linux vs. Windows

| Linux       | Windows             | Descrição                                               |
| ----------- | ------------------- | ------------------------------------------------------- |
| `-a`        | `-a`                | Todas as conexões e portas de escuta                    |
| `-t` / `-u` | `-p TCP` / `-p UDP` | Apenas TCP / UDP                                        |
| `-n`        | `-n`                | Formato numérico (sem DNS)                              |
| `-l`        | `find "LISTENING"`  | Portas em estado `LISTEN`                               |
| `-p`        | `-o` / `-b`         | PID e nome do processo / executável (`-abo` no Windows) |
| `-r` / `-s` | `-r` / `-s`         | Tabela de roteamento / estatísticas por protocolo       |
| `-c`        | `<interval>` 		| Atualização contínua 									  |


### 2.2 Comandos de Segurança (Detecção de Backdoors e Scans)

```
# Linux: portas em LISTEN com PID e processos não-localhost
sudo netstat -tlnp
sudo netstat -tlnp | grep -v "127.0.0.1"

# Portas altas suspeitas (&gt;10000) em LISTEN
sudo netstat -tlnp | grep LISTEN | awk '$4 ~ /:1[0-9]{4}/'

# Top 10 IPs com mais conexões ESTABLISHED
netstat -tn | grep ESTABLISHED | awk '{print $5}' | cut -d: -f1 | sort | uniq -c | sort -nr | head -n10

# Detectar possível scan (múltiplas conexões SYN_RECV do mesmo IP)
netstat -tn | grep SYN_RECV | awk '{print $5}' | cut -d: -f1 | sort | uniq -c | awk '$1 &gt; 10'

```

```
# Windows (como Administrador)
netstat -ano
netstat -abo
netstat -an | find "ESTABLISHED"

```

---

## 3\. Ataques por Camada — Modelo OSI

| Camada | Nome            | Função                                     | Ataque Associado (Foco CEH)                  |
| ------ | --------------- | ------------------------------------------ | -------------------------------------------- |
| **1**  | Física          | Transmissão de sinais e meios físicos      | **Sniffing**                                 |
| **2**  | Enlace de Dados | Comunicação local e endereçamento MAC      | **Spoofing** (MAC Spoofing / Flooding)       |
| **3**  | Rede            | Roteamento e endereçamento lógico (IP)     | **Man-in-the-Middle (MITM)** / ARP Poisoning |
| **4**  | Transporte      | Entrega confiável origem–destino (TCP/UDP) | **Reconnaissance / DoS**                     |
| **5**  | Sessão          | Controle de sessões de comunicação         | **Session Hijacking**                        |
| **6**  | Apresentação    | Formatação, codificação e criptografia     | **Phishing** / SSL Stripping                 |
| **7**  | Aplicação       | Serviços consumidos pelo usuário           | **Exploit** (SQLi, XSS, etc.)                |

&gt; [!tip] Dica de Prova CEH Memorize especialmente o mapeamento clássico: **Sniffing (L1)**, **Spoofing (L2)**, **MITM (L3)**, **DoS (L4)** e **Hijacking (L5)**.

---

## 🔗 Notas e Laboratórios Relacionados

* [[Modulo\_08\_Sniffing]]
* [[Modulo\_10\_Denial\_of\_Service]]
* [[Modulo\_11\_Session\_Hijacking]]
* [[Port\_Scanning\_e\_Hping3]]
* [[Nmap\_e\_NSE\_Scripting\_Engine]]