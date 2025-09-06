# Foundry UUPS Upgradeable Contracts

Part of **Lesson 13: Foundry Upgradable Contracts** in the Cyfrin Foundry Solidity curriculum. This project demonstrates how to build, test, and deploy **UUPS (Universal Upgradeable Proxy Standard)** upgradeable smart contracts using Foundry tools.

---

##  Features

- Learn how to set up and deploy **upgradeable contracts** with the UUPS proxy pattern.
- Understand upgradeability concepts like **`delegatecall`**, **EIP-1967 storage**, and proxy implementation.
- Hands-on with **deploying**, **upgrading**, **testing**, and **estimating gas** in upgradeable workflows.

---

##  Tech Stack

- **Solidity** — Smart contract language.  
- **Foundry** (`forge`, `cast`, `anvil`) — Development, testing, and deployment toolkit.  
- **OpenZeppelin UUPS patterns** — Proxy logic, upgrade safety (optionally via OpenZeppelin library).  

---

##  Usage

###  Local Deployment

1. Start a local Ethereum node:  
   ```bash
   make anvil
