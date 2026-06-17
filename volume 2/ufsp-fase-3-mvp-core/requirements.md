# Requirements Document - USFP Volume 2 Fase 3 MVP Core

## Introduction

O Volume 2 da Fase 3 MVP Core do USFP implementa a **camada de liquidez permissionada** com AMM de curva constante (CPMM), oráculo TWAP com assinaturas ECDSA, circuit breaker programável e proteção contra slippage. Esta fase integra os módulos de compliance da Fase 2 com infraestrutura de mercado secundário, completando o ciclo de vida do ativo tokenizado: emissão → elegibilidade → swap → proteção de mercado.

O design garante que toda operação de swap respeita compliance bilateral, que o oráculo só aceita atualizações assinadas pelo admin, que desvios de preço acima do threshold disparam pausa automática, e que o invariante CPMM (k = reserveA × reserveB) é preservado ou cresce após cada swap.

### Objetivos da Fase 3 — Volume 2

**Objetivos de Engenharia:**
- Implementar `RLAMMV1` com curva CPMM (x·y=k), fee de 0.30% e proteção de slippage
- Implementar `CircuitBreaker` com threshold em bps e pausa automática por desvio de preço
- Implementar `MockTWAPOracle` com validação de assinatura ECDSA (nonce + timestamp)
- Integrar compliance (`IComplianceGate`) como pré-condição de swap e addLiquidity
- Entregar testes de integração E2E cobrindo todos os caminhos críticos

**Objetivos Técnicos:**
- `RLAMMV1.swap()` com invariante k ≥ k_anterior após cada operação
- `CircuitBreaker.checkDivergence()` com threshold configurável em basis points
- `MockTWAPOracle.updatePrice()` com `ECDSA.recover` + nonce anti-replay
- Fee máxima configurável: ≤ 3% (300 bps) com `require(_bps <= 300)`
- Testes de integração: 5 cenários + 1 invariante de liquidez

### Restrições Técnicas

- Solidity ^0.8.20 com checked arithmetic nativo
- Foundry como único toolchain
- Dependência de `@openzeppelin/contracts/utils/cryptography/ECDSA.sol`
- Invariante CPMM: `kAfter >= kBefore` após qualquer swap (fees aumentam k)
- Fee máxima: 300 bps (3%) — proteção contra configuração abusiva
- Circuit breaker threshold: configurável em bps, pausa automática sem intervenção humana

---

## Glossary

- **CPMM**: Constant Product Market Maker — curva x·y=k para precificação de swaps
- **RLAMM**: Rate-Limited Automated Market Maker — AMM com controles de compliance e rate limiting
- **Invariante k**: Produto das reservas `reserveA × reserveB` — deve ser preservado ou crescer após swaps
- **Slippage**: Diferença entre preço esperado e preço executado em um swap
- **minAmountOut**: Parâmetro de proteção contra slippage — swap reverte se output < minAmountOut
- **Circuit Breaker**: Mecanismo de pausa automática ativado por desvio de preço acima do threshold
- **TWAP**: Time-Weighted Average Price — preço médio ponderado pelo tempo
- **ECDSA**: Elliptic Curve Digital Signature Algorithm — usado para validar atualizações do oráculo
- **Nonce**: Contador anti-replay para assinaturas do oráculo
- **Deviation BPS**: Desvio de preço em basis points — threshold para ativação do circuit breaker
- **Cold/Warm Access**: Custo de SLOAD frio/quente conforme EIP-2929
- **feeBps**: Taxa de swap em basis points (30 = 0.30%)
- **reserveA / reserveB**: Reservas dos dois tokens no pool AMM
- **checkDivergence**: Função que verifica desvio de preço e dispara circuit breaker se necessário
- **forcePause**: Função administrativa para pausar/retomar o circuit breaker manualmente

---

## Requirements

### Requirement 1: MockTWAPOracle com Validação ECDSA

**User Story:** Como o sistema de precificação, quero um oráculo TWAP com atualizações validadas por assinatura ECDSA, para que apenas o admin autorizado possa modificar preços e ataques de manipulação sejam prevenidos.

#### Acceptance Criteria

1. WHEN `MockTWAPOracle` é deployado com `(address _admin, uint256 _priceA, uint256 _priceB)`, THE contract SHALL armazenar `admin`, `priceA`, `priceB` e definir `lastUpdate = block.timestamp`
2. WHEN `updatePrice(_priceA, _priceB, signature)` é chamado, THE function SHALL calcular `messageHash = keccak256(abi.encodePacked(_priceA, _priceB, lastUpdate, nonce))` e recuperar o signatário via `ECDSA.recover(ECDSA.toEthSignedMessageHash(messageHash), signature)`
3. WHEN o signatário recuperado não é o `admin`, THE function SHALL reverter com `"Invalid oracle signature"`
4. WHEN a assinatura é válida, THE function SHALL atualizar `priceA`, `priceB`, incrementar `nonce`, atualizar `lastUpdate = block.timestamp` e emitir `PriceUpdated(priceA, priceB, timestamp)`
5. THE `nonce` SHALL ser incrementado a cada atualização bem-sucedida para prevenir ataques de replay
6. WHEN `getPrices()` é chamado, THE function SHALL retornar `(priceA, priceB, lastUpdate)` como `view`
7. WHEN `updatePrice` é chamado por não-admin, THE function SHALL reverter com `"Not admin"` (modifier `onlyAdmin`)

### Requirement 2: CircuitBreaker com Threshold Programável

**User Story:** Como o sistema de proteção de mercado, quero um circuit breaker que pause automaticamente operações quando o desvio de preço excede o threshold configurado, para que choques de mercado não causem perdas catastróficas.

#### Acceptance Criteria

1. WHEN `CircuitBreaker` é deployado com `(uint256 _maxDeviationBps, uint256 _refA, uint256 _refB)`, THE contract SHALL armazenar `maxDeviationBps`, `referencePriceA`, `referencePriceB` e definir `paused = false`
2. WHEN `checkDivergence(currentA, currentB)` é chamado e `paused == true`, THE function SHALL retornar imediatamente sem modificar estado
3. WHEN `checkDivergence` é chamado e o desvio de `currentA` ou `currentB` excede `(referencePrice × maxDeviationBps) / 10000`, THE function SHALL definir `paused = true` e emitir `Triggered(currentA, currentB, deviationBps)`
4. WHEN o desvio está dentro do threshold, THE function SHALL atualizar `referencePriceA = currentA` e `referencePriceB = currentB` (rolling reference)
5. WHEN `forcePause(bool _state)` é chamado pelo owner, THE function SHALL definir `paused = _state` e emitir `PauseStateUpdated(_state)`
6. WHEN `setThreshold(uint256 _bps)` é chamado pelo owner, THE function SHALL atualizar `maxDeviationBps`
7. WHEN `isPaused()` é chamado, THE function SHALL retornar o estado atual de `paused` como `view`
8. THE desvio calculado SHALL usar valor absoluto: `dev = currentPrice > refPrice ? current - ref : ref - current`

### Requirement 3: RLAMMV1 com Curva CPMM e Compliance

**User Story:** Como um investidor elegível, quero fazer swaps em um AMM com curva CPMM, proteção de slippage e verificação de compliance, para que transações sejam executadas de forma justa e segura.

#### Acceptance Criteria

1. WHEN `RLAMMV1` é deployado com `(address _compliance, address _breaker, address _oracle, uint256 _reserveA, uint256 _reserveB)`, THE contract SHALL armazenar todas as dependências e definir `feeBps = 30`
2. WHEN `swap(tokenIn, amountIn, minAmountOut, recipient)` é chamado, THE function SHALL verificar em sequência: `amountIn > 0`, `complianceGate.isEligible(msg.sender)`, `!circuitBreaker.isPaused()`
3. WHEN `tokenIn == address(0)` (swap A→B), THE function SHALL calcular: `fee = amountIn × feeBps / 10000`, `amountInAfterFee = amountIn - fee`, `newReserveA = reserveA + amountInAfterFee`, `newReserveB = k / newReserveA + 1`, `amountOut = reserveB - newReserveB`
4. WHEN `tokenIn != address(0)` (swap B→A), THE function SHALL calcular a direção inversa com a mesma fórmula CPMM
5. WHEN `amountOut < minAmountOut`, THE function SHALL reverter com `"Slippage too high"` antes de modificar estado
6. WHEN `amountOut == 0` ou `amountOut >= reserveB` (ou `reserveA`), THE function SHALL reverter com `"Reserve bounds"`
7. WHEN o swap é bem-sucedido, THE function SHALL atualizar `reserveA` e `reserveB` e emitir `Swap(sender, tokenIn, amountIn, amountOut, fee)`
8. WHEN `addLiquidity(amountA, amountB)` é chamado pelo owner, THE function SHALL verificar `complianceGate.isEligible(msg.sender)`, adicionar às reservas e emitir `LiquidityAdded(amountA, amountB)`
9. WHEN `setFee(uint256 _bps)` é chamado pelo owner, THE function SHALL verificar `_bps <= 300` e atualizar `feeBps`

### Requirement 4: Invariante CPMM — Preservação de Liquidez

**User Story:** Como um auditor de smart contracts, quero que o invariante k = reserveA × reserveB seja preservado ou cresça após cada swap, para que a liquidez do pool nunca seja drenada por bugs matemáticos.

#### Acceptance Criteria

1. FOR ALL swaps bem-sucedidos: `reserveA_after × reserveB_after >= reserveA_before × reserveB_before`
2. THE invariante SHALL ser verificável via `test_Invariant_LiquidityPreserved` que compara `kBefore` e `kAfter`
3. WHEN fees são aplicadas (`feeBps > 0`), THE invariante SHALL crescer (k aumenta com fees)
4. WHEN `feeBps == 0`, THE invariante SHALL ser aproximadamente preservado (tolerância de 1 wei por arredondamento)
5. THE invariante SHALL ser testado com fuzz test cobrindo múltiplos tamanhos de swap

### Requirement 5: Proteção contra Slippage

**User Story:** Como um trader, quero que meu swap reverta se o output for menor que o mínimo especificado, para que eu não sofra perdas por slippage excessivo.

#### Acceptance Criteria

1. WHEN `minAmountOut > 0` e `amountOut < minAmountOut`, THE swap SHALL reverter com `"Slippage too high"` antes de qualquer modificação de estado
2. WHEN `minAmountOut == 0`, THE swap SHALL executar sem verificação de slippage (sem proteção)
3. THE verificação de slippage SHALL ocorrer após o cálculo de `amountOut` mas antes da atualização das reservas
4. WHEN um swap grande causa slippage > 1% em pool com reservas de 1M, THE test SHALL demonstrar a reversão com `minAmountOut` adequado

### Requirement 6: Integração E2E — Ciclo Completo

**User Story:** Como um engenheiro de integração, quero testes E2E cobrindo o ciclo completo emissão → elegibilidade → swap → circuit breaker → retomada, para que o sistema seja validado end-to-end antes do deploy.

#### Acceptance Criteria

1. THE `setUp()` SHALL deployar `ComplianceGateMock`, `CircuitBreaker`, `MockTWAPOracle`, `RLAMMV1` e `PayoffEngine` com configurações determinísticas
2. `test_EligibleSwapSuccess`: swap de endereço elegível deve retornar `amountOut > 0`
3. `test_IneligibleSwapReverts`: swap de endereço inelegível deve reverter com `"Not eligible"`
4. `test_SlippageProtectionReverts`: swap com `minAmountOut` impossível deve reverter com `"Slippage too high"`
5. `test_CircuitBreakerTriggersAndBlocksSwap`: atualização de preço com desvio >5% deve disparar circuit breaker e bloquear swaps subsequentes
6. `test_ForceResumeAndControlledResume`: após circuit breaker ativo, `forcePause(false)` deve permitir swaps novamente
7. `test_Invariant_LiquidityPreserved`: `kAfter >= kBefore` após swap elegível
8. WHEN `forge test --match-contract Phase3IntegrationTest` é executado, THE suite SHALL passar 100%

### Requirement 7: Segurança e Validações

**User Story:** Como um auditor de segurança, quero que todos os contratos da Fase 3 implementem validações robustas, para que ataques de manipulação, replay e drenagem de liquidez sejam prevenidos.

#### Acceptance Criteria

1. THE `MockTWAPOracle` SHALL usar nonce anti-replay: cada assinatura é válida apenas uma vez
2. THE `RLAMMV1.swap()` SHALL verificar compliance ANTES de qualquer cálculo (fail fast)
3. THE `RLAMMV1.swap()` SHALL verificar circuit breaker ANTES de qualquer cálculo
4. THE verificação de slippage SHALL ocorrer ANTES da atualização de estado (Checks-Effects-Interactions)
5. THE `setFee` SHALL ter limite máximo de 300 bps para prevenir fee abusiva
6. THE `CircuitBreaker` SHALL usar valor absoluto para calcular desvio (sem underflow)
7. WHEN `reserveA` ou `reserveB` seria zerado por um swap, THE function SHALL reverter com `"Reserve bounds"`

---

## Property-Based Testing Acceptance Criteria

### PBT1: Invariante CPMM — k Não Decresce

**Property:** Para qualquer swap bem-sucedido, o produto das reservas deve ser maior ou igual ao produto anterior.

**Formal Definition:**
```
FOR ALL swaps (amountIn, tokenIn) que não revertem:
  reserveA_after × reserveB_after >= reserveA_before × reserveB_before
```

**Rationale:** Garante que a liquidez do pool nunca é drenada por bugs matemáticos. Detecta erros de arredondamento e overflow.

**Test Strategy:** Fuzz test com `bound()` para `amountIn ∈ [1, reserveA/10]` verificando invariante após cada swap.

---

### PBT2: Monotonicidade do Output — Mais Input, Mais Output

**Property:** Para a mesma direção de swap, aumentar `amountIn` deve aumentar (ou manter igual) `amountOut`.

**Formal Definition:**
```
FOR ALL amountIn1 <= amountIn2 (mesma direção):
  swap(amountIn1).amountOut <= swap(amountIn2).amountOut
```

**Rationale:** Garante que a curva CPMM é monotônica. Detecta bugs de inversão de lógica.

**Test Strategy:** Fuzz test gerando pares (a1, a2) com a1 <= a2 e verificando relação de outputs.

---

### PBT3: Proteção de Slippage — Reversão Garantida

**Property:** Se `minAmountOut > amountOut_calculado`, o swap deve sempre reverter.

**Formal Definition:**
```
FOR ALL (amountIn, minAmountOut):
  IF minAmountOut > calculateOutput(amountIn) THEN swap reverts
```

**Rationale:** Garante que a proteção de slippage não tem exceções. Detecta bugs de comparação.

**Test Strategy:** Fuzz test calculando output esperado e definindo `minAmountOut = output + 1`.

---

### PBT4: Circuit Breaker — Threshold Determinístico

**Property:** O circuit breaker deve disparar se e somente se o desvio excede o threshold.

**Formal Definition:**
```
FOR ALL (currentPrice, refPrice, threshold):
  |currentPrice - refPrice| > refPrice × threshold / 10000
  ⟺ circuitBreaker.isPaused() == true após checkDivergence
```

**Rationale:** Garante que o circuit breaker é determinístico e não tem falsos positivos/negativos.

**Test Strategy:** Fuzz test com desvios aleatórios acima e abaixo do threshold.

---

### PBT5: Idempotência do Circuit Breaker

**Property:** Chamar `checkDivergence` quando já pausado não deve modificar estado.

**Formal Definition:**
```
IF paused == true:
  checkDivergence(any, any) → paused == true (sem mudança)
```

**Rationale:** Garante que o circuit breaker não tem efeitos colaterais quando já ativo.

**Test Strategy:** Fuzz test chamando `checkDivergence` múltiplas vezes após pausa e verificando estado.

---

## Non-Functional Requirements

### Performance

- **Gas `swap` elegível**: ≤ 100.000 gas (CPMM + compliance + evento)
- **Gas `isEligible` cold**: ≤ 2.600 gas (herdado da Fase 2)
- **Gas `checkDivergence`**: ≤ 30.000 gas (aritmética simples + possível evento)
- **Gas `updatePrice`**: ≤ 50.000 gas (ECDSA.recover + storage writes + evento)
- **Tempo de testes**: `forge test --match-contract Phase3IntegrationTest` em <30 segundos

### Security

- **Anti-Replay**: Nonce incrementado a cada atualização do oráculo
- **Fail Fast**: Compliance e circuit breaker verificados antes de qualquer cálculo
- **Checks-Effects-Interactions**: Slippage verificado antes de atualizar reservas
- **Fee Cap**: `setFee` limitado a 300 bps — sem fee abusiva
- **Reserve Bounds**: Swap reverte se output zeraría uma reserva
- **Valor Absoluto**: Desvio calculado sem risco de underflow

### Testing & Quality

- **Cobertura**: ≥ 85% para todos os contratos da Fase 3
- **Testes de Integração**: 7 testes cobrindo todos os caminhos críticos
- **Invariante CPMM**: Verificado em teste dedicado e fuzz test
- **CI Verde**: `forge test --match-contract Phase3IntegrationTest` 100% passando

---

## Matriz de Validação Técnica

| Requisito | Implementação | Método de Verificação |
|---|---|---|
| Compliance pré-swap | `require(complianceGate.isEligible(msg.sender))` | `test_IneligibleSwapReverts` — reversão 100% |
| Oracle TWAP com assinatura ECDSA | `ECDSA.recover` + nonce/timestamp | `test_CircuitBreakerTriggersAndBlocksSwap` com `vm.sign` |
| Circuit Breaker programável | `checkDivergence()` com threshold em bps | Pausa automática >5%; retomada via `forcePause(false)` |
| Proteção contra slippage | `minAmountOut` enforced pré-state-change | `test_SlippageProtectionReverts` |
| Invariante CPMM | `kAfter >= kBefore` após swap | `test_Invariant_LiquidityPreserved` |
| Fluxo E2E completo | `test_ForceResumeAndControlledResume` | Emissão → Elegibilidade → Swap → CB → Retomada |
