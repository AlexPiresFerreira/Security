---
tags:
  - 802-1x
  - nac
  - radius
  - eap
  - freeradius
  - network-security
aliases:
  - 802.1X
  - Port-Based Network Access Control
  - EAP-TLS e PEAP
  - FreeRADIUS
categoria: Redes e Enumeração
modulo_ceh: "15 - Hacking Wireless Networks / Defesa em Profundidade"
fontes_mescladas:
  - "802.1x.md"
data: 2026-12-08
---

# 🔐 Controle de Acesso à Rede: IEEE 802.1X, EAP e RADIUS

Padrão IEEE **802.1X** (*Port-Based Network Access Control*) para autenticação prévia de dispositivos e usuários em redes cabeadas, Wi-Fi corporativo (WPA2/WPA3-Enterprise) e VPNs.

---

## 1. Arquitetura de 3 Componentes e Fluxo

```mermaid
flowchart LR
    S["1. Supplicant (Cliente)<br />Windows, Linux (wpa_supplicant), macOS"] &lt;-- "EAP" --&gt; A["2. Authenticator<br />Switch gerenciado, Access Point, VPN Gateway"]
    A &lt;-- "RADIUS (UDP 1812/1813)" --&gt; AS["3. Authentication Server<br />FreeRADIUS, Microsoft NPS, Cisco ISE, ClearPass"]

```

**Fluxo Passo a Passo:**

1. *Supplicant* conecta à porta (estado inicial: **não autorizado**).
2. *Authenticator* envia `EAP-Request/Identity` → *Supplicant* responde com `EAP-Response/Identity`.
3. *Authenticator* encapsula o EAP em `RADIUS Access-Request` para o *Authentication Server*.
4. Servidor valida credenciais (AD/LDAP/banco) e responde:
  * `RADIUS Access-Accept` (pode atribuir **VLAN**, **ACL**, limite de banda) → porta passa para **autorizado**.
  * `RADIUS Access-Reject` → porta permanece **bloqueada** (ou vai para VLAN de quarentena/convidados).

---

## 2\. Comparação de Métodos EAP (*Extensible Authentication Protocol*)

| Método                             | Segurança | Cert. Cliente | Cert. Servidor | Complexidade | Observações                                                                        |
| ---------------------------------- | --------- | ------------- | -------------- | ------------ | ---------------------------------------------------------------------------------- |
| **EAP-TLS**                        | ⭐⭐⭐⭐⭐     | ✅ Sim         | ✅ Sim          | Alta         | Autenticação mútua via PKI; não transmite senhas; resistente a MITM                |
| **PEAP** (`PEAP-MSCHAPv2` / `GTC`) | ⭐⭐⭐⭐      | ❌ (Senha)     | ✅ Sim          | Média        | Túnel TLS protege senha; suporte nativo Windows; padrão corporativo comum          |
| **EAP-TTLS**                       | ⭐⭐⭐⭐      | ❌ (Senha)     | ✅ Sim          | Média        | Similar ao PEAP; suporta PAP/CHAP/MS-CHAPv2 internos; comum em Linux/universidades |
| **EAP-FAST**                       | ⭐⭐⭐       | ❌ (PAC)       | ❌ Não          | Baixa        | Proprietário Cisco; usa *Protected Access Credential*                              |
| **EAP-MD5**                        | ⭐         | ❌ Não         | ❌ Não          | Baixa        | ❌ **Inseguro — não usar**                                                          |

---

## 3\. Configuração Prática

### 3.1 FreeRADIUS (Ubuntu/Debian)

```
sudo apt update &amp;&amp; sudo apt install freeradius freeradius-utils

```

* `/etc/freeradius/3.0/clients.conf`:

```
client switch01 {
    ipaddr = 192.168.1.10
    secret = Senha_Secreta_Switch123!
    shortname = switch01
}

```

* `/etc/freeradius/3.0/users` (atribuição dinâmica de VLAN):

```
maria.santos Cleartext-Password := "Senha@456"
    Tunnel-Type = VLAN,
    Tunnel-Medium-Type = IEEE-802,
    Tunnel-Private-Group-Id = "10"

```

* Integração AD (`/etc/freeradius/3.0/mods-enabled/ldap`): configurar `server`, `identity`, `base_dn` e `filter = "(sAMAccountName=%{%{Stripped-User-Name}:-%{User-Name}})"`.
* **Testes e Execução:**

```
sudo freeradius -X                              # Modo debug
sudo systemctl enable --now freeradius          # Produção
radtest joao.silva Senha@123 localhost 0 testing123

```

### 3.2 Switch Cisco (IOS)

```
aaa new-model
radius server RADIUS01
 address ipv4 192.168.1.100 auth-port 1812 acct-port 1813
 key Senha_Secreta_Switch123!
aaa authentication dot1x default group radius
dot1x system-auth-control

interface GigabitEthernet0/1
 switchport mode access
 switchport access vlan 10
 authentication port-control auto
 authentication host-mode single-host
 authentication periodic
 authentication timer reauthenticate 3600
 authentication event fail action authorize vlan 99
 mab
 authentication order dot1x mab

```

* Verificação: `show dot1x all`, `show authentication sessions interface Gi0/1`, `test aaa group radius server 192.168.1.100 username teste password teste123 legacy`.

### 3.3 Supplicant (Windows e Linux)

* **Windows (cabeada):** Habilitar serviço `dot3svc` (`Wired AutoConfig`) e aplicar perfil XML via `netsh lan add profile filename="C:\802.1x-profile.xml" interface="Ethernet"`.
* **Linux (** **wpa\_supplicant.conf** **):**

```
network={
    ssid="Empresa-Segura"
    key_mgmt=WPA-EAP
    eap=PEAP
    identity="joao.silva@empresa.local"
    password="Senha@123"
    phase2="auth=MSCHAPV2"
    ca_cert="/etc/ssl/certs/empresa-ca.pem"
}

```

```
sudo wpa_supplicant -B -i wlan0 -c /etc/wpa_supplicant/wpa_supplicant.conf
sudo wpa_supplicant -B -i eth0 -c /etc/wpa_supplicant/wpa_supplicant.conf -D wired  # Cabeada

```

---

## 4\. Boas Práticas e Troubleshooting

* Usar **EAP-TLS** ou **PEAP-MSCHAPv2** com validação obrigatória do certificado do servidor RADIUS (CN e CA).
* Segmentação dinâmica: Corporativo (`VLAN 10`), Convidados (`VLAN 99`), Quarentena (`VLAN 999`), reautenticação periódica (1h) e monitoramento em `/var/log/freeradius/radius.log` \+ teste de porta UDP `1812` (`nc -zv 192.168.1.100 1812`).

---

## 🔗 Notas e Laboratórios Relacionados

* [[Modulo\_15\_Wireless\_Network\_Hacking]]
* [[Defesa\_em\_Profundidade\_e\_Compliance]]
* [[Active\_Directory\_e\_Kerberos]]
* [[PKI\_Certificados\_SSL\_TLS\_e\_IPSec]]