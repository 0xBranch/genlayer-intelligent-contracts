# GenLayer Intelligent Contracts

Two original, independently reusable Intelligent Contracts that turn
subjective trust decisions into consensus-verified on-chain records.
Both fetch live web content inside the non-deterministic block, fence
that content as untrusted data against prompt injection, and require
validators to agree on a closed verdict label before anything is stored.

| Contract | Problem it solves | Deployment (Studio Next, chain 61997) |
| --- | --- | --- |
| [Project Identity Attestor](project-identity-attestor/) | Token/project impersonation: does a claimed official website itself corroborate the claimed X handle and contract address? | `0x4F41452498d8a0C18a804C036A35C6D979534bD9` |
| [Milestone Acceptance Judge](milestone-acceptance-judge/) | Freelance/grant acceptance: does the delivered content meet criteria frozen on-chain before delivery? | `0xb532d526fFbceB6a17Bf7bdEeF66126E7AE3515f` |

Explorer: https://explorer-studio-dev.genlayer.com/address/0x4F41452498d8a0C18a804C036A35C6D979534bD9
and https://explorer-studio-dev.genlayer.com/address/0xb532d526fFbceB6a17Bf7bdEeF66126E7AE3515f

Each folder contains the full contract source (`contract.py`, pinned
GenVM runner) and a README with usage, verdict semantics, and limits.
Deployment and verification transaction hashes are in
[`deployments.json`](deployments.json).

Note: Studio Next is a hosted test environment; state there is not
permanent. The contracts are network-agnostic and can be redeployed
from source to Studionet or Bradbury unchanged.
