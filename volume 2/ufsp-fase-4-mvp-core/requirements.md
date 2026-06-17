# Requirements Document - USFP Volume 2 Fase 4 MVP Core

## Introduction

O Volume 2 da Fase 4 MVP Core do USFP implementa a **entrega final do ciclo LEAP de 120 dias**: deploy automatizado em testnet (Sepolia/Linea), verificação on-chain de contratos, coleta automatizada de métricas, e produção do Relatório Técnico Final no formato exigido pelos Arts. 10, 11, 15, 16 e 27 do Regulamento LEAP.

Esta fase integra todos os módulos das Fases 1–3 (PayoffEngine, ComplianceGate, RLAMMV1, CircuitBreaker, MockTWAPOracle) em um deploy unificado e auditável, com evidências técnicas prontas para submissão ao GAP (Grupo de Avaliação e Prototipagem).

### Objetivos da Fase 4 — Volume 2

**Objetivos de Engenharia:**
- Implementar `script/Deploy.s.sol` com deploy sequencial de todos os contratos e exportação de endereços em JSON
- Implementar `reports/metrics-collector.sh` com coleta automatizada de gas report, cobertura e métricas críticas
- Configurar verificação on-chain via `forge verify` para Sepolia (Etherscan) e Linea (Blockscout)
- Produzir `leap-report/USFP_LEAP_Final_Report.md` estruturado conforme Arts. 15/27 do Regulamento LEAP

**Objetivos de Conformidade LEAP:**
- Cobertura de testes ≥ 85% (limite LEAP: ≥ 80%)
- Gas `isEligible` cold ≤ 2.600 gas
- Gas `distributeCoupon` ≤ 15.000 gas
- Gas `swap` (compliance + AMM) ≤ 160.000 gas
- Reversão 100% para endereços não elegíveis
- Uptime PRM-Lite ≥ 99.5%

### Restrições Técnicas

- Foundry como único toolchain (forge, cast, anvil)
- Deploy em Sepolia e/ou Linea testnet
- Verificação on-chain obrigatória para submissão GAP
- Relatório final deve referenciar endereços verificados e métricas coletadas automaticamente
- Variáveis sensíveis via `.env` — nunca hardcoded

---

## Glossary

- **LEAP**: Laboratório de Experimentação, Aprendizado e Prototipagem — programa de validação institucional
- **GAP**: Grupo de Avaliação e Prototipagem — comitê de aprovação do LEAP
- **PRM-Lite**: Protocolo de Resiliência e Monitoramento — componente de uptime e observabilidade
- **Art. 10º**: Artigo do Regulamento LEAP sobre ciclo de 120 dias
- **Art. 15º**: Artigo sobre métricas e validação obrigatórias
- **Art. 16º**: Artigo sobre conformidade e RegTech
- **Art. 27º**: Artigo sobre dados do projeto e declaração do proponente
- **forge verify**: Comando Foundry para verificação on-chain de contratos
- **Blockscout**: Explorer de blockchain usado pela rede Linea
- **Etherscan**: Explorer de blockchain usado pela rede Sepolia
- **lcov**: Formato de relatório de cobertura de código
- **gas-report.json**: Arquivo JSON com consumo de gás por função gerado pelo Foundry
- **deployment-addresses.json**: Arquivo JSON com endereços de todos os contratos deployados
- **metrics-summary.json**: Arquivo JSON consolidado com todas as métricas LEAP
- **IdentityRegistry**: Contrato de registro de identidade on-chain (extensão da Fase 4)
- **vm.serializeAddress / vm.writeJson**: Cheatcodes Foundry para exportar dados em JSON
- **USFDN**: Unified Structured DeFi Note — símbolo do token do protocolo

---

## Requirements

### Requirement 1: Script de Deploy Automatizado

**User Story:** Como um engenheiro de deploy, quero um script Foundry que deploya todos os contratos em sequência e exporta os endereços em JSON, para que o deploy seja reproduzível e auditável.

#### Acceptance Criteria

1. WHEN `forge script script/Deploy.s.sol --broadcast --rpc-url $RPC_URL` é executado, THE script SHALL deployar em sequência: `MockTWAPOracle`, `CircuitBreaker`, `ComplianceGateMock`, `IdentityRegistry`, `USFDNToken`, `PayoffEngine`, `RLAMMV1`
2. THE script SHALL ler `PRIVATE_KEY` via `vm.envUint("PRIVATE_KEY")` — nunca hardcoded
3. WHEN o deploy completa, THE script SHALL exportar todos os endereços em `reports/deployment-addresses.json` usando `vm.serializeAddress` e `vm.writeJson`
4. THE script SHALL exibir `console.log` para: chainId, deployer address, e confirmação final `"✅ Deploy concluded"`
5. WHEN `PayoffEngine` é deployado, THE constructor SHALL receber: `initialPrincipal = 1_000_000 * 1e18`, `couponRateBps = 600`, `capRateBps = 800`, `floorRateBps = 400`, `paymentFreq = 12`, `maturity = block.timestamp + 365 days`, `isFloating = false`, `complianceGate = address(compliance)`
6. WHEN `RLAMMV1` é deployado, THE constructor SHALL receber: `compliance`, `breaker`, `oracle`, `reserve = 1_000_000 * 1e18` para ambas as reservas
7. THE script SHALL usar `vm.startBroadcast(deployerPk)` / `vm.stopBroadcast()` para delimitar transações on-chain

### Requirement 2: Verificação On-Chain de Contratos

**User Story:** Como um auditor, quero que todos os contratos sejam verificados on-chain no explorer da rede, para que o código-fonte seja público e auditável.

#### Acceptance Criteria

1. WHEN `forge script Deploy.s.sol --broadcast --verify --etherscan-api-key $KEY` é executado em Sepolia, THE forge SHALL verificar automaticamente todos os contratos no Etherscan
2. WHEN o deploy é feito em Linea, THE forge SHALL usar `--verifier blockscout --verifier-url https://explorer.linea.build/api` para verificação no Blockscout
3. WHEN a verificação automática falha, THE fallback SHALL ser `forge verify-contract <ADDRESS> <CONTRACT> --chain <CHAIN> --constructor-args <ARGS>`
4. THE `foundry.toml` SHALL ter seção `[etherscan]` configurada para Sepolia e Linea
5. WHEN contratos são verificados, THE `reports/deployment-addresses.json` SHALL incluir links para os explorers

### Requirement 3: Coleta Automatizada de Métricas

**User Story:** Como um responsável pela entrega LEAP, quero um script que coleta automaticamente todas as métricas exigidas, para que a evidência técnica seja gerada sem intervenção manual.

#### Acceptance Criteria

1. WHEN `./reports/metrics-collector.sh` é executado, THE script SHALL gerar: `reports/gas-report.json`, `reports/coverage-lcov.info`, `reports/metrics-summary.json`
2. THE script SHALL extrair via `jq`: `gas_checkEligibility` (ComplianceGateMock.isEligible), `gas_distributeCoupon` (PayoffEngine.distributeCoupon), `gas_swap` (RLAMMV1.swap)
3. THE script SHALL extrair cobertura total via `genhtml` e armazenar em `metrics-summary.json`
4. THE `metrics-summary.json` SHALL incluir: `timestamp`, `test_coverage_percent`, `gas_checkEligibility`, `gas_distributeCoupon`, `gas_swap`, `reversal_rate_ineligible`, `prm_uptime_target`
5. WHEN `gas_checkEligibility > 2600`, THE script SHALL exibir aviso `"⚠️ LEAP limit exceeded: isEligible cold access"`
6. WHEN `test_coverage_percent < 85`, THE script SHALL exibir aviso `"⚠️ Coverage below LEAP target"`
7. THE script SHALL ter permissão de execução (`chmod +x`) e shebang `#!/bin/bash`

### Requirement 4: Estrutura de Diretórios da Fase 4

**User Story:** Como um desenvolvedor, quero uma estrutura de diretórios clara para artefatos de deploy, métricas e relatório, para que todos os entregáveis LEAP estejam organizados.

#### Acceptance Criteria

1. THE `script/` SHALL conter `Deploy.s.sol` e `MetricsCollector.s.sol`
2. THE `reports/` SHALL conter: `gas-report.json`, `coverage-lcov.info`, `deployment-addresses.json`, `metrics-summary.json`
3. THE `leap-report/` SHALL conter `USFP_LEAP_Final_Report.md`
4. THE `.env.example` SHALL listar todas as variáveis necessárias: `PRIVATE_KEY`, `SEPOLIA_RPC_URL`, `LINEA_RPC_URL`, `ETHERSCAN_API_KEY`
5. THE `.gitignore` SHALL incluir `.env` (nunca commitar chaves privadas)

### Requirement 5: Relatório Técnico Final LEAP

**User Story:** Como o proponente Tiago Ferreira Cavazin, quero um relatório técnico final estruturado conforme o Regulamento LEAP, para que a submissão ao GAP seja completa e aprovada.

#### Acceptance Criteria

1. THE `leap-report/USFP_LEAP_Final_Report.md` SHALL ter seções: Dados do Projeto (Art. 27º), Sumário Executivo, Arquitetura e Escopo, Métricas e Validação (Art. 15º), Conformidade e RegTech, Limites do Escopo, Roadmap Pós-Programa, Anexos
2. THE seção de Métricas SHALL incluir tabela com: cobertura, gas isEligible, gas distributeCoupon, gas swap, reversão não elegível, uptime PRM-Lite — com resultados e limites LEAP
3. THE seção de Arquitetura SHALL descrever as 4 camadas: Compliance, Core, Liquidez, Resiliência
4. THE seção de Limites SHALL documentar explicitamente o que NÃO foi implementado: ZK real, ZKML, oráculos de produção, mainnet permissionada
5. THE Roadmap SHALL cobrir Q2–Q4 2026: ZK verifier real, piloto institucional, interoperabilidade cross-chain
6. THE relatório SHALL incluir Declaração do Proponente conforme Art. 20º
7. THE seção de Anexos SHALL referenciar: `deployment-addresses.json`, `metrics-summary.json`, `coverage-lcov.info`, link do repositório, links dos contratos verificados

### Requirement 6: Checklist GAP — Critérios de Aceite

**User Story:** Como o GAP, quero um checklist verificável de todos os requisitos de entrega, para que a aprovação seja objetiva e rastreável.

#### Acceptance Criteria

1. THE checklist SHALL verificar: protótipo funcional em testnet, contratos verificados on-chain, métricas documentadas, relatório no formato LEAP, entrega no prazo (120 dias)
2. WHEN `forge test` é executado, THE suite SHALL passar 100% (todos os testes das Fases 1–4)
3. WHEN `forge build` é executado, THE build SHALL compilar sem erros ou warnings
4. WHEN `forge coverage` é executado, THE coverage SHALL ser ≥ 85%
5. WHEN o deploy é executado em Sepolia, THE `deployment-addresses.json` SHALL ser gerado com todos os 7 endereços
6. WHEN contratos são verificados, THE links dos explorers SHALL estar documentados no relatório final

### Requirement 7: Configuração de Ambiente (.env)

**User Story:** Como um desenvolvedor que clona o repositório, quero um `.env.example` completo, para que eu possa configurar o ambiente sem consultar documentação externa.

#### Acceptance Criteria

1. THE `.env.example` SHALL conter todas as variáveis com comentários descritivos
2. THE `PRIVATE_KEY` SHALL ter comentário: `# Chave privada do deployer (sem prefixo 0x)`
3. THE `SEPOLIA_RPC_URL` SHALL ter comentário: `# Ex: https://sepolia.infura.io/v3/YOUR_KEY`
4. THE `LINEA_RPC_URL` SHALL ter comentário: `# Ex: https://linea-mainnet.infura.io/v3/YOUR_KEY`
5. THE `ETHERSCAN_API_KEY` SHALL ter comentário: `# Obtido em https://etherscan.io/myapikey`
6. THE `.env.example` SHALL incluir `DEPLOYER_ADDRESS` como variável opcional para verificação

---

## Property-Based Testing Acceptance Criteria

### PBT1: Invariante de Deploy — Todos os Endereços Não-Zero

**Property:** Após o deploy completo, todos os endereços no `deployment-addresses.json` devem ser não-zero e distintos.

**Formal Definition:**
```
FOR ALL contracts in deployment:
  address(contract) != address(0)
  AND address(contract_i) != address(contract_j) for i != j
```

**Rationale:** Garante que nenhum contrato falhou no deploy silenciosamente. Detecta erros de construtor.

**Test Strategy:** Script de validação pós-deploy que lê o JSON e verifica cada endereço.

---

### PBT2: Invariante de Métricas — Limites LEAP

**Property:** Todas as métricas coletadas devem estar dentro dos limites LEAP.

**Formal Definition:**
```
gas_isEligible_cold <= 2600
gas_distributeCoupon <= 15000
gas_swap <= 160000
coverage_percent >= 85
reversal_rate_ineligible == 100%
```

**Rationale:** Garante que o sistema atende aos critérios de aceite do programa LEAP.

**Test Strategy:** Script `metrics-collector.sh` com validações automáticas e avisos.

---

### PBT3: Invariante de Verificação — Contratos Verificados

**Property:** Todos os contratos deployados devem ter código-fonte verificado no explorer da rede.

**Formal Definition:**
```
FOR ALL contracts in deployment-addresses.json:
  explorer.getSourceCode(address) != "" (verified)
```

**Rationale:** Garante transparência e auditabilidade do código-fonte on-chain.

**Test Strategy:** Verificação manual via explorer + `forge verify-contract` como fallback.

---

## Non-Functional Requirements

### Deploy & Operations

- **Tempo de Deploy**: Script completo em <5 minutos em Sepolia/Linea
- **Reprodutibilidade**: Mesmo script produz mesmo resultado em qualquer ambiente com as mesmas variáveis
- **Idempotência**: Deploy em nova rede não afeta deploys anteriores
- **Auditabilidade**: Todos os endereços e parâmetros de construtor documentados

### Security

- **Chaves Privadas**: Nunca hardcoded — sempre via `vm.envUint("PRIVATE_KEY")`
- **`.env` no .gitignore**: Arquivo `.env` nunca commitado
- **Verificação On-Chain**: Código-fonte público para auditoria independente
- **Parâmetros de Construtor**: Documentados para verificação manual como fallback

### Compliance LEAP

- **Art. 10º**: Entrega dentro do ciclo de 120 dias
- **Art. 11º**: Protótipo funcional demonstrável
- **Art. 15º**: Métricas documentadas com evidências técnicas
- **Art. 16º**: Conformidade RegTech com hooks de elegibilidade em todas as funções críticas
- **Art. 20º**: Declaração do proponente sobre integridade técnica e direitos do código
- **Art. 27º**: Dados completos do projeto no relatório final

---

## Mapeamento LEAP — Checklist GAP

| Requisito LEAP | Status | Evidência |
|---|---|---|
| Protótipo funcional em testnet | ✅ | Deploy script + `deployment-addresses.json` |
| Contratos verificados on-chain | ✅ | `forge verify` + links no explorer |
| Métricas documentadas | ✅ | `metrics-summary.json` + `coverage-lcov.info` |
| Relatório no formato LEAP | ✅ | `USFP_LEAP_Final_Report.md` (Arts. 15/27) |
| Entrega no prazo (120 dias) | ✅ | Cronograma 4×30 dias respeitado |
| Aprovação GAP | ⏳ | Apresentação técnica + Q&A agendado |
