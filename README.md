# Zazuchain
Tokenized Milestone Escrow (RWA Demo)  Proof-of-Concept showcasing how real-world infrastructure projects can be financed on-chain using tokenized SPVs (Special Purpose Vehicles), escrow, and milestone-based payouts. ⚠️ Disclaimer: This repository is for demo and educational purposes only. It does not represent a live investment product 


Tokenized Milestone Escrow (RWA Demo)

Proof-of-Concept showcasing how real-world infrastructure projects can be financed on-chain using tokenized SPVs (Special Purpose Vehicles), escrow, and milestone-based payouts.
⚠️ Disclaimer: This repository is for demo and educational purposes only. It does not represent a live investment product or securities offering.

🚨 Problem

Small and mid-sized contractors who win government tenders often struggle to raise capital. They borrow at predatory rates (24–36% annualized) just to mobilize funds for execution. Payments from government agencies are delayed, creating a liquidity trap.

💡 Solution

This demo turns each project into a tokenized SPV:

Investors subscribe using stablecoins (USDC on testnet).

Funds are held in an on-chain escrow.

Capital is released only when milestones are verified.

When the government pays, smart contracts distribute proceeds automatically to investors pro-rata.

✨ Features

ERC-1155 Project Shares — each project issues distinct investor tokens.

Milestone Gating — funds unlock only when milestones are marked complete.

Automated Payouts — government receivables distributed to investors pro-rata.

Admin Panel (Demo Mode) — simulate milestone verification and government payouts.

Investor Dashboard — view raised funds, project progress, claimable USDC.

Testnet Deployment — runs on Sepolia with mock USDC.

🛠️ Tech Stack

Smart Contracts: Solidity, OpenZeppelin (ERC-1155, ERC-20, Ownable)

Framework: Foundry / Hardhat (tests + deployment)

Frontend: Next.js 14, TailwindCSS, wagmi + RainbowKit

Database/Storage (optional): Supabase for project docs & mock KYC

Deployment: Vercel (frontend), Sepolia testnet (contracts)

🧩 Demo Flow

Contractor creates a project → sets target, milestones, and profit split.

Investors subscribe → receive ERC-1155 project shares.

Admin (oracle in demo) releases milestones → escrow disburses capital.

Government payout simulated → smart contract distributes returns.

Investors claim USDC → balances update.

📊 Roadmap

✅ Proof-of-Concept demo (testnet, single project).

🔲 Multi-project support with on-chain registry.

🔲 Third-party oracles / auditors for milestone verification.

🔲 Secondary marketplace for project share liquidity.

🔲 KYC/AML integration for compliant pilots.
