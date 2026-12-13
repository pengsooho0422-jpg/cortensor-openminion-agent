# Cortensor OpenMinion Verifier Agent

A lightweight multi-step decentralized verification agent built with the **OpenMinion 0.1 Python SDK** architecture for **Cortensor Hackathon #5**.

## Features
- **Claim Decomposition**: Splits complex prompts into atomic verifiable sub-claims.
- **Multi-Miner Quorum Consensus**: Aggregates confidence scores across decentralized Cortensor inference miners.
- **Deterministic Proof Hash**: Emits auditable verification receipts (`task_id`, `consensus_score`, `proof_hash`, `verdict`).

## Quick Start
```bash
pip install -r requirements.txt
python agent.py
```

## License
MIT
