# Pyraxis Protocol

**Cross-chain Atomic Settlement Infrastructure on Stacks**

Pyraxis is a trustless, non-custodial settlement layer for executing atomic swaps
across heterogeneous blockchain networks. Built on Stacks, it leverages
hash-time-locked settlements to guarantee either full execution or complete
reversion — no intermediaries, no custody risk, no partial states.

---

## How It Works

Pyraxis uses a cipher-lock/key mechanism to coordinate cross-chain transfers:

1. **Initiator** forges a settlement, locking funds in escrow with a `cipher-lock`
   (SHA-256 hash of a secret key) and a `dissolution-window` (block expiry).
2. **Recipient** on the target chain creates a mirrored settlement using the same `cipher-lock`.
3. **Recipient** resolves the settlement by revealing the `cipher-key`, claiming funds
   and simultaneously exposing the key on-chain.
4. **Initiator** uses the now-public `cipher-key` to claim their funds on the target chain.
5. If either party abandons the swap, both sides **reclaim** their funds once the
   dissolution window passes.

---

## Core Functions

| Function | Description |
|---|---|
| `forge-settlement` | Lock funds and open a new cross-chain settlement |
| `resolve-settlement` | Claim funds by revealing the valid cipher key |
| `reclaim-settlement` | Recover funds after the dissolution window expires |
| `anchor-funds` | Deposit tokens into your Pyraxis ledger |
| `release-funds` | Withdraw tokens from your Pyraxis ledger |

---

## Admin Functions (Sovereign)

| Function | Description |
|---|---|
| `register-asset` | Whitelist a SIP-010 token for use in settlements |
| `set-settlement-toll` | Update the protocol fee (basis points, max 1000 = 10%) |
| `appoint-toll-arbiter` | Designate the address that receives settlement tolls |

---

## Settlement States
```
FORGED ──► RESOLVED   (cipher-key revealed, recipient claims)
  │
  └───────► RECLAIMED  (dissolution window passed, initiator recovers)
```

---

## Security Properties

- **Atomicity** — Both legs complete or neither does; no partial execution.
- **Non-custodial** — Funds are locked in contract escrow, never held by a third party.
- **Trustless** — Cipher-lock cryptography enforces resolution without relying on counterparty honesty.
- **Time-bounded** — Every settlement has a hard `dissolution-block`; stale settlements are always recoverable.
- **Permissioned assets** — Only sovereign-registered SIP-010 tokens can be used, preventing malicious token injection.

---

## Fee Structure

Tolls are assessed at forge time and routed directly to the `toll-arbiter`. Default
toll is **25 bps (0.25%)**. Sovereign can adjust up to a hard ceiling of **1000 bps (10%)**.

---

## Development
```bash
clarinet check pyraxis.clar   # syntax check
clarinet test                  # run tests
clarinet deploy --testnet      # deploy to testnet
```