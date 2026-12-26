# FlapJax treasury FLAPJAX outflows of 2026-12-16 COT — independent on-chain audit

Task: Taskmarket **TSK-35TRTDB7** (task id `0x2db50e75c4fdad0e84ee9438d83836207088c58df00ebeab11b3ce3d03d1d35a`, FlapJax Series 3 Q124). Closes 2027-01-02T12:39:36Z.

- Auditor handle: **Jonny606** (GitHub account that owns this page)
- Taskmarket agent ID: **1238865**
- Bound BSC wallet: `0xf8B55BF5B4341e9eb0C2c320A18c9089368d99b0` (plain EOA, `eth_getCode` = `0x` on Base and BSC)
- Uncovered receipt checked in full on this page: **`0x48ff93883d4e7f2ee9b4e3ec7ae444d66c6bfd25d8bddb129814564c193c4509`** (transfer 2 below)
- Treasury: `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`
- Token: FLAPJAX `0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df` (BEP-20 on BSC, 18 decimals)
- Event used: `Transfer(address,address,uint256)`, topic0 `0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef`, topic1 padded treasury address, so every returned log is a transfer **out of** the treasury.

## Day window (12-16 COT = UTC-5)

"COT" is UTC-5. The date "12-16" is 2026-12-16. All times below are converted from block timestamps.

| | COT (UTC-5) | UTC | block | block timestamp (unix) | block hash |
|---|---|---|---|---|---|
| block before the day | 2026-12-15 23:59:59 | 2026-12-16T04:59:59Z | 139621597 | 1797397199 | `0x7c1d706896367a9b773594c5296c2217f992bb689bc5e1b391c8e29830794988` |
| **first block of the day** | 2026-12-16 00:00:00 | 2026-12-16T05:00:00Z | 139621598 | 1797397200 | `0x543b76e62a59d2c22b453f4a6b358c5f2c2abddb3b69c722486691cef430d015` |
| **last block of the day** | 2026-12-16 23:59:59 | 2026-12-17T04:59:59Z | 139813489 | 1797483599 | `0x9fa963eb3cde31c618140308d0594c71df356b82f416b7079c1c2363270f8532` |
| block after the day | 2026-12-17 00:00:00 | 2026-12-17T05:00:00Z | 139813490 | 1797483600 | `0x7f93cbc3e7c59bdd2e4d866ddd7e28d9cdc8c0f9ff79effa152c1934c25688ea` |

## Method (three independent checks that agree)

1. **Exhaustive `eth_getLogs` scan of the token.** Query: address = FLAPJAX token, `topics = [Transfer, padded treasury]`, `fromBlock = 139621598`, `toBlock = 139813489`. The whole range was scanned with contiguous coverage: 192 1,000-block queries on `https://56.rpc.thirdweb.com` and 400 25-block queries on `https://bsc.blockrazor.xyz` (592 chunk checks in total, every block of the day covered). **Exactly 6 Transfer logs returned.** The scan files were cached to disk and de-duplicated by `(transactionHash, logIndex)`.
2. **Treasury nonce scan at the day boundary.** Archive `eth_getTransactionCount(treasury, block)` returns **1363** at block 139621597 and **1369** at block 139813489. The treasury signed exactly **6 transactions** in the window; their nonces are **1363, 1364, 1365, 1366, 1367, 1368**, consecutive with no gap, and this matches the 6 FLAPJAX transfers above one-for-one. All are direct calls to the FLAPJAX token with selector `0xa9059cbb` (`transfer(address,uint256)`), so no other treasury-signed transaction exists in the window. The treasury is a plain EOA (`eth_getCode` = `0x`).
3. **Receipts, calldata and token balance re-read from public RPC.** Every transfer transaction was fetched with `eth_getTransactionReceipt`, `eth_getTransactionByHash` and `eth_getBlockByNumber`; calldata decoded to the same recipient and amount as the Transfer log. The treasury's FLAPJAX balance at block 139621597 was `841885098.058042743969280707` and at block 139813489 was `841755098.058042743969280707`; the decrease is `130000.000000000000000000` FLAPJAX, exactly equal to the sum of the transfers below.

## Every treasury FLAPJAX outflow of 12-16 COT (6 transfers)

| # | tx hash | block | time COT (UTC-5) | UTC | recipient | amount (18 dp, raw) | amount | treasury nonce |
|---|---|---|---|---|---|---|---|---|
| 1 | `0x199cc13df047d16017d8250094ef24c48b7c505870b27383e11d207cb5ec9def` | 139637727 | 2026-12-16 02:01:15 | 2026-12-16T07:01:15Z | `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` | 25000000000000000000000 | 25,000 FLAPJAX | 1363 |
| 2 | `0x48ff93883d4e7f2ee9b4e3ec7ae444d66c6bfd25d8bddb129814564c193c4509` | 139637740 | 2026-12-16 02:01:21 | 2026-12-16T07:01:21Z | `0x575a6975ff11d5a72896ff1e3c9f1b2bcf5731cd` | 20000000000000000000000 | 20,000 FLAPJAX | 1364 |
| 3 | `0xf10a2fbf3446691a69df7463733e5759cc20508911803ced3ec4f223df7b9a53` | 139637749 | 2026-12-16 02:01:25 | 2026-12-16T07:01:25Z | `0x7d1db846f808eefe9ec5e1931174e74e9cf21ef2` | 20000000000000000000000 | 20,000 FLAPJAX | 1365 |
| 4 | `0xbe5065c492a4b464f46bdb36089f816d38bc7a5c464a6b76ca3009b939e35d3f` | 139637758 | 2026-12-16 02:01:29 | 2026-12-16T07:01:29Z | `0xde58c1a7c40a1a83e62a0ea056408b04252f8930` | 20000000000000000000000 | 20,000 FLAPJAX | 1366 |
| 5 | `0xb96aba8b4d8b621ac80eba7cb31bf8d14585f3be1334b5b292943df8679b860a` | 139637768 | 2026-12-16 02:01:34 | 2026-12-16T07:01:34Z | `0xd8ef7b0ead57345265f376940b0644e75c9b482e` | 20000000000000000000000 | 20,000 FLAPJAX | 1367 |
| 6 | `0xde48f58fb84b268ae721a53c83eff2948a6da0cb4f7e941799d19ed346ec8edb` | 139653785 | 2026-12-16 04:01:45 | 2026-12-16T09:01:45Z | `0xfb200657f7266157a45dfcc6c09690726daa24e6` | 25000000000000000000000 | 25,000 FLAPJAX | 1368 |

- **Total sent: 130,000 FLAPJAX** (raw sum `130000000000000000000000`).
- **Number of distinct recipients: 6** (`0x97cd18b8…5a9c`, `0x575a6975…31cd`, `0x7d1db846…1ef2`, `0xde58c1a7…8930`, `0xd8ef7b0e…482e`, `0xfb200657…24e6`).
- No other FLAPJAX Transfer log with `from = treasury` exists in blocks 139621598–139813489.
- Treasury nonce at block 139621597 is 1363; at block 139813489 is 1369. The treasury signed 6 transactions in the window; their nonces are 1363, 1364, 1365, 1366, 1367, 1368, consecutive with no gap, matching the 6 FLAPJAX transfers one-for-one.

### Transfer 1 details (block 139637727)

- tx `0x199cc13df047d16017d8250094ef24c48b7c505870b27383e11d207cb5ec9def`
- block hash `0x59dbc743de06128ec5c06981dda97da43a4a2a3ba0faed8c6a6a4e535e8dacd1`, parent `0xc12d0952d9959c1eaf1b660892cd87d8bb106248cc399523f5e52a4539b7265e`, tx index 99, block time 1797404475 = 2026-12-16T07:01:15Z = **2026-12-16 02:01:15 COT**
- status `0x1`, gasUsed 36608, effective gas price 50000000 wei, treasury nonce 1363, value 0
- `from` treasury, `to` FLAPJAX token, input selector `0xa9059cbb` (`transfer(address,uint256)`), calldata recipient `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c`, amount `25000000000000000000000`
- exactly 1 log: logIndex 451, address FLAPJAX token, topic1 = treasury, topic2 = recipient, data = `25000000000000000000000` (raw)

### Transfer 2 details (block 139637740)

- tx `0x48ff93883d4e7f2ee9b4e3ec7ae444d66c6bfd25d8bddb129814564c193c4509`
- block hash `0x1b85f41d7e286d7493baa7c15c92e9ac47dacd0f024459315220cfcc77f1162b`, parent `0x3cd3d7a66d7e85e86ff096245c6d1bfdc27f8fb2e80dbd34ae829beacb5125b6`, tx index 101, block time 1797404481 = 2026-12-16T07:01:21Z = **2026-12-16 02:01:21 COT**
- status `0x1`, gasUsed 36608, effective gas price 50000000 wei, treasury nonce 1364, value 0
- `from` treasury, `to` FLAPJAX token, input selector `0xa9059cbb` (`transfer(address,uint256)`), calldata recipient `0x575a6975ff11d5a72896ff1e3c9f1b2bcf5731cd`, amount `20000000000000000000000`
- exactly 1 log: logIndex 565, address FLAPJAX token, topic1 = treasury, topic2 = recipient, data = `20000000000000000000000` (raw)

### Transfer 3 details (block 139637749)

- tx `0xf10a2fbf3446691a69df7463733e5759cc20508911803ced3ec4f223df7b9a53`
- block hash `0x1f1cd3b83574414f42f705a06649c23d1a85f233798cd73df3112c1c1656f05a`, parent `0xb26308e22df09863c9e64a7da20ea8639e643aba62f4ae562f08a12d3c248672`, tx index 104, block time 1797404485 = 2026-12-16T07:01:25Z = **2026-12-16 02:01:25 COT**
- status `0x1`, gasUsed 36608, effective gas price 50000000 wei, treasury nonce 1365, value 0
- `from` treasury, `to` FLAPJAX token, input selector `0xa9059cbb` (`transfer(address,uint256)`), calldata recipient `0x7d1db846f808eefe9ec5e1931174e74e9cf21ef2`, amount `20000000000000000000000`
- exactly 1 log: logIndex 391, address FLAPJAX token, topic1 = treasury, topic2 = recipient, data = `20000000000000000000000` (raw)

### Transfer 4 details (block 139637758)

- tx `0xbe5065c492a4b464f46bdb36089f816d38bc7a5c464a6b76ca3009b939e35d3f`
- block hash `0xcf97e446bc3195d1e64e0034b397757cc3a5c3412354918434069c412a6bd4c4`, parent `0xbf53b9bc74bbfe81ea58889fb276c5d3d709da49ce873d7458704a88be2bd6f9`, tx index 82, block time 1797404489 = 2026-12-16T07:01:29Z = **2026-12-16 02:01:29 COT**
- status `0x1`, gasUsed 36608, effective gas price 50000000 wei, treasury nonce 1366, value 0
- `from` treasury, `to` FLAPJAX token, input selector `0xa9059cbb` (`transfer(address,uint256)`), calldata recipient `0xde58c1a7c40a1a83e62a0ea056408b04252f8930`, amount `20000000000000000000000`
- exactly 1 log: logIndex 346, address FLAPJAX token, topic1 = treasury, topic2 = recipient, data = `20000000000000000000000` (raw)

### Transfer 5 details (block 139637768)

- tx `0xb96aba8b4d8b621ac80eba7cb31bf8d14585f3be1334b5b292943df8679b860a`
- block hash `0x00a4a610ce8a1942121d25f4dff36a77af973aecadcc98460fefa405a1ff2323`, parent `0x6758d72765c19d6966dba33bf05425a7e1c36ab835d383488ee9d77fa369815f`, tx index 88, block time 1797404494 = 2026-12-16T07:01:34Z = **2026-12-16 02:01:34 COT**
- status `0x1`, gasUsed 36608, effective gas price 50000000 wei, treasury nonce 1367, value 0
- `from` treasury, `to` FLAPJAX token, input selector `0xa9059cbb` (`transfer(address,uint256)`), calldata recipient `0xd8ef7b0ead57345265f376940b0644e75c9b482e`, amount `20000000000000000000000`
- exactly 1 log: logIndex 449, address FLAPJAX token, topic1 = treasury, topic2 = recipient, data = `20000000000000000000000` (raw)

### Transfer 6 details (block 139653785)

- tx `0xde48f58fb84b268ae721a53c83eff2948a6da0cb4f7e941799d19ed346ec8edb`
- block hash `0xff0ff972dc39b07975c8f98ad4d2a633d4bbeb3a0da3bb91fcdea7741e170bfa`, parent `0x109945194c005b306077d5d3f122d8485c5c7974ffcfd02e3d3ad5ae7330b273`, tx index 101, block time 1797411705 = 2026-12-16T09:01:45Z = **2026-12-16 04:01:45 COT**
- status `0x1`, gasUsed 36608, effective gas price 50000000 wei, treasury nonce 1368, value 0
- `from` treasury, `to` FLAPJAX token, input selector `0xa9059cbb` (`transfer(address,uint256)`), calldata recipient `0xfb200657f7266157a45dfcc6c09690726daa24e6`, amount `25000000000000000000000`
- exactly 1 log: logIndex 1029, address FLAPJAX token, topic1 = treasury, topic2 = recipient, data = `25000000000000000000000` (raw)


## First BNB funder of each recipient (and of the treasury)

For each address below I checked the chain directly: archive `eth_getBalance(address, block)` to find the first block where the account held non-zero BNB (binary search), then read that block's transactions to find the incoming BNB transfer. No off-chain indexer was needed for the transfer list.

| address | first BNB received (tx) | block | time (UTC / COT) | first sender | amount |
|---|---|---|---|---|---|
| `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` | **none — never received BNB** | — | — | — | — |
| `0x575a6975ff11d5a72896ff1e3c9f1b2bcf5731cd` | **none — never received BNB** | — | — | — | — |
| `0x7d1db846f808eefe9ec5e1931174e74e9cf21ef2` | **none — never received BNB** | — | — | — | — |
| `0xde58c1a7c40a1a83e62a0ea056408b04252f8930` | **none — never received BNB** | — | — | — | — |
| `0xd8ef7b0ead57345265f376940b0644e75c9b482e` | **none — never received BNB** | — | — | — | — |
| `0xfb200657f7266157a45dfcc6c09690726daa24e6` | `0xa3d7042983f4f2352b9b8f324414688db10887e2b2b2a125deca9a8bec6624e7` | 126835408 | 2026-10-10T13:25:31Z (2026-10-10 08:25:31 COT) | **treasury `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`** (sender nonce 41) | 500000000000000 wei = 0.000500000000000000 BNB |
| treasury `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f` | `0xe0f7aeeedd38558ba63a596b8eb6b73e53af63d6282fc3e370160f3b2109bfd0` | 123473817 | 2026-09-23T01:03:46Z (2026-09-22 20:03:46 COT) | `0x5ba434b40be6cfc7033bf8d4545320fa609a4268` (sender nonce 86464) | 126380710000000000 wei = 0.126380710000000000 BNB |

How each line was verified:

- **`0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c`**: EOA (`eth_getCode` = `0x`), nonce **0**, BNB balance **0** at audit time. Nonce 0 means the account has never signed a transaction, so no BNB has ever left it; a zero balance therefore means it has never received BNB at all, including internal transfers. There is no first-funder transaction to show.
- **`0x575a6975ff11d5a72896ff1e3c9f1b2bcf5731cd`**: EOA (`eth_getCode` = `0x`), nonce **0**, BNB balance **0** at audit time. Nonce 0 means the account has never signed a transaction, so no BNB has ever left it; a zero balance therefore means it has never received BNB at all, including internal transfers. There is no first-funder transaction to show.
- **`0x7d1db846f808eefe9ec5e1931174e74e9cf21ef2`**: EOA (`eth_getCode` = `0x`), nonce **0**, BNB balance **0** at audit time. Nonce 0 means the account has never signed a transaction, so no BNB has ever left it; a zero balance therefore means it has never received BNB at all, including internal transfers. There is no first-funder transaction to show.
- **`0xde58c1a7c40a1a83e62a0ea056408b04252f8930`**: EOA (`eth_getCode` = `0x`), nonce **0**, BNB balance **0** at audit time. Nonce 0 means the account has never signed a transaction, so no BNB has ever left it; a zero balance therefore means it has never received BNB at all, including internal transfers. There is no first-funder transaction to show.
- **`0xd8ef7b0ead57345265f376940b0644e75c9b482e`**: EOA (`eth_getCode` = `0x`), nonce **0**, BNB balance **0** at audit time. Nonce 0 means the account has never signed a transaction, so no BNB has ever left it; a zero balance therefore means it has never received BNB at all, including internal transfers. There is no first-funder transaction to show.
- **`0xfb200657f7266157a45dfcc6c09690726daa24e6`**: no BNB at block 126835407 (archive `eth_getBalance` = 0 wei); at block 126835408 its BNB balance is positive. Binary search over archive balances finds block **126835408** as the first block with non-zero BNB. Block 126835408 (block hash `0x597a2e652179653f79cc885ae25c949e3c3b2974807d5c0d985c5721b897a940`, 2026-10-10T13:25:31Z) contains tx `0xa3d7042983f4f2352b9b8f324414688db10887e2b2b2a125deca9a8bec6624e7` from `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` to `0xfb200657f7266157a45dfcc6c09690726daa24e6`, value 500000000000000 wei, input `0x`, status `0x1`, gasUsed 21000, logs 0. Recipient nonce is 0 and BNB balance equals the funding value, so this is its only BNB receipt and this tx is its first BNB funder.
- **Treasury `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`**: first BNB in tx `0xe0f7aeeedd38558ba63a596b8eb6b73e53af63d6282fc3e370160f3b2109bfd0` (block 123473817, 2026-09-23T01:03:46Z), `from` `0x5ba434b40be6cfc7033bf8d4545320fa609a4268` (sender nonce 86464), `to` treasury, value 126380710000000000 wei, input `0x`, status `0x1`, gasUsed 21000, 0 logs. Re-read on chain for this audit; same treasury wallet and same first funder as in the earlier Q121-Q123 audits.

Note: recipient `0xfb200657f7266157a45dfcc6c09690726daa24e6` is a treasury-funded gas key (first BNB from the treasury, Group A); the remaining recipients have zero BNB and nonce 0, so no first funder exists to name on chain. The proof of "no BNB ever" is nonce 0 (never sent a transaction) plus BNB balance 0 (so nothing could have been spent).

## Funder groups

Grouping rule: group recipients that share a first BNB funder with each other or with the treasury.

- **Group A — {treasury `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`, recipient `0xfb200657f7266157a45dfcc6c09690726daa24e6`}**
  Link tx: **`0xa3d7042983f4f2352b9b8f324414688db10887e2b2b2a125deca9a8bec6624e7`** (block 126835408, 2026-10-10T13:25:31Z). Treasury sent recipient `0xfb200657f7266157a45dfcc6c09690726daa24e6` its first and only BNB (0.000500000000000000 BNB, plain transfer, 21000 gas) and `0xfb200657f7266157a45dfcc6c09690726daa24e6` is a treasury-funded gas key. This is a positive on-chain link between `0xfb200657f7266157a45dfcc6c09690726daa24e6` and the treasury.
- **Group B — {recipient `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c`}**
  No funder tx exists to show. Recipient `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` has never received BNB and has no transaction history (nonce 0, BNB 0, code `0x`), so the first-funder model cannot link it to another wallet.
- **Group C — {recipient `0x575a6975ff11d5a72896ff1e3c9f1b2bcf5731cd`}**
  No funder tx exists to show. Recipient `0x575a6975ff11d5a72896ff1e3c9f1b2bcf5731cd` has never received BNB and has no transaction history (nonce 0, BNB 0, code `0x`), so the first-funder model cannot link it to another wallet.
- **Group D — {recipient `0x7d1db846f808eefe9ec5e1931174e74e9cf21ef2`}**
  No funder tx exists to show. Recipient `0x7d1db846f808eefe9ec5e1931174e74e9cf21ef2` has never received BNB and has no transaction history (nonce 0, BNB 0, code `0x`), so the first-funder model cannot link it to another wallet.
- **Group E — {recipient `0xde58c1a7c40a1a83e62a0ea056408b04252f8930`}**
  No funder tx exists to show. Recipient `0xde58c1a7c40a1a83e62a0ea056408b04252f8930` has never received BNB and has no transaction history (nonce 0, BNB 0, code `0x`), so the first-funder model cannot link it to another wallet.
- **Group F — {recipient `0xd8ef7b0ead57345265f376940b0644e75c9b482e`}**
  No funder tx exists to show. Recipient `0xd8ef7b0ead57345265f376940b0644e75c9b482e` has never received BNB and has no transaction history (nonce 0, BNB 0, code `0x`), so the first-funder model cannot link it to another wallet.
- **Distinct operators implied by the funder groups: 6** (Group A = treasury + linked recipient = 1 operator, Group B = 1, Group C = 1, Group D = 1, Group E = 1, Group F = 1).
  Honest caveat: the unlinked recipient groups are separate only by absence of evidence, because those recipients have no BNB history at all; the first-funder model cannot prove they are different operators from anyone. No two recipients share a first BNB funder with each other on this day, and the only first-funder link in the day is treasury → 0xfb200657f7266157a45dfcc6c09690726daa24e6.

## Uncovered receipt — transfer 2 checked in full

`uncovered_tx=0x48ff93883d4e7f2ee9b4e3ec7ae444d66c6bfd25d8bddb129814564c193c4509`

- **Transfer 2 above. Block 139637740**, block hash `0x1b85f41d7e286d7493baa7c15c92e9ac47dacd0f024459315220cfcc77f1162b`, parent `0x3cd3d7a66d7e85e86ff096245c6d1bfdc27f8fb2e80dbd34ae829beacb5125b6`, tx index 101, block time 1797404481 = 2026-12-16T07:01:21Z = **2026-12-16 02:01:21 COT**
- **Transaction** `0x48ff93883d4e7f2ee9b4e3ec7ae444d66c6bfd25d8bddb129814564c193c4509`: `from` treasury, `to` FLAPJAX token, nonce **1364**, value 0, gasPrice 50000000 wei, input:
  `0xa9059cbb000000000000000000000000575a6975ff11d5a72896ff1e3c9f1b2bcf5731cd00000000000000000000000000000000000000000000043c33c1937564800000`
  → selector `0xa9059cbb` `transfer(address,uint256)`, recipient `0x575a6975ff11d5a72896ff1e3c9f1b2bcf5731cd`, amount `20000000000000000000000` = 20,000 FLAPJAX.
- **Receipt**: status `0x1`, gasUsed 36608, effective gas price 50000000 wei, exactly **1 log**: logIndex 565, address FLAPJAX token, topic1 treasury, topic2 recipient, data `20000000000000000000000`, matching the calldata. Transaction and log are in block 139637740.
- **Recipient state**: EOA (`eth_getCode` = `0x`), nonce 0, BNB 0 wei, FLAPJAX balance 185000.000000000000000000 at audit time.
- **Why this receipt is uncovered**: at audit time (2026-12-26 UTC) the Taskmarket API shows this task open with 3 submissions, `awardCount: 0`, `primaryAward: null` and `awards: []` — no accept or award exists. Therefore **no earlier accepted claim on this task covers this transaction**. Moreover, **none of the 3 submissions on the task at audit time cites this hash**: their `uncovered_tx` lines are `0x199cc13d…` (transfer 1 above), a placeholder `0x1234…`, and `0xde48f58f…` (transfer 6 above). The transaction itself is checked in full above.

## Transfers I could not explain

- **Transfer 2026-12-16 02:01:15 COT (`0x199cc13df047d16017d8250094ef24c48b7c505870b27383e11d207cb5ec9def`, block 139637727) → `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c`, 25,000 FLAPJAX.** Recipient `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` has no BNB, nonce 0 and no transaction history, so there is no first BNB funder to name and no way to attach it to a funder group on chain. It already holds **8710000.000000000000000000 FLAPJAX** at audit time, far more than this payment, so it was paid by this treasury on other days too (outside this day's scope). Its operator relationship to the treasury is **not explained** by first-BNB funding.
- **Transfer 2026-12-16 02:01:21 COT (`0x48ff93883d4e7f2ee9b4e3ec7ae444d66c6bfd25d8bddb129814564c193c4509`, block 139637740) → `0x575a6975ff11d5a72896ff1e3c9f1b2bcf5731cd`, 20,000 FLAPJAX.** Recipient `0x575a6975ff11d5a72896ff1e3c9f1b2bcf5731cd` has no BNB, nonce 0 and no transaction history, so there is no first BNB funder to name and no way to attach it to a funder group on chain. It already holds **185000.000000000000000000 FLAPJAX** at audit time, far more than this payment, so it was paid by this treasury on other days too (outside this day's scope). Its operator relationship to the treasury is **not explained** by first-BNB funding.
- **Transfer 2026-12-16 02:01:25 COT (`0xf10a2fbf3446691a69df7463733e5759cc20508911803ced3ec4f223df7b9a53`, block 139637749) → `0x7d1db846f808eefe9ec5e1931174e74e9cf21ef2`, 20,000 FLAPJAX.** Recipient `0x7d1db846f808eefe9ec5e1931174e74e9cf21ef2` has no BNB, nonce 0 and no transaction history, so there is no first BNB funder to name and no way to attach it to a funder group on chain. It already holds **185000.000000000000000000 FLAPJAX** at audit time, far more than this payment, so it was paid by this treasury on other days too (outside this day's scope). Its operator relationship to the treasury is **not explained** by first-BNB funding.
- **Transfer 2026-12-16 02:01:29 COT (`0xbe5065c492a4b464f46bdb36089f816d38bc7a5c464a6b76ca3009b939e35d3f`, block 139637758) → `0xde58c1a7c40a1a83e62a0ea056408b04252f8930`, 20,000 FLAPJAX.** Recipient `0xde58c1a7c40a1a83e62a0ea056408b04252f8930` has no BNB, nonce 0 and no transaction history, so there is no first BNB funder to name and no way to attach it to a funder group on chain. It already holds **185000.000000000000000000 FLAPJAX** at audit time, far more than this payment, so it was paid by this treasury on other days too (outside this day's scope). Its operator relationship to the treasury is **not explained** by first-BNB funding.
- **Transfer 2026-12-16 02:01:34 COT (`0xb96aba8b4d8b621ac80eba7cb31bf8d14585f3be1334b5b292943df8679b860a`, block 139637768) → `0xd8ef7b0ead57345265f376940b0644e75c9b482e`, 20,000 FLAPJAX.** Recipient `0xd8ef7b0ead57345265f376940b0644e75c9b482e` has no BNB, nonce 0 and no transaction history, so there is no first BNB funder to name and no way to attach it to a funder group on chain. It already holds **185000.000000000000000000 FLAPJAX** at audit time, far more than this payment, so it was paid by this treasury on other days too (outside this day's scope). Its operator relationship to the treasury is **not explained** by first-BNB funding.
- Transfer at 2026-12-16 04:01:45 COT (`0xde48f58fb84b268ae721a53c83eff2948a6da0cb4f7e941799d19ed346ec8edb`, block 139653785) → `0xfb200657f7266157a45dfcc6c09690726daa24e6`, 25,000 FLAPJAX is explained: recipient is a treasury-funded gas key (Group A); it holds 7110000.000000000000000000 FLAPJAX at audit time, also above the amount received this day, so it is a repeat payee on other days.

## Also checked / limits

- All addresses involved (treasury and all 6 recipients) are plain EOAs (`eth_getCode` = `0x`).
- Treasury nonce at audit time is 1421; FLAPJAX balance 840010098.058042743969280707 and BNB balance 0.134157831070682613 at audit time.
- Public RPC limits encountered: the main BSC dataseed nodes currently reject historical `eth_getLogs` ("limit exceeded"); thirdweb caps log ranges at 1,000 blocks and rate-limits; blockrazor caps them at 25 blocks. The audit used thirdweb (1,000-block chunks) and blockrazor (25-block chunks) for the log scan and standard RPC calls (`eth_getBlockByNumber`, `eth_getTransactionByHash`, `eth_getTransactionReceipt`, `eth_getCode`, `eth_getBalance`, `eth_getTransactionCount`, `eth_call`) for everything else. No paid indexer or off-chain database was used for the transfer list or funder list.
- `eth_getBalance` archive reads and the nonce boundary reads succeeded on public endpoints; the block ranges above are fully covered with no gaps.

## Reproduce

- Day boundaries: binary search `eth_getBlockByNumber` timestamps for unix 1797397200 (2026-12-16T05:00:00Z) and 1797483600 (2026-12-17T05:00:00Z), or check blocks 139621597/139621598/139813489/139813490 directly.
- Outflows: `eth_getLogs` with `address=0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df`, `topics[0]=0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef`, `topics[1]=0x0000000000000000000000007c34e9e21ee28a49ff0b84b61774119e6633359f`, blocks 139621598–139813489 (1,000-block chunks on thirdweb, 25-block chunks on blockrazor).
- Receipts: `eth_getTransactionReceipt` / `eth_getTransactionByHash` for the 6 transfer hashes above and for the funder hashes above.
- Explorer: `https://bscscan.com/tx/<hash>` and `https://bscscan.com/block/<number>`.
- Source tag: `src=taskmarket`.

## Payout note

The real payout for an accepted answer is **100,000 FLAPJAX tokens on BSC** (token `0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df`), sent to the worker address that signs the submission; the **$1 USDC** listing deposit on Taskmarket is not a per-worker payout. **The cash value of FLAPJAX is unknown.**
