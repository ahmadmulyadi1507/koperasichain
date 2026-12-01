# KoperasiChain

Member-owned savings and loan cooperatives (koperasi simpan pinjam) on the Canton Network, built in Daml.

## The problem

In Indonesia, millions of people save and borrow through cooperatives (koperasi simpan pinjam, KSP). But most small cooperatives still run on paper ledgers and spreadsheets: records disagree, members cannot verify their own balances, and lending decisions depend on whoever holds the book.

## What we're building

KoperasiChain encodes a cooperative's rules as Daml contracts:

- Membership
- Savings: simpanan pokok (principal), simpanan wajib (mandatory), simpanan sukarela (voluntary)
- Loan origination with fixed terms
- Repayment schedules and late penalties
- Annual profit-sharing (SHU — Sisa Hasil Usaha)

Every member sees one synchronized, tamper-evident record of their own position. Canton's privacy model keeps each member's balances visible only to that member and the cooperative's officers — not to other members.

## Why Canton

Cooperatives are multi-party agreements where privacy and a single shared truth matter more than public transparency. On a public chain, every member's savings and loans would be visible to everyone. On a private database, the record is whatever the bookkeeper says it is. Canton gives both: synchronized settlement and counterparty-specific privacy, with the cooperative's bylaws (AD/ART) as executable Daml rules.

## Alpend stack

- **ONE** (Alpend's programmable dollar asset) as the settlement asset for contributions, loan disbursements, and repayments.
- **Alpend credit engine and money market** as the liquidity layer: when a cooperative's loan demand exceeds member deposits, it can draw from Alpend lending pools against its on-chain loan book.
- Repayment history recorded on Canton becomes portable, privacy-preserving credit history that a member can carry to another cooperative.

## Status

Early research / pre-prototype. Applying for the Palladium Labs Genesis Fund (Seed tier) — see https://palladiumlabs.org/grant/

## Roadmap (Seed scope, about 4-6 months)

1. Learn Daml; model the core contracts (membership, savings, loan lifecycle, SHU distribution) with tests in the Daml sandbox.
2. Minimal working prototype on Canton testnet with a simple web interface in Indonesian.
3. Pilot with a small test group (10-20 simulated members) to validate the loan lifecycle end to end.
4. Documentation in Indonesian and English, plus a public demo, so any registered cooperative can reuse the protocol.

## Important note

KoperasiChain is infrastructure — a protocol any registered cooperative can use. It is not itself a lending business. Operating a savings and loan cooperative in Indonesia requires a legal cooperative entity (badan hukum) and OJK supervision; that is outside the scope of this project.

## Ringkasan (Bahasa Indonesia)

KoperasiChain adalah protokol terbuka untuk koperasi simpan pinjam di jaringan Canton, dibangun dengan Daml. Aturan koperasi — keanggotaan, simpanan pokok/wajib/sukarela, pinjaman, cicilan, denda, dan bagi hasil (SHU) — ditulis sebagai kontrak yang tidak bisa diubah diam-diam. Setiap anggota melihat satu catatan yang sama tentang posisinya sendiri, tapi saldo masing-masing tetap privat.

## License

To be decided.

---
