---
tags:
  - ceh
  - modulo-19
  - cloud-computing
  - iaas
  - paas
  - saas
  - responsabilidade-compartilhada
aliases:
  - Módulo 19 CEH
  - Cloud Computing
categoria: Certificação CEH
modulo_ceh: "19 - Cloud Computing"
fontes_mescladas:
  - "Docker.md"
  - "Virtualizacao.md"
  - "010.4 - Defesa-em-Profundidade.md"
  - "Aula 11.md"
data: 2026-12-08
---

# Módulo 19 — Cloud Computing

```mermaid
flowchart TD
    A[Modelos de Servico em Nuvem] --&gt; B[IaaS<br />VMs, Rede, Storage: Cliente gerencia SO/Apps/Dados]
    A --&gt; C[PaaS<br />Runtime/Plataforma: Provedor gerencia infra/SO, Cliente gerencia Codigo/Dados]
    A --&gt; D[SaaS<br />Software Pronto: Provedor gerencia quase tudo, Cliente gerencia Usuarios/Dados]
    B --&gt; E[Modelo de Responsabilidade Compartilhada]
    C --&gt; E
    D --&gt; E

````

## **Conteúdo Consolidado**

- **Virtualização, Contêineres e Ambientes:** ![[Virtualizacao_Docker_e_Setup_Servicos]]
- **Defesa em Profundidade e Controles:** ![[Defesa_em_Profundidade_e_Compliance]]

> [!warning] Foco de Prova CEH

- **Modelos de Serviço:** _IaaS (Infrastructure as a Service)_, _PaaS (Platform as a Service)_ e _SaaS (Software as a Service)_. Quanto mais abstraído o modelo (_IaaS -> PaaS -> SaaS_), maior parte da infraestrutura subjacente é gerenciada pelo provedor — mas **a responsabilidade pelos dados, acessos e configurações do cliente nunca desaparece**.
- **Modelos de Implantação:** _Public Cloud_, _Private Cloud_, _Hybrid Cloud_ e _Community Cloud_.
- **Riscos em Nuvem:** _Misconfiguration_ (buckets/storage públicos, _security groups_ permissivos, IAM excessivo), _insecure APIs_, _account hijacking_, _data breaches_, _multi-tenancy / hypervisor_ ou isolamento de contêineres e _shadow IT_.
- **Contramedidas:** Aplicar o _Shared Responsibility Model_ com clareza, _least privilege_ em IAM + MFA, _CSPM_ / auditoria contínua de configurações, criptografia em trânsito e em repouso, _VPC/network segmentation_, _logging/SIEM_ centralizado e _backups_.

## **🔗 Notas e Laboratórios Relacionados**

- [[00_CEH_Master_Index]]
- [[Modulo_12_Evading_IDS_Firewalls_e_Honeypots]]
- [[Modulo_18_Criptografia]]
- [[Modulo_20_Threat_Hunting_e_Incident_Response]]