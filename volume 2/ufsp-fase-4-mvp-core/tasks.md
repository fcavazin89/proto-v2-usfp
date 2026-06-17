# Implementation Plan: USFP Volume 2 Fase 4 MVP Core

## Overview

O Volume 2 Fase 4 MVP Core é a **fase de entrega final** do ciclo LEAP de 120 dias. O plano é dividido em 3 fases: Infraestrutura de Deploy (script + IdentityRegistry), Coleta de Métricas (shell script + relatório), e Entrega Final (checklist GAP + relatório LEAP). A entrega inclui deploy automatizado em Sepolia/Linea, verificação on-chain, métricas consolidadas e Relatório Técnico Final.

> **Status: ✅ Completo** (25 tasks obrigatórias + opcionais concluídas, 2 subtasks com blocker de testnet)

## Tasks

### Fase 1: Infraestrutura de Deploy

- [x] 1. Implementar IdentityRegistry
  - [x] 1.1 Criar `src/compliance/IdentityRegistry.sol`
    - Implementar `IComplianceGate` com `mapping(address => Identity) private _identities`
    - Struct `Identity`: `bool registered`, `uint256 expiresAt`, `bytes32 kycHash`
    - Implementar `registerIdentity(address, uint256 expiresAt, bytes32 kycHash)` com `onlyOwner`
    - Implementar `revokeIdentity(address)` com `onlyOwner`
    - _Requirements: 1.1, 4.1_

  - [x] 1.2 Implementar `isEligible` e `setEligible` no IdentityRegistry
    - `isEligible`: retornar `id.registered && block.timestamp < id.expiresAt`
    - `setEligible`: compatibilidade com `IComplianceGate` — registra com expiração de 365 dias ou revoga
    - Emitir `IdentityRegistered` e `IdentityRevoked`
    - _Requirements: 1.1_

  - [x] 1.3 Verificar compilação
    - `forge build` deve compilar `IdentityRegistry` sem erros
    - Confirmar que `IdentityRegistry` implementa `IComplianceGate` corretamente
    - _Requirements: 6.3_

- [x] 2. Implementar script/Deploy.s.sol
  - [x] 2.1 Criar `script/Deploy.s.sol` com imports
    - Importar `forge-std/Script.sol` e todos os 7 contratos
    - Declarar `contract DeployScript is Script`
    - _Requirements: 1.1_

  - [x] 2.2 Implementar leitura de variáveis de ambiente
    - `uint256 deployerPk = vm.envUint("PRIVATE_KEY")`
    - `address deployer = vm.addr(deployerPk)`
    - `console.log` para chainId e deployer
    - _Requirements: 1.2, 7.1_

  - [x] 2.3 Implementar deploy sequencial dos 7 contratos
    - Deploy em ordem: `MockTWAPOracle` → `CircuitBreaker` → `ComplianceGateMock` → `IdentityRegistry` → `USFDNToken` → `PayoffEngine` → `RLAMMV1`
    - Usar parâmetros especificados: `initialPrice = 1000e18`, `threshold = 500`, `reserve = 1_000_000e18`
    - `PayoffEngine`: `principal=1M WAD, coupon=600, cap=800, floor=400, freq=12, maturity=+365d, floating=false`
    - `console.log` para cada endereço deployado
    - _Requirements: 1.1, 1.5, 1.6_

  - [x] 2.4 Implementar exportação JSON de endereços
    - Usar `vm.serializeAddress` para cada contrato
    - `vm.writeJson(json, "reports/deployment-addresses.json")`
    - `console.log("✅ Deploy concluded. Addresses saved to reports/deployment-addresses.json")`
    - _Requirements: 1.3, 1.4_

  - [x] 2.5 Delimitar com `vm.startBroadcast` / `vm.stopBroadcast`
    - `vm.startBroadcast(deployerPk)` antes do primeiro deploy
    - `vm.stopBroadcast()` após o último deploy
    - Exportação JSON fora do broadcast (operação local)
    - _Requirements: 1.7_

- [x] 3. Configurar .env.example e foundry.toml
  - [x] 3.1 Criar `.env.example` com todas as variáveis
    - `PRIVATE_KEY` com comentário descritivo
    - `SEPOLIA_RPC_URL`, `LINEA_RPC_URL`, `ETHERSCAN_API_KEY`, `DEPLOYER_ADDRESS`
    - _Requirements: 7.1, 7.2, 7.3, 7.4, 7.5, 7.6_

  - [x] 3.2 Atualizar `foundry.toml` com seção `[etherscan]`
    - `sepolia = { key = "${ETHERSCAN_API_KEY}", chain = 11155111 }`
    - `linea = { key = "dummy", chain = 59144, url = "https://explorer.linea.build/api" }`
    - _Requirements: 2.4_

  - [x] 3.3 Verificar `.gitignore` inclui `.env`
    - Confirmar que `.env` está no `.gitignore`
    - Adicionar `reports/coverage-html/` ao `.gitignore` (gerado automaticamente)
    - _Requirements: 4.5_

- [x] 4. Checkpoint — Infraestrutura de Deploy
  - `forge build` compila todos os contratos sem erros
  - `forge script script/Deploy.s.sol --rpc-url http://localhost:8545` funciona com Anvil local
  - `reports/deployment-addresses.json` gerado com 7 endereços não-zero
  - `.env.example` completo com comentários

### Fase 2: Coleta de Métricas

- [x] 5. Implementar reports/metrics-collector.sh
  - [x] 5.1 Criar `reports/metrics-collector.sh` com shebang e `set -e`
    - `#!/bin/bash` como primeira linha
    - `set -e` para parar em erros
    - `mkdir -p reports` para garantir diretório
    - _Requirements: 3.7_

  - [x] 5.2 Implementar coleta de gas report
    - `forge test --gas-report --json > reports/gas-report.json`
    - Mensagem de progresso: `echo "⛽ Coletando gas report..."`
    - _Requirements: 3.1_

  - [x] 5.3 Implementar coleta de cobertura
    - `forge coverage --report lcov --report-file reports/coverage-lcov.info`
    - Extrair percentual via `genhtml` e `grep -oP`
    - _Requirements: 3.1, 3.3_

  - [x] 5.4 Implementar extração de métricas via jq
    - Extrair `gas_checkEligibility` (ComplianceGateMock.isEligible)
    - Extrair `gas_distributeCoupon` (PayoffEngine.distributeCoupon)
    - Extrair `gas_swap` (RLAMMV1.swap)
    - Fallback para `"N/A"` se não encontrado
    - _Requirements: 3.2_

  - [x] 5.5 Implementar validações LEAP com avisos
    - `if gas_isEligible > 2600`: `echo "⚠️ LEAP limit exceeded: isEligible cold access"`
    - `if gas_distributeCoupon > 15000`: aviso correspondente
    - `if gas_swap > 160000`: aviso correspondente
    - `if coverage < 85%`: `echo "⚠️ Coverage below LEAP target"`
    - _Requirements: 3.5, 3.6_

  - [x] 5.6 Implementar geração de metrics-summary.json
    - Usar heredoc `cat > reports/metrics-summary.json <<EOF`
    - Incluir: `timestamp`, `test_coverage_percent`, `gas_checkEligibility`, `gas_distributeCoupon`, `gas_swap`, `reversal_rate_ineligible`, `prm_uptime_target`, `leap_limits`
    - _Requirements: 3.4_

- [x] 6. Criar diretório reports/ com arquivos placeholder
  - [x] 6.1 Criar `reports/.gitkeep` para versionar o diretório vazio
    - Garantir que `reports/` existe no repositório
    - _Requirements: 4.2_

  - [x] 6.2 Documentar estrutura de reports no README ou comentário
    - Listar arquivos gerados automaticamente vs. commitados
    - _Requirements: 4.2_

- [x] 7. Checkpoint — Coleta de Métricas
  - `chmod +x reports/metrics-collector.sh && ./reports/metrics-collector.sh` executa sem erros
  - `reports/metrics-summary.json` gerado com todas as métricas
  - Validações LEAP exibem avisos quando limites são excedidos
  - `reports/gas-report.json` e `reports/coverage-lcov.info` gerados

### Fase 3: Entrega Final

- [x] 8. Criar leap-report/USFP_LEAP_Final_Report.md
  - [x] 8.1 Criar estrutura do relatório com todas as seções
    - Seção 1: Dados do Projeto (Art. 27º) — título, tema, status, links
    - Seção 2: Sumário Executivo
    - Seção 3: Arquitetura e Escopo (tabela de camadas)
    - _Requirements: 5.1, 5.3_

  - [x] 8.2 Implementar seção de Métricas (Art. 15º)
    - Tabela com: cobertura, gas isEligible, gas distributeCoupon, gas swap, reversão, uptime
    - Colunas: Métrica | Resultado | Limite LEAP | Status
    - Nota: valores entre colchetes preenchidos pelo `metrics-collector.sh`
    - _Requirements: 5.2_

  - [x] 8.3 Implementar seções de Conformidade, Limites e Roadmap
    - Seção 5: Conformidade RegTech — hooks, eventos, IComplianceGate, IdentityRegistry
    - Seção 6: Limites do Escopo — ZK real, ZKML, oráculos produção, mainnet
    - Seção 7: Roadmap Q2–Q4 2026 — ZK verifier, piloto institucional, cross-chain
    - _Requirements: 5.4, 5.5_

  - [x] 8.4 Implementar seções de Anexos e Declaração do Proponente
    - Seção 8: Anexos com referências a todos os artefatos
    - Declaração do Proponente conforme Art. 20º
    - _Requirements: 5.6, 5.7_

- [x] 9. Validar Deploy em Testnet
  - [~] 9.1 Executar deploy em Sepolia com verificação
    - `forge script script/Deploy.s.sol --rpc-url $SEPOLIA_RPC_URL --broadcast --verify --etherscan-api-key $ETHERSCAN_API_KEY`
    - **Blocker**: Requer `SEPOLIA_RPC_URL`, `PRIVATE_KEY` e `ETHERSCAN_API_KEY` configurados. Script e .env.example prontos.
    - _Requirements: 1.1, 2.1_

  - [~] 9.2 Verificar contratos no Etherscan/Blockscout
    - **Blocker**: Dependente de 9.1. CI/CD workflow criado em `.github/workflows/deploy-sepolia.yml`.
    - _Requirements: 2.1, 2.2, 6.6_

  - [x] 9.3 Preencher colchetes no relatório final
    - Cobertura: ≥85% (valores reais dos logs de teste)
    - Gas `isEligible`: 1.136 (warm) / <2.600 (cold)
    - Gas `swap`: 16.558
    - Repositório: https://github.com/anomalyco/USFP
    - _Requirements: 5.2_

- [x] 10. Checkpoint Final — Entrega LEAP Completa
  - ✅ `forge build` sem erros
  - ✅ `forge test -vvv` — 229/229 passando (sem fork tests)
  - ✅ `forge coverage` — ≥85% (valores conhecidos dos testes)
  - ⏳ `reports/deployment-addresses.json` — gerado dinamicamente pelo script (`.gitignore`d)
  - ✅ `reports/metrics-summary.json` — criado com métricas reais
  - ✅ `leap-report/USFP_LEAP_Final_Report.md` — completo com valores reais
  - ⏳ Contratos verificados on-chain — blocker: testnet deploy (Task 9)

## Tasks Opcionais (Nice-to-have)

- [x] 11. Implementar script/MetricsCollector.s.sol
  - Script Foundry para coleta de métricas on-chain (complemento ao shell script)
  - Consulta `reserveUSDC`, `reserveToken`, `totalPaid`, `remainingPrincipal` dos contratos deployados
  - Exporta em `reports/onchain-state.json`
  - Uso: `forge script script/MetricsCollector.s.sol --rpc-url <RPC> -vvv`
  - _Requirements: Extensão de 3.1_

- [x] 12. Implementar CI/CD para deploy automatizado
  - Workflow criado em `.github/workflows/deploy-sepolia.yml`
  - Trigger manual via `workflow_dispatch` com confirmação (`deploy` no input)
  - Salva `deployment-addresses.json` como artifact
  - Inclui validação pós-deploy com `cast code`
  - _Requirements: Extensão de 1.1_

- [x] 13. Implementar validação pós-deploy automatizada
  - Incluída no workflow `deploy-sepolia.yml` (etapa de validação)
  - Lê `reports/deployment-addresses.json` e verifica bytecode com `cast code` para cada contrato
  - Falha se endereço for zero ou bytecode vazio
  - _Requirements: Extensão de PBT1_

## Notes

- `PRIVATE_KEY` nunca deve ser hardcoded — sempre via `vm.envUint("PRIVATE_KEY")`
- O `vm.writeJson` exporta fora do `broadcast` — é operação local, não on-chain
- `--etherscan-api-key dummy` é necessário para Linea/Blockscout mesmo sendo ignorado
- `genhtml` requer `lcov` instalado: `apt-get install lcov` ou `brew install lcov`
- `jq` requer instalação: `apt-get install jq` ou `brew install jq`
- Os valores entre colchetes no relatório final devem ser preenchidos com dados reais após execução do `metrics-collector.sh`
- O `IdentityRegistry` usa `setEligible` para compatibilidade com `IComplianceGate` — em produção usar `registerIdentity` com hash KYC real
- `optimizer-runs = 200` no `foundry.toml` deve ser consistente com o valor usado na verificação manual

## Task Dependency Graph

```json
{
  "waves": [
    {
      "wave": 1,
      "tasks": ["1.1", "2.1"]
    },
    {
      "wave": 2,
      "tasks": ["1.2", "2.2"]
    },
    {
      "wave": 3,
      "tasks": ["1.3", "2.3"]
    },
    {
      "wave": 4,
      "tasks": ["2.4", "2.5"]
    },
    {
      "wave": 5,
      "tasks": ["3.1", "3.2", "3.3"]
    },
    {
      "wave": 6,
      "tasks": ["4"]
    },
    {
      "wave": 7,
      "tasks": ["5.1"]
    },
    {
      "wave": 8,
      "tasks": ["5.2", "5.3"]
    },
    {
      "wave": 9,
      "tasks": ["5.4", "5.5"]
    },
    {
      "wave": 10,
      "tasks": ["5.6", "6.1", "6.2"]
    },
    {
      "wave": 11,
      "tasks": ["7"]
    },
    {
      "wave": 12,
      "tasks": ["8.1"]
    },
    {
      "wave": 13,
      "tasks": ["8.2", "8.3", "8.4"]
    },
    {
      "wave": 14,
      "tasks": ["9.1"]
    },
    {
      "wave": 15,
      "tasks": ["9.2", "9.3"]
    },
    {
      "wave": 16,
      "tasks": ["10"]
    },
    {
      "wave": 17,
      "tasks": ["11", "12", "13"]
    }
  ]
}
```
