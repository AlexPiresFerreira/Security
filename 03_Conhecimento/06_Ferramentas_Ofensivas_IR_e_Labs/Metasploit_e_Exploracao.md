---
tags:
  - metasploit
  - exploracao
  - pos-exploracao
  - password-cracking
  - hydra
  - privesc
---

# ⚔️ Metasploit, Pós-Exploração e Quebra de Senhas

## 1. Metasploit Framework (`msfconsole`)

Desenvolvido pela **Rapid7**, é o principal framework para desenvolvimento e execução de exploits, pós-exploração e automação de testes de intrusão.

### Arquitetura e Banco de Dados
- **Inicialização do banco (PostgreSQL):** `systemctl start postgresql` e `msfdb init` para armazenar hosts, serviços, vulnerabilidades e credenciais coletadas.
- **Varredura integrada:** `db_nmap -sV -sC <alvo>` importa resultados diretamente para o workspace do Metasploit.

- **Automação com Resource Scripts (`.rc`):** Arquivos com sequências de comandos executados via `msfconsole -r script.rc`.

### Tipos de Módulos
| Tipo          | Função                                     | Exemplos                                                                                               |
| :------------ | :----------------------------------------- | :----------------------------------------------------------------------------------------------------- |
| **exploit**   | Explora vulnerabilidades para obter acesso | `exploit/windows/smb/ms17_010_eternalblue`, `wp_content_injection`, `joomla_com_content_history_sqli`  |
| **payload**   | Código executado no alvo após a exploração | `windows/meterpreter/reverse_tcp`, `linux/x86/meterpreter/reverse_tcp`                                 |
| **auxiliary** | Scanners, fuzzers, sniffers e enumeradores | `arp_sweep`, `dhcp_discover`, `portscan/tcp`, `smb_version`, `ssh_version`, `http_version`, `psnuffle` |
| **post**      | Pós-exploração, coleta e persistência      | `post/windows/manage/persistence`, `hashdump`                                                          |
| **encoder**   | Ofuscação de payloads contra assinaturas   | `x86/shikata_ga_nai`                                                                                   |
| **nop**       | Instruções *No-Operation* para alinhamento | —                                                                                                      |

### Geração de Payloads com `msfvenom`
- Criação de executáveis e payloads standalone para Windows, Linux, PHP, Python e outros ambientes fora do `msfconsole`.

---

## 2. Meterpreter, Pós-Exploração e Pivoting

Após obter uma sessão **Meterpreter** (como no fluxo de laboratório explorando `ms17_010_eternalblue` ou `wp_content_injection`):
- **Reconhecimento local:** `sysinfo` (sistema e arquitetura), `getuid` (usuário atual).
- **Extração de credenciais (Windows):**
  - `hashdump`: extrai hashes da base SAM.
  - `load kiwi` / `creds_all`: coleta credenciais em memória (Mimikatz integrado).
- **Coleta em aplicações web:** Leitura de arquivos de configuração (ex.: `wp-config.php` no WordPress).
- **Persistência:** Módulos como `post/windows/manage/persistence` no Windows e técnicas equivalentes no Linux.
- **Pivoting (Movimentação Lateral):**
  - `autoroute`: cria rotas pela sessão comprometida para alcançar sub-redes internas isoladas.
  - `portfwd`: encaminha portas locais para serviços internos da rede comprometida.

### Estrutura de Relatório de Pentest (Metasploit)
Um relatório profissional deve conter: Sumário Executivo, Escopo e Metodologia, Descobertas (classificadas por criticidade), Evidências Técnicas e Recomendações de Remediação.

---

## 3. Escalação de Privilégios (Linux) e Password Cracking

### Escalação via SUID e `sudo`
- **Busca por binários SUID:** `find / -user root -perm -4000 2&gt;/dev/null` (ou `-6000` para SUID/SGID).
- **GTFOBins:** Consulta de binários legítimos com permissões elevadas (ex.: `find -exec /bin/sh \;`, `sudo git -p help` seguido de `!/bin/bash`).
- **Escape de Restricted Shell (`rbash`):** Uso de editores como `vi` para invocar `/bin/sh` ou `/bin/bash` e redefinir `$PATH`.

### Quebra de Senhas (Online vs. Offline)
| Categoria | Técnica / Ferramenta | Aplicação |
| :--- | :--- | :--- |
| **Online Ativo (Web)** | **Hydra** (`POST`/`GET`) | Requer inspecionar `method`, `form action`, nomes dos campos (`input name`) e mensagem de erro de login. |
| **Online Ativo (CMS)** | **WPScan** + **CeWL** | Enumeração (`-e vp,vt,tt,cb,dbe,u,m`) e ataque de dicionário com wordlist gerada do próprio site. |
| **Password Spraying** | **CrackMapExec** (SMB) | Testa 1 senha comum contra vários usuários para evitar *account lockout*. |
| **Offline (CPU)** | **John the Ripper** | `unshadow` (`/etc/passwd` + `/etc/shadow`) e `--format=NT` para hashes Windows com `rockyou.txt`. |
| **Offline (GPU)** | **Hashcat** | `hashcat -m <id> -a 0 hash.txt rockyou.txt` (ou `-w 4 --opencl-device-type 1,2 --force`). |

| **Pré-computado** | **Rainbow Tables** | Comparação direta contra tabelas de hashes pré-calculados. |

---

## 🔗 Conexões
- [[Nuclei_e_Bases_de_Vulnerabilidades]]
- [[Labs_CTF_Metodologia_e_Setup]]
- [[Active_Directory_e_Kerberos]]
- [[Linux_Bash_Scripting_e_Malwares]]
