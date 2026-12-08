---
tags:
  - ceh
  - modulo-18
  - criptografia
  - aes
  - rsa
  - hash
  - tls
  - ipsec
aliases:
  - Módulo 18 CEH
  - Cryptography
categoria: Certificação CEH
modulo_ceh: "18 - Cryptography"
fontes_mescladas:
  - "Fundamentos-Cripto.md"
  - "🔐 015.2. Hash e Funções de Hash Criptográfico.md"
  - "015.1 SSL&amp;TLS.md"
  - "IPSec.md"
  - "013.1 - Esteganografia.md"
  - "Aula 11.md"
data: 2026-12-08
---

# Módulo 18 — Cryptography

```mermaid
flowchart LR
    A[Criptografia Simetrica<br />Mesma Chave: AES, DES, 3DES, RC4] --&gt; D[Confidencialidade e Integridade]
    B[Criptografia Assimetrica<br />Chave Publica e Privada: RSA, ECC, DH] --&gt; E[Troca de Chaves, Assinatura Digital, PKI]
    C[Funcoes de Hash<br />Tamanho Fixo Unidirecional: SHA-256, SHA-3, MD5, SHA-1] --&gt; F[Integridade e Verificacao]

````

## **Conteúdo Consolidado**

- **Criptografia Simétrica, Assimétrica e Funções de Hash:** ![[Fundamentos_Criptografia_e_Hashing]]
- **PKI, Certificados Digitais, SSL/TLS e IPSec:** ![[PKI_Certificados_SSL_TLS_e_IPSec]]
- **Ocultação de Informações e Privacidade:** ![[Esteganografia_e_Privacidade_Digital]]

> [!warning] Foco de Prova CEH

- **Simétrica vs. Assimétrica:**
    - **Simétrica:** Usa a mesma chave secreta para cifrar e decifrar; é rápida para grandes volumes de dados, mas exige troca segura de chave. Exemplos: **AES** (blocos de 128 bits; chaves de 128/192/256 bits), **DES** (56 bits — inseguro), **3DES**, **RC4** (stream — obsoleto).
    - **Assimétrica:** Usa par de chaves (**pública** e **privada**); mais lenta, usada para troca de chaves, assinaturas digitais e _PKI_. Exemplos: **RSA**, **ECC** (_Elliptic Curve Cryptography_ — chaves menores para nível de segurança equivalente), **Diffie-Hellman** (troca de chaves).
- **Hash vs. Criptografia:** _Hash_ é função unidirecional (_one-way_) de tamanho fixo para verificar integridade (não é criptografia reversível); **MD5** (128 bits) e **SHA-1** (160 bits) são quebrados/obsoletos para segurança — prefira **SHA-256 / SHA-3** (e _bcrypt/Argon2/PBKDF2_ com _salt_ para senhas).
- **Assinatura Digital e PKI:** Assinar com a **chave privada** do remetente garante **autenticidade, integridade e não repúdio** (quem verifica usa a **chave pública** do remetente). _CA (Certificate Authority)_ emite certificados digitais (_X.509_).
- **IPSec:** Opera na camada de rede (Camada 3), nos modos **Transport** (protege apenas o _payload_ IP, comum em host-to-host/VPN) e **Tunnel** (protege pacote IP inteiro encapsulado em novo cabeçalho IP, comum em _site-to-site_), usando **AH** (integridade/autenticação, sem criptografia do payload) e **ESP** (criptografia + integridade/autenticação).
- **Contramedidas:** Banir algoritmos fracos/obsoletos (MD5, SHA-1, DES, RC4, SSLv3, TLS 1.0/1.1), usar _TLS 1.2+_ com _Perfect Forward Secrecy (ECDHE)_, validar certificados corretamente e proteger chaves privadas.

## **🔗 Notas e Laboratórios Relacionados**

- [[00_CEH_Master_Index]]
- [[Modulo_06_System_Hacking]]
- [[Modulo_07_Malware_Threats]]
- [[Modulo_08_Sniffing]]