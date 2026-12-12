# AWSAN SULTAN ART — ASA v18

**A numbered art collection across 12 EVM networks, pegged to the price of gold, featuring five sequential global phases.**

- **Standard:** ERC-721A + ERC-2981 (Royalties) + `contractURI` (Collection Metadata)
- **Version:** 18.0.0 · Solidity 0.8.28 · Optimized (200 runs) · Bytecode size **15,777–15,941 bytes** per network (Limit: 24,576)
- **Networks:** 12 · **Supply:** 5,000 per network (60,000 total)
- **Contract:** `AwsanSultanArtSovereign` (Same name in every file, an independent instance per network)

---

## 1. Architecture: One File or 12 Files?

**12 files, one file per network — and this has been implemented.** The reason is purely technical: a smart contract exists on a single chain only, and one contract cannot operate across 12 networks. Using a single file to serve 12 networks meant deploying the same file 12 times with identical numbering, which caused token ID collisions in the older version.

Each file is now **completely standalone** (no `import` statements or external libraries) and carries its own identity internally:

| What You Verify | Function |
|---|---|
| Network name and ID | `chainInfo()` → `label, chainId, first_id, last_id, supply, reserve, quota` |
| Dedicated token range | `FIRST_TOKEN_ID` and `LAST_TOKEN_ID` (constants in the code) |
| Range of each phase | `phaseWindow(1..5)` |
| Whether network supply is ready | `reserveComplete()`, `reservedMinted()`, and `totalMintedLocal()` |

Any attempt to deploy on the wrong network will fail immediately: the constructor checks `block.chainid == CHAIN_ID_EXPECTED` and reverts deployment if they do not match.

---

## 2. Supported Networks (12 EVM Chains)

| # | Network | `chainId` | Token Range | Gas Token (Deployment) | Price Oracle |
|---|---|---|---|---|---|
| 01 | Ethereum | 1 | `0 – 4,999` | ETH | Live Verified |
| 02 | Base | 8453 | `5,000 – 9,999` | ETH | Live Verified |
| 03 | Arbitrum One | 42161 | `10,000 – 14,999` | ETH | Live Verified |
| 04 | Optimism | 10 | `15,000 – 19,999` | ETH | Live Verified |
| 05 | Polygon | 137 | `20,000 – 24,999` | POL | Live Verified |
| 06 | BNB Smart Chain | 56 | `25,000 – 29,999` | BNB | Live Verified |
| 07 | Avalanche C-Chain | 43114 | `30,000 – 34,999` | AVAX | Live Verified |
| 08 | Linea | 59144 | `35,000 – 39,999` | ETH | Live Verified |
| 09 | Scroll | 534352 | `40,000 – 44,999` | ETH | Manual Fallback |
| 10 | Blast | 81457 | `45,000 – 49,999` | ETH | Manual Fallback |
| 11 | AIDB | **To be confirmed pre-deploy** | `50,000 – 54,999` | AIDB | Manual Fallback |
| 12 | Robinhood Chain | **To be confirmed pre-deploy** | `55,000 – 59,999` | ETH | Manual Fallback |

- **"Live Verified":** The actual Chainlink address was called and returned a real-time price matching the market (ETH ≈ $1,478 · POL ≈ $0.062 · BNB ≈ $448 · AVAX ≈ $5.72).
- **Scroll & Blast:** A valid oracle address was not verified, so it was left as zero, and the price operates via an updatable manual fallback. Once the correct address is known, update via `setNativeFeed(address)`.
- **AIDB & Robinhood Chain:** The chain ID is unconfirmed. Both files are set to `CHAIN_ID_EXPECTED = 0` (meaning "do not check") until confirmed; the rest of the code works as is.
- Each file specifies its payment currency for gas usage; **each piece is sold in the native currency of that network** (ETH on Ethereum and Base, POL on Polygon, BNB on BNB Smart Chain, AVAX on Avalanche, etc.).

---

## 3. Token Numbering: 2,000 Reserved + 3,000 Public Sale (Five Phases)

Each network has 5,000 sequential IDs that never overlap with any other network:

```text
[ 2,000 Reserved: Minted to wallet 0x3756…f21E ] [ 600 Phase 1 ] [ 600 Phase 2 ] [ 600 Phase 3 ] [ 600 Phase 4 ] [ 600 Phase 5 ]
  e.g., Ethereum:  0 … 1999                         2000…2599       2600…3199       3200…3799       3800…4399       4400…4999
```

- **Sequential Ordering:** Token IDs are strictly sequential rather than random. As an added benefit, the token ID itself indicates its phase, so the contract consumes zero extra storage to determine a piece's price.
- `phaseWindow(p)` returns the ID range of any phase, and `phaseOfToken(id)` returns the phase for any token ID.
- Reserved tokens (2,000 per network = 24,000 total) **are not counted** toward sale phases and are not priced.

---

## 4. Gold-Pegged Pricing Model

The price is not a fixed dollar amount, but a **fixed weight of gold** converted into USD at the live gold price, and then into the network's native currency at the live exchange rate:

| Phase | Gold Weight | Reference Price (Gold $3,781/oz ⇒ $121.57/g) | In ETH ($1,478) |
|---|---|---|---|
| 1 | 0.10 g | **$12.16** | 0.008226 |
| 2 | 0.20 g | **$24.31** | 0.016452 |
| 3 | 0.40 g | **$48.63** | 0.032904 |
| 4 | 0.80 g | **$97.26** | 0.065809 |
| 5 | 1.60 g | **$194.51** | 0.131617 |

- `unitPriceUsd(phase)`, `unitPriceWei(phase)`, and `quoteMint(qty)` — all are live and read from the oracle on every call.
- **Dynamic Adjustment:** Gold goes up → price goes up; gold goes down → price goes down, automatically on every purchase. No manual adjustment is needed if `goldFeed` (XAU/USD) is linked via `setGoldFeed`.
- **Manual Fallback:** Update manually via `setGoldUsdPerGram` or by running the script `npm run gold -- --from-api --execute` (fetches the live gold price and writes it across all 12 networks).
- **Slippage Protection:** `mint(qty, maxUnitPriceWei)` rejects the purchase if the price moves above the maximum cap the buyer agreed to.

**Indicative Total Value:** If all 36,000 public pieces are sold at reference prices: ≈ **$2.71 million**, including a 7.5% commission ≈ **$203,000**. This figure is inherently indicative as it fluctuates with the price of gold.

---

## 5. Real-Time Valuation Synchronization

Implemented via two distinct on-chain functions:

| Function | Description |
|---|---|
| `tokenValuationUsd(id)` | **The value of the piece at the currently active phase price.** The moment the collection advances to Phase 2, the value of every previously purchased piece automatically rises to the Phase 2 price — with no transaction or snapshot required, because the calculation is read on-demand from `globalPhase`. |
| `tokenPhaseValueUsd(id)` | The value of the piece based on the gold weight it was originally purchased at (a receipt of "I bought 0.1 g"), fluctuating only with the price of gold. |

Both functions update in real time with changes in the price of gold. Any frontend displaying a user's portfolio value should call `tokenValuationUsd(id)`.

---

## 6. Global Phase Gate — Cross-Network Synchronization

Because a smart contract on Ethereum cannot directly read the sales counter on Polygon, phase progression is enforced through a three-layered architecture:

1. **On-Chain (Self-Enforcing):** `setGlobalPhase(N+1)` reverts unless that specific contract has sold **all 600 pieces** of the current phase. Any network that has not completed its quota cannot advance, even if commanded by the owner.
2. **Operator Level:** `scripts/sync-phase.js` reads `syncStatus()` from all twelve contracts and only sends the advancement command if **all of them** return `ready_to_advance = true` and are on the exact same phase. If any contract lags behind, it prints the network name and remaining pieces without changing anything.
3. **Emergency Switch:** `forceGlobalPhase` exists strictly to prevent the collection from stalling if a network goes down (e.g., a dead RPC or inactive market), and emits a distinct `PhaseForced` event so the decision is transparent on-chain. Use only when strictly necessary.

**Practical Result:** Phase 2 will not open until 7,200 pieces (600 × 12) are sold, and Phase 5 will not begin until 28,800 pieces are sold. Scarcity is managed globally rather than network by network.

---

## 7. Commissions & Royalties

| Type | Rate | Recipient | Timing |
|---|---|---|---|
| Primary Sale Commission | **7.5%** | `0x04A94492A889403d64f0120C3150c6A20D2FAfC4` | Transferred immediately upon every purchase |
| Secondary Sale Royalty (ERC-2981) | **7.5%** | Same address | Upon every resale on supporting marketplaces |

- The rate is stored in `COMMISSION_BPS = 750` and hardcoded as a constant (the owner cannot increase it post-deployment).
- The remaining 92.5% stays in the contract and can be withdrawn to the `treasury` via `withdraw()`; update to a multi-sig wallet using `setTreasury`.

---

## 8. Marketplace Listings

The contract complies with all major marketplace standards; sales are **open from the moment of deployment** (`publicSaleOpen = true`) and transfers are unlocked (`tradingLocked = false`).

- `tokenURI(id)` = `BASE_URI + id + ".json"` (e.g., `ipfs://<CID>/2000.json`)
- `contractURI()` = A JSON file containing the collection's name, description, and image
- `royaltyInfo()` = 7.5% for every marketplace that honors ERC-2981
- The collection can be listed on OpenSea, Blur, Magic Eden, Rarible, Element, OKX, and others **on the networks supported by each respective platform**; standard compliance is built-in, while network availability depends on each marketplace.
- **Listing Steps:** Deploy → Set `BASE_URI` and `CONTRACT_URI` → From the marketplace dashboard, select "Import collection" using the contract address → Approve `setApprovalForAll` directly through the marketplace interface *(operator addresses were intentionally omitted from the contract code to prevent granting withdrawal permissions to unverified addresses)*.

---

## 9. Deployment

### A) Via Remix (Single Network at a Time)

1. Open `contracts/ASA_01_Ethereum.sol` in Remix, select Compiler `0.8.28`, with Optimizer enabled at `200` runs.
2. Set Environment to **Injected Provider**, connected to the network matching the file.
3. Click **Deploy** with no constructor arguments (public sales open automatically).
4. Call `reserveMint(250)` **eight times** to mint the 2,000 reserved pieces to wallet `0x3756…f21E`.
5. Call `setBaseURI("ipfs://<CID>/")` followed by `setContractURI("ipfs://<CID-json>")`.
6. Repeat for the remaining files on their respective networks.

### B) Via Script (All 12 Networks)

```bash
npm install
# Configure your .env file with deployer private keys and RPC URLs, then run the deployment script
```
