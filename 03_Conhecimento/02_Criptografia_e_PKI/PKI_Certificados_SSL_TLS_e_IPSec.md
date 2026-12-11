---
tags:
  - pki
  - icp-brasil
  - x509
  - ssl-tls
  - ipsec
  - vpn
  - openssl
  - keytool
  - iis
  - apache
aliases:
  - PKI e Certificados X.509
  - SSL e TLS
  - IPSec e VPN
  - ICP-Brasil
categoria: Criptografia e PKI
modulo_ceh: "18 - Cryptography"
fontes_mescladas:
  - "015.1_SSL_TLS.md"
  - "IPSec.md"
  - "Aula 11.md"
data: 2026-12-08
---

# 📜 PKI, Certificados X.509, SSL/TLS e IPSec

Consolidação da Infraestrutura de Chaves Públicas (**PKI / ICP-Brasil**), estrutura de **Certificados X.509**, funcionamento e configuração prática de **SSL/TLS** e arquitetura completa de **IPSec** (AH, ESP, IKEv1/IKEv2 e VPNs).

---

## 1. Equivalência de Chaves (ECDSA vs. RSA) e Iterações 3DES

- **3DES (*Triple DES* — obsoleto):** Aplica DES 3 vezes em sequências **EDE** (*Encripta \\(K_1\\) → Decripta \\(K_2\\) → Encripta \\(K_3\\)*, retrocompatível se \\(K_1=K_2=K_3\\)), **DED** ou **EEE**.
- **Armazenamento Físico de Chaves:** **Smart Card** (e-CPF/e-CNPJ A3), **Token USB** (chave não exportável) e **HSM (*Hardware Security Module*)** (*tamper-resistant* para ACs e servidores críticos).

| Tamanho [[ECDSA]] (bits) | Equivalente [[RSA]] (bits) | Status |
| :---: | :---: | :--- |
| `160 bits` | `1024 bits` | Legado / Fraco |
| `224 bits` | `2048 bits` | Padrão Mínimo Recomendado |
| `256 bits` | `3072 bits` | Alta Segurança |
| `384 bits` | `7680 bits` | Segurança Muito Alta |
| `512 bits` | `15360 bits` | Nível Máximo |

---

## 2. Processo Matemático da Assinatura Digital

**Legenda:** \\(De\\) = Dados Originais | \\(Hc\\) = Hash Calculado | \\(K_{pri}\\) = Chave Privada | \\(K_{pub}\\) = Chave Pública | \\(Ha\\) = Hash Assinado | \\(Hd\\) = Hash Decriptado.

```mermaid
flowchart TB
    subgraph Assinatura ["1. Assinatura Digital (Remetente)"]
        direction LR
        Doc1["Documento (De)"] --> P1["1. Hc = Hash(De)"] --> P2["2. Ha = Cripto(Hc, Kpri)"] --> P3["3. Anexa Ha ao Documento"]
    end
    subgraph Conferencia ["2. Conferência (Destinatário)"]
        direction LR
        Doc2["Documento Recebido (De)"] --> V1["1. Hc = Hash(De)"]
        DocAss["Assinatura (Ha)"] --> V2["2. Hd = Cripto(Ha, Kpub)"]
        V1 & V2 --> V3{"3. Hc == Hd ?"}
        V3 -- "Sim" --> OK["Válida: Autenticidade, Integridade e Não-Repúdio"]
        V3 -- "Não" --> NOK["Inválida / Documento Adulterado"]
    end
    Assinatura --> Conferencia
```

## 3. PKI, ICP-Brasil, Certificados X.509 e Revogação

### 3.1 Componentes da PKI

- **CA / AC (****Certificate Authority** **/ Autoridade Certificadora):** Emite, assina e gerencia certificados.
- **RA / AR (****Registration Authority** **/ Autoridade de Registro):** Valida presencial ou documentalmente a identidade do requerente antes da emissão pela CA.
- **VA (****Validation Authority****):** Gerencia diretórios, distribuição e validação de status/revogação.
- **ICP-Brasil:** Vinculada ao **ITI** (`estrutura.iti.gov.br`), confere validade jurídica nacional.
- **CA/Browser Forum (****cabforum.org/members****):** Define os _Baseline Requirements_ para certificados TLS públicos.

```
flowchart LR
    Req["Requerente"] -- "1. Solicita" --> AR["AR (Validação Documental)"]
    AR -- "2. Aprova e Autoriza" --> AC["AC (Assina e Emite)"]
    AC -- "3. Entrega Certificado" --> Req
```

3.2 Campos do Certificado X.509 (Console `mmc` no Windows)

|Campo X.509|Descrição|
|---|---|
|**Versão**|`v1`, `v2` ou `v3`|
|**Número de Série**|Serial único atribuído pela AC|
|**Emissor (****Issuer****)**|_Distinguished Name_ (DN) da AC emissora|
|**Not Before / Not After**|Início e expiração da validade|
|**Requerente (****Subject****)**|`CN` (_Common Name_), `O`, `OU`, `L`, `ST`, `C`|
|**Chave Pública**|Chave pública e algoritmo (`RSA`/`ECDSA`)|
|**SAN (****Subject Alternative Name****)**|Lista de domínios/IPs adicionais cobertos no mesmo certificado|
|**Key Usage**|Finalidades permitidas (assinatura, cifragem de chave, autenticação)|
|**CRL Distribution Points**|URLs para consulta de certificados revogados|

- **Wildcard (*****.dominio.com.br****):** Protege o domínio principal e subdomínios de mesmo nível.
- **DNS CAA (****Certification Authority Authorization****):** Registro DNS que restringe quais ACs podem emitir certificados para o domínio.
- **Revogação — CRL vs. OCSP:**
    - **CRL (****Certificate Revocation List****):** Lista periódica publicada pela AC; possui **latência** entre a revogação e a nova publicação e pode crescer muito.
    - **OCSP (****Online Certificate Status Protocol****) / OCSP Stapling:** Consulta em tempo real do status individual do certificado.

---

4. Protocolo SSL/TLS: Evolução, Handshake e Formatos

4.1 Evolução SSL → TLS

|Versão|Ano|Status Atual|
|---|---|---|
|**SSL 1.0**|—|Nunca lançado (falhas graves)|
|**SSL 2.0 / 3.0**|1995 / 1996|❌ **Obsoletos** (RFC 6176 / RFC 7568 — _POODLE_)|
|**TLS 1.0 / 1.1**|1999 / 2006|❌ **Obsoletos** (RFC 8996 — _BEAST_; desabilitar)|
|**TLS 1.2**|2008|✅ **Vigente** (exige _Cipher Suites_ seguras)|
|**TLS 1.3**|2018|🚀 **Vigente / Recomendado** (RFC 8446 — Handshake 1-RTT, PFS obrigatório)|

4.2 Handshake TLS e Anatomia da _Cipher Suite_

```
sequenceDiagram
    autonumber
    participant C as Cliente (Browser)
    participant S as Servidor (Web Server)
    C->>S: 1. Client Hello (Versões TLS e Cipher Suites)
    S->>C: 2. Server Hello + Certificado Digital (AC)
    Note left of C: 3. Valida Certificado (Validade, Cadeia, CN/SAN, CRL/OCSP)
    C->>S: 4. Troca de chave simétrica (ECDHE/DH) + Change Cipher Spec
    Note over C,S: 5. Application Data cifrado com Chave Simétrica (ex: AES-256)
```

$$\underbrace{\text{TLS}}_{\text{Protocolo}}\_\underbrace{\text{DHE}}_{\text{Troca de Chaves}}\_\underbrace{\text{DSS}}_{\text{Autenticação}}\_\text{WITH}\_\underbrace{\text{AES\_256\_CBC}}_{\text{Cifra Simétrica}}\_\underbrace{\text{SHA256}}_{\text{Integridade/MAC}}$$

4.3 Formatos e Extensões de Certificados

|Extensão|Chave Pública / Cert?|Chave Privada?|Codificação|Uso|
|---|---|---|---|---|
|**.csr**|✅|❌|Base64 (ASCII)|_Certificate Signing Request_ (`PKCS#10`) enviado à AC|
|**.pem**|✅|✅ (Opcional)|Base64 (ASCII)|Container texto (`-----BEGIN...-----`) para certs, cadeias e chaves|
|**.cer** **/** **.crt**|✅|❌|Base64 (ou DER)|Apenas certificados e cadeias|
|**.der**|✅|❌|**Binária**|Certificados/chaves públicas em binário puro|
|**.key**|✅|✅|Base64|Chaves privadas (ou públicas)|
|**.pfx** **/** **.p12**|✅|✅|Binária Cifrada|Padrão **PKCS#12** protegido por senha (chave + cert + cadeia)|
|**.jks**|✅|✅|Binária Java|_Java KeyStore_ (Tomcat, JBoss, Spring)|

---

5. Práticas de Emissão e Instalação (Apache2, IIS e Java Keytool)

5.1 OpenSSL + Apache2 (Debian Linux)

```
# Opção rápida: gerar chave privada (-nodes = sem senha) + CSR em 1 comando
openssl req -new -newkey rsa:2048 -nodes -keyout minhaChave.key -out minhaCSR.csr

# Passo a passo em /etc/ssl/2023
mkdir -p /etc/ssl/2023 && cd /etc/ssl/2023
openssl genrsa -out suportessl.com.br.key 2048
openssl req -new -key suportessl.com.br.key -out suportessl.com.br.csr
# DN: C=BR, ST=SP, L=OSASCO, O=SUPORTE SSL, OU=INFRAESTRUTURA, CN=www.suportessl.com.br

# Debug de conexão TLS
openssl s_client -connect host:443 -servername host
```

VirtualHost `/etc/apache2/sites-available/suporte-ssl.conf`:

```
<VirtualHost *:443>
    ServerName suporte-ssl
    ServerAlias www.suporte-ssl.com.br
    DocumentRoot /var/www/suporte-ssl
    SSLEngine on
    SSLCertificateFile /etc/ssl/2023/suportessl.com.br.cer
    SSLCertificateKeyFile /etc/ssl/2023/suportessl.com.br.key
    SSLCertificateChainFile /etc/ssl/2023/suportessl.com.br.chain.cer
</VirtualHost>
```

```
apachectl configtest && systemctl reload apache2
```

5.2 Windows Server IIS & Java Keytool

- **IIS:** `IIS Manager` → `Server Certificates` → `Create Certificate Request...` (CSP: _Microsoft RSA SChannel_, 2048 bits) → enviar `.txt` à AC → `Complete Certificate Request...` (Store _Personal_) → `Site Bindings` porta `443`.
- **Windows CLI (****certutil****):** Inspeção de certificados, AD CS, Base64/Hex e hashes.
- **Java Keytool (****.jks****):**

```
keytool -genkey -alias suportessl -keyalg RSA -keystore /etc/ssl/www.suportessl.com.br.jks -keysize 2048
keytool -certreq -alias suportessl -keystore /etc/ssl/www.suportessl.com.br.jks -file www.suportessl.com.br.csr
keytool -import -trustcacerts -alias root -file raiz.cer -keystore www.suportessl.com.br.jks
```

---

6. IPSec (_Internet Protocol Security_)

Conjunto de protocolos para proteger comunicações IP na **Camada 3 (Rede)** por meio de autenticação e criptografia (VPNs _site-to-site_ e acesso remoto).

6.1 Protocolos de Segurança e Modos de Operação

|Protocolo / Modo|RFC / Uso|O que faz|
|---|---|---|
|**AH (****Authentication Header****)**|RFC 4302 / Raro|**Autenticação + Integridade**; **NÃO** criptografa o _payload_ (protocolo IP `51`)|
|**ESP (****Encapsulating Security Payload****)**|RFC 4303 / Recomendado|**Confidencialidade (criptografia) + Autenticação + Integridade + Anti-replay** (protocolo IP `50`)|
|**Transport Mode**|Host-to-host|Protege apenas o **payload**; mantém cabeçalho IP original (menor overhead)|
|**Tunnel Mode**|Site-to-site / Gateway|Protege o **pacote IP inteiro** encapsulado em um **novo cabeçalho IP**|

6.2 IKE (_Internet Key Exchange_) e Algoritmos

- **IKEv1 (RFC 2409 — legado):** Fase 1 (_ISAKMP SA_: **Main Mode** 6 msgs ou **Aggressive Mode** 3 msgs) + Fase 2 (_IPSec SA_: **Quick Mode**).
- **IKEv2 (RFC 7296 — recomendado):** Apenas **4 mensagens** (`IKE_SA_INIT` + `IKE_AUTH`), NAT-T nativo, resistente a DoS, MOBIKE e DPD integrado.
- **Algoritmos Recomendados:** `AES-256` / `ChaCha20` (evitar DES/3DES), `SHA-256+` (evitar MD5/SHA-1), **DH Groups** `DH14` (2048), `DH15` (3072), `DH16` (4096) ou ECC `DH19` (256) / `DH20` (384) — evitar `DH1/2/5`, sempre com **PFS**.
- **Autenticação:** **PSK** (simples, não escala bem), **Certificados X.509** (escala e suporta CRL/OCSP) ou **EAP** (`EAP-TLS`, `EAP-PEAP`, `EAP-TTLS`).

6.3 Configuração strongSwan (Site-to-Site) e Firewall

`/etc/ipsec.conf` (Gateway A — `203.0.113.1`, rede `192.168.1.0/24` ↔ Gateway B — `203.0.113.2`, rede `192.168.2.0/24`):

```
config setup
    charondebug="ike 2, knl 2, cfg 2"

conn site-to-site
    type=tunnel
    authby=secret
    left=203.0.113.1
    leftsubnet=192.168.1.0/24
    leftid=@gatewayA
    right=203.0.113.2
    rightsubnet=192.168.2.0/24
    rightid=@gatewayB
    ike=aes256-sha256-modp2048!
    ikelifetime=28800s
    esp=aes256-sha256!
    lifetime=3600s
    keyexchange=ikev2
    auto=start
    dpdaction=restart
    dpddelay=30s
```

`/etc/ipsec.secrets`:

```
@gatewayA @gatewayB : PSK "ChaveSecretaMuitoForte123!@#"
```

**Comandos de Operação, Troubleshooting e Regras de Firewall:**

```
# Status e SAs
ipsec start && ipsec status && ipsec statusall
ip xfrm state && ip xfrm policy
tail -f /var/log/syslog | grep charon

# Captura de pacotes IPSec
tcpdump -i eth0 -n esp
tcpdump -i eth0 -n udp port 500    # IKE
tcpdump -i eth0 -n udp port 4500   # NAT-T

# Liberação no iptables + IP forwarding
iptables -A INPUT -p udp --dport 500 -j ACCEPT
iptables -A INPUT -p udp --dport 4500 -j ACCEPT
iptables -A INPUT -p esp -j ACCEPT
iptables -A INPUT -p ah -j ACCEPT
echo 1 > /proc/sys/net/ipv4/ip_forward
```

- **Troubleshooting comum:** _no acceptable proposal found_ (algoritmos Fase 1 incompatíveis), _no acceptable CHILD_SA proposal found_ (ESP/subnets Fase 2 incompatíveis), túnel sobe sem tráfego (checar `iptables`, `ip route` e `ip_forward`), peers atrás de NAT (ativar **NAT-T** UDP `4500`).

6.4 Comparativo de VPNs

|Característica|IPSec|OpenVPN|WireGuard|
|---|---|---|---|
|**Camada OSI**|3 (Rede)|4/5 (Transporte/Aplicação)|3 (Rede)|
|**Performance**|Alta|Média|Muito Alta|
|**Compatibilidade**|Nativa (OS)|Requer cliente|Módulo kernel|
|**Firewall-friendly**|Não (ESP)|Sim (TCP/UDP)|Sim (UDP)|

---

🔗 Notas e Laboratórios Relacionados

- [[Modulo_18_Criptografia]]
- [[Modulo_08_Sniffing]]
- [[Fundamentos_Criptografia_e_Hashing]]
- [[Defesa_em_Profundidade_e_Compliance]]
- [[Sniffing_Tcpdump_Netstat_e_Ataques_OSI]]