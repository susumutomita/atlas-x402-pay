# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Atlas Agent × x402 Payment System** - A Web3 payment automation solution that enables zero-touch payments for ChatGPT Atlas Agent when accessing paid content via HTTP 402 (Payment Required) protocol.

**Current Status**: Specification phase. Full SRS available in `spec/requirement.md` (Japanese).

## Core Architecture

The system consists of five main components that work together to enable automated payments:

```
Atlas UI → x402 Server (402 response)
    ↓
Agent Payment Tool → Policy Engine (validate) → Wallet Orchestrator (AA/MPC)
    ↓
Chain (transaction) → x402 Server (verify + deliver content)
    ↓
Observer (audit logs + alerts)
```

### Component Responsibilities

1. **Agent Payment Tool** (`src/agent-tool/` when implemented)
   - Client SDK for Atlas Agent
   - Parses 402 responses (amount, asset, chain, receiver, challenge, expiry)
   - Builds x402 Authorization headers with receipts
   - Handles retry logic and error fallback

2. **x402 Server** (`src/x402-server/` when implemented)
   - Issues 402 responses with payment requirements
   - Validates on-chain receipts against challenge/nonce
   - Prevents double-spend and replay attacks
   - Delivers content only after successful payment verification

3. **Policy Engine** (`src/policy-engine/` when implemented)
   - **Critical**: Enforces multi-dimensional transaction limits:
     - Per-transaction max (USD)
     - Daily cumulative max (USD)
     - Destination allowlist (contract addresses)
     - Method selector allowlist (function signatures)
     - Chain restrictions (EVM chain IDs)
     - Time-to-live (TTL) constraints
   - **Requirement**: 100% blocking rate for policy violations (zero false negatives)
   - Returns immediate error on policy violation with reason

4. **Wallet Orchestrator** (`src/wallet/` when implemented)
   - Abstraction layer supporting two modes:
     - **AA (Account Abstraction)**: ERC-4337 with session keys + paymaster for gas sponsoring
     - **MPC/Custodial**: Server-side signing after policy validation
   - Session key scope restrictions: address, method, amount, TTL
   - Returns receipt with txHash and block confirmation

5. **Observer** (`src/observer/` when implemented)
   - Audit logging (request ID, 402 payload, txHash, block, signatures, revert reasons, latency)
   - Metrics dashboard (success rate, latency percentiles, policy block reasons)
   - Slack/email notifications
   - **Requirement**: WORM (write-once-read-many) log integrity

## Key Technical Requirements

### Success Criteria (KPIs)
- **User operations**: Maximum 1 click (initial authorization consent)
- **Success rate**: >98% (payment → verification → content delivery)
- **Latency**: P50 < 5s, P95 < 12s (assumes L2 chain)
- **Policy compliance**: 100% blocking of non-compliant transactions
- **Audit coverage**: 100% transaction traceability

### Blockchain Stack
- **Primary chain**: Base (Ethereum L2)
- **Token**: USDC (EIP-3009 compatible preferred)
- **Standards**: ERC-4337 (Account Abstraction), EIP-3009 (transferWithAuthorization)
- **Compatibility**: Any EVM chain

### Security Design Principles
- **Session keys**: Restricted by scope (address/method/amount/TTL)
- **Revocation TTR**: <60 seconds for key invalidation
- **Double validation**: Backend policy check + smart account module verification
- **Anti-replay**: Nonce/expiry validation, challenge single-use enforcement
- **Audit trail**: Immutable logs with digest verification

## Development Phases

### Milestone 1: PoC (2 weeks)
**Goal**: End-to-end 402 → payment → content retrieval flow
- x402 server prototype (fixed pricing)
- Agent Tool basic implementation
- Minimal audit logging
- **Acceptance**: USDC/Base with P50 < 8s

### Milestone 2: Alpha (2-3 weeks)
**Goal**: Production-grade policy enforcement and error handling
- Complete Policy Engine implementation
- User consent UI for initial authorization
- Session key immediate revocation
- Enhanced audit + notifications
- Retry strategies and failure handling
- **Acceptance**: 100% policy violation blocking, effective retry logic

### Milestone 3: Beta (2 weeks)
**Goal**: Performance optimization and operational readiness
- Paymaster integration (gasless UX)
- Metrics dashboard
- Operations runbook
- **Acceptance**: P50 < 5s, P95 < 12s, uptime >99.9%

## x402 Protocol Implementation

### 402 Response Format
```json
{
  "amount": "1.00",
  "asset": "USDC",
  "chain": "base",
  "receiver": "0xMerchant",
  "challenge": "r-uuid",
  "expiry": "2025-10-31T00:00:00Z"
}
```

### Authorization Header Format
```
Authorization: X402 chain=base, asset=USDC, amount=1.00,
  receiver=0xMerchant, txhash=0x..., challenge=r-uuid, sig=0x...
```

### Critical Flow Constraints
1. Challenge must be single-use (prevent double-spend)
2. Expiry must be validated before payment
3. Receipt verification must confirm: correct chain, token, receiver, amount, and challenge binding
4. Network/temporary failures require exponential backoff retry (max 3 attempts recommended)
5. Multiple submissions with same challenge must be blocked

## Policy Engine Data Model

```typescript
type Policy = {
  maxUsdPerTx: number;        // Per-transaction ceiling
  maxUsdPerDay: number;       // Rolling 24h cumulative limit
  chains: number[];           // Allowed EVM chain IDs
  allowedTargets: `0x${string}`[];   // Destination allowlist
  allowedSelectors: `0x${string}`[]; // Function selector allowlist
  ttlSec: number;            // Session key validity period
};
```

Policy validation must occur **before** wallet signing. Any violation stops execution immediately.

## Error Handling Strategy

- **402 fetch failure**: Retry → display downtime page
- **Policy violation**: Stop immediately, display reason to user with clear explanation
- **Payment submission failure**: 3 retry attempts with exponential backoff → channel notification → recovery instructions
- **Delivery failure** (payment succeeded but no 200 response):
  1. Retry request with same receipt
  2. If persistent failure: Initiate support ticket + refund workflow

## Observability Requirements

All transactions must log:
- Request ID (correlation)
- Full 402 payload
- Transaction hash
- Block number
- Signature hash
- Revert reason (if applicable)
- End-to-end latency

Dashboard must track:
- Success rate by time window
- Latency distribution (P50, P90, P95, P99)
- Policy block reasons (categorized)
- Chain/network health

## When Implementing

1. **Start with x402 server + Agent Tool integration** (M1 focus)
2. **Policy Engine is critical path** - implement with comprehensive unit tests for all constraint types
3. **Wallet layer should be pluggable** - design interface to support both AA and MPC implementations
4. **Audit logging is non-negotiable** - implement WORM storage from day 1
5. **All monetary values should use BigNumber/Decimal** - never use floating-point arithmetic for amounts
6. **Chain confirmations**: Configure minimum block confirmations based on chain security (e.g., Base: 1-2 blocks acceptable)
7. **TypeScript strict mode**: Enable all type safety features given financial nature of the application

## Future Extensions (Out of Scope for Initial Release)

- Fiat currency fallback (Agentic Commerce integration)
- Non-custodial UI (MetaMask automation)
- KYC/accounting system integration
- Multi-asset support beyond USDC
