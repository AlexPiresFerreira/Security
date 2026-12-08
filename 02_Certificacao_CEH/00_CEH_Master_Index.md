---
tags:
  - ceh
  - certificacao
  - moc
  - ec-council
  - ethical-hacking
aliases:
  - CEH Master Index
  - Hub CEH v12/v13
  - Índice Oficial CEH
categoria: Hub de Certificação CEH
modulo_ceh: "Todos (01-20)"
fontes_mescladas:
  - "00_Index.md"
  - "05.1. Certificacoes-Recomendadas.md"
  - "Aula 1.md até Aula 11.md"
  - "010.6 - Fundamentos de Ethical Hacking.md"
data: 2026-12-08
---

# 🎯 CEH Master Index — Centro de Estudos da Certificação CEH

Este é o **centro único de estudos para o exame CEH (Certified Ethical Hacker — EC-Council)**. Todo o conhecimento teórico e técnico fica consolidado sem duplicidade em `03_Conhecimento/` e é referenciado aqui por `[[Wikilinks]]` e embeds `![[...]]`. Conteúdos exclusivos de Red Team avançado ou laboratório prático aprofundado permanecem em `03_Conhecimento/` e `04_Laboratorios_e_Praticas/`.

```mermaid
flowchart LR
    A["02_Certificacao_CEH<br />20 Módulos + Foco de Prova"] --&gt;|Embeds e Links| B["03_Conhecimento<br />Notas Atômicas Consolidadas"]
    B --&gt;|Referência Prática| C["04_Laboratorios_e_Praticas<br />Labs, MTIA, CTF e Setup"]
    A --&gt; D["Aprovação CEH<br />Portas, Ferramentas, Sinônimos e Defesas"]

````

## **📚 Mapa dos 20 Módulos do CEH**

|**Módulo**|**Tema Oficial CEH**|**Nota Guia do Módulo**|**Notas Base de Conhecimento**|
|---|---|---|---|
|**01**|Introduction to Ethical Hacking|[[Modulo_01_Introducao_ao_Ethical_Hacking]]|[[Triade_CIA_e_IAAA]], [[Risco_Vulnerabilidades_CWE_e_CVE]], [[Defesa_em_Profundidade_e_Compliance]], [[Frameworks_Seguranca_CIS_NIST_MITRE_KillChain]], [[Metodologias_Pentest_e_Ethical_Hacking]], [[Legislacao_e_Direito_Digital_Brasil]]|
|**02**|Footprinting and Reconnaissance|[[Modulo_02_Footprinting_e_Reconhecimento]]|[[OSINT_Footprinting_Google_Hacking_e_DNS]]|
|**03**|Scanning Networks|[[Modulo_03_Scanning_de_Redes]]|[[Port_Scanning_Nmap_e_NSE]]|
|**04**|Enumeration|[[Modulo_04_Enumeracao]]|[[Port_Scanning_Nmap_e_NSE]], [[Active_Directory_e_Kerberos]]|
|**05**|Vulnerability Analysis|[[Modulo_05_Analise_de_Vulnerabilidades]]|[[Risco_Vulnerabilidades_CWE_e_CVE]], [[Ferramentas_Ofensivas_Metasploit_Nuclei_e_Hydra]]|
|**06**|System Hacking|[[Modulo_06_System_Hacking]]|[[Fundamentos_Criptografia_e_Hashing]], [[Windows_Hardening_e_Analise_de_Logs]], [[Ferramentas_Ofensivas_Metasploit_Nuclei_e_Hydra]]|
|**07**|Malware Threats|[[Modulo_07_Malware_Threats]]|[[Linux_Bash_Scripting_e_Malwares]], [[Esteganografia_e_Privacidade_Digital]]|
|**08**|Sniffing|[[Modulo_08_Sniffing]]|[[Sniffing_Tcpdump_Netstat_e_Ataques_OSI]]|
|**09**|Social Engineering|[[Modulo_09_Social_Engineering]]|[[Firewalls_IDS_IPS_DoS_e_Engenharia_Social]]|
|**10**|Denial of Service|[[Modulo_10_Denial_of_Service]]|[[Firewalls_IDS_IPS_DoS_e_Engenharia_Social]], [[Sniffing_Tcpdump_Netstat_e_Ataques_OSI]]|
|**11**|Session Hijacking|[[Modulo_11_Session_Hijacking]]|[[URL_HTTP_Status_Codes_e_Session_Hijacking]]|
|**12**|Evading IDS, Firewalls, and Honeypots|[[Modulo_12_Evading_IDS_Firewalls_e_Honeypots]]|[[Firewalls_IDS_IPS_DoS_e_Engenharia_Social]], [[Port_Scanning_Nmap_e_NSE]]|
|**13**|Hacking Web Servers|[[Modulo_13_Hacking_Web_Servers]]|[[URL_HTTP_Status_Codes_e_Session_Hijacking]], [[OWASP_Top_10_e_Ataques_Web]]|
|**14**|Hacking Web Applications|[[Modulo_14_Hacking_Web_Applications]]|[[URL_HTTP_Status_Codes_e_Session_Hijacking]], [[OWASP_Top_10_e_Ataques_Web]]|
|**15**|Wireless Network Hacking|[[Modulo_15_Wireless_Network_Hacking]]|[[Seguranca_Wireless_WiFi]], [[Firewalls_IDS_IPS_DoS_e_Engenharia_Social]]|
|**16**|Hacking Mobile Platforms|[[Modulo_16_Hacking_Mobile_Platforms]]|[[Dispositivos_Moveis_IoT_e_OT]]|
|**17**|Hacking IoT and OT|[[Modulo_17_Hacking_IoT_e_OT]]|[[Dispositivos_Moveis_IoT_e_OT]]|
|**18**|Cryptography|[[Modulo_18_Criptografia]]|[[Fundamentos_Criptografia_e_Hashing]], [[PKI_Certificados_SSL_TLS_e_IPSec]], [[Esteganografia_e_Privacidade_Digital]]|
|**19**|Cloud Computing|[[Modulo_19_Cloud_Computing]]|[[Virtualizacao_Docker_e_Setup_Servicos]], [[Defesa_em_Profundidade_e_Compliance]]|
|**20**|Incident Handling and Response|[[Modulo_20_Threat_Hunting_e_Incident_Response]]|[[Windows_Hardening_e_Analise_de_Logs]], [[Frameworks_Seguranca_CIS_NIST_MITRE_KillChain]]|

> [!tip] Estratégia de Revisão para a Prova Priorize em cada módulo: (1) **portas padrão e protocolos** (TCP vs. UDP), (2) **flags e parâmetros de ferramentas** (Nmap, hping3, aircrack-ng, snort/wireshark), (3) **tipos de ataques e suas contramedidas específicas**, e (4) **diferença entre técnicas ativas e passivas**.

## **🔗 Notas e Laboratórios Relacionados**

- [[Metodologias_Pentest_e_Ethical_Hacking]]
- [[Labs_MTIA_DC1_DC2_DC3_e_Tomcat]]
- [[Labs_CTF_e_Plataformas_de_Treinamento]]