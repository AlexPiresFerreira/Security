---
tags:
  - ceh
  - modulo-14
  - web-applications
  - owasp
  - sqli
  - xss
  - csrf
  - ssrf
aliases:
  - Módulo 14 CEH
  - Hacking Web Applications
categoria: Certificação CEH
modulo_ceh: "14 - Hacking Web Applications"
fontes_mescladas:
  - "012.5 - OWASP-Top-10.md"
  - "URL.md"
  - "HTTP-Status-Codes.md"
  - "Aula 7 e 8.md"
  - "Aula 9.md"
data: 2026-12-08
---

# Módulo 14 — Hacking Web Applications

```mermaid
flowchart TD
    A[Entrada do Usuario Nao Confiavel<br />Parametros, Headers, Cookies, JSON/XML, Uploads] --&gt; B{Contexto de Processamento}
    B --&gt;|Banco de Dados| C[SQL Injection<br />In-band, Blind Boolean/Time, Out-of-band]
    B --&gt;|Navegador / DOM| D[XSS e CSRF<br />Reflected, Stored, DOM-based / Forged Requests]
    B --&gt;|Acesso a Recursos e Objetos| E[IDOR / Broken Access Control / SSRF<br />Acesso Indevido ou Requisicoes Internas]

````

## **Conteúdo Consolidado**

- **HTTP, Sessão e Status Codes:** ![[URL_HTTP_Status_Codes_e_Session_Hijacking]]
- **OWASP Top 10 e Ataques Web (SQLi, LFI, XSS, SSRF):** ![[OWASP_Top_10_e_Ataques_Web]]

> [!warning] Foco de Prova CEH

- **SQL Injection (SQLi):** Ocorre quando entrada do usuário é concatenada sem parametrização em consultas SQL. Variações: _Error-based_, _Union-based_, _Blind_ (_Boolean-based_ e _Time-based_, ex.: `SLEEP()`) e _Out-of-band_.
- **Cross-Site Scripting (XSS):** Injeção de scripts maliciosos (geralmente JavaScript) executados no navegador da vítima. Tipos: _Reflected_ (não persistido, via requisição/link), _Stored/Persistent_ (salvo no servidor/banco e exibido a outros usuários) e _DOM-based_ (manipulação do DOM no lado do cliente).
- **CSRF vs. SSRF:** _Cross-Site Request Forgery (CSRF)_ força o navegador da vítima autenticada a enviar uma requisição indesejada a outro site; _Server-Side Request Forgery (SSRF)_ faz o **servidor** da aplicação realizar requisições para recursos internos/externos controlados ou influenciados pelo atacante.
- **Outras Falhas Frequentes:** _IDOR / Broken Access Control_, _Command Injection_, _File Inclusion (LFI/RFI)_, _XXE_ e falhas de desserialização ou autenticação.
- **Contramedidas:** Usar _prepared statements_ / consultas parametrizadas contra SQLi, _context-aware output encoding_ e _CSP (Content Security Policy)_ contra XSS, _anti-CSRF tokens_ e `SameSite` contra CSRF, validação estrita de _allowlists_ e bloqueio de alvos internos/metadata em SSRF.

## **🔗 Notas e Laboratórios Relacionados**

- [[00_CEH_Master_Index]]
- [[Modulo_11_Session_Hijacking]]
- [[Modulo_13_Hacking_Web_Servers]]
- [[Labs_CTF_e_Plataformas_de_Treinamento]]