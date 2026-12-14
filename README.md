# ClaimAttestRegistry — App

![ClaimAttestRegistry logo](logo.png)

**Live demo:** https://mdashikbabus159-sudo.github.io/claim-attest-registry-app/

Bonded claim attestation: stake GEN on a factual claim, challengers counter-bond, GenLayer validators fetch both evidence pages and judge by consensus.

This repository is the **web app / demo** for ClaimAttestRegistry. The Intelligent Contract source, tests and live-test script live in the contract repository:
https://github.com/mdashikbabus159-sudo/genlayer-claim-attest-registry

## Product

ClaimAttestRegistry is a GenLayer app for bonded factual attestations:

1. Anyone registers a claim with a public evidence URL and a GEN bond (`register_claim`).
2. Anyone else challenges with counter-evidence and a matching bond (`challenge_claim`).
3. Validators fetch both evidence pages and an LLM jury decides **SUPPORTED**, **REFUTED** or **INCONCLUSIVE**, agreeing only on the verdict label under consensus, rationale stored on-chain (`resolve_claim`).
4. The loser may appeal once with an extra bond for a fresh jury; winner takes the bonds, inconclusive refunds each side, unchallenged claims expire into **ATTESTED** attestations with bond returned.
5. Per-address reputation counters track claim outcomes. Claim text and fetched pages are untrusted data: prompt-injection guard, https validation, length caps, strict verdict labels validated in-contract.

## How to use the demo

Open the live demo and walk the lifecycle simulator:

1. **Register claim + bond** — review claim, evidence URL and bond.
2. **Challenge + bond** — post the matching counter-bond, or use *Expire unchallenged* to see the ATTESTED path.
3. **Run AI jury** — pick a simulated verdict and run the jury.
4. **Appeal (loser)** — appeal for a fresh jury and FINAL settlement.

The header reads live Studionet block height from Studio RPC when reachable.

## On-chain deployment

- Contract (Studionet, chain 61999): [`0x7890BA8E8f3a77bBCA8B80fAdCbD89130f672ff3`](https://explorer-studio.genlayer.com/address/0x7890BA8E8f3a77bBCA8B80fAdCbD89130f672ff3)
- Deploy tx: https://explorer-studio.genlayer.com/tx/0xad7c23783b6a4ff4f7c571b429c16896b1350dd2227c7e5ae8a49460ed055907
- Live-tested jury verdict SUPPORTED: https://explorer-studio.genlayer.com/tx/0x1b545a54deb4fd3a28e19ca649ee8ca1c12afec3a7e87a9b9fa1948561dac85d
- Appeal upheld → FINAL settlement: https://explorer-studio.genlayer.com/tx/0x05f49e8721117be1c05509941f7a342fa2277bb82754973777c47c86c216eff5
- Contract repo: https://github.com/mdashikbabus159-sudo/genlayer-claim-attest-registry

## Run locally

Static site, no build step:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## License

MIT
