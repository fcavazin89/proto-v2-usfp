# Requirements Document - USFP Volume 2 Fase 1 MVP Core

## Introduction

O Volume 2 da Fase 1 MVP Core do USFP entrega o pacote técnico completo e autocontido do **PayoffEngine** — o motor de cálculo de rendimentos de renda fixa. Este volume foca exclusivamente na fundação matemática e de engenharia: aritmética de ponto fixo, estrutura Foundry institucional, suíte de testes com fuzzing e invariantes, pipeline CI/CD e preparação para verificação formal (Certora/Halmos).

Todo o código segue padrões institucionais: otimização de gás, matemática de ponto fixo com 18 casas decimais (WAD), cobertura de testes >85% e relatório de gás automatizado no CI.

### Objetivos da Fase 1 — Volume 2

**Objetivos de Engenharia:**
- Entregar PayoffEngine v1 pronto para clonagem, compilação e validação local em <5 minutos
- Garantir matemática determinística e auditável para cupom fixo, flutuante, cap/floor e amortização
- Estabelecer pipeline CI/CD com lint, format, gas-report e cobertura automatizados
- Preparar contratos para verificação formal com invariantes documentados

**Objetivos Técnicos:**
- Implementar `_getEffectiveRateBps()` com suporte a cap/floor
- Implementar `calculateAccruedInterest()` com aritmética WAD (1e18)
- Implementar `amortizePrincipal()` para amortização parcial
- Garantir cobertura >85% com testes unitários, fuzz e invariantes
- Exportar relatório de gás automaticamente no CI

### Restrições Técnicas

- Solidity ^0.8.20 com checked arithmetic nativo
- Foundry como único toolchain (forge, cast, anvil)
- Aritmética de ponto fixo WAD (1e18) — sem divisão antes de multiplicação
- Gas máximo: `calculateAccruedInterest` ≤ 50.000 gas
- Sem dependências externas além de `forge-std` e `openzeppelin-contracts`

---

## Glossary

- **WAD**: Unidade de ponto fixo com 18 casas decimais (1e18 = 1.0)
- **BPS**: Basis Points — 1 bps = 0.01%, 10000 bps = 100%
- **Cap**: Taxa máxima aplicável em cupom flutuante
- **Floor**: Taxa mínima aplicável em cupom flutuante
- **Amortização**: Redução parcial do principal ao longo do tempo
- **Effective Rate**: Taxa resultante após aplicação de cap/floor e spread
- **Accrued Interest**: Juros acumulados no período calculados sobre o principal
- **Invariante**: Propriedade matemática que deve ser verdadeira em qualquer estado do contrato
- **Fuzz Test**: Teste com inputs aleatórios gerados pelo Foundry para encontrar edge cases
- **Forge**: Ferramenta de compilação e teste do Foundry
- **Anvil**: Nó local EVM do Foundry para deploy e testes de integração
- **Gas Snapshot**: Arquivo `.gas-snapshot` gerado pelo Foundry com consumo de gás por função
- **Certora**: Ferramenta de verificação formal para smart contracts
- **Halmos**: Verificador formal simbólico para Foundry

---

## Requirements

### Requirement 1: Estrutura do Repositório Foundry Institucional

**User Story:** Como um engenheiro de smart contracts, quero um repositório Foundry com estrutura institucional padronizada, para que eu possa compilar, testar e fazer deploy em <5 minutos após clonar.

#### Acceptance Criteria

1. WHEN o repositório é clonado e `forge install` é executado, THE build SHALL completar sem erros em <2 minutos com `forge build`
2. THE repositório SHALL ter estrutura de diretórios: `src/` (contratos), `test/unit/` (testes unitários), `test/invariant/` (testes de invariante), `script/` (scripts de deploy), `lib/` (dependências)
3. WHEN `forge fmt --check` é executado, THE formatter SHALL retornar exit code 0 sem diferenças
4. THE `foundry.toml` SHALL configurar: `solc = "0.8.20"`, `optimizer = true`, `optimizer_runs = 200`, `fuzz.runs = 10000`, `invariant.runs = 500`, `gas_reports = ["PayoffEngine"]`
5. WHEN `forge test --gas-report` é executado, THE CI SHALL exportar relatório de gás automaticamente
6. THE repositório SHALL incluir `.github/workflows/ci.yml` com jobs: lint (forge fmt), build (forge build), test (forge test), gas-report (forge test --gas-report)

### Requirement 2: PayoffEngine v1 — Taxa Efetiva com Cap/Floor

**User Story:** Como o PayoffEngine, quero calcular a taxa efetiva aplicando cap e floor sobre a taxa base, para que cupons flutuantes respeitem limites contratuais.

#### Acceptance Criteria

1. WHEN `_getEffectiveRateBps(baseRateBps, spreadBps, capBps, floorBps)` é chamado com taxa base + spread dentro dos limites, THE function SHALL retornar `baseRateBps + spreadBps`
2. WHEN `baseRateBps + spreadBps > capBps`, THE function SHALL retornar `capBps` (taxa limitada pelo teto)
3. WHEN `baseRateBps + spreadBps < floorBps`, THE function SHALL retornar `floorBps` (taxa limitada pelo piso)
4. WHEN `capBps == 0 && floorBps == 0`, THE function SHALL tratar como sem limites e retornar `baseRateBps + spreadBps`
5. THE function SHALL ser `pure` (sem leitura de storage) e consumir ≤ 500 gas
6. WHEN `baseRateBps` ou `spreadBps` causam overflow em uint256, THE function SHALL reverter com `SafeMath` ou checked arithmetic nativo do Solidity 0.8+

### Requirement 3: PayoffEngine v1 — Cálculo de Juros Acumulados

**User Story:** Como o PayoffEngine, quero calcular juros acumulados com aritmética WAD de ponto fixo, para que os cálculos sejam determinísticos e auditáveis.

#### Acceptance Criteria

1. WHEN `calculateAccruedInterest(principal, effectiveRateBps, daysElapsed)` é chamado, THE function SHALL calcular: `interest = (principal × effectiveRateBps × daysElapsed) / (36500 × 10000)` usando aritmética WAD
2. WHEN `principal = 1e18` (1 WAD), `effectiveRateBps = 1000` (10% a.a.), `daysElapsed = 365`, THE function SHALL retornar exatamente `1e17` (0.1 WAD = 10%)
3. WHEN `daysElapsed = 0`, THE function SHALL retornar `0` sem reverter
4. WHEN `principal = 0`, THE function SHALL retornar `0` sem reverter
5. THE function SHALL consumir ≤ 50.000 gas em qualquer input válido
6. THE function SHALL ser `pure` e não modificar estado
7. WHEN `effectiveRateBps > 100000` (>1000% a.a.), THE function SHALL reverter com `RATE_TOO_HIGH` para prevenir overflow

### Requirement 4: PayoffEngine v1 — Amortização de Principal

**User Story:** Como o PayoffEngine, quero amortizar o principal parcialmente, para que títulos com amortização programada reduzam o saldo devedor corretamente.

#### Acceptance Criteria

1. WHEN `amortizePrincipal(currentPrincipal, amortizationRateBps)` é chamado, THE function SHALL calcular: `amortized = (currentPrincipal × amortizationRateBps) / 10000`
2. WHEN `amortizationRateBps = 10000` (100%), THE function SHALL retornar `currentPrincipal` (amortização total)
3. WHEN `amortizationRateBps = 0`, THE function SHALL retornar `0` (sem amortização)
4. WHEN `amortizationRateBps > 10000`, THE function SHALL reverter com `INVALID_AMORTIZATION_RATE`
5. THE function SHALL ser `pure` e consumir ≤ 1.000 gas
6. FOR ALL `currentPrincipal` e `amortizationRateBps` válidos: `amortizePrincipal(p, r) <= p` (amortização nunca excede o principal)

### Requirement 5: Suíte de Testes Unitários

**User Story:** Como um engenheiro de qualidade, quero uma suíte de testes unitários abrangente, para que todos os caminhos do PayoffEngine sejam validados.

#### Acceptance Criteria

1. THE test suite SHALL cobrir todos os caminhos de `_getEffectiveRateBps()`: sem limites, com cap ativo, com floor ativo, com ambos
2. THE test suite SHALL cobrir `calculateAccruedInterest()`: caso base (10% a.a. / 365 dias), zero days, zero principal, taxa máxima
3. THE test suite SHALL cobrir `amortizePrincipal()`: 100% amortização, 0% amortização, amortização parcial (50%), taxa inválida
4. WHEN `forge test` é executado, THE test suite SHALL passar 100% dos testes sem falhas
5. WHEN `forge coverage` é executado, THE coverage report SHALL mostrar ≥ 85% de cobertura de linhas para `PayoffEngine.sol`
6. THE test file SHALL estar em `test/unit/PayoffEngine.t.sol` e herdar de `forge-std/Test.sol`

### Requirement 6: Testes de Fuzzing

**User Story:** Como um engenheiro de segurança, quero testes de fuzzing com inputs aleatórios, para que edge cases matemáticos sejam detectados automaticamente.

#### Acceptance Criteria

1. THE fuzz test `testFuzzAccruedInterest(uint256 principal, uint256 rateBps, uint256 days)` SHALL usar `bound()` para limitar inputs a ranges válidos: `principal ∈ [1, 1e30]`, `rateBps ∈ [1, 10000]`, `days ∈ [1, 3650]`
2. WHEN o fuzz test é executado com 10.000 runs, THE test SHALL nunca reverter por overflow ou underflow
3. THE fuzz test SHALL verificar a propriedade: `calculateAccruedInterest(p, r, d) <= p` (juros nunca excedem o principal para taxas ≤ 100% a.a.)
4. THE fuzz test `testFuzzEffectiveRate(uint256 base, uint256 spread, uint256 cap, uint256 floor)` SHALL verificar: resultado sempre está entre `floor` e `cap` quando ambos são não-zero
5. WHEN `forge test --fuzz-runs 10000` é executado, THE fuzz suite SHALL completar em <60 segundos

### Requirement 7: Testes de Invariantes

**User Story:** Como um engenheiro de verificação formal, quero invariantes documentados e testados, para que propriedades matemáticas fundamentais sejam garantidas.

#### Acceptance Criteria

1. THE invariant `invariant_interestNeverExceedsPrincipal()` SHALL verificar: para qualquer estado do contrato, `accruedInterest <= principal`
2. THE invariant `invariant_effectiveRateWithinBounds()` SHALL verificar: para qualquer estado, `floorBps <= effectiveRate <= capBps` quando ambos são não-zero
3. THE invariant `invariant_amortizationMonotone()` SHALL verificar: `amortizePrincipal(p, r) <= p` para todo `p` e `r` válidos
4. WHEN `forge test --invariant` é executado com 500 runs, THE invariant suite SHALL passar 100%
5. THE invariant tests SHALL estar em `test/invariant/PayoffEngine.invariant.t.sol`
6. CADA invariante SHALL ter comentário Natspec documentando a propriedade matemática formal

### Requirement 8: Pipeline CI/CD

**User Story:** Como um engenheiro de DevOps, quero um pipeline CI/CD completo, para que cada push/PR seja validado automaticamente.

#### Acceptance Criteria

1. THE `.github/workflows/ci.yml` SHALL ter jobs sequenciais: `lint` → `build` → `test` → `gas-report`
2. WHEN um PR é aberto, THE CI SHALL executar `forge fmt --check` e falhar se houver diferenças de formatação
3. WHEN `forge build` falha, THE CI SHALL bloquear o merge do PR
4. WHEN `forge test` falha, THE CI SHALL bloquear o merge do PR e exibir o teste que falhou
5. THE CI SHALL executar `forge test --gas-report` e salvar o output como artifact do workflow
6. THE CI SHALL usar `actions/cache` para cachear dependências Foundry e reduzir tempo de build
7. WHEN todos os jobs passam, THE CI SHALL exibir badge de status no README

### Requirement 9: Deploy Local com Anvil

**User Story:** Como um desenvolvedor, quero fazer deploy local do PayoffEngine em <5 minutos, para que eu possa validar iterativamente sem custos de testnet.

#### Acceptance Criteria

1. WHEN `anvil` é iniciado e `forge script script/Deploy.s.sol --broadcast --rpc-url http://localhost:8545` é executado, THE deploy SHALL completar com sucesso
2. THE `script/Deploy.s.sol` SHALL usar `vm.startBroadcast()` e `console.log()` para exibir endereços deployados
3. WHEN o deploy completa, THE script SHALL exibir: endereço do PayoffEngine, block number, gas usado
4. THE deploy local SHALL completar em <30 segundos
5. WHEN `cast call <address> "calculateAccruedInterest(uint256,uint256,uint256)" 1000000000000000000 1000 365` é executado após deploy, THE call SHALL retornar `100000000000000000` (10% de 1 WAD)

### Requirement 10: Mapeamento com Critérios LEAP

**User Story:** Como um gestor de projeto, quero rastreabilidade entre implementação e critérios de aceite LEAP, para que a conformidade seja verificável.

#### Acceptance Criteria

1. THE `requirements.md` SHALL mapear cada requisito a um critério LEAP específico
2. THE `tasks.md` SHALL referenciar requisitos específicos em cada task
3. WHEN `forge test --gas-report` é executado, THE gas report SHALL confirmar que `calculateAccruedInterest` ≤ 50.000 gas
4. WHEN `forge coverage` é executado, THE coverage SHALL confirmar ≥ 85% de cobertura
5. THE `design.md` SHALL documentar invariantes matemáticos com notação formal

---

## Property-Based Testing Acceptance Criteria

### PBT1: Invariante de Não-Negatividade de Juros

**Property:** Para qualquer principal positivo, taxa positiva e período positivo, os juros calculados devem ser não-negativos e não exceder o principal.

**Formal Definition:**
```
FOR ALL principal > 0, rateBps ∈ [1, 10000], days ∈ [1, 3650]:
  0 <= calculateAccruedInterest(principal, rateBps, days) <= principal
```

**Rationale:** Garante que o motor de cálculo não produz valores negativos ou absurdos. Detecta bugs de overflow/underflow.

**Test Strategy:** Fuzz test com `bound()` gerando 10.000 combinações aleatórias.

---

### PBT2: Invariante de Monotonicidade da Taxa

**Property:** Aumentar a taxa base deve aumentar (ou manter igual) os juros calculados.

**Formal Definition:**
```
FOR ALL principal, days, r1 <= r2:
  calculateAccruedInterest(principal, r1, days) <= calculateAccruedInterest(principal, r2, days)
```

**Rationale:** Garante que a relação entre taxa e juros é monotônica. Detecta bugs de inversão de lógica.

**Test Strategy:** Fuzz test gerando pares (r1, r2) com r1 <= r2 e verificando a relação.

---

### PBT3: Invariante de Cap/Floor

**Property:** A taxa efetiva deve sempre estar dentro dos limites [floor, cap] quando ambos são não-zero.

**Formal Definition:**
```
FOR ALL base, spread, cap > 0, floor > 0, floor <= cap:
  floor <= _getEffectiveRateBps(base, spread, cap, floor) <= cap
```

**Rationale:** Garante que os limites contratuais são sempre respeitados. Detecta bugs de comparação.

**Test Strategy:** Fuzz test com `bound()` garantindo `floor <= cap` e verificando o resultado.

---

### PBT4: Invariante de Amortização Monotônica

**Property:** A amortização nunca deve exceder o principal original.

**Formal Definition:**
```
FOR ALL principal, amortizationRateBps ∈ [0, 10000]:
  amortizePrincipal(principal, amortizationRateBps) <= principal
```

**Rationale:** Garante que a amortização é sempre uma fração do principal. Detecta bugs de cálculo percentual.

**Test Strategy:** Fuzz test com `bound()` para `amortizationRateBps ∈ [0, 10000]`.

---

### PBT5: Propriedade de Linearidade Temporal

**Property:** Dobrar o período deve dobrar os juros (linearidade temporal).

**Formal Definition:**
```
FOR ALL principal, rateBps, days:
  calculateAccruedInterest(principal, rateBps, 2*days) == 2 * calculateAccruedInterest(principal, rateBps, days)
  (com tolerância de 1 wei para arredondamento)
```

**Rationale:** Garante que o cálculo de juros é linear no tempo. Detecta bugs de arredondamento acumulado.

**Test Strategy:** Fuzz test comparando cálculo para `days` e `2*days`.

---

## Non-Functional Requirements

### Performance

- **Gas `calculateAccruedInterest`**: ≤ 50.000 gas em qualquer input válido
- **Gas `_getEffectiveRateBps`**: ≤ 500 gas (função pure simples)
- **Gas `amortizePrincipal`**: ≤ 1.000 gas
- **Tempo de build**: `forge build` em <2 minutos após `forge install`
- **Tempo de testes**: `forge test` completo em <60 segundos
- **Tempo de fuzz (10k runs)**: <60 segundos por suite

### Security

- **Checked Arithmetic**: Solidity 0.8+ com overflow/underflow nativo — sem SafeMath manual
- **Funções Pure**: `calculateAccruedInterest`, `_getEffectiveRateBps`, `amortizePrincipal` devem ser `pure` (sem acesso a storage)
- **Validação de Inputs**: Reverter com mensagem descritiva para inputs fora de range
- **Sem Reentrância**: PayoffEngine v1 não faz chamadas externas — sem risco de reentrância
- **Sem Delegatecall**: Sem uso de proxy ou delegatecall na v1

### Testing & Quality

- **Cobertura de Linhas**: ≥ 85% para `PayoffEngine.sol`
- **Testes Unitários**: 100% dos caminhos de código cobertos
- **Fuzz Runs**: Mínimo 10.000 runs por fuzz test
- **Invariant Runs**: Mínimo 500 runs por invariante
- **CI Verde**: Todos os jobs do CI devem passar antes de merge

### Formal Verification Readiness

- **Comentários Natspec**: Todos os contratos com `@notice`, `@param`, `@return`
- **Invariantes Documentados**: Cada invariante com notação matemática formal em comentário
- **Especificações Certora**: Arquivo `.spec` preparado para verificação formal futura
- **Funções Pure**: Facilita verificação simbólica (sem efeitos colaterais)

---

## Mapeamento LEAP — Critérios de Aceite

| Requisito FASE 1 (LEAP) | Implementação | Validação |
|---|---|---|
| Base Foundry + CI/CD + linting + gas | `foundry.toml`, `ci.yml`, `forge fmt` | CI passa em push/PR, formato uniforme |
| PayoffEngine v1 (fixo/flutuante, cap/floor, amortização, fixed-point) | `_getEffectiveRateBps()`, `calculateAccruedInterest()`, `amortizePrincipal()` | Testes unitários cobrem todos os caminhos |
| Invariantes matemáticos documentados | Comentários no código + `invariant_*.sol` | `forge test --invariant` passa 100% |
| Cobertura >85% + Fuzzing + Invariant | `testFuzzAccruedInterest`, `bound()`, 3 invariantes | Relatório de cobertura confirma >85% |
| Ambiente Anvil + deploy rápido | Instruções + script prontos | Validação iterativa em <5 min |
| Relatório de gás preliminar | `forge test --gas-report` | Exportado automaticamente no CI |
