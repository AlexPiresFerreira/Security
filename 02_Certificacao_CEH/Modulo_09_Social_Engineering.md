---
tags:
  - ceh
  - modulo-09
  - social-engineering
  - phishing
  - pretexting
aliases:
  - Módulo 09 CEH
  - Social Engineering
categoria: Certificação CEH
modulo_ceh: "09 - Social Engineering"
fontes_mescladas:
  - "🎭 Adversários e Atores de Ameaças.md"
  - "Tipos-de-Ataques.md"
  - "Ferramentas - Rede Social.md"
  - "Aula 6.md"
data: 2026-12-08
---

# Módulo 09 — Social Engineering

```mermaid
flowchart LR
    A[Pesquisa e OSINT sobre o Alvo<br />Perfis, cargos, parceiros, urgencia] --&gt; B[Construcao de Pretexto / Confianca<br />Autoridade, Urgencia, Escassez, Reciprocidade]
    B --&gt; C[Abordagem<br />Phishing, Spear Phishing, Vishing, Smishing, Presencial]
    C --&gt; D[Acao da Vitima<br />Credenciais, Clique, Malware, Acesso Fisico]

````

## **Conteúdo Consolidado**

- **Vetores de Ataque e Engenharia Humana:** ![[Firewalls_IDS_IPS_DoS_e_Engenharia_Social]]

> [!warning] Foco de Prova CEH

- **Principais Modalidades:**
    - **Phishing:** Mensagens falsas enviadas em massa; **Spear Phishing** é direcionado a indivíduo/organização específica; **Whaling** mira executivos de alto escalão (_C-level_).
    - **Vishing:** Engenharia social por voz/telefone; **Smishing:** via SMS.
    - **Pretexting:** Criação de um cenário/identidade falsa (_pretexto_) para obter informações ou acesso.
    - **Baiting / Quid Pro Quo:** Oferecer isca (USB infectado, download atrativo) ou troca falsa ("suporte técnico" em troca de credenciais/ação).
    - **Tailgating / Piggybacking:** Entrar em área restrita seguindo alguém autorizado (_tailgating_ sem consentimento explícito; _piggybacking_ com permissão/conhecimento da pessoa).
- **Gatilhos Psicológicos:** Autoridade, urgência, medo, curiosidade, reciprocidade e escassez.
- **Contramedidas:** Programas contínuos de _Security Awareness_ e simulações de phishing, verificação fora de banda (_out-of-band_) para solicitações sensíveis/financeiras, MFA resistente a phishing (_FIDO2/WebAuthn_), crachás/catracas e políticas claras.

## **🔗 Notas e Laboratórios Relacionados**

- [[00_CEH_Master_Index]]
- [[Modulo_02_Footprinting_e_Reconhecimento]]
- [[Modulo_07_Malware_Threats]]
- [[Modulo_11_Session_Hijacking]]