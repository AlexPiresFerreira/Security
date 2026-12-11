---
tags:
  - threat-hunting
  - incident-response
  - forensics
  - rfc-3227
  - mitre-attack
  - ioc
---

# 🛡️ Threat Hunting, Incident Response e Forense

## 1. Ciclo de Vida de Resposta a Incidentes (Incident Response)

1. **Preparation (Preparação):** Definição de políticas, playbooks, ferramentas de coleta, canais de comunicação e treinamento da equipe antes do incidente.
2. **Detection &amp; Analysis (Detecção e Análise):** Monitoramento de alertas (SIEM/EDR), triagem de eventos, correlação de logs e confirmação do incidente.
3. **Containment, Eradication &amp; Recovery (Contenção, Erradicação e Recuperação):**
   - **Contenção de Curto Prazo:** Isolamento imediato de hosts comprometidos ou bloqueio de contas/IPs para estancar o ataque.
   - **Contenção de Longo Prazo:** Aplicações temporárias de regras/segmentação enquanto se prepara a limpeza definitiva, preservando evidências.
   - **Erradicação:** Remoção de malware, backdoors, contas maliciosas e causa raiz.
   - **Recuperação:** Restauração de sistemas a partir de backups íntegros, aplicação de patches e retorno monitorado à produção.
4. **Lessons Learned (Lições Aprendidas):** Reunião pós-incidente para documentar a linha do tempo, corrigir lacunas nos controles e atualizar playbooks.

---

## 2. Threat Hunting

Diferente da detecção reativa baseada apenas em alertas, o **Threat Hunting** é uma busca **proativa e orientada a hipóteses** (*hypothesis-driven*) por ameaças que já tenham contornado as defesas tradicionais.

- **Baseado em TTPs:** Utiliza o framework **MITRE ATT&amp;CK** (Táticas, Técnicas e Procedimentos) para formular hipóteses sobre o comportamento do adversário na rede.
- **Uso de IOCs (*Indicators of Compromise*):** Busca por hashes maliciosos, IPs/domínios de C2, chaves de registro, processos anômalos e artefatos de persistência em endpoints e logs.

---

## 3. Forense Digital: Ordem de Volatilidade (RFC 3227) e Cadeia de Custódia

### Ordem de Volatilidade (RFC 3227)
Na coleta de evidências, os dados mais voláteis (que se perdem mais rápido ao desligar ou alterar o sistema) devem ser coletados **primeiro**:
1. Registradores e cache da CPU.
2. Tabela de roteamento, cache ARP, tabela de processos, estatísticas de kernel e **memória RAM**.
3. Sistemas de arquivos temporários.
4. Discos rígidos e mídias de armazenamento não volátil.
5. Logs remotos e dados de monitoramento de rede.
6. Configurações físicas e topologia.
7. Mídias de backup e arquivamento.

### Cadeia de Custódia (*Chain of Custody*)
Documentação cronológica rigorosa que registra **quem** coletou, **quando**, **onde** e **como** a evidência foi armazenada e transferida, garantindo integridade (via cálculo de hashes criptográficos) e admissibilidade legal/auditoria.

### Contramedidas
- Segmentação de rede, princípio do menor privilégio, monitoramento contínuo (SIEM/EDR), gestão de vulnerabilidades e testes regulares dos planos de resposta a incidentes.

---

## 🔗 Conexões
- [[Frameworks_Seguranca_CIS_NIST_MITRE_KillChain]]
- [[Windows_Hardening_e_Analise_de_Logs]]
- [[Sniffing_Tcpdump_Netstat_e_Ataques_OSI]]


