---
tags:
  - ceh
  - modulo-13
  - web-servers
  - http
  - apache
  - iis
  - nginx
aliases:
  - Módulo 13 CEH
  - Hacking Web Servers
categoria: Certificação CEH
modulo_ceh: "13 - Hacking Web Servers"
fontes_mescladas:
  - "URL.md"
  - "HTTP-Status-Codes.md"
  - "Setup-Servicos.md"
  - "Aula 10.md"
data: 2026-12-08
---

# Módulo 13 — Hacking Web Servers

```mermaid
flowchart LR
    A[Reconhecimento do Servidor Web<br />Banner, Headers, Metodos HTTP, Portas 80/443/8080] --&gt; B[Mapeamento e Descoberta<br />Diretorios, Virtual Hosts, Arquivos Expostos]
    B --&gt; C[Vetores contra Servidores Web<br />Path Traversal, Misconfiguration, Credenciais Fracas, DoS]
    C --&gt; D[Hardening e Contramedidas<br />Least Privilege, Patches, WAF, Desabilitar Metodos Inseguros]

````

## **Conteúdo Consolidado**

- **Estrutura de URL e Códigos de Status HTTP:** ![[URL_HTTP_Status_Codes_e_Session_Hijacking]]
- **Ataques Web e Configuração de Servidores:** ![[OWASP_Top_10_e_Ataques_Web]]

> [!warning] Foco de Prova CEH

- **Portas e Protocolos:** HTTP roda tipicamente em TCP `80` (e alternativas como `8080`/`8000`); HTTPS roda em TCP `443` sobre TLS/SSL.
- **Métodos HTTP e Códigos de Status:** Conheça `GET`, `POST`, `PUT`, `DELETE`, `HEAD`, `OPTIONS` e `TRACE` (cuidado com `TRACE`/`TRACK` em cenários de _Cross-Site Tracing_). Famílias de status: `2xx` (sucesso), `3xx` (redirecionamento), `4xx` (erro do cliente, ex.: `401` não autorizado, `403` proibido, `404` não encontrado), `5xx` (erro do servidor).
- **Ataques Comuns a Web Servers:** _Directory/Path Traversal_ (`../` para acessar arquivos fora do _web root_), _HTTP Response Splitting_, _Web Cache Poisoning_, _DoS/Slowloris_ e exploração de serviços/módulos desatualizados ou _default credentials_ em painéis administrativos.
- **Contramedidas:** Manter servidores web (Apache, Nginx, IIS, Tomcat) atualizados, rodar o processo sob usuário de baixo privilégio (_least privilege_), remover arquivos/diretórios de exemplo e _directory listing_, desabilitar métodos HTTP desnecessários e usar _WAF_ e _reverse proxy_.

## **🔗 Notas e Laboratórios Relacionados**

- [[00_CEH_Master_Index]]
- [[Modulo_11_Session_Hijacking]]
- [[Modulo_14_Hacking_Web_Applications]]
- [[Labs_MTIA_DC1_DC2_DC3_e_Tomcat]]