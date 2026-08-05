# Confidential Settlement for x402 on Starknet

**A specification for private merchant settlement using the STRK20 privacy pool**

Solvador, draft v1.0

---

## 1. Abstract

This specification describes how an x402 payment facilitator settles merchant payments confidentially on Starknet. Buyers pay through the standard x402 exact scheme with no modifications. The facilitator aggregates payments and settles them into the STRK20 privacy pool in a single atomic, zero-knowledge-proven transaction that deposits the batch total and distributes it to merchants as encrypted notes. On-chain observers see only that the facilitator deposited a total amount; which merchants were paid, how much each received, and the link between any payer and any merchant are all hidden. Merchants hold, transfer, or exit their funds whenever they choose. The design requires no custom pool-side contracts, holds no funds inside the pool on the facilitator's behalf at any point, and constrains the facilitator's brief pre-pool custody window at the code level through a purpose-built account contract.

## 2. Design overview

The design has one guiding constraint: settlement must be a single atomic unit with no facilitator-owned value inside the pool. STRK20's atomic deposit-and-transfer makes that directly expressible.

```
Buyers ──(SNIP-12 authorizations)──▶ Settlement policy account
                                          │  batch close
                                          │  tx 1: approve(pool, total)
                                          ▼
                              build: deposit(total)
                                     + transfer(merchant_1, a_1)
                                     + ...
                                     + transfer(merchant_n, a_n)
                                          │  prove (~29 s)
                                          ▼
                              tx 2: apply_actions + proof
                                          │
                    on-chain: one public deposit of the total
                    in-pool:  n hidden merchant notes
```

This gives the design three properties:

1. **Privacy.** The only public settlement artifact is the facilitator's deposit of the batch total. Per-merchant amounts, merchant identities, and payer-merchant links are hidden.
2. **No in-pool custody.** The deposit is consumed by the merchant transfers inside the same proven transaction. If any part fails, nothing moves.
3. **Constrained pre-pool custody.** Funds do pass through the facilitator's account between collection and settlement. That account is a policy account (see 3.1) that can only move funds into the pool, and the window is minutes under lazy redemption (see 5).

## 3. Components

### 3.1 Settlement policy account

A custom Starknet account contract deployed by the facilitator, registered in the pool with its own viewing keypair. It is the `payTo` for confidential-mode payments and the depositor for all settlement batches.

A plain (non-account) contract cannot fill this role: the depositor must be a registered account because the proof's virtual execution performs signature validation and viewing-key registration is an account action. The policy therefore lives in the account itself: an OZ-style account whose `__validate__` accepts signatures only for three kinds of calls, checked from calldata target and selector. It signs buyer authorization redemptions, `approve` calls to the pool address pinned at deployment, and the pool's `apply_actions`, and nothing else. Under full operator-key compromise, funds in this account cannot exit anywhere except into the pool. The signature scheme stays standard so the SDK, proving service, and paymaster see an ordinary account.

Key material: the operator key lives in the facilitator KMS; the viewing key is stored and passed as a bigint end to end (see 7) and kept in a separate KMS scope from the operator key (see 9).

### 3.2 Settlement pipeline

A backend worker wrapping `createPrivateTransfers` from `@starkware-libs/starknet-privacy-sdk` with three providers: a viewing-key provider (the policy account's key), `ProvingServiceProofProvider` (hosted proving service; self-hosted prover is a supported route for infrastructure teams), and `IndexerDiscoveryProvider` (production discovery, self-hostable from the open-source discovery service). The pipeline runs the confidential branch of the batch scheduler: redeem authorizations, approve, build, prove, submit, confirm, reconcile.

### 3.3 Merchant registry

An extension of facilitator onboarding storing, per merchant: Starknet address, pool registration status, settlement mode (`public` | `confidential` | `dual`), and last known channel and subchannel state for the settlement asset, maintained via `discoverRequirement` pre-flight results.

### 3.4 Merchant-side discovery

Merchants find their notes with their own STRK20-capable wallet (Ready X, Xverse) or a facilitator dashboard backed by the discovery service. The facilitator never holds merchant viewing or spending keys. A merchant may opt in to sharing a viewing key for dashboard revenue display; if so it is stored encrypted and scoped to display only.

## 4. Protocol integration

### 4.1 Requirements shape

Confidential settlement is a server-side declaration carried in `PaymentRequirements`. The buyer client does not parse it; it exists so wallets and explorers can label the flow and so the facilitator knows which settlement path to run.

```json
{
  "scheme": "exact",
  "network": "starknet",
  "asset": "<token address>",
  "payTo": "<settlement policy account>",
  "maxAmountRequired": "1000000",
  "extra": {
    "confidential": true
  }
}
```

One flag is enough: the facilitator identifies the settlement path from the recipient in the signed authorization, and the implementation follows from the network, so a backend field would only duplicate information already present. The mechanism is network-agnostic, and if a network ever hosts more than one confidential settlement implementation, an optional field can be added to `extra` then, with absence meaning the default.

### 4.2 Offering public and confidential side by side

Mode selection must happen before the buyer signs, because the signed authorization's recipient determines the path. The protocol already provides the mechanism: the 402 response's `accepts` array carries one entry per mode and the client picks one.

```json
"accepts": [
  { "scheme": "exact", "network": "starknet", "payTo": "<merchant address>", "maxAmountRequired": "1000000" },
  { "scheme": "exact", "network": "starknet", "payTo": "<settlement policy account>", "maxAmountRequired": "1000000",
    "extra": { "confidential": true } }
]
```

Properties: clients need zero changes (clients that ignore `extra` still work, and array ordering sets the default, public-first for opt-in privacy or confidential-first for private-by-default); the facilitator disambiguates at settle time from the recipient in the signed authorization; the two entries may carry different prices, enabling confidential settlement as a paid tier; a merchant in `dual` mode receives funds through two channels (direct transfers and pool notes) which the dashboard must reconcile into one revenue view.

## 5. Settlement flow

1. Buyer receives a 402 whose confidential entry names the policy account, signs a SNIP-12 authorization, and retries. The facilitator verifies off-chain and serves the resource. Buyer involvement ends here; buyers never interact with the pool, proofs, or registration.
2. Authorizations accumulate for the batch window. Redemption timing is configurable: immediate pull on receipt, or lazy redemption holding signed authorizations until batch close. Lazy redemption cuts the custody window to minutes at the cost of buyer balance risk (an authorization whose account was drained fails at batch close, the same risk class as any deferred-capture scheme); a hybrid redeems micropayments lazily and large payments immediately.
3. Batch close. The pipeline computes per-merchant totals for confidential-mode merchants and pre-flights each with `discoverRequirement(merchant, token)`, collecting missing channel or subchannel setups. Merchants still unregistered are excluded and flagged.
4. Redemption and approve. Buyer pulls (if lazy) and `approve(pool, batch_total)` execute from the policy account; the approve must be its own confirmed transaction because `apply_actions` cannot share a transaction with other calls.
5. Build and prove. With `provingBlockId = currentBlock - 10`, the pipeline builds one batch: explicit setup actions for missing channels, a single `deposit({ amount: batch_total })` with no recipient, one `transfer({ recipient, amount })` per merchant, and `surplusTo(policy_account)` for dust. The proving service executes, screens the deposit, and returns proof plus screening signature.
6. Submit. The policy account submits `apply_actions` with the proof (conditional proof-facts spread, `tip: 0n`), directly or through the AVNU paymaster. On confirmation, the batch total is publicly deposited and every merchant's note exists; notes mature and become spendable roughly 10 blocks (under a minute) later.
7. Merchants discover notes through their wallet or dashboard and hold, transfer privately, or exit. A single withdraw can pay any public address directly from the pool.

Failure handling: a reverted proven transaction moves nothing; the pipeline calls `invalidateProofNonceCache()` and rebuilds (the proving provider caches the pool nonce and stale caches loop on rejected proofs). A structurally valid deposit that reverts is checked against screening first. Oversized batches fall back to chunking (see 6).

## 6. Operational parameters

Measured or protocol-fixed values, with sources.

| Parameter | Value | Source and consequence |
| --- | --- | --- |
| Operations per proven transaction | ~25 before out-of-gas | Reference repo e2e (`batch-operations.ts`, "max ~25 before OOG"). Budget = 1 deposit + 1 transfer per merchant + setups, so plan ~24 merchants per transaction with pre-opened channels; keep first-time channel setup in onboarding. Execution-resource limit, not proof size; expect increases with roadmap throughput, but 25 is today's planning constant. |
| Proving time | ~29 s (12-core / 46 GiB reference) | STRK20 docs. Machine-dependent; one proof per batch is the cost model. |
| Proof validity | 450 blocks from anchor | Pool parameter. At current 2.7–4 s blocks, roughly 20–30 minutes between proof anchor and submission: prove and submit immediately, never prove ahead of time. |
| Note maturity | 10 blocks (≈ under a minute) | Pool rule. New notes spendable after maturity; makes chunk sequencing nearly free. |
| Screening attestation freshness | 300 s max age, 60 s future skew | Pool contract v2.0 (`DEPOSITOR_VALIDATION_MAX_AGE`), verified on-chain over `{depositor, issued_at}`. Obtain attestation immediately before submission and refresh on any retry. |
| Starknet block time | ~2.7–4 s | Post-Grinta mainnet. All block-denominated limits above are minutes-scale. |
| Batch window | Facilitator's choice | No protocol constraint. Longer windows amortize proof cost and reduce public deposit fingerprints; under lazy redemption they do not extend the custody window. |

Chunking: a batch exceeding the operation ceiling splits into multiple proven transactions (100 merchants = 5 chunks, roughly 3–4 minutes end to end), each with its own approve-then-prove sequence. Size each chunk's deposit exactly so no change note is reused across chunks; if change is reused, wait out note maturity between chunks.

## 7. Implementation notes

Failure modes documented by the SDK, collected here because each silently costs real debugging time:

- The viewing key must be a bigint in `[1, MAX_VIEWING_KEY]`; a hex string compiles and silently derives wrong channel keys, making incoming notes undiscoverable. Enforce the type at the KMS boundary.
- Always pass `provingBlockId = currentBlock - 10`, re-fetched after every confirmed transaction in a sequence; this guarantees note maturity at the proof base and buffers reorgs.
- Omit `proofFacts` and `proof` keys entirely when proof facts are empty (empty arrays serialize an invalid v3 transaction); `tip: 0n` is mandatory.
- Prefer explicit pre-flight (`discoverRequirement` plus explicit `setup()` actions) over `autoSetup` for batches: `autoSetup` decides from the local registry and stale data re-opens existing channels, which reverts.
- Persist the `PrivateRegistry` returned by every `execute()` and feed it into the next build with `autoDiscover: { notes: "missing" }`; cursors are provider-specific and must not cross providers.
- Prefer explicit `.inputs(...)` note selection over `autoSelectNotes` for deterministic reconciliation.
- Screening failures surface as typed errors (`ScreeningRejected`, `ScreeningUnavailable`) from the proving flow; treat them as distinct operational alerts, not generic proving failures.

## 8. Merchant onboarding

Registration is a hard prerequisite and self-service only: the merchant publishes their own viewing key, through their STRK20 wallet or a guided dashboard flow using the SDK's `autoRegister` on their first action. Onboarding shows a registration step with status polling; unregistered merchants cannot appear in confidential batches. Registration also creates the auditor-escrowed viewing-key copy (see 10), which merchant-facing documentation should state plainly.

Key custody messaging: the facilitator never sees merchant spending or viewing keys; losing the viewing key means losing access to unspent notes; merchants should treat the pool as a settlement inbox, not cold storage.

Channel setup for a merchant's first settlement (channel plus token subchannel) is performed once at onboarding rather than inside settlement batches, preserving batch capacity.

## 9. Security and custody analysis

There are two custody surfaces and they behave very differently.

**In-pool: none.** The batch deposit is consumed by merchant transfers within the same proven transaction; at no point does a facilitator-owned note hold merchant funds. This is enforced by the pool's balance invariant, not by facilitator policy, and belongs in the audit scope and any regulatory description of the system.

**Pre-pool: a bounded public window.** Between redemption and settlement confirmation, funds sit publicly in the policy account. Three mitigations layer:

1. The policy account's `__validate__` whitelist makes the pool the only possible destination, converting the window from a trust claim into a code-level guarantee that holds under full operator-key compromise.
2. Lazy redemption bounds the window to redemption plus approve plus proving (~29 s) plus confirmation, a few minutes regardless of how long the batch window is.
3. Operational guards: per-batch value caps and a circuit breaker halting the pipeline on anomalies.

Residual risk: an attacker holding both the operator key and the viewing key can redirect in-pool transfer recipients inside a new proof, which the policy account cannot inspect (the actions are opaque to `__validate__`). Mitigation is key separation: operator and viewing keys in separate KMS scopes with separate access paths, plus the value caps above. A compromised auditor key would break confidentiality but never custody, since viewing keys cannot spend.

The pool itself is outside the facilitator's audit scope: it is formally verified (Lean) and independently audited, and the facilitator's on-chain surface is limited to the policy account.

## 10. Privacy and compliance

**Hidden:** which merchant received a settlement, per-merchant amounts, payer-merchant links, merchant balances and in-pool activity, and which notes fund any later withdrawal.

**Public, by protocol design:** the policy account's deposits (depositor, token, batch total, timing); merchant withdrawals (recipient, token, amount); registration events; nullifiers (unlinkable without a viewing key). Two behavioral consequences: jitter batch close times, since a fixed cadence is a fingerprint; and advise merchants to exit with partial, round amounts on irregular schedules, heed the SDK's `USER_LINKAGE` warnings, and avoid opening channels and withdrawing in tight succession.

**Compliance.** Two protocol mechanisms, both operated by parties independent of the facilitator. Deposit screening: FPI screens the depositing address and signs every deposit; the pool verifies on-chain; the facilitator's policy account is the single screened depositor for all merchant volume. Selective disclosure: at registration every participant's private viewing key is encrypted to an auditor key set by governance (threshold-capable, held by FPI in a dual-enclave TEE); under lawful process the auditor can decrypt one user's history without exposing anyone else, and cannot spend. For regulated merchants this is a feature: provable auditability without public exposure.

## 11. Open items

Resolved by research and reflected above: atomicity model, capacity ceiling, all timing parameters, screening mechanics and freshness, USDC availability (live June 25, 2026), wallet support (Ready X, Xverse live; Xverse Wallet API rolling out), paymaster compatibility (AVNU, native pool support with sponsored-private mode), discovery self-hosting, and custom-account compatibility in principle (docs: smart accounts work out of the box; the repo tests a custom secp256k1 account).

Remaining, for direct confirmation with StarkWare:

1. **FPI terms for a facilitator-scale depositor**: onboarding, attestation latency and rate limits, and policy for a single account depositing aggregated merchant volume at hourly cadence.
2. **Hosted proving service production terms**: endpoint, SLA, throughput, pricing, and the path to self-hosting the prover.
3. **Mainnet pool address and upgrade communication**: the canonical mainnet deployment address, version stability, and how breaking upgrades reach integrators.
4. **Mainnet operation ceiling**: confirm the ~25-operation limit against current mainnet parameters and its trajectory with roadmap throughput increases.

## 12. Rollout

1. Resolve section 11 with StarkWare, above all FPI arrangements.
2. Mainnet spike with small real amounts: policy account deployment and registration against the mainnet pool (address from section 11), a single-merchant settlement end to end, then batch ceiling measurement.
3. Pipeline hardening: registry persistence, nonce-cache invalidation, chunking, screening-error alerting, and reconciliation between the facilitator ledger and pool events.
4. Policy account audit (small, self-contained scope).
5. Merchant onboarding with self-service registration and channel setup.
6. Pilot behind confidential-mode opt-in with one or two merchants; then the network-agnostic confidential settlement extension PR to the x402 repository.