# Solana Foundation grant rejection postmortem

## Executive summary

The Solana Foundation declined the grant application because the need addressed
by the project was already covered by other tools in the Solana ecosystem.
They suggested Colosseum and Superteam as potentially better funding paths.

This is not evidence that autonomous-agent payment risks do not exist. It is
evidence that our proposed solution was not sufficiently differentiated for a
Solana public-goods grant.

## What we got right

- Autonomous payments create real concerns around limits, approvals, evidence,
  and reconciliation.
- Fail-closed decisions, idempotency, atomic budgets, immutable policy versions,
  and audit evidence are technically valuable primitives.
- The project demonstrated strong Rust, PostgreSQL, SDK, Docker, observability,
  devnet, and reliability engineering.
- A working open-source artifact is useful for portfolio and technical proof.

## What we got wrong

### 1. We confused pain with whitespace

We found a real problem and treated it as an unresolved market gap. Existing
wallet policy systems, vaults, spending-limit products, agent guardrails,
facilitators, and transaction-observability products already address parts of
the same workflow.

### 2. We under-scoped competitor discovery

The initial analysis focused on whether the problem existed, but did not first
map:

- wallet-level enforcement;
- vault and multisig spending limits;
- facilitator controls;
- on-chain agent allowances;
- transaction observability;
- x402 endpoint reliability and delivery tooling;
- open-source policy engines;
- grant-funded ecosystem projects.

### 3. We overestimated the value of an advisory API

The non-custodial API can be bypassed by an agent that does not call it. The
decision token only becomes an enforcement mechanism when a signer, wallet,
facilitator, merchant, or on-chain program verifies it. Therefore the product
could not honestly claim to prevent a compromised agent from spending.

### 4. We applied for public-goods funding too early

The application described architecture and features before demonstrating an
ecosystem-specific gap, external users, or a distribution path that existing
tools could not provide.

## Product-specific conclusions

### Landfall

Landfall remains a useful developer-tool and portfolio product. Its focused
question is: “Why did this Solana transaction land or fail?” It should stay
narrow rather than becoming a general payments platform.

### x402 Agent Governance

The current API is a useful reference implementation and integration layer, but
not a differentiated standalone Solana grant product. Do not add more policy
features until a specific underserved buyer and enforcement boundary are
validated.

### x402 Delivery Verification

This is the strongest candidate for a new grant hypothesis, but it is not yet
validated. The proposed gap is narrower: proving that a paid endpoint delivered
the resource it promised, rather than merely proving that payment settled or
that the endpoint was online.

### Stablecoin reconciliation

This may be commercially valuable, but it is primarily an enterprise treasury
and accounting product. It should be validated with paying businesses rather
than positioned first as a Solana public good.

## Revised validation process

Before writing another grant application:

1. Build a competitor matrix before designing the solution.
2. Interview 15–20 potential users and at least five competing/integrating
   ecosystem teams.
3. Identify a workflow that existing tools cannot perform or cannot perform
   without a costly integration.
4. Run a technical compatibility spike for the proposed enforcement boundary.
5. Obtain at least three pilot commitments.
6. Measure a concrete outcome: prevented loss, reduced investigation time,
   reduced reconciliation work, or increased successful delivery.
7. Submit only after the gap and distribution path are evidenced.

## New go/no-go gates

### Delivery verification

Proceed only if:

- endpoint providers confirm the delivery-verification pain;
- the verifier can work without bespoke integration for every merchant;
- deterministic checks catch real failures;
- verification cost is small relative to payment value;
- receipts are independently verifiable;
- the product is distinct from uptime monitoring, escrow, refunds, and
  transaction explorers.

### Governance vault

Do not proceed to production development until:

- CPI payments work with public x402 facilitators;
- merchants accept those transactions without custom integration;
- interviews show why existing vaults and spending limits are insufficient;
- the security-audit budget and upgrade model are credible.

## Revised decision

Pause grant applications for the current governance product. Keep the code as a
portfolio/reference implementation. Validate x402 Delivery Verification as a
new hypothesis, while keeping Landfall focused on transaction observability.

The next grant application should be based on measured differentiation, not on
the existence of a technically interesting problem.
