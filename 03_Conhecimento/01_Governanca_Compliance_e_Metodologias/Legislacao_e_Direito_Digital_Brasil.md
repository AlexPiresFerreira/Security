---
tags:
  - legislacao
  - lgpd
  - crimes-ciberneticos
  - marco-civil
  - lai
  - cdc
  - direito-digital
aliases:
  - LGPD
  - Crimes Cibernéticos Brasil
  - Marco Civil da Internet
  - Direito Digital Brasileiro
  - Lei Carolina Dieckmann
categoria: Governança, Compliance e Metodologias
modulo_ceh: "01 - Introduction to Ethical Hacking"
fontes_mescladas:
  - "🔐 013.1. LGPD — Lei Geral de Proteção de Dados.md"
  - "🚔 013.2. Crimes-Ciberneticos — Legislação Brasileira.md"
  - "📜 013.3. Leis Complementares — Direito Digital Brasileiro.md"
data: 2026-12-08
---

# ⚖️ Legislação e Direito Digital no Brasil

Consolidação da legislação brasileira aplicável à proteção de dados, crimes cibernéticos, governança na internet e transparência pública.

```mermaid
flowchart TD
    D[Incidente / Tratamento Digital no Brasil] --&gt; L1[LGPD — Lei 13.709/2018<br />Bases Legais, Direitos, ANPD]
    D --&gt; L2[Crimes Cibernéticos<br />Leis 12.737/2012 e 14.155/2021]
    D --&gt; L3[Marco Civil — Lei 12.965/2014<br />Neutralidade, Guarda de Logs]
    D --&gt; L4[Leis Complementares<br />LAI 12.527/2011, CDC 8.078/1990, Cad. Positivo]

```

---

## 1\. LGPD — Lei Geral de Proteção de Dados (Lei nº 13.709/2018)

* **Vigência:** 18 de setembro de 2020 | **Autoridade:** ANPD (`gov.br/anpd`).
* **Objetivo:** Proteger direitos fundamentais de liberdade, privacidade e livre desenvolvimento da personalidade da pessoa natural. Aplica-se a qualquer operação onde o dado seja coletado ou o titular esteja no Brasil.

### 1.1 Conceitos e Atores

* **Dado Pessoal:** Informação relacionada a pessoa natural identificada ou identificável (nome, CPF, IP, cookie, ID de dispositivo, localização).
* **Dado Pessoal Sensível:** Origem racial/étnica, convicção religiosa/filosófica, opinião política, filiação sindical, saúde, vida sexual, dado genético ou biométrico. *(Crianças e adolescentes têm proteção reforçada — Art. 14).*

| Ator                  | Papel                                     | Responsabilidade                 |
| --------------------- | ----------------------------------------- | -------------------------------- |
| **Titular**           | Pessoa natural dona dos dados             | Exercer direitos (Art. 18)       |
| **Controlador**       | Decide **o quê, como e por quê** tratar   | Conformidade geral               |
| **Operador**          | Trata em nome do controlador              | Seguir instruções do controlador |
| **Encarregado (DPO)** | Canal entre controlador, titulares e ANPD | Comunicação e orientação         |
| **ANPD**              | Autoridade reguladora                     | Fiscalizar e aplicar sanções     |

### 1.2 Bases Legais (Art. 7º e 11) e Princípios (Art. 6º)

* **10 Bases Legais:** (1) Consentimento, (2) Obrigação legal, (3) Políticas públicas, (4) Pesquisa, (5) Contrato, (6) Exercício de direitos, (7) Proteção da vida, (8) Tutela da saúde, (9) Legítimo interesse (proporcional), (10) Proteção do crédito.
* **10 Princípios (Art. 6º):** Finalidade, Adequação, Necessidade (minimização), Livre acesso, Qualidade, Transparência, Segurança, Prevenção, Não discriminação e Responsabilização.
* **Direitos dos Titulares (Art. 18):** Confirmação, acesso, correção, anonimização/bloqueio/eliminação, portabilidade, eliminação pós-consentimento, informação sobre compartilhamento e negativa, revogação e revisão de decisões automatizadas. Prazo orientativo de resposta: **15 dias**.

### 1.3 Comunicação de Incidentes (Resolução CD/ANPD nº 15/2024)

```
Detecção → Confirmar dados pessoais atingidos → Avaliar risco/dano relevante (Art. 6º)
→ SIM: Comunicar ANPD e titulares em até 3 dias úteis a partir da CIÊNCIA (Art. 9º) → Documentar

```

* **Outras Resoluções:** Res. nº 2/2022 (fiscalização/processo administrativo), Res. nº 4/2023 (dosimetria).
* **Documentos Essenciais:** Política/Aviso de Privacidade, Termo de Consentimento, **ROPA** (Registro das Operações de Tratamento), **RIPD** (Relatório de Impacto — obrigatório para dados sensíveis em larga escala, decisões automatizadas, monitoramento sistemático ou novas tecnologias de alto risco) e Contrato Controlador-Operador.
* **Sanções (Art. 52):** Advertência; multa simples de até **2% do faturamento** (teto de **R$ 50 milhões** por infração); multa diária; publicização; bloqueio; eliminação dos dados.

---

## 2\. Crimes Cibernéticos no Código Penal

Ambas as leis abaixo **alteram o Código Penal Brasileiro** (Decreto-Lei nº 2.848/1940):

### 2.1 Lei nº 12.737/2012 ("Lei Carolina Dieckmann")

| Artigo / Crime                                      | Conduta                                                                                                            | Pena Base                                                     | Agravantes / Observações                                                                                                                                  |
| --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Art. 154-A** (Invasão de Dispositivo Informático) | Invadir dispositivo alheio mediante **violação de mecanismo de segurança** para obter, adulterar ou destruir dados | **3 meses a 1 ano** de detenção + multa                       | **\+ 1/3 a 2/3** se houver prejuízo econômico, comunicações privadas, segredo comercial/industrial, info sigilosa ou controle remoto não autorizado (RAT) |
| **Art. 266, §1º** (Interrupção de Serviço)          | Interromper/perturbar serviço telegráfico, telefônico, informático, telemático ou de utilidade pública             | **1 a 3 anos** de detenção + multa                            | Cobre ataques de **DDoS** contra serviços públicos/utilidade pública                                                                                      |
| **Art. 297, §4º** (Falsificação de Doc. Eletrônico) | Falsificar documento público ou particular eletrônico                                                              | Público: **2 a 6 anos** &#124; Particular: **1 a 5 anos** \+ multa | —                                                                                                                                                         |

### 2.2 Lei nº 14.155/2021 (Agravamento de Penas)

| Crime                                                  | Conduta                                                                 | Pena Base                          | Aumento de Pena                                                        |
| ------------------------------------------------------ | ----------------------------------------------------------------------- | ---------------------------------- | ---------------------------------------------------------------------- |
| **Furto Mediante Fraude Eletrônica** (Art. 155, §4º-B) | Sistema acessa e subtrai (ex.: malware bancário)                        | **4 a 8 anos** de reclusão + multa | **\+ 1/3 a 2/3** se vítima idosa/vulnerável ou servidor fora do Brasil |
| **Estelionato Eletrônico** (Art. 171, §2º-A)           | Vítima é enganada e entrega dados/valores (ex.: phishing, golpe do PIX) | **4 a 8 anos** de reclusão + multa | **\+ 2/3** se vítima idosa/vulnerável ou servidor fora do Brasil       |

* **Mapeamento MITRE ATT&amp;CK:** Invasão (`T1190`, `T1133`), Controle remoto (`T1219`), DDoS (`T1498`, `T1499`), Furto eletrônico (`T1056`, `T1539`), Estelionato (`T1566`).
* **Ação Penal &amp; Jurisdição:** Pública condicionada à representação (invasão simples) ou incondicionada (administração/serviços públicos). O Brasil pode julgar mesmo com servidor no exterior (cooperação via MLAT).

---

## 3\. Leis Complementares do Direito Digital

### 3.1 Marco Civil da Internet (Lei nº 12.965/2014)

* **Princípios (Art. 3º):** Liberdade de expressão, privacidade, proteção de dados pessoais, **neutralidade de rede** (Art. 9º — veda *throttling* seletivo, salvo requisitos técnicos ou emergência), estabilidade/segurança, responsabilização dos agentes.
* **Guarda de Registros (logs apenas mediante ordem judicial):**
  * **Provedor de Conexão (ISP):** IP, data/hora início e fim → **1 ano**.
  * **Provedor de Aplicações:** Data/hora de uso e IP → **6 meses**.
* **Remoção de Conteúdo:** Conteúdo geral de terceiros (Art. 19 — após descumprimento de ordem judicial); imagens íntimas sem consentimento (Art. 21 — remoção em até **24h** após notificação).
* **Direitos (Art. 7º):** Inviolabilidade das comunicações, não fornecimento a terceiros sem consentimento, informações claras e exclusão ao término.

### 3.2 Lei de Acesso à Informação — LAI (Lei nº 12.527/2011)

* **Princípio:** Publicidade é a regra; sigilo é a exceção.
* **Prazos:** Resposta inicial em **20 dias** (+ **10 dias** prorrogáveis); recurso interno em **15 dias**.
* **Sigilo:** Reservado (**5 anos**), Secreto (**15 anos**), Ultrassecreto (**25 anos**).
* **Interface LAI × LGPD:** Guia orientativo conjunto ANPD + CGU.

### 3.3 CDC (Lei nº 8.078/1990) e Cadastro Positivo (Lei nº 12.414/2011 / 13.838/2019)

* **CDC:** Responsabilidade civil objetiva, relação de consumo e inversão do ônus da prova em incidentes que afetam consumidores.
* **Cadastro Positivo:** Inclusão automática (com *opt-out*) para histórico de adimplemento em birôs (Serasa, SPC).

---

## 🔗 Notas e Laboratórios Relacionados

* [[Modulo\_01\_Introducao\_ao\_Ethical\_Hacking]]
* [[Defesa\_em\_Profundidade\_e\_Compliance]]
* [[Metodologias\_Pentest\_e\_Ethical\_Hacking]]
* [[Risco\_Vulnerabilidades\_CWE\_e\_CVE]]