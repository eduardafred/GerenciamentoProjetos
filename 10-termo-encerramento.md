# TERMO DE ENCERRAMENTO DO PROJETO

**Nome do Projeto:** Utilização de Blockchain em Sistemas de Compartilhamento de Dados na Saúde (TCC)  
**Gerente do Projeto:** Eduarda Frederico  
**Patrocinador (Orientador):** Prof. Herbert R. Fernandes / Prof. Thiago B. Lô  
**Data de início real:** *12/03/2026*  
**Data de término real:** *07/12/2026*

---

## 1. OBJETIVO DO PROJETO (conforme TAP)
Analisar a viabilidade técnica e jurídica da aplicação da tecnologia *blockchain* privada (Hyperledger Besu com consenso IBFT 2.0) no compartilhamento seguro de prontuários eletrônicos padronizados (HL7 FHIR), por meio do desenvolvimento e avaliação experimental de uma prova de conceito de armazenamento híbrido (*on-chain* e *off-chain* com MongoDB, EthSigner e criptografia de envelope AES-256) em conformidade com a Lei Geral de Proteção de Dados (LGPD).

## 2. ENTREGAS REALIZADAS
- **Código-fonte da Prova de Conceito:** Rede Hyperledger Besu (5 nós), *Smart Contract* em Solidity, 60 testes automatizados no Hardhat, API REST, criptografia de envelope, MongoDB, EthSigner e monitoramento (Docker/Prometheus/Grafana) — disponível em: `https://github.com/eduardafred/blockchain-tcc`.
- **Artigo Científico (Modelo SBC):** Versão final revisada após considerações da banca, entregue à coordenação do curso.
- **Apresentação e Defesa Pública:** Realizada perante banca avaliadora no IFPR — Campus Cascavel.
- **Dossiê de Gerenciamento do Projeto:** Pasta `docs/gestao/` consolidada no repositório `https://github.com/eduardafred/GerenciamentoProjetos`.

## 3. ENTREGAS NÃO REALIZADAS OU ALTERADAS
- **Gerenciamento *on-chain* das chaves assimétricas institucionais (Pacote 1.4):** Substituído por custódia em arquivo local para fins de prototipação, conforme solicitação formal **M01** registrada em `08-log-mudancas.md`.
- **Benchmark de carga incluindo a camada REST/EthSigner (Pacote 1.5):** Direcionado diretamente às portas JSON-RPC para isolar o desempenho do consenso IBFT 2.0, conforme mudança **M03** registrada em `08-log-mudancas.md`.

## 4. CRITÉRIOS DE SUCESSO DO TAP
- **Viabilidade técnica da arquitetura híbrida (on-chain/off-chain):** Atendido.
- **Conformidade arquitetural com a LGPD e padrão HL7 FHIR:** Atendido.
- **Validação funcional das regras de acesso (RBAC) no Smart Contract:** Atendido (60/60 testes aprovados).
- **Avaliação de desempenho estável e sob estresse no IBFT 2.0:** Atendido (30–31 blocos/min).
- **Aderência estrita ao orçamento e escopo originais sem ajustes:** Parcialmente atendido ($IDC = 0,96$; ajuste formal M01).

## 5. INDICADORES FINAIS
- **Percentual de Escopo Entregue:** 85,7% da linha de base original (100% do escopo revisado).
- **Desvio de Prazo (Marco Final):** 0 dias (com pico intermediário de +14 dias recuperado).
- **IDC Final:** 0,96 ($VA = \text{R\$ } 10.446,00$; $CR = \text{R\$ } 10.900,00$).
- **IDP Final:** 0,98 ($VA = \text{R\$ } 10.446,00$; $VP = \text{R\$ } 10.686,00$).

## 6. PENDÊNCIAS E RECOMENDAÇÕES
- Alocar chaves assimétricas diretamente na *blockchain* ou em HSM em versão produtiva.
- Implementar derivação de *hash* do paciente com chave composta + *pepper* via Argon2id ou HMAC-SHA256.
- Realizar testes de estresse incluindo API REST + EthSigner e testes de tolerância a falhas de nós validadores.

## 7. ACEITE
(  ) Aceito sem ressalvas &nbsp;&nbsp;&nbsp; (  ) Aceito com ressalvas &nbsp;&nbsp;&nbsp; (  ) Não aceito

**Ressalvas:** ________________________________________________________________________

**Patrocinador (Orientador):** __________________________________ &nbsp;&nbsp;&nbsp; **Data:** ____/____/2026
