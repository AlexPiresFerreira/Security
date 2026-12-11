---
tags:
  - criptografia
  - encryption
  - hash
  - hashing
  - md5
  - sha256
  - hmac
  - bcrypt
  - argon2
  - ceh
aliases:
  - Fundamentos de Criptografia
  - Criptografia Simétrica e Assimétrica
  - Funções de Hash
  - Password Salting
  - Autenticação Windows SAM LM NTLM
categoria: Criptografia e PKI
modulo_ceh: "06 - System Hacking / 18 - Cryptography"
fontes_mescladas:
  - "Fundamentos-Cripto.md"
  - "🔐 015.2. Hash e Funções de Hash Criptográfico.md"
  - "Aula 11.md"
  - "Aula 5.md"
data: 2026-12-08
---

# 🔐 Fundamentos de Criptografia e Funções de Hash

Consolidação completa dos conceitos criptográficos, algoritmos simétricos e assimétricos, funções *hash*, *salting*, armazenamento de senhas, autenticação Windows (`SAM`, `LM`, `NTLM`) e gestão de chaves.

---

## 1. Conceitos Fundamentais, Etimologia e Terminologia

- **Etimologia (Origem Grega):** *Kryptós* (oculto, escondido, secreto) + *Gráphein* (escrita) = **"A arte da escrita secreta"**.
- **Atores Clássicos:** **Alice** (remetente) e **Bob** (destinatário).
- **Escopo de Proteção:** Dados em **armazenamento** (*at rest*) e em **transmissão** (*in transit*).
- **Serviços de Segurança:** Confidencialidade (sigilo), Integridade, Autenticidade, Disponibilidade e Não Repúdio (irretratabilidade).
  - *Ataques × Princípios Violados:* Bloqueio/Interrupção → **Disponibilidade**; Interceptação/Escuta → **Confidencialidade**; Modificação/Falsificação → **Integridade**; Personificação (*Spoofing*) → **Autenticidade**.

> [!warning] Foco de Prova CEH — Sinônimos Criptográficos
> - **Criptografia Simétrica** = **Criptografia de Chave Secreta** (mesma chave para cifrar e decifrar).
> - **Criptografia Assimétrica** = **Criptografia de Chave Pública** (par de chaves: pública e privada).
> - **Criptografia não impede diretamente** ataques físicos ou volumétricos contra a **Disponibilidade**.

| Termo Principal | Sinônimos / Equivalentes | Definição Técnica |
| :--- | :--- | :--- |
| **Texto Legível** | *Plaintext*, texto em claro, texto plano, mensagem | Informação original em formato compreensível |
| **Texto Cifrado** | *Ciphertext*, texto criptografado, texto ilegível, criptograma | Informação transformada após o algoritmo |
| **Algoritmo / Cifra** | Cifrador, *Cipher* | Procedimento matemático usado para cifrar e decifrar |
| **Chave (*Key*)** | — | Sequência secreta de bits usada pelo algoritmo |
| **Criptoanálise** | — | Ciência/arte de obter o *plaintext* ou a chave sem conhecê-la |
| **Key Clustering** | Agrupamento de Chave | Duas chaves diferentes geram o **mesmo** *ciphertext* para o mesmo *plaintext* |
| **Keyspace** | Espaço de Chaves | Coleção de todos os valores possíveis de chaves |
| **Work Factor** | Fator de Trabalho | Tempo, esforço e recursos necessários para quebrar o sistema |

---

## 2. Lei de Kerckhoffs, Força do Sistema e Fator de Trabalho

Pela **Lei de Kerckhoffs**, o algoritmo deve ser **público**; a segurança reside no sigilo e no tamanho da chave:

\\[\text{Força do Sistema} = \text{Algoritmo Robusto} + \text{Sigilo da Chave} + \text{Tamanho Apropriado da Chave}\\]

**Classificação da Segurança:**
- **Incondicionalmente Seguro:** Impossível de quebrar mesmo com recursos ilimitados.
- **Comprovadamente Seguro:** Quebrar equivale a resolver problema matematicamente intratável.
- **Suficientemente / Computacionalmente Seguro:** O custo (financeiro ou de tempo) de quebra é **maior** que o valor da informação protegida (padrão de mercado).

**Tabela de Fator de Trabalho (Busca Exaustiva Offline @ 500.000 senhas/seg):**

| Tamanho | Apenas Minúsculas (ou Maiúsculas) | Minúsculas + Maiúsculas | Min. + Maiúsc. + Números + Símbolos |
| :---: | :---: | :---: | :---: |
| **6 chars** | 10 minutos | 10 horas | 18 dias |
| **7 chars** | 4 horas | — | — |
| **8 chars** | 4 dias | — | — |
| **9 chars** | 4 meses | 172 anos | **44.530 anos** |

> [!note] Alerta de Armazenamento de Senhas
> Se um site envia sua **senha original em texto claro** ao clicar em *"Esqueci minha senha"*, isso comprova que o banco **não** usa função *hash* (que é irreversível), armazenando senhas em texto plano.

---

## 3. Criptografia Simétrica

Usa a **mesma chave secreta** para cifrar e decifrar. É rápida e ideal para grandes volumes de dados, mas exige troca segura da chave e não fornece não repúdio por si só.

```text
Plaintext ──[cifragem com chave K]──> Ciphertext
Plaintext <──[decifragem com chave K]── Ciphertext
```


3.1 Algoritmos Simétricos

|Algoritmo|Tipo / Chaves|Status e Observações|
|---|---|---|
|**AES**|Cifra de bloco (**128 bits**); chaves **128, 192 ou 256 bits**|Padrão NIST atual; amplamente utilizado|
|**ChaCha20**|Cifra de fluxo moderna (com **Poly1305**)|Alta performance; usada em TLS moderno|
|**DES**|Cifra de bloco (**56 bits** efetivos)|**Obsoleto** — vulnerável a força bruta|
|**3DES**|Aplica DES 3x (112/168 bits)|**Depreciado** e lento — evitar em sistemas novos|
|**Blowfish**|Cifra de bloco|**Legado** — preferir AES ou ChaCha20|

3.2 Modos de Operação

- **ECB (****Electronic Codebook****) — NÃO USAR:** Blocos de _plaintext_ iguais geram blocos cifrados iguais, revelando padrões.
- **CBC (****Cipher Block Chaining****) — Legado:** Exige IV imprevisível/único e _padding_. **Não autentica dados** — deve ser combinado com MAC; implementação incorreta permite ataques de **Padding Oracle**.
- **GCM (****Galois/Counter Mode****) — Recomendado (AEAD):** Oferece confidencialidade + autenticação. **Nunca reutilize o mesmo nonce com a mesma chave.**
- **ChaCha20-Poly1305 — Recomendado (AEAD):** Combina cifragem de fluxo e autenticação.

**Exemplo Prático — AES-GCM em Python (****pip install pycryptodome****):**

```
from Crypto.Cipher import AES
from Crypto.Random import get_random_bytes

key = get_random_bytes(32)  # Chave de 256 bits
cipher = AES.new(key, AES.MODE_GCM)
ciphertext, tag = cipher.encrypt_and_digest(b"Mensagem secreta")

# Decifragem e verificação da autenticação
decipher = AES.new(key, AES.MODE_GCM, nonce=cipher.nonce)
plaintext = decipher.decrypt_and_verify(ciphertext, tag)
print(plaintext.decode("utf-8"))
```

---

4. Criptografia Assimétrica e Híbrida

Usa um **par de chaves matematicamente vinculadas**: **Chave Pública** (compartilhável) e **Chave Privada** (secreta).

- **Confidencialidade:** Cifrar com a **Chave Pública do destinatário** → apenas a **Chave Privada** dele decifra.
- **Autenticidade / Assinatura:** Assinar com a **Chave Privada do remetente** → qualquer um verifica com a **Chave Pública** dele.

4.1 Algoritmos Assimétricos

- **RSA (****Rivest, Shamir e Adleman****):** Baseado em aritmética modular e fatoração de dois grandes números primos. Mínimo comum: **2048 bits** (preferir esquemas **OAEP** para cifragem e **PSS** para assinatura; não adequado para cifrar arquivos grandes diretamente).
- **ECC (****Elliptic Curve Cryptography****):** Segurança equivalente ao RSA com chaves menores. **ECDH** (acordo de chaves), **ECDSA** e **EdDSA** (`Ed25519` em SSH).
- **Diffie–Hellman (DH / ECDH):** Estabelecimento de segredo compartilhado (processado por KDF). Sem autenticação das partes, é vulnerável a **Man-in-the-Middle**.
- **DSA / DSS:** Proposto pelo NIST (1991, padrão FIPS) exclusivamente para **assinatura digital** e autenticação.

4.2 Criptografia Híbrida

Combina troca assimétrica de chaves/identidade com a velocidade da cifra simétrica autenticada (ex.: TLS 1.3 usa **ECDHE** + certificados/assinaturas + **AES-GCM**; usado também em OpenPGP).

---

5. Funções de Hash Criptográfico e HMAC

Transformam uma entrada de tamanho arbitrário em uma saída de **tamanho fixo** (_digest_). **Hash não é criptografia** (é unidirecional / irreversível).

- **Propriedades:** Determinismo, Rapidez, **Efeito Avalanche** (pequena mudança na entrada altera totalmente a saída), Resistência à pré-imagem, à segunda pré-imagem e a colisões.
- **Colisão de Hash:** Duas entradas distintas produzem exatamente o mesmo hash.

|Algoritmo|Bits (Hex)|Status|Uso Recomendado|
|---|---|---|---|
|**MD5**|128 (`32 chars`)|❌ **OBSOLETO** (colisões desde 2004)|Apenas checksums não críticos|
|**SHA-1**|160 (`40 chars`)|❌ **DEPRECADO** (SHAttered, 2017)|Não usar (banido em TLS/X.509)|
|**SHA-256 / SHA-512**|256 (`64 chars`) / 512 (`128 chars`)|✅ **SEGURO**|Uso geral, integridade, JWT (`HS256`/`RS256`), Blockchain|
|**SHA-3 (Keccak)**|224–512|✅ **SEGURO**|Construção _sponge_ (diversidade algorítmica)|
|**BLAKE2 / BLAKE3**|256–512|✅ **SEGURO E RÁPIDO**|Alto desempenho (`b3sum`, BTRFS)|

5.1 Verificação de Integridade via CLI

```
# Linux / macOS
echo -n "Hello World" | sha256sum
sha256sum arquivo.zip
echo "hash_esperado  arquivo.zip" | sha256sum -c
md5sum arquivo.zip
sha512sum arquivo.zip
b3sum arquivo.zip
openssl dgst -sha256 arquivo.zip
```

```
# Windows PowerShell & CMD
Get-FileHash .\arquivo.zip -Algorithm SHA256 | Format-List
certutil -hashfile .\arquivo.zip SHA256
```

5.2 HMAC (_Hash-based Message Authentication Code_)

Combina uma **chave secreta** com um hash (`HMAC(K, m) = H((K ⊕ opad) || H((K ⊕ ipad) || m))`), garantindo **integridade e autenticidade** (não garante não repúdio, pois ambas as partes conhecem a chave) e prevenindo **Length Extension Attack**.

```
import hmac, hashlib

chave = b"chave_secreta_compartilhada"
mensagem = b"Dados importantes"
mac = hmac.new(chave, mensagem, hashlib.sha256).digest()

# Nunca compare HMACs com '==' (previne timing attacks)
if hmac.compare_digest(mac, hmac.new(chave, mensagem, hashlib.sha256).digest()):
    print("HMAC válido")
```

5.3 Casos de Uso de Hash

- **Assinatura Digital (OpenSSL):**

```
openssl genrsa -out private.key 4096
openssl rsa -in private.key -pubout -out public.key
openssl dgst -sha256 -sign private.key -out documento.sig documento.pdf
openssl dgst -sha256 -verify public.key -signature documento.sig documento.pdf
```

- **Blockchain:** Cada bloco contém o hash do bloco anterior + transações + nonce, garantindo imutabilidade.
- **Forense / IOCs:** Hashes SHA-256 de artefatos maliciosos consultados via API do VirusTotal ou feeds (MISP, OpenCTI).
- **Git:** Identificação de commits (migrando de SHA-1 para SHA-256).

---

6. Senhas, Salting, Cracking e Autenticação Windows (`SAM`, `LM`, `NTLM`)

6.1 Armazenamento Seguro de Senhas e _Salt_

- **Problema sem** **Salt****:** Dois usuários com a mesma senha (`123456`) geram hashes idênticos (ex.: MD5 `e10adc3949ba59abbe56e057f20f883e`), permitindo quebra em massa via **Rainbow Tables**.
- **Password Salting:** Adição de valor **aleatório e único** (ou baseado em timestamp preciso, ex.: `14/07/2025 19:19:30`) antes do hash. O _salt_ não precisa ser secreto e é armazenado junto ao hash.
- **Algoritmos Recomendados (lentos /** **memory-hard****):**
    - **Argon2id (Recomendado — vencedor PHC 2015):** Configurável em tempo, memória e paralelismo.
    - **bcrypt:** Salt automático, _cost factor_ configurável (ex.: `rounds=12` = $2^{12} = 4096$ iterações), limite de 72 bytes.
    - **scrypt:** Resistente a ASICs (`hashlib.scrypt`).

```
import bcrypt
hash_gerado = bcrypt.hashpw(b"minha_senha", bcrypt.gensalt(rounds=12))
print(bcrypt.checkpw(b"minha_senha", hash_gerado))

# Argon2id (pip install argon2-cffi)
from argon2 import PasswordHasher
ph = PasswordHasher(time_cost=2, memory_cost=65536, parallelism=2)
h = ph.hash("minha_senha")
ph.verify(h, "minha_senha")
```

6.2 Autenticação Microsoft (`SAM`, `NTDS.dit`, `LM`, `NTLM`)

- **SAM (****Security Accounts Manager****):** Banco de dados local do Windows que armazena hashes dos usuários da máquina.
- **NTDS.dit:** Banco de dados do [[Active_Directory_e_Kerberos|Active Directory]] com hashes de domínio.
- **Protocolos de Hash:** **LM (****LAN Manager****)** (legado e frágil) e **NTLM (****NT LAN Manager****)**.

6.3 Ataques a Hashes e Ferramentas

- **Tipos:** _Dictionary Attack_ (`rockyou.txt` ~14M senhas, `SecLists`), _Brute Force_, _Rule-Based_, _Mask Attack_, _Hybrid_ e _Rainbow Tables_.

```
# Hashcat (GPU)
hashcat -m 0 -a 0 hash.txt rockyou.txt        # Dicionário MD5
hashcat -m 0 -a 3 hash.txt ?a?a?a?a?a?a       # Brute force 6 chars MD5

# John the Ripper (CPU)
john --format=raw-md5 hash.txt
john --wordlist=rockyou.txt hashes.txt
```

---

7. Gestão de Chaves, SSH e OpenPGP/GPG

- **Geração:** Sempre usar **CSPRNG** (nunca escolher chaves manualmente).
- **Armazenamento:** HSM, KMS ou cofres de segredos; **nunca** em código-fonte, contêineres, logs ou Git.
- **Rotação e Destruição:** Definir rotação por risco/política; considerar cópias em memória, swap e snapshots ao descartar.
- **SSH e GPG:**

```
# SSH Ed25519
ssh-keygen -t ed25519 -C "seu-email"

# GPG / OpenPGP
gpg --full-generate-key
gpg --encrypt --recipient destinatario@example.com arquivo.txt
gpg --output arquivo.txt --decrypt arquivo.txt.gpg
gpg --armor --detach-sign arquivo.txt
gpg --verify arquivo.txt.asc arquivo.txt
```

---

🔗 Notas e Laboratórios Relacionados

- [[Modulo_06_System_Hacking]]
- [[Modulo_18_Criptografia]]
- [[PKI_Certificados_SSL_TLS_e_IPSec]]
- [[Esteganografia_e_Privacidade_Digital]]
- [[Active_Directory_e_Kerberos]]
- [[Labs_MTIA_DC1_DC2_DC3_e_Tomcat]]