# Relatório de Status Final — Encerramento do Projeto de TCC

**Projeto:** Utilização de Blockchain em Sistemas de Compartilhamento de Dados na Saúde  
**Gerente do Projeto:** Eduarda Frederico  
**Patrocinador (Orientador):** Prof. Herbert R. Fernandes / Prof. Thiago B. Lô  
**Data de Status (Encerramento):** *07/12/2026*  
**Repositório:** https://github.com/eduardafred/blockchain-tcc 

---

## 1. Farol Geral por Dimensão

| Dimensão | Farol | Síntese da Situação Final |
| :--- | :---: | :--- |
| **Escopo** | 🟡 Amarelo | 85,7% da linha de base original entregue integralmente; **100% do escopo revisado** concluído após aprovação formal da mudança M01. |
| **Prazo** | 🟡 Amarelo | Marco final (Banca) entregue sem atraso (0 dias), porém houve desvios intermediários de até +14 dias (M2) absorvidos por ações corretivas. |
| **Custo** | 🟡 Amarelo | Custo Real ($CR = \text{R\$ } 10.900,00$) superou a Linha de Base ($ONT = \text{R\$ } 10.686,00$) em R$ 214,00 ($IDC = 0,96$), mantendo-se dentro do Orçamento Total (R$ 11.220,30). |
| **Riscos** | 🟢 Verde | Riscos R1, R2 e R3 materializados e absorvidos pela reserva de contingência (R$ 866,00); risco imprevisto R5 mitigado na revisão final. |
| **Qualidade** | 🟢 Verde | 60 testes automatizados aprovados no Hardhat (100%), consenso IBFT 2.0 estável (30–31 blocos/min sob estresse) e artigo aprovado no modelo SBC. |

---

## 2. Indicadores Finais de Desempenho (EVM e Esforço)

- **Orçamento no Término (ONT / Linha de Base):** R$ 10.686,00
- **Orçamento Total (com Reserva Gerencial de 5%):** R$ 11.220,30
- **Valor Planejado (VP):** R$ 10.686,00
- **Valor Agregado (VA):** R$ 10.446,00
- **Custo Real (CR):** R$ 10.900,00
- **Variação de Custo (VC):** -R$ 454,00
- **Variação de Prazo (VPr):** -R$ 240,00
- **Índice de Desempenho de Custo (IDC):** 0,96
- **Índice de Desempenho de Prazo (IDP):** 0,98
- **Esforço Total:** 368,0 h realizadas frente a 328,0 h estimadas via PERT (+12,2%)

---

## 3. Pendências Entregues ao Patrocinador (Evolução Futura)

As pendências abaixo não impedem o encerramento da Prova de Conceito, sendo formalmente transferidas como recomendações para trabalhos futuros:
1. Migração da custódia de chaves assimétricas institucionais de arquivo local para mapeamento *on-chain* ou módulo HSM dedicado (decorrente da Mudança M01).
2. Implementação em código de chave composta de alta entropia (CPF + Data de Nascimento + Nome da Mãe + *pepper*) com função de derivação custosa (Argon2id ou HMAC-SHA256) para o identificador do paciente.
3. Execução de testes de estresse ponta a ponta incluindo a camada da API REST e do EthSigner em infraestrutura dedicada (>8 GB RAM).
4. Avaliação de tolerância a falhas com derrubada intencional de nós validadores IBFT 2.0 e implementação de filtros avançados nas consultas estatísticas da Secretaria de Saúde.