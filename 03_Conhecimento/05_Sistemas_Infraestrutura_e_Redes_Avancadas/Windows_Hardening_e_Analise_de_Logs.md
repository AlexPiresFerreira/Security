---
tags: [windows, hardening, powershell, logs, blue-team, apache, grep, awk]
origem: [Windows-Hardening.md, Analise-de-Logs.md]
---

# Windows Hardening e Análise de Logs

## Princípios de Windows Hardening
- Menor Privilégio (*Least Privilege*), Defesa em Profundidade (*Defense in Depth*), Seguro por Padrão (*Secure by Default*) e Minimização da Superfície de Ataque.

## Controles Essenciais no Windows
- **Atualizações:** Windows Update e **WSUS**.
- **Windows Defender &amp; Ransomware:**
  - `Get-MpComputerStatus`, `Update-MpSignature`, `Start-MpScan -ScanType FullScan`.
  - *Controlled Folder Access:* `Set-MpPreference -EnableControlledFolderAccess Enabled`.
- **Windows Firewall:**
  - `Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled True -DefaultInboundAction Block`
  - Criação de regras específicas com `New-NetFirewallRule`.
- **Contas e UAC:**
  - Desabilitar ou renomear a conta `Administrator` (`Disable-LocalUser` / `Rename-LocalUser`) e desabilitar a conta `Guest`.
  - Configurar UAC com `ConsentPromptBehaviorAdmin = 2`.
- **Desabilitar Serviços e Protocolos Inseguros:**
  - Serviços: `RemoteRegistry`, `RemoteAccess`, `WMPNetworkSvc`, `XblAuthManager`, `XblGameSave`, `XboxNetApiSvc`, `Fax`, `Browser`, `SSDPSRV`, `upnphost`.
  - **SMBv1:** `Disable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol`.
  - **LLMNR:** `EnableMulticast = 0`.
  - **NetBIOS:** `SetTcpipNetbios(2)`.
  - **WDigest / LM Hash / Token Filter:** `UseLogonCredential = 0`, `NoLMHash = 1`, `LocalAccountTokenFilterPolicy = 0`.

## Hardening Avançado, Auditoria e Frameworks
- **BitLocker:** `Enable-BitLocker -MountPoint "C:" -EncryptionMethod XtsAes256`.
- **AppLocker:** `New-AppLockerPolicy`.
- **Isolamento:** Credential Guard (`IsolatedUserMode`, `HypervisorPlatform`) e Windows Defender Application Guard.
- **Auditoria e PowerShell Logging:**
  - `auditpol /set /subcategory:"..." /success:enable /failure:enable`.
  - *PowerShell Script Block Logging:* registra scripts no canal `Microsoft-Windows-PowerShell/Operational` sob o **Event ID 4104**.
- **Baselines:** CIS Benchmarks / CIS-CAT (`.\CIS-CAT.bat -a -s -html`) e Microsoft Security Compliance Toolkit (Policy Analyzer, LGPO).

---

## Análise de Logs em Linha de Comando (Linux / Apache)
- **Comandos básicos:**
  - `wc -l/-w/-c`: contagem de linhas, palavras e bytes.
  - `head -n1/-n500` e `tail -n1/-f`: visualização de início/fim e monitoramento em tempo real.
  - `cut -d " " -f1`, `sort -u/-n/-r`, `uniq -c/-d/-u`.
  - `grep -E/-i/-v/-n/-c/-r/-C/-A/-B` para buscas com regex e contexto.
  - `awk`: manipulação por campos (`$0`, `$1..`, `NR`, `NF`, `FS`, `printf`).
- **Apache Common Log Format:** `IP - - [Timestamp] "Request" Status Bytes`.

### Detecção de Ataques em Logs Web (`access.log`)
- **SQL Injection:** `grep -i "union.*select\|' or '1'='1\|drop table" access.log`
- **XSS:** `grep -i "<script\|javascript:\|onerror=" access.log` 
- **Directory Traversal:** `grep -i "\.\./\|\.\.%2F" access.log`
- **Scanners (Nmap, Nikto, SQLMap, Burp, Acunetix):** `grep -i "nmap\|nikto\|sqlmap\|burp\|acunetix" access.log`
- **Brute Force (401/403 por IP):**
  `grep "401\|403" access.log | awk '{print $1}' | sort | uniq -c | sort -nr`
- **Enumeração anômala (404 em massa):**
  `awk '$9==404' access.log | awk '{print $1}' | sort | uniq -c | sort -nr`


