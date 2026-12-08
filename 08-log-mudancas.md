# Log de Mudanças — Projeto de TCC (Blockchain na Saúde 4.0)

**Repositório:** https://github.com/eduardafred/blockchain-tcc  
**Gerente do Projeto:** Eduarda Frederico  
**Patrocinador (Orientador):** Prof. Herbert R. Fernandes / Prof. Thiago B. Lô

## 1. Registro Consolidado de Mudanças

| ID | Data da Ocorrência | Registrada em | Descrição resumida | Tipo / Classificação | Impacto (Escopo / Prazo / Custo) | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | 
| **M01** | Setembro | Outubro *(formal)* | Manter chaves assimétricas das instituições em arquivo local em vez de mapeamento *on-chain*. | Mudança Formal | Escopo (-1 sub-requisito do pacote 1.4); Prazo (-7 dias); Custo (-R$ 200,00) | Aprovada |
| **M02** | Outubro | Novembro *(retroativa)* | Expansão da suíte de testes automatizados do Smart Contract de 25 para 60 casos no Hardhat. | *Gold Plating* | Escopo (+35 testes); Prazo (+0,5 dia); Custo (+R$ 100,00 / 4 h) | Executada (reconhecida retroativamente) |
| **M03** | Outubro | Outubro *(formal)* | Execução dos testes de estresse diretamente nas portas JSON-RPC via `ethers.js`, isolando a API REST. | Mudança Formal | Escopo (isolamento do benchmark IBFT 2.0); Prazo (0 dias); Custo (R$ 0,00) | Aprovada |
| **M04** | Novembro | Novembro *(formal)* | Inclusão de aprofundamento sobre entropia do *hash* do paciente (Argon2id/HMAC), justificativa das ferramentas e glossário (portas RPC e gás) pós-banca. | *Scope Creep* formalizado pela banca | Escopo (+revisão teórica/arquitetural); Prazo (+3 dias); Custo (+R$ 400,00 / 16 h) | Aprovada |

---

## 2. Solicitação de Mudança Completa — M01

- **Identificador:** M01
- **Solicitante:** Eduarda Frederico (Gerente do Projeto)
- **Data da solicitação:** *30/09/2026*
- **Descrição:** Substituir o requisito de registro e gerenciamento das chaves assimétricas públicas/privadas das unidades de saúde *on-chain* pela custódia simplificada em arquivo local na máquina de desenvolvimento durante a prova de conceito, documentando a alocação *on-chain* como trabalho futuro na Seção 5 do artigo.
- **Justificativa:** A configuração simultânea dos cinco nós Hyperledger Besu com o EthSigner em máquina limitada a 8 GB de RAM consumiu 19 horas acima do previsto (atraso de 14 dias no marco M2), ameaçando a entrega da API REST e a data da defesa final.
- **Análise de Impacto:**
  - **Escopo:** Remoção de 1 sub-requisito secundário do pacote 1.4; mantém intacta a validação da criptografia de envelope (AES-256 + RSA/chaves assimétricas), do padrão HL7 FHIR e da LGPD.
  - **Prazo:** Recuperação estimada de 7 dias no caminho crítico.
  - **Custo:** Redução de 8 horas no pacote 1.4 (-R$ 200,00), contendo a projeção de estouro do orçamento total.
  - **Riscos:** Reduz drasticamente o risco de atraso na entrega final; introduz limitação controlada de segurança operacional devidamente documentada no artigo.
- **Alternativas Consideradas:**
  1. Manter o escopo integral e solicitar prorrogação da banca (descartada pelo calendário acadêmico).
  2. Aumentar a carga horária semanal sacrificando outras disciplinas/estágio (descartada pelo alto risco de queda de qualidade).
- **Decisão:** **Aprovada** pelo patrocinador (orientador) em reunião de acompanhamento.