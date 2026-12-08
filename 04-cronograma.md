# Cronograma Executivo e Caminho Crítico — Linha de Base (`baseline-v1`)

**Projeto:** Utilização de Blockchain em Sistemas de Compartilhamento de Dados na Saúde  
**Horizonte de Planejamento:** 6 Meses (24 Semanas)  
**Esforço Total Planejado (PERT):** 328,0 horas (média de ~13,7 horas/semana)  
**Versão:** 1.0 (`baseline-v1`)  

---

## 1. Sequenciamento de Atividades e Caminho Crítico Previsto

A Tabela 1 apresenta o sequenciamento das atividades vinculadas aos pacotes da EAP, suas predecessoras lógicas, durações estimadas e pertinência ao **Caminho Crítico** previsto na linha de base.

| ID | EAP | Atividade | Duração (Sem.) | Esforço PERT (h) | Predecessora | Período Previsto | Caminho Crítico? |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| **A1** | 1.1 | Revisão bibliográfica e levantamento regulatório (LGPD/FHIR) | 4 sem. | 44,0 | Início | Mês 1 (Sem. 1–4) | **Sim** |
| **A2** | 1.2 | Modelagem arquitetural e configuração dos 5 nós Besu (IBFT 2.0) | 3 sem. | 36,0 | A1 | Mês 2 (Sem. 5–7) | **Sim** |
| **A3** | 1.2 | Configuração e acoplamento do EthSigner via Docker | 1 sem. | 21,0 | A2 | Mês 2 (Sem. 8) | **Sim** |
| **A4** | 1.3 | Codificação do Smart Contract em Solidity e deploy no Hardhat | 2 sem. | 30,0 | A3 | Mês 3 (Sem. 9–10) | **Sim** |
| **A5** | 1.3 | Elaboração e execução de testes automatizados do contrato | 1 sem. | 20,0 | A4 | Mês 3 (Sem. 11) | Não (folga 1 sem.) |
| **A6** | 1.4 | Desenvolvimento da API REST, HL7 FHIR e Criptografia AES-256 | 3 sem. | 38,0 | A4 | Mês 3–4 (Sem. 11–13) | **Sim** |
| **A7** | 1.4 | Integração com MongoDB, chaves *on-chain* e portas JSON-RPC | 2 sem. | 26,0 | A6 | Mês 4 (Sem. 14–15) | **Sim** |
| **A8** | 1.5 | Provisionamento de Prometheus/Grafana e scripts `ethers.js` | 1 sem. | 18,0 | A5 | Mês 4 (Sem. 14) | Não (folga 2 sem.) |
| **A9** | 1.5 | Execução dos testes de carga estável e estresse progressivo | 1 sem. | 20,0 | A7, A8 | Mês 4 (Sem. 16) | **Sim** |
| **A10** | 1.6 | Redação completa do artigo científico (Introdução a Resultados) | 4 sem. | 40,0 | A9 | Mês 5 (Sem. 17–20) | **Sim** |
| **A11** | 1.6 | Revisão bibliográfica/SBC e ajustes de considerações da banca | 2 sem. | 16,0 | A10 | Mês 6 (Sem. 21–22) | **Sim** |
| **A12** | 1.7 | Elaboração de slides, ensaios e defesa pública do TCC | 2 sem. | 19,0 | A11 | Mês 6 (Sem. 23–24) | **Sim** |

### Análise do Caminho Crítico Previsto (`baseline-v1`)
- **Sequência Crítica Prevista:** `A1 → A2 → A3 → A4 → A6 → A7 → A9 → A10 → A11 → A12` (totalizando 24 semanas sem folga total).
- **Gargalo Crítico Identificado no Planejamento:** O subconjunto formado pelas atividades **A6 e A7 (Pacote 1.4 — API REST, Criptografia de Envelope e MongoDB)** concentrava o maior volume de horas consecutivas (64,0 h em 5 semanas), sendo projetado na linha de base como o principal ponto de atenção para cumprimento do prazo.

---

## 2. Diagrama de Gantt (Visão Mensal e Semanal — Linha de Base)

```text
Ativ. | Pacote EAP                          |Junho   | Julho   | Agosto   | Setembro   | Outubro   | Novembro   |
      |                                     | 1 2 3 4 | 5 6 7 8 | 9 10 11 12|13 14 15 16|17 18 19 20|21 22 23 24|
------+-------------------------------------+---------+---------+-----------+-----------+-----------+-----------+
A1    | 1.1 Revisão Bibliográfica/LGPD      | █ █ █ █ |         |           |           |           |           |
A2    | 1.2 Rede Besu (5 nós / IBFT 2.0)    |         | █ █ █   |           |           |           |           |
A3    | 1.2 EthSigner (Docker)              |         |       █ |           |           |           |           |
A4    | 1.3 Smart Contract (Solidity)       |         |         | █ █       |           |           |           |
A5    | 1.3 Testes Automatizados (Hardhat)  |         |         |     ░     |           |           |           |
A6    | 1.4 API REST, FHIR e AES-256        |         |         |     █  █  | █         |           |           |
A7    | 1.4 MongoDB e Integração RPC        |         |         |           |    █  █   |           |           |
A8    | 1.5 Prometheus, Grafana e Scripts   |         |         |           |    ░      |           |           |
A9    | 1.5 Testes de Carga e Estresse      |         |         |           |          █|           |           |
A10   | 1.6 Redação Artigo Científico (SBC) |         |         |           |           | █  █  █  █|           |
A11   | 1.6 Revisões e Ajustes Pós-Banca    |         |         |           |           |           | █  █      |
A12   | 1.7 Apresentação e Defesa Pública   |         |         |           |           |           |       █  █|
------+-------------------------------------+---------+---------+-----------+-----------+-----------+-----------+
Legenda:  █ Atividade no Caminho Crítico    ░ Atividade com Folga
```

---

## 3. Marcos Principais do Projeto (*Milestones*)

| Marco | Descrição do Marco | Prazo Planejado | Critério de Verificação |
| :---: | :--- | :---: | :--- |
| **M1** | **Aprovação do TAP e EAP** | Junho (Semana 4) | Baseline `baseline-v1` validada pelos orientadores e revisão bibliográfica concluída. |
| **M2** | **Rede Besu + EthSigner Ativa** | Julho (Semana 8) | 5 nós Hyperledger Besu em consenso IBFT 2.0 e EthSigner respondendo via JSON-RPC. |
| **M3** | **Pré-banca / Qualificação Técnica** | Setembro (Semana 12) | Smart Contract testado no Hardhat e núcleo da API REST/criptografia estruturado. |
| **M4** | **Testes de Carga e Estresse Concluídos** | Outubro (Semana 16) | Coleta de métricas de *mempool* e blocos/minuto finalizada no Grafana. |
| **M5** | **Entrega Final e Defesa Pública** | Novembro (Semana 24) | Artigo SBC final entregue, código publicado no GitHub e aprovação pela banca. |