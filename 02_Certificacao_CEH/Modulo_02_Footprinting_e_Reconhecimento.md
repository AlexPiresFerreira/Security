---
tags:
  - ceh
  - modulo-02
  - footprinting
  - reconnaissance
  - osint
  - dns
aliases:
  - Módulo 02 CEH
  - Footprinting and Reconnaissance
categoria: Certificação CEH
modulo_ceh: "02 - Footprinting and Reconnaissance"
fontes_mescladas:
  - "OSINT-Fundamentos.md"
  - "Google Hacking.md"
  - "Ferramentas - Rede Social.md"
  - "100.1. DNS.md"
  - "Aula 2.md"
data: 2026-12-08
---

# Módulo 02 — Footprinting and Reconnaissance

```mermaid
flowchart LR
    A[OSINT e Buscas Web<br />Google Dorks / Redes Sociais] --&gt; B[Footprinting de Dominio e DNS<br />WHOIS, A, AAAA, MX, NS, TXT, PTR, AXFR]
    B --&gt; C[Footprinting de Rede e Email<br />Blocos IP, ASN, Cabecalhos de E-mail]
    C --&gt; D[Mapeamento da Superficie de Ataque<br />Subdominios, Tecnologias e Exposicoes]

````

## **Conteúdo Consolidado**

- **Coleta Passiva, Dorks, Redes Sociais e DNS:** ![[OSINT_Footprinting_Google_Hacking_e_DNS]]

> [!warning] Foco de Prova CEH

- **Passivo vs. Ativo:** _Passive Footprinting_ coleta dados sem interação direta com a infraestrutura do alvo (WHOIS, registros DNS públicos, _Google Hacking/Dorks_, vazamentos/CT logs); _Active Footprinting_ envolve contato direto ou sondagem ativa.
- **Registros DNS Essenciais:** `A` (IPv4), `AAAA` (IPv6), `NS` (_Name Server_), `MX` (_Mail Exchange_ — prioridade menor indica maior preferência), `PTR` (resolução reversa IP -> nome), `TXT`/`SPF`/`DMARC` (políticas e verificações), `SOA` (_Start of Authority_) e `AXFR` (_Zone Transfer_ — transferência completa de zona, perigosa se aberta).
- **Ferramentas e Técnicas:** `whois`, `nslookup`, `dig`, _Google Advanced Operators_ (`site:`, `filetype:`, `inurl:`, `intitle:`, `cache:`), _Shodan/Censys_ e análise de _email headers_ (`Received`, `Return-Path`, IP de origem).
- **Contramedidas:** Restringir _DNS Zone Transfer (AXFR)_ apenas a servidores secundários autorizados, usar _Split-Horizon DNS_, minimizar exposição de metadados/banners públicos e monitorar menções/vazamentos de credenciais.

## **🔗 Notas e Laboratórios Relacionados**

- [[00_CEH_Master_Index]]
- [[Modulo_03_Scanning_de_Redes]]
- [[Modulo_04_Enumeracao]]