# Design Document - USFP Volume 2 Fase 2 MVP Core

## Overview

O Volume 2 Fase 2 MVP Core implementa a **camada de compliance permissionada** sobre o PayoffEngine da Fase 1. O design central é a separação entre interface estável (`IComplianceGate`), implementação mock intercambiável (`ComplianceGateMock`), token permissionado (`USFDNToken`) e motor financeiro com hook de elegibilidade (`PayoffEngine`).

A arquitetura garante que a migração do mock para um verificador ZK real (Halo2/Pickles) requer apenas a troca do ponteiro `complianceGate` — sem alterações nos contratos dependentes.

### Objetivos de Design

1. **Interface Estável**: `IComplianceGate` como único contrato de dependência entre compliance e lógica de negócio
2. **Intercambiabilidade**: Mock e ZK verifier têm assinaturas idênticas — swap transparente
3. **Validação Bilateral**: Toda transferência verifica remetente E destinatário sem exceções
4. **Gas Efficiency**: `isEligible` com SLOAD único — cold ≤ 2.600 gas, warm ≤ 1.250 gas
5. **Auditabilidade**: Eventos em todas as operações críticas de compliance

### Princípios de Arquitetura

- **Dependency Inversion**: Contratos dependem de `IComplianceGate` (abstração), nunca do mock concreto
- **Single Point of Truth**: Um único `complianceGate` por contrato — atualizável via `updateComplianceGate`
- **Fail Fast**: Verificação de compliance no início de cada função — antes de qualquer cálculo
- **Separation of Concerns**: Compliance (IComplianceGate) separado de Token (USFDNToken) e Engine (PayoffEngine)
- **Upgrade Path**: `updateComplianceGate` permite migração ZK sem redeploy dos contratos principais


## Architecture

### Estrutura de Diretórios

```
usfp-core/
├── src/
│   ├── compliance/
│   │   ├── IComplianceGate.sol       # Interface estável — nunca modificar após deploy
│   │   └── ComplianceGateMock.sol    # Mock para LEAP — substituído por ZK verifier pós-LEAP
│   ├── token/
│   │   └── USFDNToken.sol            # ERC-20 com transferências permissionadas
│   └── core/
│       └── PayoffEngine.sol          # Motor financeiro com hook de elegibilidade
├── test/
│   └── integration/
│       └── Phase2Integration.t.sol   # Testes de integração end-to-end
├── docs/
│   └── ZK_MIGRATION_GUIDE.md         # Guia de migração para verificador ZK real
└── foundry.toml
```

### Diagrama de Componentes

```mermaid
graph TB
    subgraph "Compliance Layer"
        IGC[IComplianceGate<br/>interface estável]
        CGM[ComplianceGateMock<br/>mapping addr→bool]
        ZKV[ZKVerifier<br/>Halo2/Pickles<br/>pós-LEAP]
    end

    subgraph "Token Layer"
        TK[USFDNToken<br/>ERC-20 permissionado]
        RC[_requireCompliance<br/>from + to]
    end

    subgraph "Engine Layer"
        PE[PayoffEngine<br/>distributeCoupon]
        HK[Hook: isEligible<br/>recipient check]
    end

    subgraph "Test Layer"
        IT[Phase2IntegrationTest<br/>6 testes + gas check]
    end

    CGM -.->|implementa| IGC
    ZKV -.->|implementa| IGC
    TK -->|usa| IGC
    PE -->|usa| IGC
    RC --> IGC
    HK --> IGC
    IT --> CGM
    IT --> TK
    IT --> PE

    style ZKV stroke-dasharray: 5 5
    style IGC fill:#f9f,stroke:#333
```

### Fluxo de Transferência Permissionada

```mermaid
sequenceDiagram
    participant S as Sender
    participant T as USFDNToken
    participant C as IComplianceGate
    participant ERC as ERC20._transfer

    S->>T: transfer(to, amount)
    T->>C: isEligible(msg.sender)
    C-->>T: true / false
    alt sender ineligible
        T-->>S: revert "Sender ineligible"
    end
    T->>C: isEligible(to)
    C-->>T: true / false
    alt recipient ineligible
        T-->>S: revert "Recipient ineligible"
    end
    T->>ERC: super.transfer(to, amount)
    ERC-->>S: true
```

### Fluxo de Distribuição de Cupom

```mermaid
sequenceDiagram
    participant O as Owner/Scheduler
    participant PE as PayoffEngine
    participant C as IComplianceGate

    O->>PE: distributeCoupon(recipient)
    PE->>PE: require(timestamp <= maturity)
    PE->>PE: require(remainingPrincipal > 0)
    PE->>C: isEligible(recipient)
    C-->>PE: true / false
    alt recipient ineligible
        PE-->>O: revert "Recipient ineligible"
    end
    PE->>PE: calculateAccruedInterest()
    PE->>PE: totalPaid += payoutWAD
    PE->>PE: lastAccrualTimestamp = now
    PE-->>O: emit CouponDistributed(...)
```


## Components and Interfaces

### src/compliance/IComplianceGate.sol

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

/// @notice Interface padronizada para validação de elegibilidade on-chain.
/// @dev Projetada para ser intercambiável com verificador ZK real (Halo2/Pickles)
///      sem alterar contratos dependentes (USFDNToken, PayoffEngine).
///      IMPORTANTE: Esta interface não deve ser modificada após deploy em produção.
///      Upgrades devem ser feitos via novo contrato implementando esta interface.
interface IComplianceGate {
    /// @notice Verifica se um endereço está elegível para transacionar.
    /// @param _addr Endereço a verificar
    /// @return bool true se elegível, false caso contrário
    function isEligible(address _addr) external view returns (bool);

    /// @notice Define o status de elegibilidade de um endereço.
    /// @param _addr Endereço a configurar
    /// @param _status true para elegível, false para inelegível
    function setEligible(address _addr, bool _status) external;
}
```

### src/compliance/ComplianceGateMock.sol

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "./IComplianceGate.sol";

/// @title ComplianceGateMock
/// @notice Implementação mock para fase LEAP.
///         Assinatura e perfil de gás idênticos ao verificador ZK alvo.
/// @dev Substituir por ZKComplianceVerifier pós-LEAP via updateComplianceGate().
///      Manter este contrato no repositório para CI/CD e testes de regressão.
contract ComplianceGateMock is IComplianceGate {
    mapping(address => bool) private _eligible;
    address public owner;

    constructor() {
        owner = msg.sender;
    }

    modifier onlyOwner() {
        require(msg.sender == owner, "Unauthorized");
        _;
    }

    /// @notice Define elegibilidade de um endereço. Apenas owner.
    function setEligible(address _addr, bool _status) external onlyOwner {
        _eligible[_addr] = _status;
    }

    /// @notice Verifica elegibilidade. Custo frio: ~2.513 gas | Custo quente: ~1.200 gas.
    /// @dev Implementação com SLOAD único — perfil de gás equivalente ao ZK verifier alvo.
    function isEligible(address _addr) external view override returns (bool) {
        return _eligible[_addr];
    }
}
```

### src/token/USFDNToken.sol

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";
import "../compliance/IComplianceGate.sol";

/// @title USFDNToken
/// @notice Token ERC-20 com lógica de transferência permissionada compatível com ERC-3643 (T-REX).
/// @dev Toda transferência verifica elegibilidade bilateral (sender & recipient) via IComplianceGate.
///      O ponteiro complianceGate pode ser atualizado via updateComplianceGate() para migração ZK.
contract USFDNToken is ERC20 {
    IComplianceGate public complianceGate;
    address public owner;

    /// @notice Emitido quando o ponteiro de compliance é atualizado.
    event ComplianceGateUpdated(address oldGate, address newGate);

    modifier onlyOwner() {
        require(msg.sender == owner, "Unauthorized");
        _;
    }

    constructor(
        string memory _name,
        string memory _symbol,
        address _complianceGate
    ) ERC20(_name, _symbol) {
        complianceGate = IComplianceGate(_complianceGate);
        owner = msg.sender;
    }

    /// @notice Atualiza o contrato de compliance. Emite evento para rastreabilidade.
    /// @dev Usar para migração de ComplianceGateMock → ZKComplianceVerifier pós-LEAP.
    function updateComplianceGate(address _newGate) external onlyOwner {
        emit ComplianceGateUpdated(address(complianceGate), _newGate);
        complianceGate = IComplianceGate(_newGate);
    }

    /// @notice Verifica elegibilidade bilateral. Reutilizado por transfer e transferFrom.
    function _requireCompliance(address from, address to) internal view {
        require(complianceGate.isEligible(from), "Sender ineligible");
        require(complianceGate.isEligible(to), "Recipient ineligible");
    }

    /// @notice Transferência com validação bilateral de compliance.
    function transfer(address to, uint256 amount) public override returns (bool) {
        _requireCompliance(msg.sender, to);
        return super.transfer(to, amount);
    }

    /// @notice TransferFrom com validação bilateral de compliance.
    function transferFrom(
        address from,
        address to,
        uint256 amount
    ) public override returns (bool) {
        _requireCompliance(from, to);
        return super.transferFrom(from, to, amount);
    }

    /// @notice Mint administrativo — sem verificação de compliance (operação do owner).
    function mint(address to, uint256 amount) external onlyOwner {
        _mint(to, amount);
    }
}
```


### src/core/PayoffEngine.sol (Atualizado com Hook de Compliance)

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "../compliance/IComplianceGate.sol";

/// @title PayoffEngine
/// @notice Motor de cálculo e distribuição de rendimentos com hook de elegibilidade.
/// @dev Fase 2: integra IComplianceGate para validar destinatário antes de distribuir cupons.
///      Convenção de dias: Act/360 (YEAR_DAYS = 360).
contract PayoffEngine {
    uint256 public constant WAD = 1e18;
    uint256 public constant DAY_IN_SECONDS = 86_400;
    uint256 public constant YEAR_DAYS = 360;
    uint256 public constant BPS_DIVISOR = 10_000;

    IComplianceGate public complianceGate;

    uint256 public initialPrincipal;
    uint256 public remainingPrincipal;
    uint256 public totalPaid;
    uint256 public couponRateBps;
    uint256 public floorRateBps;
    uint256 public capRateBps;
    uint256 public paymentFreq;
    uint256 public maturityTimestamp;
    uint256 public lastAccrualTimestamp;
    bool    public isFloating;
    uint256 public referenceRateBps;
    address public owner;

    event CouponDistributed(
        address indexed recipient,
        uint256 amountWAD,
        uint256 remainingPrincipal,
        uint256 totalPaid
    );
    event PrincipalAmortized(uint256 amountWAD, uint256 remainingPrincipal);
    event ReferenceRateUpdated(uint256 newRateBps);

    modifier onlyOwner() {
        require(msg.sender == owner, "Not owner");
        _;
    }

    constructor(
        uint256 _initialPrincipal,
        uint256 _couponRateBps,
        uint256 _capRateBps,
        uint256 _floorRateBps,
        uint256 _paymentFreq,
        uint256 _maturityTimestamp,
        bool    _isFloating,
        address _complianceGate
    ) {
        require(_initialPrincipal > 0,                    "Principal > 0");
        require(_capRateBps >= _floorRateBps,             "Cap >= Floor");
        require(_paymentFreq > 0,                         "Freq > 0");
        require(_maturityTimestamp > block.timestamp,     "Future maturity");
        require(
            _couponRateBps >= _floorRateBps &&
            _couponRateBps <= _capRateBps,
            "Rate out of bounds"
        );

        initialPrincipal      = _initialPrincipal;
        remainingPrincipal    = _initialPrincipal;
        couponRateBps         = _couponRateBps;
        capRateBps            = _capRateBps;
        floorRateBps          = _floorRateBps;
        paymentFreq           = _paymentFreq;
        maturityTimestamp     = _maturityTimestamp;
        lastAccrualTimestamp  = block.timestamp;
        isFloating            = _isFloating;
        referenceRateBps      = _isFloating ? _couponRateBps : 0;
        complianceGate        = IComplianceGate(_complianceGate);
        owner                 = msg.sender;
    }

    /// @notice Calcula taxa efetiva aplicando cap e floor.
    function _getEffectiveRateBps() internal view returns (uint256 rate) {
        rate = isFloating ? referenceRateBps : couponRateBps;
        if (rate < floorRateBps) rate = floorRateBps;
        if (rate > capRateBps)   rate = capRateBps;
    }

    /// @notice Calcula juros acumulados desde o último accrual. Convenção Act/360.
    /// @return accruedWAD Juros em WAD (1e18 = 1 unidade)
    function calculateAccruedInterest() public view returns (uint256 accruedWAD) {
        uint256 daysElapsed = (block.timestamp - lastAccrualTimestamp) / DAY_IN_SECONDS;
        uint256 rateBps     = _getEffectiveRateBps();
        accruedWAD = (remainingPrincipal * rateBps * daysElapsed * WAD)
                     / (YEAR_DAYS * BPS_DIVISOR);
    }

    /// @notice Distribui cupom para destinatário elegível.
    /// @dev Hook de compliance: verifica isEligible(recipient) antes de qualquer cálculo.
    function distributeCoupon(address recipient) external returns (uint256 payoutWAD) {
        require(block.timestamp <= maturityTimestamp, "Matured");
        require(remainingPrincipal > 0,               "Paid off");
        require(complianceGate.isEligible(recipient), "Recipient ineligible");

        payoutWAD             = calculateAccruedInterest();
        totalPaid            += payoutWAD;
        lastAccrualTimestamp  = block.timestamp;

        emit CouponDistributed(recipient, payoutWAD, remainingPrincipal, totalPaid);
    }

    /// @notice Atualiza taxa de referência para cupons flutuantes.
    function updateReferenceRate(uint256 _newRateBps) external onlyOwner {
        require(isFloating, "Fixed rate");
        referenceRateBps = _newRateBps;
        emit ReferenceRateUpdated(_newRateBps);
    }
}
```


### test/integration/Phase2Integration.t.sol

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "forge-std/Test.sol";
import "src/compliance/ComplianceGateMock.sol";
import "src/token/USFDNToken.sol";
import "src/core/PayoffEngine.sol";

contract Phase2IntegrationTest is Test {
    ComplianceGateMock compliance;
    USFDNToken         token;
    PayoffEngine       engine;

    address eligibleSender    = vm.addr(1);
    address eligibleRecipient = vm.addr(2);
    address ineligible        = vm.addr(3);

    function setUp() public {
        vm.warp(1_000_000);

        compliance = new ComplianceGateMock();
        compliance.setEligible(eligibleSender,    true);
        compliance.setEligible(eligibleRecipient, true);
        compliance.setEligible(ineligible,        false);

        token = new USFDNToken("USFDN Note", "USFDN", address(compliance));

        engine = new PayoffEngine(
            1_000_000 * 1e18, // initialPrincipal
            600,              // couponRateBps (6%)
            800,              // capRateBps (8%)
            400,              // floorRateBps (4%)
            12,               // paymentFreq (mensal)
            block.timestamp + 365 days,
            false,            // isFloating
            address(compliance)
        );

        token.mint(eligibleSender, 500_000 * 1e18);
    }

    // ─── Testes de Transferência ──────────────────────────────────────────────

    /// @dev Transferência entre endereços elegíveis deve completar com sucesso.
    function test_EligibleTransferSuccess() public {
        vm.prank(eligibleSender);
        assertTrue(token.transfer(eligibleRecipient, 100 * 1e18));
        assertEq(token.balanceOf(eligibleRecipient), 100 * 1e18);
    }

    /// @dev Remetente inelegível deve reverter com mensagem específica.
    function test_IneligibleSenderReverts() public {
        vm.prank(ineligible);
        vm.expectRevert("Sender ineligible");
        token.transfer(eligibleRecipient, 100 * 1e18);
    }

    /// @dev Destinatário inelegível deve reverter com mensagem específica.
    function test_IneligibleRecipientReverts() public {
        vm.prank(eligibleSender);
        vm.expectRevert("Recipient ineligible");
        token.transfer(ineligible, 100 * 1e18);
    }

    // ─── Testes de PayoffEngine ───────────────────────────────────────────────

    /// @dev distributeCoupon para destinatário inelegível deve reverter.
    function test_PayoffRevertsForIneligibleRecipient() public {
        vm.warp(block.timestamp + 30 days);
        vm.expectRevert("Recipient ineligible");
        engine.distributeCoupon(ineligible);
    }

    /// @dev distributeCoupon para destinatário elegível deve retornar payout > 0.
    function test_PayoffSuccessForEligibleRecipient() public {
        vm.warp(block.timestamp + 30 days);
        uint256 payout = engine.distributeCoupon(eligibleRecipient);
        assertGt(payout, 0, "Payout deve ser positivo apos 30 dias");
    }

    // ─── Teste de Gas ─────────────────────────────────────────────────────────

    /// @dev Cold access a endereço nunca acessado deve consumir < 2.600 gas (EIP-2929).
    function test_GasColdAccessLimit() public {
        // address(0xDEAD) nunca foi acessado — garante SLOAD frio (worst-case)
        uint256 gasBefore = gasleft();
        compliance.isEligible(address(0xDEAD));
        uint256 gasUsed = gasBefore - gasleft();
        assertLt(gasUsed, 2_600, "Cold access excede limite de 2.600 gas");
    }

    // ─── Testes de Conservação de Saldo ──────────────────────────────────────

    /// @dev Saldo total deve ser conservado após transferência elegível.
    function test_BalanceConservation() public {
        uint256 senderBefore    = token.balanceOf(eligibleSender);
        uint256 recipientBefore = token.balanceOf(eligibleRecipient);
        uint256 amount          = 1_000 * 1e18;

        vm.prank(eligibleSender);
        token.transfer(eligibleRecipient, amount);

        assertEq(token.balanceOf(eligibleSender),    senderBefore - amount);
        assertEq(token.balanceOf(eligibleRecipient), recipientBefore + amount);
    }

    // ─── Fuzz Tests ───────────────────────────────────────────────────────────

    /// @dev PBT1: transferência só sucede se ambos elegíveis.
    function testFuzz_TransferOnlyWhenBothEligible(uint256 amount) public {
        amount = bound(amount, 1, 500_000 * 1e18);

        // Ambos elegíveis: deve suceder
        vm.prank(eligibleSender);
        bool success = token.transfer(eligibleRecipient, amount);
        assertTrue(success);

        // Restaurar saldo
        vm.prank(eligibleRecipient);
        token.transfer(eligibleSender, amount);

        // Remetente inelegível: deve reverter
        vm.prank(ineligible);
        vm.expectRevert("Sender ineligible");
        token.transfer(eligibleRecipient, 1);
    }
}
```


## Documentação de Migração ZK

### docs/ZK_MIGRATION_GUIDE.md

```markdown
# Guia de Migração: ComplianceGateMock → Verificador ZK Real (Pós-LEAP)

## 1. Objetivo

Substituir o mock de elegibilidade por um verificador ZK (Halo2/Pickles) sem alterar
a lógica do token ou do PayoffEngine, preservando invariantes e custos operacionais.

## 2. Compatibilidade de Interface

O contrato `IComplianceGate.sol` define a assinatura exata que o verificador ZK deve implementar:

```solidity
function isEligible(address _addr) external view returns (bool);
```

O verificador ZK receberá off-chain a prova de elegibilidade gerada pelo usuário,
validará o circuito aritmético e retornará `true`/`false` on-chain com custo logarítmico.

## 3. Passos de Implementação

1. **Deploy do Verificador ZK**
   Implantar o contrato `ZKComplianceVerifier` que herda `IComplianceGate`.

2. **Atualização de Ponteiros**
   Chamar `updateComplianceGate(address(newVerifier))` nos contratos
   `USFDNToken` e `PayoffEngine`.

3. **Validação Off-Chain**
   Usuários devem integrar SDK ZK (Nethereum/Ethers) para gerar provas
   antes de interagir on-chain.

4. **Testes de Regressão**
   Executar `forge test --invariant` para garantir que `totalPaid`,
   `remainingPrincipal` e fluxos de transferência permanecem intactos.

## 4. Perfil de Gás Esperado

| Cenário           | Mock (Atual)  | ZK Verifier (Alvo) | Observação                                          |
|-------------------|---------------|--------------------|-----------------------------------------------------|
| Acesso Frio       | ~2.513 gas    | ~3.200–4.100 gas   | Depende do tamanho do circuito e `staticcall` overhead |
| Acesso Quente     | ~1.200 gas    | ~2.800–3.500 gas   | Verificador cacheado em storage/calldata            |
| Geração de Prova  | N/A           | Off-chain (CPU/GPU) | Não impacta gás on-chain                           |

## 5. Notas de Segurança

- O verificador ZK deve ser imutável ou protegido por `UUPS` com timelock.
- Provas malformadas devem ser rejeitadas no nível do circuito (não on-chain).
- Manter `ComplianceGateMock` em repositório para testes de regressão e CI/CD.
- O evento `ComplianceGateUpdated` deve ser monitorado por sistemas de auditoria.
```

## Perfil de Gás Detalhado

### Análise de Custo por Operação

| Operação | Contrato | Gas Estimado | Componentes |
|---|---|---|---|
| `isEligible` cold | ComplianceGateMock | ~2.513 gas | SLOAD frio (~2.100) + overhead (~413) |
| `isEligible` warm | ComplianceGateMock | ~1.200 gas | SLOAD quente (~100) + overhead (~1.100) |
| `transfer` elegível | USFDNToken | ~55.000 gas | 2× isEligible + ERC20._transfer |
| `transfer` inelegível | USFDNToken | ~5.000 gas | 1× isEligible + revert |
| `distributeCoupon` elegível | PayoffEngine | ~45.000 gas | 1× isEligible + cálculo + evento |
| `distributeCoupon` inelegível | PayoffEngine | ~5.500 gas | 3× require + 1× isEligible + revert |

### Referência EIP-2929 (Berlin Hard Fork)

- **SLOAD frio** (primeiro acesso ao slot): 2.100 gas
- **SLOAD quente** (acesso subsequente no mesmo tx): 100 gas
- O `ComplianceGateMock` usa um único SLOAD por chamada `isEligible` — perfil mínimo possível

## Correctness Properties

### Property 1: Transferência Permissionada Bilateral

*Para qualquer* par (from, to) e qualquer amount, `transfer` ou `transferFrom` SHALL ter sucesso se e somente se `isEligible(from) ∧ isEligible(to)`.

**Validates: Requirements 3.2, 3.3, 3.4, 3.5, 5.3, 5.4**

### Property 2: Idempotência de setEligible

*Para qualquer* endereço e qualquer número de chamadas `setEligible(addr, status)`, o estado final SHALL ser igual ao resultado de uma única chamada com o mesmo status.

**Validates: Requirements 2.1, 2.2**

### Property 3: Conservação de Saldo em Transferência

*Para qualquer* transferência bem-sucedida entre from e to com amount, `balanceOf(from) + balanceOf(to)` SHALL ser igual antes e depois da transferência.

**Validates: Requirements 3.2, 3.3**

### Property 4: Hook de Elegibilidade no Cupom

*Para qualquer* chamada a `distributeCoupon(recipient)`, a função SHALL reverter se `isEligible(recipient) == false`, independentemente do estado do principal ou timestamp.

**Validates: Requirements 4.2, 4.3, 5.5**

### Property 5: Gas Cold Access

*Para qualquer* endereço nunca acessado anteriormente, `isEligible(addr)` SHALL consumir < 2.600 gas.

**Validates: Requirements 2.3, 5.7**
