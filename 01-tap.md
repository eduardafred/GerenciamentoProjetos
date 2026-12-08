# Termo de Abertura do Projeto (TAP) — Versão Linha de Base (`baseline-v1`)

**Projeto:** Utilização de Blockchain em Sistemas de Compartilhamento de Dados na Saúde  
**Instituição:** Instituto Federal do Paraná (IFPR) — Campus Cascavel  
**Curso:** Tecnologia em Análise e Desenvolvimento de Sistemas (TADS)  
**Gerente do Projeto / Desenvolvedora:** Eduarda Frederico  
**Patrocinadores (Orientadores):** Prof. Herbert R. Fernandes e Prof. Thiago B. Lô  
**Repositório Oficial:** https://github.com/eduardafred/blockchain-tcc  
**Versão do Documento:** 1.0 (`baseline-v1`)  

---

## 1. Justificativa e Contexto do Projeto

Com o avanço da transformação digital no setor médico — fenômeno denominado **Saúde 4.0** — e as diretrizes da Estratégia de Saúde Digital para o Brasil (ESD28 / RNDS), cresce a demanda por sistemas capazes de integrar prontuários clínicos entre diferentes instituições de saúde de forma ágil, segura e auditável. Contudo, o compartilhamento tradicional enfrenta barreiras severas de interoperabilidade semântica, fragmentação de registros e vulnerabilidades de privacidade.

Simultaneamente, a **Lei Geral de Proteção de Dados Pessoais (LGPD — Lei nº 13.709/2018)** classifica os dados de saúde como dados pessoais sensíveis, exigindo controles rigorosos de acesso, rastreabilidade (trilhas de auditoria, Art. 37) e mecanismos de anonimização irreversível por esforços razoáveis (Art. 12), em consonância com o dever legal de guarda de prontuários por 20 anos (Lei nº 13.787/2018). Nesse cenário, justifica-se o desenvolvimento deste projeto para investigar e validar arquiteturalmente o uso de *blockchain* permissionada combinada a armazenamento *off-chain* criptografado como resposta técnica e jurídica a esses desafios.

---

## 2. Objetivo Geral e Objetivos Específicos

### 2.1. Objetivo Geral
Analisar a viabilidade técnica e jurídica da aplicação da tecnologia *blockchain* privada (Hyperledger Besu com consenso IBFT 2.0) no compartilhamento seguro de prontuários eletrônicos padronizados (HL7 FHIR), por meio do desenvolvimento e avaliação experimental de uma prova de conceito funcional em conformidade com a LGPD.

### 2.2. Objetivos Específicos
1. Modelar uma arquitetura híbrida de dados dividida entre camada *on-chain* (hashes de integridade, metadados estatísticos anonimizados e controle de permissões) e camada *off-chain* (prontuários clínicos cifrados).
2. Implementar uma rede *blockchain* privada e permissionada utilizando Hyperledger Besu com protocolo de consenso IBFT 2.0 e custódia isolada de chaves via EthSigner.
3. Desenvolver um contrato inteligente (*Smart Contract*) em Solidity para controle de acesso baseado em papéis (Instituições de Saúde e Secretaria de Saúde) e registro imutável de auditoria.
4. Implementar a camada de aplicação (API REST) com modelagem no padrão **HL7 FHIR** (JSON), persistência em **MongoDB** e proteção criptográfica por **Criptografia de Envelope** (AES-256 + chaves assimétricas).
5. Avaliar a segurança lógica do contrato por testes automatizados (Hardhat) e mensurar o desempenho e limites da rede sob carga estável e estresse progressivo (Prometheus e Grafana).

---

## 3. Escopo Preliminar (Linha de Base Original)

### 3.1. Dentro do Escopo
- Levantamento bibliográfico e regulatório (Saúde 4.0, HL7 FHIR, Blockchain, Hyperledger Besu, Criptografia Híbrida e LGPD).
- Provisionamento de rede Hyperledger Besu local com 5 nós (4 validadores IBFT 2.0 e 1 nó não validador) e serviço EthSigner em Docker.
- Desenvolvimento e implantação de *Smart Contract* em Solidity via framework Hardhat com suíte de testes unitários/funcionais.
- Desenvolvimento de API REST para formatação HL7 FHIR, cálculo de *hash* SHA-256, criptografia de envelope (AES-256), armazenamento *off-chain* no MongoDB e mapeamento de chaves assimétricas institucionais *on-chain*.
- Instrumentação de monitoramento (Prometheus + Grafana) e execução de testes de carga estável e estresse progressivo via scripts Node.js (`ethers.js`).
- Redação do artigo científico no modelo da Sociedade Brasileira de Computação (SBC) e apresentação pública perante banca avaliadora.

### 3.2. Fora do Escopo
- Desenvolvimento de interface gráfica completa (*front-end* web/mobile) para médicos ou pacientes (interação validada via API REST e scripts automatizados).
- Implantação em ambiente de produção hospitalar real com dados de pacientes reais (utilização exclusiva de dados sintéticos/anonimizados).
- Integração direta com o barramento produtivo da Rede Nacional de Dados em Saúde (RNDS).

---

## 4. Principais Entregas

1. **Código-fonte da Prova de Conceito:** Repositório público no GitHub contendo scripts de inicialização da rede Besu, arquivos Docker, *Smart Contract* (Solidity), testes Hardhat, API REST e scripts de benchmark.
2. **Artigo Científico (Modelo SBC):** Manuscrito técnico-científico documentando fundamentação teórica, arquitetura, metodologia experimental, resultados e análise jurídica.
3. **Defesa Pública do TCC:** Apresentação oral e arguição perante banca examinadora no IFPR — Campus Cascavel.
4. **Dossiê de Gerenciamento (`docs/gestao/`):** Artefatos completos de planejamento, monitoramento, controle de mudanças e encerramento do projeto.

---

## 5. Premissas e Restrições

### 5.1. Premissas
- Disponibilidade de ferramentas e frameworks *open-source* (Hyperledger Besu, EthSigner, Hardhat, MongoDB, Docker, Prometheus e Grafana) sem custos de licenciamento de software.
- Acompanhamento periódico pelos professores orientadores para validação arquitetural e revisão textual.

### 5.2. Restrições
- **Restrição de Hardware:** Toda a infraestrutura de rede distribuída, contêineres, banco de dados e testes de carga será executada em uma única máquina local com sistema operacional Ubuntu, processador Intel Core i5 (13ª Geração) e **8 GB de memória RAM**.
- **Restrição de Prazo:** Duração fixa de **6 meses** (24 semanas), condicionada ao calendário acadêmico oficial de entrega e defesa de TCC do curso de TADS/IFPR.
- **Restrição de Recursos Humanos:** Equipe composta exclusivamente pela autora (atuação simultânea como gerente de projeto, arquiteta, desenvolvedora e redatora), conciliando o TCC com disciplinas regulares e estágio.

---

## 6. Riscos Iniciais de Alto Nível

1. **R1 — Retrabalho textual ou arquitetural pós-banca:** Solicitações de ajustes conceituais ou aprofundamentos teóricos pela banca avaliadora na reta final.
2. **R2 — Gargalo de memória RAM (8 GB):** Sobrecarga computacional ao executar simultaneamente os 5 nós Hyperledger Besu, EthSigner, MongoDB, Prometheus, Grafana e scripts de estresse.
3. **R3 — Incompatibilidade de versões:** Conflitos de dependências entre versões do cliente Besu, EthSigner, Hardhat e bibliotecas `ethers.js`.
4. **R4 — Redução de disponibilidade semanal:** Sobreposição de entregas de outras disciplinas ou demandas de estágio reduzindo as horas semanais dedicadas ao projeto.

---

## 7. Resumo de Prazo e Orçamento Estimado (Linha de Base)

- **Duração Total Prevista:** 6 meses (24 semanas).
- **Esforço Técnico Estimado (PERT):** 328,0 horas (custo de oportunidade de R$ 25,00/h = R$ 8.200,00).
- **Custos Diretos Auxiliares e Indiretos (rateio 10%):** R$ 1.620,00.
- **Reserva de Contingência (VME dos riscos mapeados):** R$ 866,00.
- **Linha de Base dos Custos (ONT):** **R$ 10.686,00**.
- **Reserva Gerencial (5% da ONT):** R$ 534,30.
- **Orçamento Total Aprovado:** **R$ 11.220,30**.

---

## 8. Critérios de Sucesso do Projeto

1. **Viabilidade Técnica:** Execução funcional de ponta a ponta dos fluxos de escrita, compartilhamento autorizativo e validação de integridade híbrida (*on-chain* / *off-chain*).
2. **Conformidade Legal e Padronização:** Aderência arquitetural aos princípios da LGPD (Arts. 12, 16 e 37), Lei nº 13.787/2018 e modelagem de prontuários no padrão HL7 FHIR.
3. **Segurança Lógica:** Aprovação de 100% dos casos de teste automatizados de controle de acesso (RBAC) e regras de negócio no *Smart Contract*.
4. **Estabilidade de Desempenho:** Manutenção da regularidade de criação de blocos no consenso IBFT 2.0 (1 bloco a cada 2 segundos) tanto em regime estável quanto sob carga de estresse.
5. **Conformidade Gerencial:** Entrega do artigo científico no modelo SBC e aprovação perante a banca dentro do calendário letivo e do orçamento total aprovado.

---

## 9. Partes Interessadas (*Stakeholders*)

| Parte Interessada | Papel no Projeto | Interesse / Responsabilidade |
| :--- | :--- | :--- |
| **Eduarda Frederico** | Gerente de Projeto e Desenvolvedora | Planejar, executar, testar, documentar e defender o TCC. |
| **Prof. Herbert R. Fernandes** | Patrocinador / Orientador | Orientar decisões técnicas, validar marcos e aprovar entregas. |
| **Prof. Thiago B. Lô** | Patrocinador / Coorientador | Coorientar arquitetura *blockchain*/segurança e revisar o manuscrito. |
| **Banca Avaliadora (IFPR)** | Avaliadores / Clientes Acadêmicos | Avaliar rigor científico, técnico e metodológico do TCC. |
| **Prof. Nelson Bellincanta Filho** | Avaliador de Gestão de Projetos | Avaliar a governança, rastreabilidade e encerramento gerencial. |

---

## 10. Aprovação Formal da Linha de Base

Este Termo de Abertura autoriza formalmente o início da execução do projeto conforme a linha de base `baseline-v1`.

- **Gerente do Projeto:** Eduarda Frederico  
- **Patrocinadores:** Prof. Herbert R. Fernandes / Prof. Thiago B. Lô  
- **Status:** Aprovado (`baseline-v1`)