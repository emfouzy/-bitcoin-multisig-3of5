# Bitcoin Multisignature 3-of-5 — Regtest

Implementation of Bitcoin Multisig 3-of-5 using Bitcoin Core 27.0
on Regtest network via Google Colab.

📚 Course: B221 Digital Currency Programming — BlockU (blocku.tech)
🏆 Grade: A — 93/100

## What this project covers
- Bitcoin Core 27.0 setup on Google Colab (Ubuntu)
- Generate 5 director keypairs (private key / public key / address)
- Create P2SH Multisig 3-of-5 address from redeemScript
- Fund multisig address & mine 101 blocks for coinbase maturity
- Build raw transaction & staged signing (Direksi 1 → 3 → 5)
- Broadcast to Regtest blockchain & verify final balance
- Proof that 2-of-5 signatures are rejected by the network

## Tech used
Bitcoin Core 27.0 · Python · Google Colab · Regtest · P2SH · Multisignature · BDB Legacy Wallet

## Key concepts
- P2SH redeemScript mechanism & OP_CHECKMULTISIG
- UTXO management & coinbase maturity (101 blocks)
- Staged signing with chained hex outputs
- Script execution layer vs mempool/UTXO layer errors
- Real-world use cases: corporate treasury, escrow with arbiter

## Files
- `Bitcoin_Multisignature_Emfauzy.ipynb` — Google Colab notebook
- `Laporan_Bitcoin_Multisig_3of5_Emfauzy.pdf` — Full project report

## Run on Google Colab
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1NAZY34-sRt_QoqKLkIYB3BryQ5gn8zfq?usp=sharing)
