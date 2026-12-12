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




---


# AWSAN SULTAN ART — ASA v18

**مجموعة فنية مرقّمة على 12 شبكة EVM، بسعر مربوط بالذهب، وخمس مراحل عالمية متسلسلة.**

- المعيار: ERC-721A + ERC-2981 (عوائد) + `contractURI` (ميتاداتا المجموعة)
- الإصدار: 18.0.0 · Solidity 0.8.28 · محسّن 200 run · حجم البايت كود **15,777–15,941 بايت** لكل شبكة (الحد 24,576)
- الشبكات: 12 · القطع: 5,000 لكل شبكة (60,000 إجمالاً)
- العقد: `AwsanSultanArtSovereign` (نفس الاسم في كل ملف، نسخة مستقلة لكل شبكة)

---

## 1. الرد على سؤالك: ملف واحد أم 12 ملف؟

**12 ملفاً، ملف لكل شبكة — وهذا ما تم تنفيذه.** السبب تقني بحت: العقد الذكي موجود على سلسلة واحدة فقط، ولا يمكن لعقد واحد أن يعمل على 12 شبكة. الملف الواحد الذي يخدم 12 شبكة هو ملف واحد يُنشر 12 مرة بأرقام متطابقة، وهذا ما كان يسبب تصادم الأرقام في النسخة القديمة.

كل ملف الآن **مستقل تماماً** (لا `import` ولا مكتبات خارجية)، ويحمل هويته بالداخل:

| ما تحقّق منه | الدالة |
|---|---|
| اسم الشبكة ورقمها | `chainInfo()` → `label, chainId, first_id, last_id, supply, reserve, quota` |
| نطاق الرموز المخصص لها | `FIRST_TOKEN_ID` و `LAST_TOKEN_ID` (ثابتان في الكود) |
| نطاق كل مرحلة | `phaseWindow(1..5)` |
| هل القطع تجهزت للشبكة؟ | `reserveComplete()` و `reservedMinted()` و `totalMintedLocal()` |

وأي محاولة نشر على شبكة خاطئة تفشل فوراً: الباني يتحقق `block.chainid == CHAIN_ID_EXPECTED` ويرفض النشر.

---

## 2. جدول الشبكات الاثنتي عشرة

| # | الشبكة | chainId | نطاق الرموز | عملة الغاز (نشر العقد) | أوراكل السعر |
|---|---|---|---|---|---|
| 01 | Ethereum | 1 | `0 – 4,999` | ETH | موثّق حيّاً |
| 02 | Base | 8453 | `5,000 – 9,999` | ETH | موثّق حيّاً |
| 03 | Arbitrum One | 42161 | `10,000 – 14,999` | ETH | موثّق حيّاً |
| 04 | Optimism | 10 | `15,000 – 19,999` | ETH | موثّق حيّاً |
| 05 | Polygon | 137 | `20,000 – 24,999` | POL | موثّق حيّاً |
| 06 | BNB Smart Chain | 56 | `25,000 – 29,999` | BNB | موثّق حيّاً |
| 07 | Avalanche C-Chain | 43114 | `30,000 – 34,999` | AVAX | موثّق حيّاً |
| 08 | Linea | 59144 | `35,000 – 39,999` | ETH | موثّق حيّاً |
| 09 | Scroll | 534352 | `40,000 – 44,999` | ETH | احتياطي يدوي |
| 10 | Blast | 81457 | `45,000 – 49,999` | ETH | احتياطي يدوي |
| 11 | AIDB | **يُثبَّت قبل النشر** | `50,000 – 54,999` | AIDB | احتياطي يدوي |
| 12 | Robinhood Chain | **يُثبَّت قبل النشر** | `55,000 – 59,999` | ETH | احتياطي يدوي |

- «موثّق حيّاً» = تم استدعاء عنوان Chainlink فعلياً وقراءة سعر حقيقي مطابق للسوق (ETH ≈ 1,478$ · POL ≈ 0.062$ · BNB ≈ 448$ · AVAX ≈ 5.72$).
- Scroll و Blast: لم يُتحقّق من عنوان أوراكل صحيح، لذلك أُترك صفراً ويعمل السعر بالاحتياطي اليدوي القابل للتحديث. عند معرفة العنوان الصحيح: `setNativeFeed(address)`.
- **AIDB و Robinhood**: رقم السلسلة غير مؤكد. الملفان مضبوطان على `CHAIN_ID_EXPECTED = 0` (أي «لا تتحقق») حتى تثبّتهما؛ وبقية الكود يعمل كما هو.
- كل ملف يحدد عملة الدفع لاستخدامه في الغاز؛ **القطعة تُباع بعملة الشبكة نفسها** (ETH على Ethereum وBase، POL على Polygon، BNB على BNB، AVAX على Avalanche...).

---

## 3. الترقيم: 2000 محجوزة + 3000 للبيع بخمس مراحل

لكل شبكة 5,000 رقم متسلسل، لا تتقاطع مع غيرها أبداً:

```
[ 2000 محجوزة: تُسكّ للمحفظة 0x3756…f21E ] [ 600 مرحلة1 ] [ 600 مرحلة2 ] [ 600 مرحلة3 ] [ 600 مرحلة4 ] [ 600 مرحلة5 ]
  مثلاً Ethereum:  0 … 1999                     2000…2599     2600…3199     3200…3799     3800…4399     4400…4999
```

- **الترتيب متسلسل** كما فضّلت، وليس عشوائياً. فائدة إضافية: رقم القطعة نفسه يخبرك بمرحلتها، ولذلك لا يستهلك العقد أي تخزين إضافي لمعرفة سعر القطعة.
- `phaseWindow(p)` يعيد لك مدى أي مرحلة، و`phaseOfToken(id)` يعيد المرحلة لأي رقم.
- المحجوزات (2,000 لكل شبكة = 24,000 إجمالاً) **لا تُحسب** من مراحل البيع ولا تُسعّر.

## 4. الأسعار: خمس مراحل، كل مرحلة وزن ذهب

السعر ليس رقماً ثابتاً بالدولار، بل **وزن ذهب ثابت** يُحوَّل إلى دولار بسعر الذهب اللحظي، ثم إلى عملة الشبكة بسعر الصرف اللحظي:

| المرحلة | وزن الذهب | سعر اليوم (ذهب 3,781$/أونصة ⇒ 121.57$/غ) | بالـ ETH (1,478$) |
|---|---|---|---|
| 1 | 0.10 غ | **12.16 $** | 0.008226 |
| 2 | 0.20 غ | **24.31 $** | 0.016452 |
| 3 | 0.40 غ | **48.63 $** | 0.032904 |
| 4 | 0.80 غ | **97.26 $** | 0.065809 |
| 5 | 1.60 غ | **194.51 $** | 0.131617 |

- `unitPriceUsd(phase)` و `unitPriceWei(phase)` و `quoteMint(qty)` — كلها حيّة، تقرأ الأوراكل في كل مرة.
- **الذهب يصعد → السعر يصعد، والذهب يهبط → السعر يهبط**، تلقائياً عند كل عملية شراء. لا حاجة لتعديل يدوي إذا ربطت `goldFeed` (XAU/USD) بـ `setGoldFeed`.
- بديل: التحديث اليدوي عبر `setGoldUsdPerGram` أو السكربت `npm run gold -- --from-api --execute` (يجلب سعر الذهب اللحظي ويكتبه على 12 شبكة).
- حماية للمشتري: `mint(qty, maxUnitPriceWei)` يرفض الشراء إذا تحرّك السعر فوق السقف الذي وافق عليه.

**القيمة الإجمالية الاسترشادية** لو بيعت الكميات الـ36,000 كلها بأسعار اليوم: ≈ 2.71 مليون دولار، منها عمولة 7.5% ≈ 203 ألف دولار. الرقم استرشادي بطبيعته لأنه يتحرك مع الذهب.

## 5. المزامنة اللحظية عند الانتقال للمرحلة التالية

هذه النقطة كانت سؤالك الأدق، وهي منفّذة بدالتين:

| الدالة | ماذا تعيد |
|---|---|
| `tokenValuationUsd(id)` | **قيمة القطعة بسعر المرحلة النشطة الآن.** لحظة انتقال المجموعة للمرحلة 2، ترتفع قيمة كل قطعة مشتراة سابقاً إلى سعر المرحلة 2 تلقائياً — بلا معاملة ولا لقطة بيانات، لأن الحساب يُقرأ من `globalPhase` عند الطلب. |
| `tokenPhaseValueUsd(id)` | قيمة القطعة بوزن الذهب الذي شُترت به (إيصال «اشتريت 0.1 غ»)، ويتحرك مع الذهب فقط. |

الاثنتان تتحدثان لحظياً مع تغيّر سعر الذهب أيضاً. أي واجهة تعرض رصيد المستخدم تستدعي الأولى.

## 6. بوابة المراحل العالمية — كيف لا تُفتح مرحلة قبل استكمال كل الشبكات

المشكلة الحقيقية: لا يمكن لعقد على Ethereum أن يقرأ عدّاد المبيعات على Polygon مباشرة. الحل ثلاثي الطبقات:

1. **على السلسلة (فرض ذاتي):** `setGlobalPhase(N+1)` يرفض التنفيذ إلا إذا كان هذا العقد قد باع **600 قطعة كاملة** من المرحلة الحالية. أي شبكة لم تُكمل حصتها لا تستطيع التقدّم ولو أمرها المالك.
2. **على مستوى المُشغّل:** `scripts/sync-phase.js` يقرأ `syncStatus()` من الاثني عشر عقداً، ولا يرسل الأمر إلا إذا كانت **كلها** `ready_to_advance = true` وكانت على نفس المرحلة. إن بقي أي عقد، يطبع اسم الشبكة وعدد القطع المتبقية ولا يغيّر شيئاً.
3. **مفتاح طوارئ:** `forceGlobalPhase` موجود فقط لتفادي توقف المجموعة إذا تعطّلت شبكة (RPC ميت أو سوق ميت)، ويُطلق حدثاً مميزاً `PhaseForced` ليكون القرار مرئياً على السلسلة. لا تستخدمه إلا وأنت قاصد.

النتيجة العملية: المرحلة 2 لا تفتح إلا بعد بيع 7,200 قطعة (600 × 12)، والمرحلة الخامسة لا تبدأ إلا بعد 28,800 قطعة. هذا هو «البحث عن القطع داخل الشبكات» الذي طلبته: الندرة تُدار عالمياً، لا شبكةً بشبكة.

## 7. العمولات

| النوع | النسبة | المستلم | التوقيت |
|---|---|---|---|
| عمولة البيع الأول | **7.5%** | `0x04A94492A889403d64f0120C3150c6A20D2FAfC4` | تُحوَّل فور كل عملية شراء |
| عائد البيع الثانوي (ERC-2981) | **7.5%** | نفس العنوان | عند كل إعادة بيع على المنصات الداعمة |

- النسبة مخزّنة في `COMMISSION_BPS = 750` وثابتة في الكود (لا يمكن للمالك رفعها بعد النشر — ضمانة للمشترين).
- الباقي 92.5% يبقى في العقد ويُسحب إلى `treasury` عبر `withdraw()`؛ غيّره بـ `setTreasury` إلى محفظة متعددة التوقيع.

## 8. الإدراج على المنصات

العقد متوافق مع كل ما تحتاجه المنصات، والبيع **مفتوح من لحظة النشر** (`publicSaleOpen = true`) والنقل غير مقفل (`tradingLocked = false`).

- `tokenURI(id)` = `BASE_URI + id + ".json"` مثل `ipfs://<CID>/2000.json`
- `contractURI()` = ملف JSON باسم المجموعة ووصفها وصورتها
- `royaltyInfo()` = 7.5% لكل منصة تحترم ERC-2981
- المجموعة قابلة للإدراج على OpenSea وBlur وMagic Eden وRarible وElement وOKX وغيرها **على الشبكات التي تدعمها تلك المنصة**؛ التوافق مضمون على مستوى المعيار، وأما توفّر الشبكة في المنصة فيُراجع في صفحتها.
- خطوات الإدراج: نشر → تعيين `BASE_URI` و`CONTRACT_URI` → من لوحة المنصة: «Import collection» بعنوان العقد → الموافقة على `setApprovalForAll` من واجهة المنصة نفسها (لم أضع عناوين مشغّلي المنصات داخل الكود عن قصد: الموافقة على عنوان خاطئ = منح صلاحية سحب قطعك لطرف مجهول).

## 9. النشر

### أ) عبر Remix (الأسهل، ملف واحد في كل مرة)

1. افتح `contracts/ASA_01_Ethereum.sol` في Remix، اختر Compiler `0.8.28`، Optimizer مفعّل بـ 200.
2. Environment: Injected Provider، والشبكة المطابقة للملف.
3. Deploy بلا أي وسيط (البيع يفتح تلقائياً).
4. استدعِ `reserveMint(250)` **ثماني مرات** لتسليم الـ2000 قطعة للمحفظة `0x3756…f21E`.
5. `setBaseURI("ipfs://<CID>/")` ثم `setContractURI("ipfs://<CID-json>")`.
6. كرّر مع بقية الملفات على شبكاتها.

### ب) عبر السكربت (12 شبكة بأمر واحد)

```bash
npm install
cp .env.example .env      # ضع PRIVATE_KEY و BASE_URI و CONTRACT_URI
npm run deploy                       # كل الشبكات المضبوطة
npm run deploy -- --only 1,2         # Ethereum و Base فقط
npm run status                       # لوحة حالة كاملة
npm run sync-phase                   # تقرير جاهزية المراحل (آمن)
npm run sync-phase -- --execute      # الانتقال عند اكتمال كل الشبكات
```

`deploy.js` يمنع النشر على شبكة خاطئة، ينفّذ الحجز على 8 دفعات (لأن سكّ 2000 مرة واحدة لا يتجاوز حد الغاز على Avalanche)، ويكتب العناوين في `deployments.json`.

## 10. الغاز المقاس فعلياً (من الاختبار)

| العملية | الغاز |
|---|---|
| نشر العقد | 3,535,817 |
| الحجز 250 قطعة (×8) | 599,712 لكل دفعة |
| شراء قطعة واحدة | 182,544 |
| تحديث سعر الذهب | 29,873 |

الإجمالي لكل شبكة ≈ **7.98 مليون غاز**. على Base وOptimism تكلفة رمزية، وعلى Ethereum عند 3 gwei ≈ 0.024 ETH. جهّز في المحفظة ما يكفي: ~0.05 ETH على Ethereum، و0.01 ETH على كل L2، و~0.1 BNB، و~1 POL، و~0.5 AVAX.

## 11. الأمان

- `nonReentrant` على الشراء والسحب، واسترجاع تلقائي للزيادة في `msg.value`.
- فرض سقف المحفظة (10 لكل مرحلة) وسقف المعاملة (5) قابلين للتعديل.
- قراءة الأوراكل بـ `staticcall` مع فحص طول البيانات وحداثتها (3 ساعات) وحدود عقلانية للسعر — عنوان خاطئ أو أوراكل متوقف لا يُسقط البيع، بل يتحول للاحتياطي.
- الملكية: انقلها إلى محفظة متعددة التوقيع بعد النشر (`transferOwnership`)؛ هي التي تتحكم في `setGlobalPhase` و`withdraw` والميتاداتا.
- لا تشارك `PRIVATE_KEY`، ولا ترفع `.env` إلى GitHub (مستبعد في `.gitignore`).

## 12. ما يجب حسمه قبل النشر

1. **AIDB**: رقم السلسلة وعملة الغاز ونطاق RPC — حالياً `chainId = 0` (بلا تحقق).
2. **Robinhood Chain**: رقم السلسلة الرئيسية لم يتأكد (تيستنت = 46630) — حالياً `chainId = 0`.
3. **`CONTRACT_URI`**: يجب أن يكون ملف JSON حقيقياً؛ ملف الصورة القديم لن يعرض اسم المجموعة على OpenSea.
4. **`BASE_URI`**: مجلد IPFS فيه `<id>.json` لكل رقم حتى 59,999 (الملفات الميتاداتا الحالية غير صالحة لهذا الترقيم).
5. **أوراكل Scroll و Blast**: يُفضّل ربطهما بعنوان Chainlink صحيح عبر `setNativeFeed`.

## 13. ما تم اختباره (48 فحصاً، كلها ناجحة)

نُشر العقد على EVM محلي في نسختَي Ethereum (0–4999) و Scroll (40000–44999) وتم التحقق من: فتح البيع فور النشر، الحجز 2000 للمحفظة المحددة، رفض الشراء قبل اكتمال الحجز، سكّ الرقم 2000 كأول بيع على Ethereum و42000 على Scroll، العمولة 7.5% تصل فوراً، استرجاع الزيادة، سقف المحفظة، إغلاق المرحلة عند 600، رفض التقدّم قبل استكمال الحصة، مضاعفة السعر عند المرحلة 2، إعادة تقييم القطع القديمة لحظياً، رفض تخطي المراحل، صعود وهبوط السعر مع الذهب، الأوراكل المتقادم يعود للاحتياطي، عائد 7.5% على إعادة البيع، النقل والتداول، وقفل التداول عند الحاجة.


## 14. ترتيب المستودع

```
contracts/    12 ملف عقد، واحد لكل شبكة (هذه هي الملفات التي تنشرها)
artifacts/    ABI + بايت كود جاهز لكل شبكة (يستخدمه سكربت النشر بلا حاجة لترجمة)
abi/          ABI موحّد لكل الشبكات (نفس الواجهة)
config/       networks.json: الأرقام والنطاقات وعناوين RPC
scripts/      deploy.js · sync-phase.js · update-gold.js · status.js
docs/         RANGES.md: جدول النطاقات الكامل من رقم إلى رقم
```

- الملف القديم `AwsanSultanArtSovereign.sol` (v11) في جذر المستودع يجب حذفه أو نقله إلى `archive/` حتى لا يُنشر بالخطأ؛ لا علاقة له بهذه النسخة.
- بعد أول نشر يُنشأ `deployments.json` تلقائياً (عناوين العقود) ويُرفع إلى المستودع كسجل.

---

**الملكية الفكرية:** ENG. AWSAN ADEL ABDULBARI AHMED SULTAN — `github.com/awsanadelabdulbariahmedsultan-art/ASA-AWSAN-SULTAN-ART-NFT`
