# Requirements Document - USFP Volume 2 Fase 2 MVP Core

## Introduction

O Volume 2 da Fase 2 MVP Core do USFP implementa a **camada de compliance permissionada** sobre o PayoffEngine da Fase 1. O foco é a separação entre interface estável (`IComplianceGate`), mock ZK-verifier intercambiável (`ComplianceGateMock`), token ERC-20 com restrições bilaterais de transferência (`USFDNToken`) e hook de elegibilidade integrado ao motor financeiro.

O design garante que a migração futura do mock para um verificador ZK real (Halo2/Pickles) não exija alterações nos contratos dependentes — apenas a troca do ponteiro `complianceGate`.

### Objetivos da Fase 2 — Volume 2

**Objetivos de Engenharia:**
- Definir interface `IComplianceGate` estável e intercambiável com verificador ZK real
- Implementar `ComplianceGateMock` com perfil de gás documentado (cold ≤ 2.600 gas, warm ≤ 1.250 gas)
- Implementar `USFDNToken` com validação bilateral (sender & recipient) em todas as transferências
- Integrar hook `complianceGate.isEligible(recipient)` no `PayoffEngine.distributeCoupon()`
- Entregar guia de migração ZK completo para integração pós-LEAP

**Objetivos Técnicos:**
- `IComplianceGate` com assinatura exata compatível com Halo2/Pickles
- `ComplianceGateMock` com `mapping(address => bool)` e `onlyOwner` para `setEligible`
- `USFDNToken` herdando `ERC20` com override de `transfer` e `transferFrom`
- `PayoffEngine` atualizado com `IComplianceGate` injetado via construtor
- Testes de integração cobrindo todos os caminhos de elegibilidade

### Restrições Técnicas

- Solidity ^0.8.20 com checked arithmetic nativo
- Foundry como único toolchain
- `IComplianceGate` deve ser a única dependência entre compliance e token/engine
- Gas `isEligible` cold access ≤ 2.600 gas (limite SLOAD frio EIP-2929)
- Sem modificação da interface `IComplianceGate` após deploy — upgrades via novo contrato

---

## Glossary

- **IComplianceGate**: Interface padronizada para validação de elegibilidade on-chain
- **ComplianceGateMock**: Implementação mock com `mapping(address => bool)` para fase LEAP
- **ZK Verifier**: Verificador zero-knowledge (Halo2/Pickles) que substituirá o mock pós-LEAP
- **USFDNToken**: Token ERC-20 com transferências permissionadas via `IComplianceGate`
- **Validação Bilateral**: Verificação de elegibilidade tanto do remetente quanto do destinatário
- **Hook de Elegibilidade**: `require(complianceGate.isEligible(recipient))` no `distributeCoupon`
- **Cold Access**: Primeiro acesso a um slot de storage — custo ~2.100–2.600 gas (EIP-2929)
- **Warm Access**: Acesso subsequente ao mesmo slot — custo ~100–200 gas (EIP-2929)
- **LEAP**: Critérios de aceite do programa de validação institucional
- **Halo2**: Sistema de provas ZK desenvolvido pela Zcash Foundation
- **Pickles**: Sistema de provas ZK recursivo da Mina Protocol
- **UUPS**: Universal Upgradeable Proxy Standard para contratos atualizáveis
- **Timelock**: Mecanismo de atraso obrigatório para operações administrativas críticas
- **updateComplianceGate**: Função para trocar o ponteiro de compliance sem alterar lógica

---

## Requirements

### Requirement 1: Interface IComplianceGate Estável

**User Story:** Como um arquiteto de smart contracts, quero uma interface `IComplianceGate` estável e bem definida, para que o mock e o verificador ZK real sejam intercambiáveis sem alterar contratos dependentes.

#### Acceptance Criteria

1. WHEN `IComplianceGate` é definida, THE interface SHALL declarar exatamente duas funções: `isEligible(address _addr) external view returns (bool)` e `setEligible(address _addr, bool _status) external`
2. THE interface SHALL ter comentário Natspec `@notice` descrevendo o propósito e `@dev` documentando a compatibilidade com verificadores ZK (Halo2/Pickles)
3. WHEN um contrato implementa `IComplianceGate`, THE compiler SHALL verificar que ambas as funções estão implementadas com as assinaturas exatas
4. THE interface SHALL estar em `src/compliance/IComplianceGate.sol` com licença MIT e pragma ^0.8.20
5. WHEN `USFDNToken` ou `PayoffEngine` referenciam compliance, THE contracts SHALL usar apenas `IComplianceGate` — nunca o tipo concreto `ComplianceGateMock`

### Requirement 2: ComplianceGateMock com Perfil de Gás Documentado

**User Story:** Como um engenheiro de testes, quero um `ComplianceGateMock` com perfil de gás idêntico ao verificador ZK alvo, para que os testes de integração reflitam custos reais de produção.

#### Acceptance Criteria

1. WHEN `ComplianceGateMock` é deployado, THE contract SHALL implementar `IComplianceGate` com `mapping(address => bool) private _eligible`
2. WHEN `setEligible(address, bool)` é chamado por não-owner, THE function SHALL reverter com `"Unauthorized"`
3. WHEN `isEligible(address)` é chamado pela primeira vez para um endereço (cold access), THE function SHALL consumir ≤ 2.600 gas
4. WHEN `isEligible(address)` é chamado subsequentemente para o mesmo endereço (warm access), THE function SHALL consumir ≤ 1.250 gas
5. THE `ComplianceGateMock` SHALL ter comentário Natspec documentando os custos de gás: `/// @notice Custo frio: ~2.513 gas | Custo quente: ~1.200 gas`
6. WHEN `ComplianceGateMock` é deployado, THE `owner` SHALL ser definido como `msg.sender` no construtor

### Requirement 3: USFDNToken com Validação Bilateral

**User Story:** Como o sistema de compliance, quero que o `USFDNToken` valide elegibilidade de remetente E destinatário em toda transferência, para que tokens nunca circulem entre endereços não aprovados.

#### Acceptance Criteria

1. WHEN `USFDNToken` é deployado, THE constructor SHALL aceitar `(string name, string symbol, address complianceGate)` e armazenar `complianceGate` como `IComplianceGate`
2. WHEN `transfer(address to, uint256 amount)` é chamado, THE function SHALL verificar `complianceGate.isEligible(msg.sender)` E `complianceGate.isEligible(to)` antes de executar
3. WHEN `transferFrom(address from, address to, uint256 amount)` é chamado, THE function SHALL verificar `complianceGate.isEligible(from)` E `complianceGate.isEligible(to)` antes de executar
4. WHEN o remetente não é elegível, THE transfer SHALL reverter com `"Sender ineligible"`
5. WHEN o destinatário não é elegível, THE transfer SHALL reverter com `"Recipient ineligible"`
6. WHEN `updateComplianceGate(address newGate)` é chamado pelo owner, THE function SHALL atualizar `complianceGate` e emitir `ComplianceGateUpdated(address oldGate, address newGate)`
7. WHEN `mint(address to, uint256 amount)` é chamado pelo owner, THE function SHALL criar tokens sem verificação de compliance (mint é operação administrativa)
8. THE `_requireCompliance(address from, address to)` SHALL ser função `internal view` reutilizada por `transfer` e `transferFrom`

### Requirement 4: PayoffEngine Atualizado com Hook de Elegibilidade

**User Story:** Como o PayoffEngine, quero verificar elegibilidade do destinatário antes de distribuir cupons, para que pagamentos nunca sejam feitos a endereços não aprovados.

#### Acceptance Criteria

1. WHEN `PayoffEngine` é deployado, THE constructor SHALL aceitar `address _complianceGate` e armazenar como `IComplianceGate`
2. WHEN `distributeCoupon(address recipient)` é chamado, THE function SHALL verificar `complianceGate.isEligible(recipient)` antes de calcular e distribuir o cupom
3. WHEN o destinatário não é elegível, THE `distributeCoupon` SHALL reverter com `"Recipient ineligible"`
4. WHEN `block.timestamp > maturityTimestamp`, THE `distributeCoupon` SHALL reverter com `"Matured"`
5. WHEN `remainingPrincipal == 0`, THE `distributeCoupon` SHALL reverter com `"Paid off"`
6. WHEN o cupom é distribuído com sucesso, THE function SHALL emitir `CouponDistributed(address recipient, uint256 amountWAD, uint256 remainingPrincipal, uint256 totalPaid)`
7. THE `PayoffEngine` constructor SHALL validar: `_initialPrincipal > 0`, `_capRateBps >= _floorRateBps`, `_paymentFreq > 0`, `_maturityTimestamp > block.timestamp`, `_couponRateBps` dentro de `[_floorRateBps, _capRateBps]`
8. THE `calculateAccruedInterest()` SHALL usar `YEAR_DAYS = 360` (convenção Act/360) e retornar valor em WAD

### Requirement 5: Testes de Integração Completos

**User Story:** Como um engenheiro de qualidade, quero testes de integração cobrindo todos os caminhos de elegibilidade, para que o sistema seja validado end-to-end antes do deploy.

#### Acceptance Criteria

1. THE test suite SHALL ter `setUp()` que deploya `ComplianceGateMock`, `USFDNToken` e `PayoffEngine` com endereços pré-configurados: `eligibleSender`, `eligibleRecipient`, `ineligible`
2. WHEN `test_EligibleTransferSuccess()` é executado, THE test SHALL verificar que transferência entre endereços elegíveis completa com sucesso e atualiza saldos
3. WHEN `test_IneligibleSenderReverts()` é executado, THE test SHALL verificar que `vm.expectRevert("Sender ineligible")` é acionado
4. WHEN `test_IneligibleRecipientReverts()` é executado, THE test SHALL verificar que `vm.expectRevert("Recipient ineligible")` é acionado
5. WHEN `test_PayoffRevertsForIneligibleRecipient()` é executado, THE test SHALL verificar que `distributeCoupon(ineligible)` reverte com `"Recipient ineligible"`
6. WHEN `test_PayoffSuccessForEligibleRecipient()` é executado, THE test SHALL verificar que `distributeCoupon(eligibleRecipient)` retorna `payout > 0` após 30 dias
7. WHEN `test_GasColdAccessLimit()` é executado, THE test SHALL verificar que `isEligible(address(0xDEAD))` consome < 2.600 gas em cold access
8. WHEN `forge test --match-contract Phase2IntegrationTest` é executado, THE suite SHALL passar 100% dos testes

### Requirement 6: Guia de Migração ZK

**User Story:** Como um arquiteto de sistema, quero um guia de migração completo do mock para o verificador ZK real, para que a transição pós-LEAP seja executável sem ambiguidade.

#### Acceptance Criteria

1. THE `docs/ZK_MIGRATION_GUIDE.md` SHALL documentar os 4 passos de migração: deploy do verificador ZK, atualização de ponteiros, validação off-chain e testes de regressão
2. THE guide SHALL incluir tabela de perfil de gás comparando mock vs. ZK verifier para cold e warm access
3. THE guide SHALL especificar que `updateComplianceGate(address)` deve ser chamado em `USFDNToken` e `PayoffEngine`
4. THE guide SHALL incluir nota de segurança: verificador ZK deve ser imutável ou protegido por UUPS com timelock
5. THE guide SHALL especificar que `ComplianceGateMock` deve ser mantido no repositório para CI/CD e testes de regressão

### Requirement 7: Estrutura de Diretórios Atualizada

**User Story:** Como um desenvolvedor, quero uma estrutura de diretórios clara e organizada, para que os módulos de compliance, token e core sejam facilmente navegáveis.

#### Acceptance Criteria

1. THE `src/compliance/` SHALL conter `IComplianceGate.sol` e `ComplianceGateMock.sol`
2. THE `src/token/` SHALL conter `USFDNToken.sol`
3. THE `src/core/` SHALL conter `PayoffEngine.sol` (atualizado com hook de compliance)
4. THE `test/integration/` SHALL conter `Phase2Integration.t.sol`
5. THE `docs/` SHALL conter `ZK_MIGRATION_GUIDE.md`
6. WHEN `forge build` é executado na raiz, THE build SHALL compilar todos os contratos sem erros

---

## Property-Based Testing Acceptance Criteria

### PBT1: Invariante de Transferência Permissionada

**Property:** Para qualquer par (from, to), uma transferência só deve ser bem-sucedida se e somente se ambos estão elegíveis.

**Formal Definition:**
```
FOR ALL from, to, amount:
  transfer(from, to, amount) succeeds ⟺ isEligible(from) ∧ isEligible(to)
```

**Rationale:** Garante que a lógica bilateral de compliance não tem exceções. Detecta bugs de curto-circuito na validação.

**Test Strategy:** Fuzz test com 4 combinações de elegibilidade (T/T, T/F, F/T, F/F) e valores aleatórios.

---

### PBT2: Invariante de Idempotência do setEligible

**Property:** Chamar `setEligible(addr, true)` múltiplas vezes deve ter o mesmo efeito que chamar uma única vez.

**Formal Definition:**
```
FOR ALL addr:
  setEligible(addr, true); setEligible(addr, true) ≡ setEligible(addr, true)
  isEligible(addr) == true após qualquer número de chamadas com true
```

**Rationale:** Garante que operações de whitelist são idempotentes. Detecta bugs de estado acumulativo.

**Test Strategy:** Fuzz test chamando `setEligible` múltiplas vezes e verificando estado final.

---

### PBT3: Invariante de Conservação de Saldo

**Property:** Para qualquer transferência bem-sucedida, a soma dos saldos de remetente e destinatário deve ser conservada.

**Formal Definition:**
```
FOR ALL from, to, amount (transfer succeeds):
  balanceOf(from) + balanceOf(to) [antes] == balanceOf(from) + balanceOf(to) [depois]
```

**Rationale:** Garante que a lógica de compliance não introduz criação ou destruição de tokens. Detecta bugs de override incorreto.

**Test Strategy:** Fuzz test verificando conservação de saldo antes e depois de transferências elegíveis.

---

### PBT4: Invariante de Cupom Não-Negativo

**Property:** O cupom calculado deve ser sempre não-negativo para qualquer estado válido do PayoffEngine.

**Formal Definition:**
```
FOR ALL estados válidos (remainingPrincipal > 0, timestamp <= maturity):
  calculateAccruedInterest() >= 0
```

**Rationale:** Garante que o motor financeiro não produz valores negativos. Detecta bugs de underflow.

**Test Strategy:** Fuzz test com estados aleatórios válidos verificando não-negatividade.

---

## Non-Functional Requirements

### Performance

- **Gas `isEligible` cold**: ≤ 2.600 gas (limite SLOAD frio EIP-2929)
- **Gas `isEligible` warm**: ≤ 1.250 gas
- **Gas `transfer` com compliance**: ≤ 60.000 gas (2× `isEligible` + ERC-20 transfer)
- **Gas `distributeCoupon`**: ≤ 80.000 gas (1× `isEligible` + cálculo + evento)

### Security

- **Validação Bilateral**: Toda transferência verifica remetente E destinatário — sem exceções
- **onlyOwner em setEligible**: Apenas o owner pode modificar a whitelist
- **Interface como Contrato**: Dependências usam `IComplianceGate` — nunca o tipo concreto
- **Sem Reentrância**: `distributeCoupon` atualiza estado antes de emitir evento
- **Validação de Construtor**: PayoffEngine valida todos os parâmetros no construtor

### Testing & Quality

- **Cobertura**: ≥ 85% para todos os contratos da Fase 2
- **Testes de Integração**: 6 testes cobrindo todos os caminhos de elegibilidade
- **Gas Test**: `test_GasColdAccessLimit` valida limite de 2.600 gas automaticamente
- **CI Verde**: Todos os testes passam em `forge test --match-contract Phase2IntegrationTest`

### Compliance & Auditability

- **Interface Estável**: `IComplianceGate` não deve ser modificada após deploy
- **Evento de Atualização**: `ComplianceGateUpdated` emitido em toda troca de ponteiro
- **Guia de Migração**: Documentação completa para transição ZK pós-LEAP
- **Mock Preservado**: `ComplianceGateMock` mantido no repositório para CI/CD

---

## Mapeamento LEAP — Critérios de Aceite

| Critério LEAP | Implementação | Validação |
|---|---|---|
| Token `USFDNToken` com validação bilateral via `IComplianceGate` | `_requireCompliance(from, to)` em `transfer` e `transferFrom` | `test_IneligibleSenderReverts`, `test_IneligibleRecipientReverts` |
| `ComplianceGateMock` com interface estável compatível com Halo2/Pickles | `IComplianceGate` com assinaturas exatas | Compilação + testes de integração |
| Hook `isEligible(recipient)` em `distributeCoupon` e transferências | `require(complianceGate.isEligible(recipient))` | `test_PayoffRevertsForIneligibleRecipient` |
| Testes validam reversão 100% para endereços não elegíveis | 4 testes de reversão na suite | `forge test` 100% passando |
| `gas(isEligible)` ≤ 2.600 cold, ≤ 1.250 warm | `mapping(address => bool)` com SLOAD único | `test_GasColdAccessLimit` |
| Guia de migração ZK entregue | `docs/ZK_MIGRATION_GUIDE.md` | Revisão manual + checklist |
