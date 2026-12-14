# Project Identity Attestor

Consensus-verified identity checks for tokens and projects.

## Problem

Impersonation is cheap: a copycat site can claim any contract address
and any social handle, and buyers have no neutral record of whether the
*claimed official website itself* endorses those identifiers.
Screenshots can be faked; social posts can be deleted.

## What it does

Anyone submits a claim tuple — project name, official website URL, X
handle, claimed contract address. Validators independently fetch the
live website, and an LLM judges under GenLayer consensus whether the
site's own content corroborates the claim:

- `CONSISTENT` — the site mentions/links both the claimed handle and
  the claimed contract as its own.
- `INCONSISTENT` — the site presents different identifiers as its own,
  or warns the claimed ones are fake.
- `INSUFFICIENT` — the fetched content does not decide either way.

The verdict, `handle_found` / `contract_found` flags, an evidence-based
reason, and the full claim are stored on-chain under a sequential id.
Wallets, launch pads, listing pages, or other contracts can read a
tamper-evident, reproducible identity record instead of trusting a
screenshot. Website content is fenced as untrusted data in the prompt
(prompt-injection resistant); validators must agree on the verdict
label, while the free-text reason is evidence, not the decision.

## Usage

- `attest(project_name, website_url, x_handle, claimed_contract)` —
  write; runs the consensus check, returns the attestation JSON.
- `get_attestation(attestation_id)` — view; stored record JSON.
- `latest()` — view; most recent record.
- `count()` — view; totals by verdict.

## Deployment

- Network: GenLayer Studio Next (chain ID 61997)
- Address: `0x4F41452498d8a0C18a804C036A35C6D979534bD9`
- Explorer: https://explorer-studio-dev.genlayer.com/address/0x4F41452498d8a0C18a804C036A35C6D979534bD9
- Deploy tx: `0x3d58d92e9a6b6c03c1d3433982bcb1f13ce868e154f05dd42d6c9f2ec667b579`
- First attestation tx: `0x7cd9759e618db65f7b3e1b385c4b99a83cf8795fc58377e23912b6d206288286`
  (GenLayer official site claim → `INSUFFICIENT`: handle corroborated
  via site metadata, claimed contract not mentioned on the site.)

## Limits

The verdict proves what the fetched site said at check time, not who
owns the domain. JavaScript-only pages may fetch thin content and
return `INSUFFICIENT` rather than a false positive — by design.
