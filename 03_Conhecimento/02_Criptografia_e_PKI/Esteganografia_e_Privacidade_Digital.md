---
tags:
  - esteganografia
  - steganography
  - steganalysis
  - covert-channel
  - privacidade
  - forensics
  - ctf
aliases:
  - Esteganografia
  - Steganalysis
  - Canais Encobertos
  - Ferramentas de Privacidade Digital
categoria: Criptografia e PKI
modulo_ceh: "07 - Malware Threats / 18 - Cryptography"
fontes_mescladas:
  - "013.1 - Esteganografia.md"
  - "🖼️ Esteganografia.md"
  - "2.2. Ferramentas de Privacidade Digital.md"
  - "Aula 11.md"
data: 2026-12-08
---

# 🖼️ Esteganografia, Esteganálise e Privacidade Digital

Técnicas de ocultação de dados em mídias e protocolos (*covert channels*), detecção forense (*steganalysis*) e ferramentas de privacidade digital.

---

## 1. Conceito e Diferença para Criptografia

**Esteganografia** (do grego *steganos* = coberto + *graphia* = escrita) é a prática de **ocultar a própria existência** de uma informação dentro de um arquivo ou meio portador (*cover object*).

| Aspecto | Criptografia | Esteganografia |
| :--- | :--- | :--- |
| **Objetivo** | Tornar a mensagem **ilegível** | Tornar a mensagem **invisível** |
| **Detectável?** | Sim (sabe-se que há dado cifrado) | Não (aparenta ser arquivo comum) |
| **Boa prática** | **Criptografar + Esteganografar** (dupla proteção) | Não confundir com marca d'água digital (rastreio/direitos autorais) |

---

## 2. Tipos de Esteganografia

### 2.1 Imagens — Técnica LSB (*Least Significant Bit*)
Altera o bit menos significativo de cada canal RGB (`±1` na cor — imperceptível ao olho humano). Uma imagem `800×600` RGB suporta ~`180.000 bits` (~`22 KB`).
- **Exemplo:** Canal `10110101` (`181`) → `10110100` (`180`).
- **Regra Crítica:** Salvar sempre em formatos **sem perda** (**PNG** ou **BMP**). **JPEG** recomprime com perdas e destrói os LSBs.

**Implementação Didática LSB em Python (`pip install pillow numpy`):**
```python
from pathlib import Path
import numpy as np
from PIL import Image

def ocultar_texto(entrada, texto, saida):
    with Image.open(entrada) as im:
        pixels = np.array(im.convert("RGB").copy(), dtype=np.uint8)
    dados = texto.encode("utf-8")
    payload = len(dados).to_bytes(4, "big") + dados
    bits = np.unpackbits(np.frombuffer(payload, dtype=np.uint8))
    if len(bits) &gt; pixels.size:
        raise ValueError("Mensagem excede capacidade da imagem.")
    valores = pixels.reshape(-1)
    valores[:len(bits)] = (valores[:len(bits)] &amp; 0b11111110) | bits
    Image.fromarray(pixels, mode="RGB").save(saida, format="PNG")

def extrair_texto(caminho):
    with Image.open(caminho) as im:
        valores = np.array(im.convert("RGB"), dtype=np.uint8).reshape(-1)
    tamanho = int.from_bytes(np.packbits(valores[:32] &amp; 1).tobytes(), "big")
    bits_msg = valores[32 : 32 + tamanho * 8] &amp; 1
    return np.packbits(bits_msg).tobytes().decode("utf-8")

```

**Ferramentas para Imagens:**

* **Steghide** (JPEG, BMP, WAV, AU; usa AES-128) &amp; **Stegseek** (força bruta rápida em CTF):

```
steghide embed -cf imagem.jpg -ef mensagem.txt -p senha123
steghide extract -sf imagem.jpg -p senha123
steghide info imagem.jpg
stegseek imagem.jpg /usr/share/wordlists/rockyou.txt

```

* **Outguess:** `outguess -k "senha" -d msg.txt orig.jpg stego.jpg` | extrair: `outguess -k "senha" -r stego.jpg out.txt`
* **Stegosuite** / **OpenStego** (GUIs para PNG/BMP/GIF).

### 2.2 Áudio e Vídeo

* **Áudio:** *LSB* em WAV 16-bit, *Echo Hiding* (ecos imperceptíveis), *Phase Coding* (fase espectral) e *Spread Spectrum*.
  * Ferramentas: **DeepSound** (AES-256, Windows) e **Sonic Visualiser** (visualização de **espectrograma** — muito usado em CTFs para flags visuais em áudio).
* **Vídeo:** LSB em frames individuais, modificação de *motion vectors* (H.264/H.265). Ferramentas: **OpenPuff**, **StegoVideo**.

### 2.3 Texto e Documentos

* **Whitespace Steganography (SNOW):** `snow -C -m "segredo" -p "senha" arq.txt stego.txt` | `snow -C -p "senha" stego.txt`.
* **Unicode Homoglyphs:** Caracteres visualmente idênticos com *code points* distintos (`'a'` Latino `U+0061` vs. `'а'` Cirílico `U+0430`) — usado em phishing homoglítico.
* **Zero-Width Characters:** `U+200B`, `U+200C`, `U+FEFF` e **Spam Mimic** (`spammimic.com`).

### 2.4 Arquivos, Metadados e Sistemas de Arquivos

* **Concatenação:** `cat imagem.jpg arquivo.zip &gt; stego.jpg` e extração com `unzip stego.jpg`.
* **Slack Space:** Espaço não utilizado no final de clusters do disco (analisado por Autopsy/FTK).
* **NTFS Alternate Data Streams (ADS):**

```
echo "Mensagem secreta" &gt; arquivo.txt:hidden.txt
more &lt; arquivo.txt:hidden.txt
dir /r

```

```
Get-Item arquivo.txt -Stream *

```

* **Metadados (ExifTool):** Permite ocultar scripts/payloads em tags como `Comment` (ex.: injeção de Web Shell PHP em imagem, alterando o hash pelo efeito avalanche):

```
exiftool -a -G1 imagem.jpg
exiftool -Comment="mensagem oculta" imagem.jpg
exiftool "-Comment&lt;=simple-backdoor.php" imagem.jpg
exiftool -all= imagem.jpg  # Remove metadados (privacidade)

```

### 2.5 Rede (*Covert Channels*)

* **ICMP Tunneling (** **ptunnel** **):** Dados no payload de pacotes ICMP (`ptunnel -p proxy -lp 8000 -da dest -dp 80`).
* **DNS Tunneling (** **iodine** **,** **dnscat2** **):** `dnscat2 --secret=senha123 example.com`.
  * *Indicadores Blue Team:* Subdomínios muito longos (`&gt; 50 chars`), alto volume para o mesmo domínio, registros `TXT` em Base64 e TTL muito baixo.
* **HTTP/HTTPS:** Headers customizados, cookies, User-Agent e *timing channels*.

---

## 3\. Esteganálise (*Steganalysis*) e Workflow CTF

**Técnicas de Detecção:** *Chi-Square Attack* (distribuição anômala de LSBs), *Visual Attack* (`convert imagem.png -evaluate multiply 128 lsb_visual.png`), *RS Analysis* e análise de tamanho/estrutura.

**Checklist Rápido de Triagem (sempre trabalhar em cópia preservando o hash original):**

```
file challenge.*
sha256sum challenge.*
exiftool -a -G1 challenge.*
strings -o challenge.* | grep -i "flag\|ctf\|htb\|thm\|password\|secret"
binwalk -e challenge.*
zsteg -a challenge.png          # Específico para PNG/BMP (gem install zsteg)
steghide info challenge.jpg &amp;&amp; stegseek challenge.jpg /usr/share/wordlists/rockyou.txt
stegdetect challenge.jpg
java -jar StegExpose.jar /pasta/imagens/ 0.2

```

**Uso Real por Ameaças:** O grupo **APT32 (OceanLotus)** utilizou imagens PNG com dados de C2 ocultos via esteganografia em LSB; técnicas como *Stegosploit* ocultam *shellcode* em imagens para evasão de antivírus/DLP.

---

## 4\. Ferramentas de Privacidade Digital

| Categoria               | Ferramentas e Características                                                                                       |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **Buscadores Privados** | **DuckDuckGo** (não rastreia), **Startpage** (Google sem rastreamento), **Qwant** (foco europeu em privacidade)     |
| **Mensagens Seguras**   | **Signal** (E2E, open source), **Wire** (corporativo), **Telegram** (E2E apenas em chats secretos)                  |
| **Navegadores**         | **Tor Browser** (anonimato via rede Tor), **Brave** (bloqueia rastreadores), **Firefox** (open source configurável) |
| **VPNs**                | **NordVPN**, **ExpressVPN** (política *no-logs*)                                                                    |
| **E-mail Seguro**       | **ProtonMail** (criptografado, sediado na Suíça)                                                                    |
| **Senhas &amp; Pagamentos** | **My Passwords** (gerenciador mobile), **Bitcoin** (criptomoeda pseudoanônima)                                      |

---

## 🔗 Notas e Laboratórios Relacionados

* [[Modulo\_07\_Malware\_Threats]]
* [[Modulo\_18\_Criptografia]]
* [[Fundamentos\_Criptografia\_e\_Hashing]]
* [[Linux\_Bash\_Scripting\_e\_Malwares]]
* [[Labs\_MTIA\_DC1\_DC2\_DC3\_e\_Tomcat]]
* [[Labs\_CTF\_e\_Plataformas\_de\_Treinamento]]