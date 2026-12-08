---
tags:
  - ceh
  - modulo-16
  - mobile
  - android
  - ios
  - mdm
aliases:
  - Módulo 16 CEH
  - Hacking Mobile Platforms
categoria: Certificação CEH
modulo_ceh: "16 - Hacking Mobile Platforms"
fontes_mescladas:
  - "010.4 - Defesa-em-Profundidade.md"
  - "Fundamentos-Cripto.md"
  - "Aula 10.md"
data: 2026-12-08
---

# Módulo 16 — Hacking Mobile Platforms

```mermaid
flowchart TD
    A[Plataforma Movel Android / iOS] --&gt; B[Riscos do Dispositivo<br />Rooting / Jailbreak, OS Desatualizado, Perda/Roubo]
    A --&gt; C[Riscos da Aplicacao<br />Armazenamento Inseguro, Comunicacao Sem TLS, Vazamento em Logs/Cache]
    A --&gt; D[Riscos da Rede e Permissao<br />Permissoes Excessivas, Wi-Fi Inseguro, Apps Sideloaded]
    B --&gt; E[Controles Corporativos<br />MDM / MAM / BYOD, Criptografia, Certificate Pinning]

````

## **Conteúdo Consolidado**

- **Plataformas Móveis, IoT e Sistemas Industriais:** ![[Dispositivos_Moveis_IoT_e_OT]]

> [!warning] Foco de Prova CEH

- **Android vs. iOS:** Ambos usam _sandboxing_ de aplicativos e modelos de permissões; o _rooting_ (Android) e o _jailbreaking_ (iOS) removem restrições do sistema e ampliam a superfície de ataque (permitindo acesso a áreas restritas e hooks em tempo de execução).
- **Vetor de Ataque em Apps e Dispositivos:** Aplicativos maliciosos ou de fontes não confiáveis (_sideloading_), armazenamento local sem criptografia, uso de HTTP em vez de HTTPS, _SSL/TLS pinning_ ausente ou contornado, vazamento de dados sensíveis em _backups_ ou _logs_ e redes Wi-Fi públicas inseguras.
- **BYOD vs. COPE / MDM:** Em cenários _BYOD (Bring Your Own Device)_, _MDM (Mobile Device Management)_ e _MAM (Mobile Application Management)_ ajudam a impor bloqueio de tela, criptografia de disco, instalação de políticas/patches e _remote wipe_ (preservando dados pessoais quando possível).
- **Contramedidas:** Manter SO e aplicativos atualizados, instalar apps apenas de lojas oficiais, aplicar _MDM/MAM_, usar criptografia em repouso e em trânsito (TLS), exigir autenticação biométrica/PIN forte e _remote wipe_.

## **🔗 Notas e Laboratórios Relacionados**

- [[00_CEH_Master_Index]]
- [[Modulo_15_Wireless_Network_Hacking]]
- [[Modulo_17_Hacking_IoT_e_OT]]
- [[Modulo_18_Criptografia]]