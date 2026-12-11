---
tags: [active-directory, kerberos, windows, ldap, ntlm, red-team, blue-team]
origem: [Active-Directory.md]
---

# Active Directory e Kerberos

## Estrutura Lógica e Física
- **Hierarquia lógica:** Floresta (*Forest*) → Domínio (*Domain*) → Unidade Organizacional (*OU* — contendo *Users*, *Computers*, *Groups*) → Objetos.
- **Estrutura física:** *Sites* e Controladores de Domínio (*Domain Controllers* / DCs), que armazenam o banco de dados `NTDS.dit`.

## Administração via PowerShell (AD DS)
- **Instalação e promoção:**
  - `Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools`
  - `Install-ADDSForest`
- **Usuários:** `New-ADUser`, `Get-ADUser`, `Set-ADUser`, `Disable-ADAccount`, `Remove-ADUser`.
- **Grupos (Security / Distribution; escopos Domain Local, Global, Universal):** `New-ADGroup`, `Add-ADGroupMember`.
- **Computadores e OUs:** `Get-ADComputer`, `New-ADOrganizationalUnit`, `Move-ADObject`.

## Group Policy Objects (GPOs)
- **Comandos principais:** `New-GPO`, `New-GPLink`, `Get-GPO -All`, `Backup-GPO`, `Restore-GPO`.
- **Exemplos de políticas recomendadas:**
  - *Password Policy:* mínimo de 14 caracteres, complexidade habilitada, expiração em 90 dias, histórico de 24 senhas.
  - *Account Lockout:* bloqueio após 5 tentativas inválidas por 30 minutos.
  - *Windows Defender Firewall:* habilitado nos perfis Domain, Private e Public.
  - *AppLocker:* controle de execução de aplicações.

## Protocolos de Autenticação e Diretório
- **Kerberos (88/TCP e 88/UDP):**
  - Autenticação baseada em tickets: o *KDC* emite o *TGT* (criptografado com o hash da conta `krbtgt`), que é usado para solicitar o *TGS* de acesso a serviços.
  - Comandos úteis: `klist`, `klist purge`, `kinit`.
- **LDAP / Global Catalog:**
  - LDAP (`389/TCP`), LDAPS (`636/TCP`), Global Catalog (`3268/TCP` e `3269/TCP`).
- **NTLM:** Protocolo legado vulnerável a *Pass-the-Hash* e *NTLM Relay*.

## Segurança e Hardening de AD
- **Protected Users Group:** Bloqueia NTLM, criptografia DES/RC4, cache de credenciais e delegação via CredSSP.
- **Credential Guard:** Isolamento de segredos LSASS (`LsaCfgFlags = 1`).
- **LAPS:** Gerenciamento automático de senhas de administrador local (`Update-AdmPwdADSchema`, `Set-AdmPwdComputerSelfPermission`, `Get-AdmPwdPassword`).
- **Tiering Model:**
  - **Tier 0:** DCs, Domain Admins, PAWs (*Privileged Access Workstations*).
  - **Tier 1:** Servidores de aplicação e dados.
  - **Tier 2:** Estações de trabalho (*Workstations*).

## Event IDs Críticos no AD
| Event ID | Descrição |
| :--- | :--- |
| `4624` / `4625` | Logon bem-sucedido / Falha de logon |
| `4720` / `4722` | Usuário criado / Usuário habilitado |
| `4723` / `4724` | Alteração de senha / Redefinição de senha |
| `4728` / `4732` / `4756` | Membro adicionado a grupo de segurança Global / Local / Universal |

## Principais Ataques e Ferramentas de Enumeração
- **Pass-the-Hash (PtH):** Uso direto do hash NTLM (`mimikatz # sekurlsa::pth`).
- **Kerberoasting:** Solicitação de TGS para contas com SPN e quebra offline (`.\Rubeus.exe kerberoast /outfile:hashes.txt`). Gera **Event ID 4769**. Mitigação: senhas com 25+ caracteres, MSA ou gMSA.
- **AS-REP Roasting:** Exploração de contas sem pré-autenticação Kerberos (`.\Rubeus.exe asreproast`).
- **Golden Ticket:** Criação de TGT forjado com o hash `krbtgt` (`kerberos::golden`). Gera **Event ID 4768**. Mitigação: rotacionar a conta `krbtgt` duas vezes.
- **DCSync:** Simulação de replicação de DC para extrair hashes (`lsadump::dcsync`). Gera **Event ID 4662**.
- **Zerologon (CVE-2020-1472):** Mitigada pelo patch **KB4571723**.
- **Enumeração:**
  - **BloodHound:** Coleta com `SharpHound.exe -c All` e análise em grafo no Neo4j.
  - **PowerView:** `Get-DomainUser`, `Find-DomainShare`, `Get-DomainGPPPassword`.
  - **ADRecon:** `.\ADRecon.ps1`.


