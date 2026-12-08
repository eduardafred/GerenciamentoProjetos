# Estrutura Analítica do Projeto (EAP) — Linha de Base (`baseline-v1`)

**Projeto:** Utilização de Blockchain em Sistemas de Compartilhamento de Dados na Saúde  
**Gerente do Projeto:** Eduarda Frederico  
**Versão:** 1.0 (`baseline-v1`)  

---

## 1. Decomposição Hierárquica (WBS)

```text
1. TCC: Arquitetura Blockchain para Compartilhamento de Dados na Saúde
├── 1.1 Revisão Bibliográfica e Regulatória (44,0 h | R$ 1.100,00)
│   ├── 1.1.1 Levantamento sobre Saúde 4.0 e interoperabilidade (HL7 FHIR)
│   ├── 1.1.2 Estudo de arquiteturas Blockchain, Hyperledger Besu e IBFT 2.0
│   └── 1.1.3 Análise jurídica da LGPD (Lei 13.709/2018) e Lei 13.787/2018
├── 1.2 Modelagem Arquitetural, Rede Besu e EthSigner (57,0 h | R$ 1.425,00)
│   ├── 1.2.1 Definição dos fluxos híbridos (on-chain e off-chain) e atores
│   ├── 1.2.2 Configuração do bloco gênesis e inicialização de 5 nós Besu (IBFT 2.0)
│   └── 1.2.3 Provisionamento do EthSigner em Docker para custódia isolada de chaves
├── 1.3 Desenvolvimento e Testes do Smart Contract (50,0 h | R$ 1.250,00)
│   ├── 1.3.1 Codificação do contrato em Solidity (cadastro, RBAC, auditoria e estatísticas)
│   ├── 1.3.2 Configuração do ambiente Hardhat e scripts de implantação (deploy)
│   └── 1.3.3 Desenvolvimento e execução de testes automatizados de regras de negócio
├── 1.4 API REST, Criptografia de Envelope e MongoDB (64,0 h | R$ 1.600,00)
│   ├── 1.4.1 Estruturação da API REST e parser de prontuários no padrão HL7 FHIR (JSON)
│   ├── 1.4.2 Implementação da Criptografia de Envelope (AES-256 + chaves assimétricas)
│   ├── 1.4.3 Integração com MongoDB (persistência off-chain) e mapeamento on-chain de chaves
│   └── 1.4.4 Integração da API com EthSigner e portas JSON-RPC da rede Besu
├── 1.5 Monitoramento e Testes de Carga e Estresse (38,0 h | R$ 950,00)
│   ├── 1.5.1 Configuração de contêineres Prometheus e dashboards no Grafana
│   ├── 1.5.2 Desenvolvimento de scripts automatizados em Node.js / ethers.js
│   └── 1.5.3 Execução de testes em regime estável e estresse progressivo (degraus)
├── 1.6 Redação do Artigo Científico SBC e Revisões (56,0 h | R$ 1.400,00)
│   ├── 1.6.1 Redação de Introdução, Referencial Teórico e Metodologia (template SBC)
│   ├── 1.6.2 Consolidação de gráficos, Resultados, Discussões e Considerações Finais
│   └── 1.6.3 Revisão gramatical, adequação às normas SBC e ajustes pós-banca
└── 1.7 Preparação da Apresentação e Defesa Pública (19,0 h | R$ 475,00)
    ├── 1.7.1 Elaboração dos slides executivos da apresentação
    └── 1.7.2 Ensaios cronometrados e apresentação formal perante a banca
```

---

## 2. Dicionário da EAP (Pacotes de Trabalho)

| Código | Pacote de Trabalho | Descrição Detalhada do Escopo (`baseline-v1`) | Entregáveis / Critérios de Aceitação | PERT (h) | Custo Est. (R$) |
| :--- | :--- | :--- | :--- | :---: | :---: |
| **1.1** | **Revisão bibliográfica e regulatória** | Pesquisa em bases científicas (IEEE, ACM, SBC, JMIR) sobre Saúde 4.0, HL7 FHIR, *blockchain* permissionada e criptografia híbrida, somada à análise normativa da LGPD e da Lei dos Prontuários Eletrônicos. | Fichamento bibliográfico e Seção 2 do artigo estruturada com citações validadas pelo orientador. | 44,0 | 1.100,00 |
| **1.2** | **Modelagem arquitetural, rede Besu e EthSigner** | Desenho dos diagramas de fluxo de escrita, leitura e composição de rede; configuração de 5 nós Hyperledger Besu (4 validadores IBFT 2.0 + 1 não validador) e acoplamento do EthSigner via Docker. | Rede local operacional com 5 nós sincronizados via P2P e assinatura remota funcional via EthSigner. | 57,0 | 1.425,00 |
| **1.3** | **Desenvolvimento e testes do Smart Contract** | Implementação do contrato inteligente em Solidity com controle de papéis (`INSTITUICAO_ROLE`, `SECRETARIA_ROLE`), registro de hashes/metadados, solicitação/concessão de acesso e testes no Hardhat. | Contrato compilado, implantado na rede Besu e 100% dos casos de teste automatizados aprovados. | 50,0 | 1.250,00 |
| **1.4** | **API REST, Criptografia de Envelope e MongoDB** | Construção do *backend* para validação HL7 FHIR (JSON), geração de *hash* SHA-256, cifragem AES-256 com DEK/IV, persistência no MongoDB, re-envelopamento na leitura e mapeamento de chaves assimétricas *on-chain*. | Fluxos completos de escrita e compartilhamento funcionando entre Hospital A, Hospital B e Secretaria. | 64,0 | 1.600,00 |
| **1.5** | **Monitoramento e testes de carga e estresse** | Provisionamento de Prometheus (coleta a cada 2 s) e Grafana; criação de scripts TypeScript (`ethers.js`) para testes de carga estável (5 TPS escrita / 20 TPS leitura) e estresse em degraus. | Dashboards capturando *mempool* e blocos/minuto sem perda de integridade do livro-razão. | 38,0 | 950,00 |
| **1.6** | **Redação do artigo científico SBC e revisões** | Escrita integral do manuscrito no modelo SBC, inserção dos diagramas e gráficos experimentais, revisão de formatação e incorporação das considerações da banca avaliadora. | Artigo PDF no padrão SBC aprovado pelos orientadores e banca examinadora. | 56,0 | 1.400,00 |
| **1.7** | **Preparação da apresentação e defesa** | Síntese visual do projeto em apresentação de slides, preparo de evidências técnicas e ensaios para defesa pública no IFPR. | Defesa pública realizada e ata de aprovação emitida pela banca. | 19,0 | 475,00 |
| **Total** | | | | **328,0** | **8.200,00** |

> **Nota de Rastreabilidade:** Na versão `baseline-v1`, o pacote `1.4` previa o mapeamento *on-chain* das chaves assimétricas institucionais. Esse sub-requisito foi formalmente alterado no Mês 3 por meio da Solicitação de Mudança **M01** (registrada em `08-log-mudancas.md`).