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

Key material: under the enforcement layer of 4.3 the operator and viewing keys are generated and held inside the settlement enclave; the viewing key is passed as a bigint end to end (see 8). Where the enclave is not yet deployed, the keys live in separate KMS scopes (see 10).

### 3.2 Settlement pipeline

A backend worker wrapping `createPrivateTransfers` from `@starkware-libs/starknet-privacy-sdk` with three providers: a viewing-key provider (the policy account's key), `ProvingServiceProofProvider` (a hosted proving service if StarkWare offers one — no public endpoint exists today, see section 12 — or the self-hosted prover stack, published as pinned container images, see section 7), and `IndexerDiscoveryProvider` (production discovery, self-hostable from the open-source discovery service). The pipeline runs the confidential branch of the batch scheduler: redeem authorizations, approve, build, prove, submit, confirm, reconcile.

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
    "confidential": true,
    "commitment": "<sha256(merchant_binding_pubkey || salt)>"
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

### 4.3 Merchant binding

In public settlement the merchant is identified by `payTo`; in confidential settlement `payTo` is the policy account, so the payment must be bound to the merchant some other way. A hidden recipient imposes a hard limit here: the chain cannot publicly verify that funds reached an address it is not allowed to see, because anything publicly verifiable would reveal the recipient. The binding is therefore built in two layers, one mandatory layer that makes misattribution cryptographically provable, and one optional layer that makes it impossible at a measurable privacy cost.

**Layer 1, commitment binding (mandatory).** Every confidential payment carries a merchant commitment, `sha256(merchant_binding_pubkey || salt)`, with a fresh salt per payment. SHA-256 is a deliberate choice: the commitment is only logged on-chain and verified off-chain (by the arbiter in disputes and by the enclave every batch), so it needs no Cairo-friendly hash, and SHA-256 keeps merchant integration inside every language's standard library with no extra dependency. The recommended salt derivation is `HMAC(merchant_secret, payment_id)`, so the merchant stores one secret and can re-derive any payment's opening on demand. The merchant's own resource server computes the commitment, places it in the 402 `extra`, and keeps the opening; the facilitator never produces commitments. The commitment is a field of the SNIP-12 payment struct the buyer signs, and the policy account emits `PaymentCommitted(commitment, amount)` at redemption. The chain now holds, for every payment, a buyer-signed and event-logged statement of who the money is for, opaque to observers (salted hash, unlinkable across payments, zero privacy loss). If the facilitator credits the wrong merchant, the merchant opens the commitment and proves non-receipt through selective disclosure of their viewing key to an arbiter, and the on-chain record settles the dispute against the facilitator. Trust in correct attribution becomes accountability with cryptographic evidence. The commitment also is the merchant identity for routing, so resource servers collecting for multiple merchants need no additional identifier, and the facilitator's registry maps `merchant_binding_pubkey` to the merchant's shielded address.

The commitment field, its computation, the salt derivation, and the client's obligation to sign it are not facilitator middleware behavior; they are normative parts of the extension, defined in 4.4. x402's `extra` is scheme-defined free-form data, so the extension is self-published by Solvador with no upstream approval, merchants producing plain 402 responses without facilitator tooling remain fully supported, and other facilitators are free to adopt it as written.

**Layer 2, TEE-attested settlement (enforcement).** The residual power in layer 1 is that the facilitator alone assembles the transfer list inside the proof. Layer 2 removes that power by moving settlement construction and signing into a trusted execution environment. The operator key and the viewing key are generated inside the enclave and never leave it, so the policy account's signer is the enclave, and the enclave signs a settlement transaction only after checking it against merchant-signed routing entries: at onboarding each merchant signs, with their `merchant_binding_pubkey`, a routing statement mapping that key to their shielded address, and before signing a batch the enclave verifies that every transfer recipient and amount matches the per-merchant sums of the batch's `PaymentCommitted` payments resolved through those merchant-signed routes. A misattributed transfer therefore requires breaking the enclave, not just compromising the facilitator's infrastructure or operators. Proving stays outside the enclave and outside the trust boundary for safety: the enclave signs the invocation before it reaches the prover, and that signature is validated inside the proof's virtual execution, so the returned transaction needs no re-verification against the signed intent (see the prover trust model in 10). The enclave's job is building the action list and gating the signature.

The enclave's code measurement is published with remote attestation so merchants can verify that the key signing settlements is bound to the audited settlement logic, and the attestation reference belongs in merchant-facing documentation next to the policy account address. Dual-vendor attestation (for example AMD SEV-SNP alongside Intel TDX) is an optional hardening step that removes single-manufacturer trust. The costs are stated plainly: a TEE trust assumption replaces facilitator trust, and attestation infrastructure must be operated and kept current. In exchange there is no privacy loss, no merchant-side claiming or proving, and no protocol or pool changes.

Placing both keys in the enclave also closes the residual risk noted in section 10: the operator-plus-viewing-key compromise scenario collapses into the single question of enclave integrity.

Layer 1 changes the buyer trust model from "the facilitator will credit correctly" to "the facilitator cannot miscredit without leaving proof". Layer 2 removes the residual trust for merchants who want it. The facilitator's settlement journal (batch id, payment id, commitment, amounts) remains the operational record tying the two layers together.

### 4.4 Extension definition (normative)

Everything above is packaged as a single self-published extension so that any x402 implementation can support confidential settlement from this section alone.

**Identifier.** `solvador.confidential-settlement`, version `1`. The extension occupies two keys inside the scheme-defined `extra` object of a `PaymentRequirements` entry; it defines no new schemes, networks, or top-level fields.

| Field | Type | Presence | Meaning |
| --- | --- | --- | --- |
| `extra.confidential` | boolean | required, must be `true` | Marks this entry as settling confidentially; `payTo` is a facilitator settlement account, not the merchant |
| `extra.commitment` | hex string, 32 bytes | required | `sha256(merchant_binding_pubkey || salt)` with a fresh salt per payment; recommended derivation `salt = HMAC(merchant_secret, payment_id)` |

**Server rule.** The resource server computes the commitment itself and keeps the opening `(merchant_binding_pubkey, salt)`. It never places a merchant address, shielded or public, anywhere in the entry.

**Client rule.** A client selecting a confidential entry includes `extra.commitment` as a field of the SNIP-12 payment struct it signs. A client that does not implement the extension simply selects another entry; no other client behavior changes.

**Facilitator rule.** The facilitator emits `PaymentCommitted(commitment, amount)` on-chain at redemption and settles to the merchant whose registered binding pubkey opens the commitment. How settlement then reaches the merchant (sections 5 through 7) is deliberately outside the extension: the wire format is settlement-implementation-agnostic, which is what allows the same two fields to serve other networks and other confidential backends.

The extension text is published by Solvador at a stable URL and versioned there; a breaking change bumps the version, and entries produced under different versions are distinguishable by the publishing URL referenced in facilitator documentation.

## 5. Settlement flow

1. Buyer receives a 402 whose confidential entry names the policy account, signs a SNIP-12 authorization, and retries. The facilitator verifies off-chain and serves the resource. Buyer involvement ends here; buyers never interact with the pool, proofs, or registration.
2. Authorizations accumulate for the batch window. Redemption timing is configurable: immediate pull on receipt, or lazy redemption holding signed authorizations until batch close. Lazy redemption cuts the custody window to minutes at the cost of buyer balance risk (an authorization whose account was drained fails at batch close, the same risk class as any deferred-capture scheme); a hybrid redeems micropayments lazily and large payments immediately.
3. Batch close. The pipeline computes per-merchant totals for confidential-mode merchants and pre-flights each with `discoverRequirement(merchant, token)`, collecting missing channel or subchannel setups. Merchants still unregistered are excluded and flagged.
4. Redemption and approve. Buyer pulls (if lazy) and `approve(pool, batch_total)` execute from the policy account; the approve must be its own confirmed transaction because `apply_actions` cannot share a transaction with other calls.
5. Build and prove. With `provingBlockId = currentBlock - 10`, the pipeline builds one batch: explicit setup actions for missing channels, a single `deposit({ amount: batch_total })` with no recipient, one `transfer({ recipient, amount })` per merchant, and `surplusTo(policy_account)` for dust. The proving service executes the batch virtually and returns the proof together with the screening attestation, which FPI's cloud function produces and the prover's proof interceptor relays (see 11).
6. Submit. The policy account submits `apply_actions` with the proof (conditional proof-facts spread, `tip: 0n`), directly or through the AVNU paymaster. On confirmation, the batch total is publicly deposited and every merchant's note exists; notes mature and become spendable roughly 10 blocks (under a minute) later.
7. Merchants discover notes through their wallet or dashboard and hold, transfer privately, or exit. A single withdraw can pay any public address directly from the pool.

Failure handling: a reverted proven transaction moves nothing; the pipeline calls `invalidateProofNonceCache()` and rebuilds (the proving provider caches the pool nonce and stale caches loop on rejected proofs). A structurally valid deposit that reverts is checked against screening first. Oversized batches fall back to chunking (see 7).

## 6. Reference implementation

Interfaces and pseudocode in this section are normative for structure and checks; exact selectors, ABI encodings, and SDK signatures are pinned during development against the deployed pool version.

### 6.1 Settlement policy account (Cairo)

An OZ base account with one override. Storage holds the operator public key, the pool address, the settlement asset address, and a `paused` flag; pool and asset are set at deployment and changeable only through a timelocked admin path.

```cairo
fn __validate__(self: @ContractState, calls: Array<Call>) -> felt252 {
    self.assert_not_paused();
    self.assert_valid_operator_signature();   // standard STARK ECDSA over the tx hash
    for call in calls.span() {
        let ok =
            // (a) redemption: SNIP-9 outside execution on buyer accounts;
            //     only redeems intents the buyer signed, funds flow inward
            *call.selector == EXECUTE_FROM_OUTSIDE_V2_SELECTOR
            // (b) approve on the settlement asset, spender pinned to the pool
            || (*call.to == self.asset.read()
                && *call.selector == APPROVE_SELECTOR
                && *call.calldata.at(0) == self.pool.read().into())
            // (c) the proven settlement transaction itself
            || (*call.to == self.pool.read()
                && *call.selector == APPLY_ACTIONS_SELECTOR);
        assert(ok, errors::CALL_NOT_WHITELISTED);
    }
    starknet::VALIDATED
}
```

The whitelist reads only calldata and the account's own storage, which keeps it inside `__validate__` syscall restrictions. `__execute__` is stock apart from emitting `PaymentCommitted(commitment, amount)` on each redemption call, per the binding scheme in 4.3. The audit scope is this contract alone; the enclave settlement logic of 4.3 is reviewed as part of the pipeline, not as on-chain code.

### 6.2 Settlement pipeline (TypeScript)

Wiring, once at startup:

```typescript
const transfers = createPrivateTransfers({
  // Minimal account form: the factory accepts { address, signer } (PrivateTransfersUser).
  // Under 4.3 layer 2 the signer and viewing-key provider are backed by the settlement
  // enclave, which builds and gates every settlement; a KMS-backed signer is the
  // fallback where layer 2 is not yet deployed.
  account: { address: POLICY_ACCOUNT_ADDRESS, signer: settlementSigner },
  viewingKeyProvider: { getViewingKey: async () => settlementViewingKey() },   // bigint
  // Config form: the factory constructs ProvingServiceProofProvider and
  // IndexerDiscoveryProvider itself, avoiding the SDK's deep-import workaround.
  provingProvider: { url: PROVING_SERVICE_URL, chainId: CHAIN_ID },
  discoveryProvider: { url: INDEXER_URL },
  poolContractAddress: POOL_ADDRESS,
})
```

Per chunk, after redemption and a confirmed approve:

```typescript
const provingBlockId = (await provider.getBlockNumber()) - 10

const b = transfers.build({ registry })      // persisted PrivateRegistry from the last run
b.surplusTo(account.address)
for (const m of chunk.needsChannel) b.setup(m.address)
b.with(ASSET, (t) => {
  for (const m of chunk.needsSubchannel) t.setup(m.address)
  t.deposit({ amount: chunk.total })         // no recipient: enters the tx balance sheet
  for (const m of chunk.merchants) t.transfer({ recipient: m.address, amount: m.amount })
})

const { callAndProof, registry: next } = await b.execute({ provingBlockId })
const proofDetails = callAndProof.proof.proofFacts?.length
  ? { proofFacts: callAndProof.proof.proofFacts, proof: callAndProof.proof.data }
  : {}
const tx = await account.execute(callAndProof.call, { tip: 0n, ...proofDetails })
await provider.waitForTransaction(tx.transaction_hash)
persistRegistry(next)
```

### 6.3 Batch construction

Inputs are the confirmed confidential-mode payments of the closed window. The algorithm is deterministic so a crashed run rebuilds identically.

1. Group payments by merchant and sum to per-merchant amounts.
2. Drop merchants failing the `discoverRequirement` pre-flight at `Register`; flag them and carry their payments to the next batch.
3. Sort merchants by address and partition into chunks where `1 (deposit) + setups + transfers <= MAX_OPS_PER_TX`.
4. Set each chunk's deposit to the exact sum of its transfers, so no change note is created or reused across chunks and no maturity wait applies between them.
5. Execute chunks sequentially: redeem (if lazy), approve, refresh `provingBlockId`, build, prove, submit, confirm.

### 6.4 Settlement state machine

Per batch: `OPEN -> CLOSED -> REDEEMED -> APPROVED -> PROVING -> SUBMITTED -> CONFIRMED`, terminal failure state `FAILED` reachable from every step after `CLOSED`. Per payment: `verified -> collected -> settled | carried | refunded`. Transitions are journaled before the corresponding on-chain action so recovery replays from the journal, and `PROVING` retries always start with `invalidateProofNonceCache()` and a fresh screening attestation.

### 6.5 Configuration

| Key | Meaning | Initial value |
| --- | --- | --- |
| `POOL_ADDRESS` | Mainnet pool | from section 12, verified against the class hash pinned there |
| `PROVING_SERVICE_URL` | Prover endpoint (hosted or self-hosted) | from section 12 |
| `INDEXER_URL` | Discovery service (self-hosted) | own deployment |
| `SETTLEMENT_ASSET` | Settlement token | USDC |
| `MAX_OPS_PER_TX` | Chunk operation ceiling | 25, remeasured on mainnet |
| `BATCH_WINDOW` | Accumulation window | 1 h, jittered ±10 min |
| `EAGER_PULL_THRESHOLD` | Immediate redemption above this amount | tier-dependent |
| `BATCH_VALUE_CAP` | Circuit breaker per batch | ops-defined |

### 6.6 Error handling

| Symptom | Cause | Action |
| --- | --- | --- |
| `ScreeningRejected` | FPI declined the depositor | Halt pipeline, page operator; do not retry |
| `ScreeningUnavailable` | Screener outage | Backoff and retry; attestation is re-fetched per attempt |
| `SCREENING_EXPIRED` revert | >300 s between attestation and inclusion | Rebuild with fresh attestation, submit immediately |
| `Note not mature` | `provingBlockId` not backed off, or reused change | Use `currentBlock - 10`; check chunk deposit sizing |
| `INVALID_NONCE` on retry | Stale cached pool nonce | `invalidateProofNonceCache()` then rebuild |
| Revert on channel setup | Stale registry re-opened a channel | Refresh registry, rebuild without that setup |
| `CALL_NOT_WHITELISTED` | Pipeline built a non-whitelisted call | Bug; halt and alert, never widen the whitelist ad hoc |
| Redemption revert at batch close | Buyer balance drained | Mark payment `refunded`/failed, rebuild chunk without it |
| `-32005` service-busy / HTTP 503 | Transient prover overload or outage | SDK retries these with built-in backoff; pass `{ maxRetries: 0 }` to disable and let the pipeline's journaled retry own the schedule |

## 7. Operational parameters

Measured or protocol-fixed values, with sources.

| Parameter | Value | Source and consequence |
| --- | --- | --- |
| Operations per proven transaction | ~25 before out-of-gas | Reference repo e2e (`batch-operations.ts`, "max ~25 before OOG"). Budget = 1 deposit + 1 transfer per merchant + setups, so plan ~24 merchants per transaction with pre-opened channels; keep first-time channel setup in onboarding. Execution-resource limit, not proof size; expect increases with roadmap throughput, but 25 is today's planning constant. |
| Proving time | ~29 s (12-core / 46 GiB reference) | STRK20 docs. Machine-dependent; one proof per batch is the cost model. |
| Proof validity | 450 blocks from anchor | Pool parameter, confirmed in the reference config (`PROOF_VALIDITY_BLOCKS=450`). At current 2.7–4 s blocks, roughly 20–30 minutes between proof anchor and submission: prove and submit immediately, never prove ahead of time. |
| Note maturity | 10 blocks (≈ under a minute) | Pool rule. New notes spendable after maturity; makes chunk sequencing nearly free. |
| Screening attestation freshness | 300 s max age, 60 s future skew | Pool contract v2.0 (`DEPOSITOR_VALIDATION_MAX_AGE`), verified on-chain over `{depositor, issued_at}`. Obtain attestation immediately before submission and refresh on any retry. |
| Starknet block time | ~2.7–4 s | Post-Grinta mainnet. All block-denominated limits above are minutes-scale. |
| Batch window | Facilitator's choice | No protocol constraint. Longer windows amortize proof cost and reduce public deposit fingerprints; under lazy redemption they do not extend the custody window. |

Chunking: a batch exceeding the operation ceiling splits into multiple proven transactions (100 merchants = 5 chunks, roughly 3–4 minutes end to end), each with its own approve-then-prove sequence. Size each chunk's deposit exactly so no change note is reused across chunks; if change is reused, wait out note maturity between chunks.

Self-hosting: the prover stack is published as pinned container images — transaction prover, proof interceptor, and discovery service at `PRIVACY-0.14.3-RC.2` on GHCR, with `eqlabs/pathfinder:v0.22.7` as the pinned node — so the self-hosted route in 3.2 is a deployment exercise, not a build-from-source project. Self-hosting does not remove the FPI dependency: the proof interceptor still calls FPI's cloud function for screening (see 11 and section 12, item 1).

## 8. Implementation notes

Failure modes documented by the SDK, collected here because each silently costs real debugging time:

- The viewing key must be a bigint in `[1, MAX_VIEWING_KEY]`; a hex string compiles and silently derives wrong channel keys, making incoming notes undiscoverable. Enforce the type at the KMS boundary.
- Always pass `provingBlockId = currentBlock - 10`, re-fetched after every confirmed transaction in a sequence; this guarantees note maturity at the proof base and buffers reorgs.
- Omit `proofFacts` and `proof` keys entirely when proof facts are empty (empty arrays serialize an invalid v3 transaction); `tip: 0n` is mandatory.
- Prefer explicit pre-flight (`discoverRequirement` plus explicit `setup()` actions) over `autoSetup` for batches: `autoSetup` decides from the local registry and stale data re-opens existing channels, which reverts.
- Persist the `PrivateRegistry` returned by every `execute()` and feed it into the next build with `autoDiscover: { notes: "missing" }`; cursors are provider-specific and must not cross providers.
- Prefer explicit `.inputs(...)` note selection over `autoSelectNotes` for deterministic reconciliation.
- Screening failures surface as typed errors (`ScreeningRejected`, `ScreeningUnavailable`) from the proving flow; treat them as distinct operational alerts, not generic proving failures.
- Distribution: `@starkware-libs/starknet-privacy-sdk` (currently `0.14.3-rc.5`) is published to GitHub Packages (`npm.pkg.github.com`), not the public npm registry; the build needs a scoped `.npmrc` and a GitHub token, including in CI.
- The proving provider accepts `nodeUrl` only together with `poolAddress` (explicit throw otherwise); the config form in 6.2 sidesteps this by pinning both.
- Proving and discovery requests can be wrapped in Oblivious HTTP via `ohttp: true | { relayUrl, publicKeyConfig }`. If enabled, pin `publicKeyConfig`: fetching `/ohttp-keys` at runtime is trust-on-first-use. See 11 for why OHTTP is not the answer to prover-side confidentiality here.

## 9. Merchant onboarding

Registration is a hard prerequisite and self-service only: the merchant publishes their own viewing key, through their STRK20 wallet or a guided dashboard flow using the SDK's `autoRegister` on their first action. Onboarding shows a registration step with status polling; unregistered merchants cannot appear in confidential batches. Onboarding also collects the merchant's signed routing statement binding their `merchant_binding_pubkey` to their shielded address, which the settlement enclave verifies before every batch (4.3, layer 2). Registration also creates the auditor-escrowed viewing-key copy (see 11), which merchant-facing documentation should state plainly.

Key custody messaging: the facilitator never sees merchant spending or viewing keys; losing the viewing key means losing access to unspent notes; merchants should treat the pool as a settlement inbox, not cold storage.

Channel setup for a merchant's first settlement (channel plus token subchannel) is performed once at onboarding rather than inside settlement batches, preserving batch capacity.

## 10. Security and custody analysis

There are two custody surfaces and they behave very differently.

**In-pool: none.** The batch deposit is consumed by merchant transfers within the same proven transaction; at no point does a facilitator-owned note hold merchant funds. This is enforced by the pool's balance invariant, not by facilitator policy, and belongs in the audit scope and any regulatory description of the system.

**Pre-pool: a bounded public window.** Between redemption and settlement confirmation, funds sit publicly in the policy account. Three mitigations layer:

1. The policy account's `__validate__` whitelist makes the pool the only possible destination, converting the window from a trust claim into a code-level guarantee that holds under full operator-key compromise.
2. Lazy redemption bounds the window to redemption plus approve plus proving (~29 s) plus confirmation, a few minutes regardless of how long the batch window is.
3. Operational guards: per-batch value caps and a circuit breaker halting the pipeline on anomalies.

**Prover: availability and confidentiality trust, never safety.** The proof invocation the SDK sends to the prover is a fully signed v3 invoke transaction — signing happens before the request leaves the pipeline, and the proof's virtual execution validates that signature. A malicious prover therefore cannot redirect recipients, alter amounts, or forge settlements; it can at worst observe, delay, or refuse service. What it observes, and the mitigation, are covered in 11.

Residual risk: an attacker holding both the operator key and the viewing key could redirect in-pool transfer recipients inside a new proof, which the policy account cannot inspect (the actions are opaque to `__validate__`). Under layer 2 of 4.3 both keys live inside the settlement enclave and the enclave refuses to sign transfers that deviate from merchant-signed routes, so this scenario reduces to enclave compromise; value caps remain as defense in depth. A compromised auditor key would break confidentiality but never custody, since viewing keys cannot spend.

The pool itself is outside the facilitator's audit scope: it is formally verified (the reference repo carries the Lean formalization in `lean/`) and independently audited (reports in `docs/audit/`), and the facilitator's on-chain surface is limited to the policy account.

## 11. Privacy and compliance

**Hidden:** which merchant received a settlement, per-merchant amounts, payer-merchant links, merchant balances and in-pool activity, and which notes fund any later withdrawal.

**Public, by protocol design:** the policy account's deposits (depositor, token, batch total, timing); merchant withdrawals (recipient, token, amount); registration events; nullifiers (unlinkable without a viewing key). Two behavioral consequences: jitter batch close times, since a fixed cadence is a fingerprint; and advise merchants to exit with partial, round amounts on irregular schedules, heed the SDK's `USER_LINKAGE` warnings, and avoid opening channels and withdrawing in tight succession.

**Prover-side exposure.** The prover virtually executes the batch and therefore sees every transfer recipient and amount — the full merchant payout list — in the clear. The SDK's Oblivious HTTP support (RFC 9458, enforced in the SDK's own mainnet profile) does not change this: OHTTP hides the request's sender from the gateway, not its content, and the sender is already public here since the policy account is the visible depositor. OHTTP is a wallet-grade mitigation; for a facilitator, the only way to keep the payout list from a third party is the self-hosted prover route (see 7). Until the prover is self-hosted, the trust extended to it is availability and confidentiality only — never safety (see 10).

**Compliance.** Two protocol mechanisms, both operated by parties independent of the facilitator. Deposit screening: the attestation is produced by FPI's cloud function, relayed into the transaction by the prover's proof interceptor as `additional_data.signature = { issued_at, sig_r, sig_s }`, and verified on-chain against the proven deposit's `from_addr`; the facilitator's policy account is the single screened depositor for all merchant volume. Selective disclosure: at registration every participant's private viewing key is encrypted to an auditor key set by governance (threshold-capable, held by FPI in a dual-enclave TEE); under lawful process the auditor can decrypt one user's history without exposing anyone else, and cannot spend. For regulated merchants this is a feature: provable auditability without public exposure.

## 12. Open items

Resolved by research and reflected above: atomicity model, capacity ceiling, all timing parameters, screening mechanics, freshness, and wire format (attestation from FPI's cloud function, relayed by the proof interceptor, verified against `from_addr`), the prover trust model (the invocation is signed before proving, so a malicious prover cannot redirect or forge — see 10), USDC availability (live June 25, 2026), wallet support (Ready X, Xverse live; Xverse Wallet API rolling out), paymaster compatibility (AVNU, native pool support with sponsored-private mode), discovery and prover self-hosting (pinned images, see 7), and custom-account compatibility in principle (docs: smart accounts work out of the box; the repo tests a custom secp256k1 account). Also noted for later: in-pool DeFi anonymizers (Ekubo swap, Vesu lending) ship with published class hashes in the reference repo, a path to private swap and lending settlement beyond plain payouts.

Remaining, for direct confirmation with StarkWare:

1. **FPI access for a facilitator-scale depositor**: how a self-run proof interceptor deployment is granted access to FPI's cloud function — credentials, rate limits, attestation latency — plus onboarding and policy for a single account depositing aggregated merchant volume at hourly cadence. (The relay path is confirmed in code: the interceptor calls the cloud function even when self-hosted.)
2. **Hosted proving service production terms**: endpoint, SLA, throughput, pricing — including whether a hosted tier exists at all. Confirmed non-public: the SDK embeds no hosted endpoint (`provingProvider.url` is mandatory), and StarkWare's own demo mainnet config ships `TODO_MAINNET_PROVER_URL`. The self-hosting path is already concrete (section 7); this item decides whether it is the only path.
3. **Mainnet pool address and upgrade communication**: the canonical mainnet deployment address (also unpublished — the demo mainnet config ships `TODO_MAINNET_POOL_ADDRESS`), version stability, and how breaking upgrades reach integrators. Any address received is verified against the pool class hash `0x52107fadffab71bdcbb6b2ccb68ba3e1b5558d94036538053e159d3076ad633` (`PRIVACY-0.14.3-RC.0`) before deployment proceeds.
4. **Mainnet operation ceiling**: confirm the ~25-operation limit against current mainnet parameters and its trajectory with roadmap throughput increases.

## 13. Rollout

1. Resolve section 12 with StarkWare, above all FPI arrangements.
2. Mainnet spike with small real amounts: policy account deployment and registration against the mainnet pool (address from section 12), a single-merchant settlement end to end, then batch ceiling measurement.
3. Pipeline hardening: registry persistence, nonce-cache invalidation, chunking, screening-error alerting, and reconciliation between the facilitator ledger and pool events.
4. Policy account audit (small, self-contained scope), and enclave settlement logic review with published attestation measurements.
5. Merchant onboarding with self-service registration and channel setup.
6. Pilot behind confidential-mode opt-in with one or two merchants; then publish the confidential settlement extension as a Solvador-authored specification at a stable URL, versioned independently of any upstream process.