# Agent Payments Lab

Five projects about one question: **what is an AI agent actually allowed to
spend?**

An agent can hold a key, sign a payment, and still be wrong. A signature proves
who authorized a body. It does not prove the body fits a budget, names the
right recipient, or expires before the mandate does. This lab builds the
missing layer in five steps, from a naive wallet to a working gate.

## The ladder

| # | Project | Question it answers | What is in it |
|---|---|---|---|
| 1 | [agent-wallet-101](https://github.com/shripad-jyothinath/agent-wallet-101) | What does a static spending policy miss? | A wallet with an allow-list, a per-transaction cap, and a daily cap, plus attack notes |
| 2 | [x402-replay-lab](https://github.com/shripad-jyothinath/x402-replay-lab) | Why does a signed payment need a nonce and an expiry? | x402 challenge and signing, a legacy gate and a bound gate side by side, replay and free-riding demos |
| 3 | [mandate-spec](https://github.com/shripad-jyothinath/mandate-spec) | How do you describe authority? | Ed25519-signed mandates, JSON Schema, a semantic validator, narrowing delegation, a CLI |
| 4 | [authority-closure](https://github.com/shripad-jyothinath/authority-closure) | What does a payment object actually authorize? | Effect closure for EIP-3009, Permit2, ERC-20 approvals, and x402, with a 12-case corpus |
| 5 | [mandate-firewall](https://github.com/shripad-jyothinath/mandate-firewall) | How do you enforce it before signing? | A FastAPI gate with a session ledger, signed receipts, a dashboard, and ten attack scenarios |

Projects 1 and 2 are learning builds: small, explicit, and written to expose
the failure. Projects 3 to 5 are the professional layer: versioned releases,
schemas, CI, tests, and docs.

## Start here

The capstone is the fastest way to see the whole idea:

```bash
git clone https://github.com/shripad-jyothinath/mandate-firewall
cd mandate-firewall
python -m venv .venv
. .venv/bin/activate
pip install -e ".[dev]"
mandate-firewall demo
mandate-firewall serve   # dashboard on 127.0.0.1:8403
```

If you want the argument rather than the demo:

1. [authority-closure/docs/closure.md](https://github.com/shripad-jyothinath/authority-closure/blob/main/docs/closure.md)
   defines what an effect is and why Permit2 has no bound destination.
2. [mandate-firewall/docs/threat-model.md](https://github.com/shripad-jyothinath/mandate-firewall/blob/main/docs/threat-model.md)
   lists what the gate stops and what it does not.
3. [mandate-firewall/docs/architecture.md](https://github.com/shripad-jyothinath/mandate-firewall/blob/main/docs/architecture.md)
   walks the decision path and the deployment gaps.

## Why this shape

The December 2026 SoK on agent-to-agent payments
([arXiv:2604.03733](https://arxiv.org/abs/2604.03733)) looked at six protocol
combinations and found that only **4 of 29 payment facts were bound** across
them. The rest were unsigned, unverified, or assumed. The x402 free-riding
paper ([arXiv:2605.30998](https://arxiv.org/abs/2605.30998)) shows the same
problem at the envelope level: the resource a client thinks it is paying for
and the authorization that moves the money can disagree.

Most agent-payment code checks a signature and stops. These projects ask the
next question: given a valid signature, what can the object do, and is that
inside the mandate?

## What each layer adds

```
agent-wallet-101      limits in one process
x402-replay-lab       nonce and expiry in the payment
mandate-spec          a signed, delegable description of authority
authority-closure     the effects a payment object permits
mandate-firewall      the state and the decision that ties them together
```

The first four are libraries or labs. The fifth is the composition. Each repo
stands alone; the capstone depends on tagged releases of 3 and 4.

## Stack

Python 3.10+, Ed25519 via `cryptography`, FastAPI for the gate, JSON Schema for
the mandate format, pytest and GitHub Actions throughout. No Docker, no chain
node, no external services.

## References

- SoK: agent-to-agent payments, [arXiv:2604.03733](https://arxiv.org/abs/2604.03733)
- Free-riding in x402, [arXiv:2605.30998](https://arxiv.org/abs/2605.30998)
- Five attacks on x402, [arXiv:2605.11781](https://arxiv.org/abs/2605.11781)
- Agents on blockchains: a survey, [arXiv:2601.04583](https://arxiv.org/abs/2601.04583)
- EIP-3009, `transferWithAuthorization`
- Permit2, Uniswap Labs

## License

MIT. See [LICENSE](LICENSE).
