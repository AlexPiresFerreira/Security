---
tags:
  - osint
  - footprinting
  - reconnaissance
  - google-dorking
  - dns
  - redes-sociais
aliases:
  - OSINT
  - Footprinting Passivo e Ativo
  - Google Hacking
  - Google Dorks
  - DNS Seguro Cloudflare
categoria: Redes e Enumeração
modulo_ceh: "02 - Footprinting and Reconnaissance"
fontes_mescladas:
  - "OSINT-Fundamentos.md"
  - "Google Hacking.md"
  - "Ferramentas - Rede Social.md"
  - "100.1. DNS.md"
data: 2026-12-08
---

# 🔍 OSINT, Google Hacking, Redes Sociais e DNS Seguro

Consolidação de técnicas de **OSINT** (*Open Source Intelligence*), **Footprinting**, operadores avançados de **Google Dorking**, ferramentas de investigação em **redes sociais** e configuração de **DNS Seguro**.

---

## 1. OSINT e Footprinting

**OSINT** é a coleta e análise de informações obtidas de **fontes públicas e acessíveis** (sites, redes sociais, fóruns, registros públicos, documentos PDF/DOCX/XLSX, metadados EXIF de imagens) para gerar inteligência **sem interação direta** com o alvo.

### 1.1 Footprinting Passivo vs. Ativo

| Tipo | Características | Técnicas | Prós / Contras |
| :--- | :--- | :--- | :--- |
| **Passivo** | Sem interação direta com o alvo | Redes sociais, WHOIS, Google Dorking, DNS público, vazamentos de dados | Não detectável, sem risco de bloqueio, legal (fontes públicas) |
| **Ativo** | Interação direta com o alvo | Port scanning (Nmap), Ping sweep, Traceroute, Banner grabbing, DNS zone transfer | Detectável, gera alertas, exige autorização formal |

---

## 2. Ferramentas OSINT Gerais e de Domínios

- **Maltego** (`maltego.com`): GUI para mapeamento de redes e relacionamentos (Pessoa → E-mails, Domínio → IPs, IP → Geolocalização, E-mail → Redes sociais).
- **SpiderFoot** (`github.com/smicallef/spiderfoot`): Automação de coleta OSINT (IPs, domínios, e-mails) via interface web (`http://localhost:5001`).
```bash
  # Docker ou instalação manual
  docker run -p 5001:5001 spiderfoot/spiderfoot
  python3 sf.py -l 127.0.0.1:5001

```

- **Recon-ng** (`github.com/lanmaster53/recon-ng`): Framework modular CLI para reconhecimento.

```
./recon-ng
# Dentro do recon-ng:
marketplace search
marketplace install all
workspaces create exemplo
db insert domains
modules load recon/domains-hosts/google_site_web
run

```

- **WHOIS:** Consulta de proprietário do domínio, datas de registro/expiração, servidores DNS e e-mail de contato (`whois exemplo.com`).
- **Sherlock** (`github.com/sherlock-project/sherlock`): Busca de nomes de usuário em múltiplas redes sociais (`python3 sherlock usuario_alvo --output resultado.txt`).
- **Metagoofil** (`github.com/laramies/metagoofil`): Extração de metadados de documentos públicos (nomes de usuários, caminhos de diretórios, softwares e versões).

```
python3 metagoofil.py -d exemplo.com -t pdf,doc,xls -l 100 -o resultados

```

- **Social-Searcher** (`social-searcher.com`): Busca por posts públicos em redes sociais.

---

## **3. Google Hacking (Google Dorking)**

Uso de operadores avançados do Google para localizar arquivos sensíveis, diretórios expostos e painéis administrativos. Base de referência: **Google Hacking Database (GHDB)** (`exploit-db.com/google-hacking-database`).

### **3.1 Operadores Principais**

|Operador|Uso|
|---|---|
|`site:`|Restringe a busca a um domínio ou site específico|
|`filetype:` / `ext:`|Procura um tipo/extensão específico de arquivo (`pdf`, `sql`, `conf`, `log`)|
|`intitle:` / `allintitle:`|Busca termos no título da página|
|`inurl:` / `allinurl:`|Busca termos no endereço da URL|
|`intext:` / `allintext:`|Busca termos no conteúdo da página|
|`"index of/"`|Encontra diretórios expostos (`intitle:"index of" "parent directory"`)|
|`cache:`|Mostra versão em cache no Google|
|`related:`|Mostra sites relacionados a um domínio|
|`info:`|Informações sobre um site específico|
|`"` / `+` / `-`|Termo exato / incluir termo / excluir termo|
|`AROUND(n)`|Termos próximos entre si com distância de até `n` palavras|

[exploit-db.com/google-hacking-database](https://www.exploit-db.com/google-hacking-database)

### **3.2 Exemplos Práticos**

```
site:exemplo.com ext:sql
inurl:admin site:exemplo.com
intitle:"Network Camera" inurl:view.shtml
filetype:conf inurl:firewall
ext:sql | ext:txt | ext:log "confidencial" site:exemplo.com

```

---

## **4. Ferramentas OSINT para Redes Sociais**

|Plataforma|Ferramentas e Referências Principais|
|---|---|
|**Twitter / X**|`site:twitter.com palavra`, Advanced Search (`twitter.com/search-advanced`), **TweetBeaver**, **Foller.me**, **SocialBearing**, **Mentionmapp**, **Twitonomy**, **Twingulate**, **SnapBird**, **DoesFollow**, **Treeverse**, **Spoonbill**, **OneMillionTweetMap**, **TWDown**, IntelTechniques Twitter|
|**Facebook**|Mobile View (`m.facebook.com`), **Lookup-ID** (URL/usuário → ID numérico), **PeopleFinder**, **SearchIsBack**, **UK OSINT**, **Sowdust** (`github.com/sowdust/graph-search`), FB Expand, TubeNinja, IntelTechniques Facebook|
|**Instagram**|**Yooying**, **Social Searcher**, **Tagboard**, **HypeAuditor** (análise de seguidores/fakes), **Mulpix** (localização/hashtags), **UserSearch.org**, **InstaSave**, **4K Stogram**, **InstaDP**, **StoriesIG**, **Picodash**, **Pictame**, IntelTechniques Instagram|
|**Reddit**|`site:reddit.com palavra`, `reddit.com/search?q=keyword`, `reddit.com/user/username`, **Pushshift** (histórico via API), **Web Archive**, IntelTechniques Communities|
|**TikTok**|**OSINT Combine Quick Search** (`osintcombine.com/tiktok-quick-search`), **TikTokAPI**, **SaveFrom**, **AirMore**|
|**Snapchat**|**Lensesnap**, **Snapdex**, **Sovi** (`sovi.app` — busca por localização)|

---

## **5. DNS Seguro (Cloudflare `1.1.1.1`)**

Conforme documentação oficial da Cloudflare (`developers.cloudflare.com/1.1.1.1/ip-addresses/`):

|Perfil|IPv4|IPv6|
|---|---|---|
|**Sem filtragem (Padrão)**|`1.1.1.1`, `1.0.0.1`|`2606:4700:4700::1111`, `2606:4700:4700::1001`|
|**Bloqueio de malware** (`1.1.1.1 for Families`)|`1.1.1.2`, `1.0.0.2`|`2606:4700:4700::1112`, `2606:4700:4700::1002`|
|**Bloqueio de malware + conteúdo adulto**|`1.1.1.3`, `1.0.0.3`|`2606:4700:4700::1113`, `2606:4700:4700::1003`|

---

## **🔗 Notas e Laboratórios Relacionados**

- [[Modulo_02_Footprinting_e_Reconhecimento]]
- [[Port_Scanning_e_Hping3]]
- [[Nmap_e_NSE_Scripting_Engine]]
- [[Metodologias_Pentest_e_Ethical_Hacking]]