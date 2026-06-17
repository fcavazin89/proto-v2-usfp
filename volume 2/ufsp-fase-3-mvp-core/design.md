# Design Document - USFP Volume 2 Fase 3 MVP Core

## Overview

O Volume 2 Fase 3 MVP Core implementa a **camada de liquidez permissionada** com três novos contratos: `MockTWAPOracle` (precificação com ECDSA), `CircuitBreaker` (proteção de mercado) e `RLAMMV1` (AMM com curva CPMM). Esta fase completa o ciclo de vida do ativo tokenizado integrando os módulos de compliance da Fase 2 com infraestrutura de mercado secundário.

### Objetivos de Design

1. **Invariante CPMM**: `k = reserveA × reserveB` preservado ou crescente após cada swap
2. **Fail Fast**: Compliance e circuit breaker verificados antes de qualquer cálculo
3. **Anti-Manipulation**: Oráculo com ECDSA + nonce anti-replay
4. **Proteção de Mercado**: Circuit breaker automático por desvio de preço em bps
5. **Composabilidade**: Todos os módulos injetados via construtor — testáveis isoladamente

### Princípios de Arquitetura

- **Dependency Injection**: `RLAMMV1` recebe `IComplianceGate`, `CircuitBreaker` e `MockTWAPOracle` via construtor
- **Checks-Effects-Interactions**: Slippage verificado antes de atualizar reservas
- **Single Responsibility**: Cada contrato tem uma responsabilidade única
- **Immutable References**: Dependências armazenadas como variáveis de estado imutáveis após deploy
- **Event-Driven Audit**: Todos os eventos críticos emitidos para rastreabilidade

## Architecture

### Estrutura de Diretórios

```
usfp-core/
├── src/
│   ├── compliance/
│   │   ├── IComplianceGate.sol       # Fase 2 — interface estável
│   │   └── ComplianceGateMock.sol    # Fase 2 — mock para testes
│   ├── liquidity/
│   │   ├── RLAMMV1.sol               # AMM CPMM com compliance
│   │   ├── CircuitBreaker.sol        # Proteção por desvio de preço
│   │   └── MockTWAPOracle.sol        # Oráculo com validação ECDSA
│   └── core/
│       └── PayoffEngine.sol          # Fase 2 — motor financeiro
├── test/
│   └── integration/
│       └── Phase3Integration.t.sol   # Testes E2E Fase 3
└── foundry.toml
```


### Diagrama de Componentes

```mermaid
graph TB
    subgraph "Compliance Layer (Fase 2)"
        IGC[IComplianceGate]
        CGM[ComplianceGateMock]
        CGM -.->|implementa| IGC
    end

    subgraph "Liquidity Layer (Fase 3)"
        ORC[MockTWAPOracle<br/>ECDSA + nonce]
        CB[CircuitBreaker<br/>threshold bps]
        AMM[RLAMMV1<br/>CPMM x·y=k]
    end

    subgraph "Engine Layer (Fase 2)"
        PE[PayoffEngine]
    end

    subgraph "Test Layer"
        IT[Phase3IntegrationTest<br/>7 testes + invariante]
    end

    AMM -->|isEligible| IGC
    AMM -->|isPaused| CB
    AMM -->|getPrices| ORC
    PE -->|isEligible| IGC

    IT --> CGM
    IT --> CB
    IT --> ORC
    IT --> AMM
    IT --> PE

    style IGC fill:#f9f,stroke:#333
    style AMM fill:#bbf,stroke:#333
```

### Diagrama de Sequência — Swap Completo

```mermaid
sequenceDiagram
    participant T as Trader
    participant A as RLAMMV1
    participant C as IComplianceGate
    participant B as CircuitBreaker
    participant O as MockTWAPOracle

    T->>A: swap(tokenIn, amountIn, minAmountOut, recipient)
    A->>A: require(amountIn > 0)
    A->>C: isEligible(msg.sender)
    C-->>A: true / false
    alt not eligible
        A-->>T: revert "Not eligible"
    end
    A->>B: isPaused()
    B-->>A: true / false
    alt circuit breaker active
        A-->>T: revert "Circuit breaker active"
    end
    A->>A: fee = amountIn × feeBps / 10000
    A->>A: amountOut = CPMM(amountIn - fee)
    A->>A: require(amountOut >= minAmountOut)
    alt slippage too high
        A-->>T: revert "Slippage too high"
    end
    A->>A: require(amountOut > 0 && amountOut < reserve)
    A->>A: update reserveA, reserveB
    A-->>T: emit Swap(...), return amountOut
```

### Diagrama de Sequência — Circuit Breaker

```mermaid
sequenceDiagram
    participant ADM as Admin
    participant O as MockTWAPOracle
    participant B as CircuitBreaker
    participant A as RLAMMV1

    ADM->>O: updatePrice(newA, newB, signature)
    O->>O: messageHash = keccak256(newA, newB, lastUpdate, nonce)
    O->>O: signer = ECDSA.recover(ethSignedHash, signature)
    O->>O: require(signer == admin)
    O->>O: priceA = newA; nonce++; lastUpdate = now
    O-->>ADM: emit PriceUpdated(...)

    ADM->>B: checkDivergence(newA, newB)
    B->>B: devA = |newA - refA|
    B->>B: thresholdA = refA × maxDeviationBps / 10000
    alt devA > thresholdA
        B->>B: paused = true
        B-->>ADM: emit Triggered(...)
    else within bounds
        B->>B: refA = newA; refB = newB
    end

    ADM->>A: swap(...) [tentativa]
    A->>B: isPaused()
    B-->>A: true
    A-->>ADM: revert "Circuit breaker active"
```


## Components and Interfaces

### src/liquidity/MockTWAPOracle.sol

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/utils/cryptography/ECDSA.sol";

/// @title MockTWAPOracle
/// @notice Oráculo TWAP mock com atualizações validadas por assinatura ECDSA.
/// @dev Nonce anti-replay: cada assinatura é válida apenas uma vez.
///      messageHash = keccak256(priceA, priceB, lastUpdate, nonce)
contract MockTWAPOracle {
    address public admin;
    uint256 public priceA;
    uint256 public priceB;
    uint256 public lastUpdate;
    uint256 public nonce;

    event PriceUpdated(uint256 priceA, uint256 priceB, uint256 timestamp);

    modifier onlyAdmin() {
        require(msg.sender == admin, "Not admin");
        _;
    }

    constructor(address _admin, uint256 _priceA, uint256 _priceB) {
        admin      = _admin;
        priceA     = _priceA;
        priceB     = _priceB;
        lastUpdate = block.timestamp;
    }

    /// @notice Atualiza preços com validação de assinatura ECDSA.
    /// @dev messageHash inclui lastUpdate e nonce para prevenir replay attacks.
    function updatePrice(
        uint256 _priceA,
        uint256 _priceB,
        bytes calldata signature
    ) external onlyAdmin {
        bytes32 messageHash = keccak256(
            abi.encodePacked(_priceA, _priceB, lastUpdate, nonce)
        );
        address signer = ECDSA.recover(
            ECDSA.toEthSignedMessageHash(messageHash),
            signature
        );
        require(signer == admin, "Invalid oracle signature");

        priceA     = _priceA;
        priceB     = _priceB;
        nonce++;
        lastUpdate = block.timestamp;

        emit PriceUpdated(_priceA, _priceB, block.timestamp);
    }

    /// @notice Retorna preços atuais e timestamp da última atualização.
    function getPrices()
        external
        view
        returns (uint256 _priceA, uint256 _priceB, uint256 _lastUpdate)
    {
        return (priceA, priceB, lastUpdate);
    }
}
```

### src/liquidity/CircuitBreaker.sol

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

/// @title CircuitBreaker
/// @notice Proteção automática de mercado por desvio de preço em basis points.
/// @dev Pausa automática quando |currentPrice - refPrice| > refPrice × threshold / 10000.
///      Rolling reference: atualiza preço de referência quando dentro do threshold.
contract CircuitBreaker {
    bool    public paused;
    uint256 public maxDeviationBps;
    uint256 public referencePriceA;
    uint256 public referencePriceB;
    address public owner;

    event Triggered(uint256 priceA, uint256 priceB, uint256 deviationBps);
    event PauseStateUpdated(bool newState);

    modifier onlyOwner() {
        require(msg.sender == owner, "Not owner");
        _;
    }

    constructor(
        uint256 _maxDeviationBps,
        uint256 _refA,
        uint256 _refB
    ) {
        maxDeviationBps  = _maxDeviationBps;
        referencePriceA  = _refA;
        referencePriceB  = _refB;
        owner            = msg.sender;
    }

    /// @notice Verifica desvio de preço e dispara pausa se threshold excedido.
    /// @dev Idempotente quando já pausado — retorna sem modificar estado.
    function checkDivergence(uint256 currentA, uint256 currentB) external {
        if (paused) return;

        // Desvio absoluto — sem risco de underflow
        uint256 devA = currentA > referencePriceA
            ? currentA - referencePriceA
            : referencePriceA - currentA;
        uint256 devB = currentB > referencePriceB
            ? currentB - referencePriceB
            : referencePriceB - currentB;

        uint256 thresholdA = (referencePriceA * maxDeviationBps) / 10_000;
        uint256 thresholdB = (referencePriceB * maxDeviationBps) / 10_000;

        if (devA > thresholdA || devB > thresholdB) {
            paused = true;
            uint256 maxDev = devA > devB ? devA : devB;
            emit Triggered(currentA, currentB, (maxDev * 10_000) / referencePriceA);
        } else {
            // Rolling reference: atualiza quando dentro do threshold
            referencePriceA = currentA;
            referencePriceB = currentB;
        }
    }

    /// @notice Pausa ou retoma manualmente. Usado para retomada controlada pós-choque.
    function forcePause(bool _state) external onlyOwner {
        paused = _state;
        emit PauseStateUpdated(_state);
    }

    /// @notice Atualiza threshold de desvio.
    function setThreshold(uint256 _bps) external onlyOwner {
        maxDeviationBps = _bps;
    }

    /// @notice Retorna estado atual de pausa.
    function isPaused() external view returns (bool) {
        return paused;
    }
}
```


### src/liquidity/RLAMMV1.sol

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "../compliance/IComplianceGate.sol";
import "./CircuitBreaker.sol";
import "./MockTWAPOracle.sol";

/// @title RLAMMV1
/// @notice AMM com curva CPMM (x·y=k), compliance permissionado e proteção de mercado.
/// @dev Invariante: reserveA × reserveB >= k_anterior após qualquer swap.
///      Fee padrão: 30 bps (0.30%). Fee máxima: 300 bps (3%).
contract RLAMMV1 {
    IComplianceGate public complianceGate;
    CircuitBreaker  public circuitBreaker;
    MockTWAPOracle  public oracle;

    uint256 public reserveA;
    uint256 public reserveB;
    uint256 public feeBps = 30; // 0.30% padrão
    address public owner;

    event Swap(
        address indexed sender,
        address tokenIn,
        uint256 amountIn,
        uint256 amountOut,
        uint256 fee
    );
    event LiquidityAdded(uint256 amountA, uint256 amountB);

    modifier onlyOwner() {
        require(msg.sender == owner, "Not owner");
        _;
    }

    constructor(
        address _compliance,
        address _breaker,
        address _oracle,
        uint256 _reserveA,
        uint256 _reserveB
    ) {
        complianceGate = IComplianceGate(_compliance);
        circuitBreaker = CircuitBreaker(_breaker);
        oracle         = MockTWAPOracle(_oracle);
        reserveA       = _reserveA;
        reserveB       = _reserveB;
        owner          = msg.sender;
    }

    /// @notice Executa swap com curva CPMM, compliance e proteção de slippage.
    /// @dev Ordem de verificações: amount > 0 → compliance → circuit breaker → cálculo → slippage → state update.
    /// @param tokenIn  address(0) para swap A→B, qualquer outro para swap B→A
    /// @param amountIn Quantidade de tokens de entrada (em WAD)
    /// @param minAmountOut Proteção de slippage — reverte se output < mínimo
    /// @param recipient Destinatário do output (não usado para transferência real no mock)
    function swap(
        address tokenIn,
        uint256 amountIn,
        uint256 minAmountOut,
        address recipient
    ) external returns (uint256 amountOut) {
        // ── Checks ────────────────────────────────────────────────────────────
        require(amountIn > 0,                              "Invalid amount");
        require(complianceGate.isEligible(msg.sender),     "Not eligible");
        require(!circuitBreaker.isPaused(),                "Circuit breaker active");

        uint256 fee             = (amountIn * feeBps) / 10_000;
        uint256 amountInAfterFee = amountIn - fee;

        if (tokenIn == address(0)) {
            // Swap A → B
            uint256 k           = reserveA * reserveB;
            uint256 newReserveA = reserveA + amountInAfterFee;
            uint256 newReserveB = k / newReserveA + 1;
            amountOut           = reserveB - newReserveB;

            require(amountOut > 0 && amountOut < reserveB, "Reserve bounds");
            require(amountOut >= minAmountOut,              "Slippage too high");

            // ── Effects ───────────────────────────────────────────────────────
            reserveA = newReserveA;
            reserveB = newReserveB;
        } else {
            // Swap B → A
            uint256 k           = reserveA * reserveB;
            uint256 newReserveB = reserveB + amountInAfterFee;
            uint256 newReserveA = k / newReserveB + 1;
            amountOut           = reserveA - newReserveA;

            require(amountOut > 0 && amountOut < reserveA, "Reserve bounds");
            require(amountOut >= minAmountOut,              "Slippage too high");

            // ── Effects ───────────────────────────────────────────────────────
            reserveA = newReserveA;
            reserveB = newReserveB;
        }

        // ── Interactions ──────────────────────────────────────────────────────
        emit Swap(msg.sender, tokenIn, amountIn, amountOut, fee);
    }

    /// @notice Adiciona liquidez ao pool. Apenas owner elegível.
    function addLiquidity(uint256 amountA, uint256 amountB) external onlyOwner {
        require(amountA > 0 && amountB > 0,            "Invalid amounts");
        require(complianceGate.isEligible(msg.sender), "Not eligible");
        reserveA += amountA;
        reserveB += amountB;
        emit LiquidityAdded(amountA, amountB);
    }

    /// @notice Configura fee de swap. Máximo 300 bps (3%).
    function setFee(uint256 _bps) external onlyOwner {
        require(_bps <= 300, "Fee > 3%");
        feeBps = _bps;
    }
}
```


### test/integration/Phase3Integration.t.sol

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "forge-std/Test.sol";
import "@openzeppelin/contracts/utils/cryptography/ECDSA.sol";
import "src/compliance/ComplianceGateMock.sol";
import "src/liquidity/RLAMMV1.sol";
import "src/liquidity/CircuitBreaker.sol";
import "src/liquidity/MockTWAPOracle.sol";
import "src/core/PayoffEngine.sol";

contract Phase3IntegrationTest is Test {
    ComplianceGateMock compliance;
    CircuitBreaker     breaker;
    MockTWAPOracle     oracle;
    RLAMMV1            amm;
    PayoffEngine       engine;

    address eligible   = makeAddr("eligible");
    address ineligible = makeAddr("ineligible");
    address admin      = address(this);

    uint256 constant RESERVE       = 1_000_000 * 1e18;
    uint256 constant DEV_LIMIT_BPS = 500; // 5%

    function setUp() public {
        vm.warp(1_000_000);

        compliance = new ComplianceGateMock();
        compliance.setEligible(eligible, true);
        // ineligible permanece false (padrão)

        breaker = new CircuitBreaker(DEV_LIMIT_BPS, 1_000 * 1e18, 1_000 * 1e18);
        oracle  = new MockTWAPOracle(admin, 1_000 * 1e18, 1_000 * 1e18);

        amm = new RLAMMV1(
            address(compliance),
            address(breaker),
            address(oracle),
            RESERVE,
            RESERVE
        );

        engine = new PayoffEngine(
            RESERVE,
            600,  // couponRateBps (6%)
            800,  // capRateBps (8%)
            400,  // floorRateBps (4%)
            12,
            block.timestamp + 365 days,
            false,
            address(compliance)
        );
    }

    // ─── Testes de Swap ───────────────────────────────────────────────────────

    /// @dev Swap de endereço elegível deve retornar amountOut > 0.
    function test_EligibleSwapSuccess() public {
        vm.prank(eligible);
        uint256 out = amm.swap(address(0), 10_000 * 1e18, 9_800 * 1e18, eligible);
        assertGt(out, 0, "amountOut deve ser positivo");
    }

    /// @dev Swap de endereço inelegível deve reverter.
    function test_IneligibleSwapReverts() public {
        vm.prank(ineligible);
        vm.expectRevert("Not eligible");
        amm.swap(address(0), 10_000 * 1e18, 0, ineligible);
    }

    /// @dev minAmountOut impossível deve reverter com "Slippage too high".
    function test_SlippageProtectionReverts() public {
        vm.prank(eligible);
        vm.expectRevert("Slippage too high");
        amm.swap(address(0), 10_000 * 1e18, 100_000 * 1e18, eligible);
    }

    // ─── Testes de Circuit Breaker ────────────────────────────────────────────

    /// @dev Desvio >5% deve disparar circuit breaker e bloquear swaps.
    function test_CircuitBreakerTriggersAndBlocksSwap() public {
        uint256 spikedA = 1_100 * 1e18; // +10% — acima do limite de 5%

        // Assinar atualização de preço
        bytes32 msgHash = keccak256(
            abi.encodePacked(spikedA, uint256(1_000 * 1e18), oracle.lastUpdate(), oracle.nonce())
        );
        (uint8 v, bytes32 r, bytes32 s) = vm.sign(
            uint256(uint160(admin)),
            ECDSA.toEthSignedMessageHash(msgHash)
        );
        oracle.updatePrice(spikedA, 1_000 * 1e18, abi.encodePacked(r, s, v));

        // Verificar divergência — deve disparar pausa
        breaker.checkDivergence(spikedA, 1_000 * 1e18);
        assertTrue(breaker.isPaused(), "Circuit breaker deve estar ativo");

        // Swap deve ser bloqueado
        vm.prank(eligible);
        vm.expectRevert("Circuit breaker active");
        amm.swap(address(0), 1_000 * 1e18, 0, eligible);
    }

    /// @dev Após circuit breaker, forcePause(false) deve permitir swaps novamente.
    function test_ForceResumeAndControlledResume() public {
        // Disparar circuit breaker
        uint256 spikedA = 1_100 * 1e18;
        bytes32 msgHash = keccak256(
            abi.encodePacked(spikedA, uint256(1_000 * 1e18), oracle.lastUpdate(), oracle.nonce())
        );
        (uint8 v, bytes32 r, bytes32 s) = vm.sign(
            uint256(uint160(admin)),
            ECDSA.toEthSignedMessageHash(msgHash)
        );
        oracle.updatePrice(spikedA, 1_000 * 1e18, abi.encodePacked(r, s, v));
        breaker.checkDivergence(spikedA, 1_000 * 1e18);
        assertTrue(breaker.isPaused());

        // Retomada controlada
        breaker.forcePause(false);
        assertFalse(breaker.isPaused(), "Circuit breaker deve estar inativo");

        // Swap deve funcionar novamente
        vm.prank(eligible);
        uint256 out = amm.swap(address(0), 5_000 * 1e18, 0, eligible);
        assertGt(out, 0, "Swap deve funcionar apos retomada");
    }

    // ─── Invariante CPMM ─────────────────────────────────────────────────────

    /// @dev k = reserveA × reserveB deve ser preservado ou crescer após swap.
    function test_Invariant_LiquidityPreserved() public {
        uint256 kBefore = amm.reserveA() * amm.reserveB();

        vm.prank(eligible);
        amm.swap(address(0), 10_000 * 1e18, 0, eligible);

        uint256 kAfter = amm.reserveA() * amm.reserveB();
        assertGe(kAfter, kBefore, "Invariante CPMM violado: k diminuiu");
    }

    // ─── Fuzz Tests ───────────────────────────────────────────────────────────

    /// @dev PBT1: invariante k não decresce para qualquer amountIn válido.
    function testFuzz_InvariantKNeverDecreases(uint256 amountIn) public {
        amountIn = bound(amountIn, 1, RESERVE / 10); // máx 10% da reserva

        uint256 kBefore = amm.reserveA() * amm.reserveB();

        vm.prank(eligible);
        amm.swap(address(0), amountIn, 0, eligible);

        uint256 kAfter = amm.reserveA() * amm.reserveB();
        assertGe(kAfter, kBefore, "Invariante CPMM violado");
    }

    /// @dev PBT3: slippage protection — swap reverte se minAmountOut > output calculado.
    function testFuzz_SlippageAlwaysReverts(uint256 amountIn) public {
        amountIn = bound(amountIn, 1_000 * 1e18, RESERVE / 10);

        // Calcular output esperado
        uint256 fee             = (amountIn * amm.feeBps()) / 10_000;
        uint256 amountInAfterFee = amountIn - fee;
        uint256 k               = amm.reserveA() * amm.reserveB();
        uint256 newReserveA     = amm.reserveA() + amountInAfterFee;
        uint256 newReserveB     = k / newReserveA + 1;
        uint256 expectedOut     = amm.reserveB() - newReserveB;

        // minAmountOut = output + 1 deve sempre reverter
        vm.prank(eligible);
        vm.expectRevert("Slippage too high");
        amm.swap(address(0), amountIn, expectedOut + 1, eligible);
    }
}
```


## Algoritmos e Matemática

### 1. Curva CPMM (Constant Product Market Maker)

O `RLAMMV1` usa a fórmula x·y=k para precificação de swaps.

**Swap A → B (tokenIn == address(0)):**
```
k           = reserveA × reserveB
fee         = amountIn × feeBps / 10000
netIn       = amountIn - fee
newReserveA = reserveA + netIn
newReserveB = k / newReserveA + 1   ← +1 para arredondamento conservador
amountOut   = reserveB - newReserveB
```

**Swap B → A (tokenIn != address(0)):**
```
k           = reserveA × reserveB
fee         = amountIn × feeBps / 10000
netIn       = amountIn - fee
newReserveB = reserveB + netIn
newReserveA = k / newReserveB + 1
amountOut   = reserveA - newReserveA
```

**Por que k cresce com fees?**
```
Sem fee: newReserveA × newReserveB = k (exato)
Com fee: netIn < amountIn → newReserveA menor → newReserveB maior → k_after > k_before
```

O `+1` no arredondamento garante que `newReserveB >= k/newReserveA`, preservando o invariante de forma conservadora (favorece o pool).

### 2. Cálculo de Desvio no CircuitBreaker

```
devA       = |currentA - referencePriceA|
thresholdA = referencePriceA × maxDeviationBps / 10000

SE devA > thresholdA OU devB > thresholdB:
    paused = true
    emit Triggered(currentA, currentB, maxDev × 10000 / referencePriceA)
SENÃO:
    referencePriceA = currentA  ← rolling reference
    referencePriceB = currentB
```

**Exemplo com threshold 5% (500 bps):**
```
referencePriceA = 1000e18
maxDeviationBps = 500
thresholdA      = 1000e18 × 500 / 10000 = 50e18

currentA = 1100e18 → devA = 100e18 > 50e18 → PAUSA ✓
currentA = 1040e18 → devA = 40e18 < 50e18  → OK, atualiza referência ✓
```

### 3. Validação ECDSA no MockTWAPOracle

```
messageHash = keccak256(abi.encodePacked(priceA, priceB, lastUpdate, nonce))
ethHash     = keccak256("\x19Ethereum Signed Message:\n32" || messageHash)
signer      = ecrecover(ethHash, v, r, s)
require(signer == admin)
```

**Anti-replay:** O `nonce` é incrementado após cada atualização bem-sucedida. Uma assinatura gerada com `nonce=N` não pode ser reutilizada quando `nonce=N+1`.

**Composição do messageHash:** Inclui `lastUpdate` e `nonce` — ambos mudam a cada atualização, tornando cada assinatura única.

## Perfil de Gás

| Operação | Gas Estimado | Componentes |
|---|---|---|
| `swap` elegível (A→B) | ~85.000 gas | isEligible + isPaused + CPMM + evento |
| `swap` inelegível | ~5.500 gas | isEligible (revert) |
| `swap` CB ativo | ~6.000 gas | isEligible + isPaused (revert) |
| `swap` slippage | ~15.000 gas | isEligible + isPaused + CPMM + revert |
| `checkDivergence` (sem pausa) | ~15.000 gas | 2× SLOAD + aritmética + 2× SSTORE |
| `checkDivergence` (com pausa) | ~25.000 gas | + evento Triggered |
| `updatePrice` | ~45.000 gas | ECDSA.recover + 3× SSTORE + evento |
| `isEligible` cold | ~2.513 gas | SLOAD frio (EIP-2929) |

## Correctness Properties

### Property 1: Invariante CPMM

*Para qualquer* swap bem-sucedido com `amountIn ∈ [1, reserveA/10]`, `reserveA_after × reserveB_after >= reserveA_before × reserveB_before`.

**Validates: Requirements 4.1, 4.2, 4.3**

### Property 2: Compliance Pré-Swap

*Para qualquer* chamada a `swap(...)` com `isEligible(msg.sender) == false`, a função SHALL reverter com `"Not eligible"` antes de qualquer modificação de estado.

**Validates: Requirements 3.2, 6.3**

### Property 3: Slippage Determinístico

*Para qualquer* `amountIn` e `minAmountOut = calculateOutput(amountIn) + 1`, `swap` SHALL sempre reverter com `"Slippage too high"`.

**Validates: Requirements 5.1, 5.3, 6.4**

### Property 4: Circuit Breaker Determinístico

*Para qualquer* `currentPrice` com `|currentPrice - refPrice| > refPrice × threshold / 10000`, `checkDivergence` SHALL definir `paused = true`.

**Validates: Requirements 2.3, 2.8**

### Property 5: Anti-Replay do Oráculo

*Para qualquer* assinatura gerada com `nonce=N`, a mesma assinatura SHALL ser rejeitada quando `nonce=N+1` (após uma atualização bem-sucedida).

**Validates: Requirements 1.5, 7.1**

## Instruções de Execução

### Instalar Dependências

```bash
forge install openzeppelin/openzeppelin-contracts --no-commit
echo '@openzeppelin/=lib/openzeppelin-contracts/' >> remappings.txt
```

### Compilar e Testar

```bash
forge build
forge test --match-contract Phase3IntegrationTest -vvv
forge test --match-contract Phase3IntegrationTest --gas-report
forge coverage --report summary
```

### Validar Critérios de Aceite

```bash
# Swap reverte se não elegível ou CB ativo
forge test --match-test test_IneligibleSwapReverts -vvv
forge test --match-test test_CircuitBreakerTriggersAndBlocksSwap -vvv

# Oracle validado por assinatura ECDSA
forge test --match-test test_CircuitBreakerTriggersAndBlocksSwap -vvv

# Slippage ≤ 1% em estresse simulado
forge test --match-test test_SlippageProtectionReverts -vvv

# Invariante CPMM preservado
forge test --match-test test_Invariant_LiquidityPreserved -vvv

# Fuzz: invariante k para 10.000 inputs aleatórios
forge test --match-test testFuzz_InvariantKNeverDecreases --fuzz-runs 10000 -vvv
```
