---
tags:
  - ceh
  - modulo-11
  - session-hijacking
  - cookies
  - web
aliases:
  - Módulo 11 CEH
  - Session Hijacking
categoria: Certificação CEH
modulo_ceh: "11 - Session Hijacking"
fontes_mescladas:
  - "URL.md"
  - "HTTP-Status-Codes.md"
  - "012.5 - OWASP-Top-10.md"
  - "Aula 7 e 8.md"
data: 2026-12-08
---

# Módulo 11 — Session Hijacking

```mermaid
flowchart LR
    A[Autenticacao Legitima] --&gt; B[Emissao de Session ID / Token<br />Cookie ou Parametro]
    B --&gt; C[Captura ou Predicao do Token<br />Sniffing, XSS, Session Fixation, Predicao]
    C --&gt; D[Sequestro da Sessao<br />Acesso Como Usuario Autenticado]

````

## **Conteúdo Consolidado**

- **Estrutura Web, Códigos HTTP e Sequestro de Sessão:** ![[URL_HTTP_Status_Codes_e_Session_Hijacking]]

> [!warning] Foco de Prova CEH

- **Conceito:** Após a autenticação, aplicações web usam _Session IDs_ ou tokens para manter o estado sobre o protocolo HTTP (que é _stateless_). No _Session Hijacking_, o atacante obtém ou força um identificador válido para assumir a sessão.
- **Técnicas Frequentes:**
    - **Session Sniffing:** Captura do _session ID_ em tráfego não criptografado.
    - **Session Fixation:** O atacante induz a vítima a usar um _session ID_ conhecido/definido previamente antes ou durante o login.
    - **Previsibilidade / Brute Force:** Tokens gerados com entropia fraca ou padrão sequencial.
    - **Roubo via XSS:** _Cross-Site Scripting_ acessa cookies não protegidos por `HttpOnly`.
- **Contramedidas:** Usar sempre HTTPS/TLS; configurar cookies com flags `HttpOnly` (bloqueia acesso via `document.cookie`), `Secure` (envia apenas sobre HTTPS) e `SameSite` (`Strict` ou `Lax`); gerar novo _session ID_ após o login e aplicar _timeout_ / invalidação no _logout_.

## **🔗 Notas e Laboratórios Relacionados**

- [[00_CEH_Master_Index]]
- [[Modulo_08_Sniffing]]
- [[Modulo_14_Hacking_Web_Applications]]
- [[Modulo_18_Criptografia]]