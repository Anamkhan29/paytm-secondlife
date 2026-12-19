# Paytm MoneyBridge — Turn eligible rewards into spending power

**Paytm Build for India AI Hackathon · Gurugram**

[Live Demo](https://anamkhan29.github.io/paytm-secondlife/) · [GitHub Repository](https://github.com/Anamkhan29/paytm-secondlife)

> Instead of only asking people to add money to a digital wallet, give them a new way to earn it from the things they already own.

SecondLife is an independent, concept-stage circular commerce application that connects resale with digital wallet adoption. It demonstrates how selling unused belongings could create wallet balance that customers can spend with local merchants.

## MoneyBridge — primary hackathon feature

MoneyBridge is a proposed feature inside a digital payments hub. It consolidates **eligible, partner-funded rewards** into a single redemption experience, converts approved sample rewards into wallet balance, and lets the user optionally reserve a portion against a financial goal. SecondLife remains as a secondary demonstration of another wallet funding channel.

### Three wallet growth objectives

| Objective | MoneyBridge demonstration |
| --- | --- |
| Make the wallet the default balance | Convert eligible sample reward points and credits into the existing simulated wallet, then scan and pay using wallet-first checkout. |
| Wallet to BFSI | Explicitly choose how much to reserve from a reward conversion for a user-defined goal. The same goal supports optional educational financial-service previews; no investment, loan, insurance or real account is opened. |
| Merchant and platform play | Partners review and issue one-time sample reward events into a user's inventory. The consumer separately confirms eligible redemption; partner issuance and converted reward value are visible in the merchant hub. |

### Demo flow

1. Open **MoneyBridge** from Home or the sidebar. Five eligible sample sources provide ₹1,500 in potential wallet credits; a store-only voucher is deliberately excluded.
2. Enter a target amount in the reward optimizer. Review the selected combination. The deterministic subset optimizer minimizes excess above the target (or maximizes coverage when the target cannot be reached), breaking equal-value ties by earlier expiration.
3. Review conversion, enter an optional goal allocation, confirm the simulated redemption and check wallet history.
4. Pay a sample merchant via wallet-first checkout. Reserved goal funds are protected from payments.
5. Open **Merchant Hub**, review and confirm a sample partner reward issuance. Return to MoneyBridge to see the new reward. Issuing a reward does not credit the wallet until redemption is confirmed.
6. Review the **Impact** screen for actual demo reward credits, reserved reward balance, partner issuance counts, wallet spending and collections.

### Implementation and limitations

The reward registry, rates, expiry windows and source balances are seeded fictional partner data. The optimizer is an exhaustive subset search over a small sample inventory, not a trained AI model or live API. Reward eligibility, user confirmation, duplicate redemption prevention and wallet accounting are implemented in the browser using localStorage. Every amount is simulated. Production conversion would depend on participating partners, consented account connectivity, verified redemption and settlement terms, secure idempotent backend processing and authorized wallet/payment infrastructure. Do not infer that every gift card, loyalty point or employer benefit is convertible.

## Secondary concept: SecondLife

## Problem statement

**Wallet: Use the Paytm wallet to gain market share — Make the wallet the default balance.**

UPI makes it convenient to pay directly from a bank account. A wallet therefore needs to offer a distinct benefit that encourages customers to keep and spend a balance.

At the same time, selling unused belongings can be inconvenient: owners must estimate prices, prepare listings, find buyers and coordinate a handover.

## Our solution — a proposed integrated Paytm wallet feature

SecondLife is a proposed feature inside Paytm, demonstrated independently in this browser prototype. It connects these two challenges through an AI-assisted resale journey:

1. A customer adds a photo and describes an unused item.
2. The application classifies the item and estimates an indicative value using sample comparable prices.
3. The customer reviews matched, simulated buyer offers and chooses one.
4. Following a simulated verified handover, the sale proceeds are credited to the demo wallet.
5. The customer can use the balance for simulated purchases with everyday merchants.

The core idea is a new source of wallet funding, rather than merely another marketplace for used goods. The same wallet connects three objectives:

- **Wallet default balance:** resale and partner payouts credit the demo wallet; wallet-first and split payment options encourage spend.
- **Wallet to BFSI — AI-Powered Goal Funding:** users describe unused belongings, receive indicative resale estimates ranked against their funding gap, and choose how much of confirmed sale proceeds to earmark for a goal. Existing financial-service previews remain optional and informational; no automatic product purchase.
- **Merchant and platform:** partners submit offers on an active demo listing, platforms can simulate one payout per sample event, and a merchant view shows wallet and UPI collections. The role views use the same local demo ledger rather than separate live accounts.

## Payments hub scope

The independent, mobile-first payments hub demonstrates representative consumer services: sample Scan & Pay, money transfers to fictional contacts and bank recipients, balance/history, demo wallet top-ups and receipts, mobile/DTH/FASTag and electricity/water/gas/broadband/card-bill payments, sample travel and metro checkout, offer discovery and financial-service educational previews. SecondLife is accessible as a feature from the home page instead of being the entire application. A fictional bank balance starts at ₹50,000 and is debited for simulated UPI and wallet top-ups. All recipients and billers are samples; no booking, settlement, real QR, live account, actual reward, actual financial product or real payment is created. This is not a complete Paytm app replica or production integration.

## Key features

| Feature | Prototype implementation |
| --- | --- |
| Item listing | Upload a photo, enter the item name and description, select condition and confirm ownership |
| Assisted categorization | Lightweight text classifier identifies supported product categories |
| Resale valuation | Condition-adjusted price range derived from seeded comparable values |
| Buyer matching | Review and accept simulated resale partner offers |
| Wallet ledger | Credit sale proceeds and prevent a negative wallet balance |
| Merchant checkout | Simulated Scan & Pay with sample merchants, custom amounts, wallet-first UPI split, and downloadable demo receipts |
| AI-Powered Goal Funding | Create a goal and inventory, rank condition-adjusted indicative resale estimates against the funding gap, and allocate confirmed sale proceeds with an explicit editable split |
| BFSI discovery | Connect goal context to optional existing financial-service educational previews; no actual referral or eligibility decision |
| Merchant Hub | Partner-submitted offer, three one-time sample platform payouts and collection breakdown |
| Impact dashboard | Display wallet funding, spending, retained balance, resale-funded goal balance, contributing sales and partner metrics |
| Demo reset | Clear browser-local state and repeat the experience |

## How it works

```mermaid
flowchart TD
    A[Customer adds item details and photo] --> B[Text categorization]
    B --> C[Indicative valuation from sample prices]
    C --> D[Simulated buyer offers]
    D --> E[Customer accepts offer]
    E --> F[Confirm simulated handover]
    F --> G[Credit demo wallet ledger]
    G --> J[Optional sale proceeds allocation to goal]
    J --> K[Goal progress and optional financial-service discovery]
    G --> H[Simulated merchant checkout]
    H --> I[Impact dashboard]
```

### Example customer journey

Anam has a pair of unused wireless headphones in good condition. SecondLife estimates an illustrative resale range of ₹1,200–₹1,500. Anam accepts a sample offer of ₹1,350, confirms a simulated handover and sees ₹1,350 credited to her demo wallet. She can choose to reserve ₹500 for her goal and retain ₹850 as spendable demo wallet balance. Goal recommendations estimate potential funding only; progress changes after a confirmed simulated sale, not after an estimate.

These values are examples from the demo's seeded data, not live market prices or actual payments.

## Technical architecture

```mermaid
flowchart LR
    A[Browser UI: HTML and CSS] --> B[JavaScript application]
    B --> C[Text classifier]
    B --> D[Valuation and offer logic]
    B --> E[Simulated wallet ledger]
    E --> F[Browser localStorage]
    B --> G[Impact calculations]
    A --> H[Local photo preview]
```

| Layer | Current technology |
| --- | --- |
| User interface | HTML5, CSS3 |
| Application logic | Vanilla JavaScript |
| Categorization | Lightweight Naive Bayes-style text classification with a small seeded vocabulary |
| Pricing and buyer matching | Rule-based logic and sample data |
| Persistence | Browser localStorage |
| Deployment | Static web hosting |

## Run locally

Clone the repository:

```bash
git clone https://github.com/Anamkhan29/paytm-secondlife.git
cd paytm-secondlife
```

Open `index.html` in a modern browser, or start a local server:

```bash
python3 -m http.server 8080
```

Then open [http://localhost:8080](http://localhost:8080).

No API key, package installation or build step is required for the current demo.

### Repository structure

```text
paytm-secondlife/
├── index.html    # Application interface
├── style.css     # Responsive visual styling
├── app.js        # Categorization, offers, wallet and analytics
├── .nojekyll    # Static GitHub Pages configuration
└── README.md    # Project documentation
```

## Demo walkthrough

1. Open the live demo, select **Explore SecondLife**, and select **Use sample** for any item.
2. Confirm ownership and select **Estimate & find buyers**.
3. Review the indicative price range and accept a sample offer.
4. Confirm the simulated handover to credit the wallet.
5. In Wallet, choose a demo merchant and select **Simulate scan**, or open a merchant payment directly. Enter a whole-rupee amount; see the wallet/UPI breakdown, confirm the simulated payment, and review or save the receipt. A shortfall is covered by simulated UPI only. Wallet-spend metrics count only the wallet-funded portion. Total funding distinguishes resale, platform payouts and other demo credits; consumer transfers/bills are excluded from the local merchant collection metric.
6. Open **Goal Funding**, set a financial goal, add sample belongings or describe your own, and review the estimated funding plan. Select an item to sell, accept a sample offer, choose the amount to reserve at handover, and confirm. Review actual demo goal progress and remaining spendable balance. Release funds if needed; educational financial-service previews remain optional.
7. In **Merchant Hub**, create a custom partner offer on an active listing, review a sample platform payout and confirm it to replenish the wallet. Review merchant collections.
8. Review the **Impact** dashboard.
9. Select **Reset demo** to try another scenario.

## Business value for Paytm

| Stakeholder | Potential benefit |
| --- | --- |
| Consumers | Easier resale, transparent estimated offers and usable wallet proceeds |
| Resale partners | Access to qualified second-hand goods and new sellers |
| Local merchants | Potential repeat purchases using wallet balance |
| Paytm | Additional wallet funding channel, wallet retention and repeat transactions |

Rather than relying exclusively on cashback or bank-funded top-ups, SecondLife could encourage wallet adoption by creating value from unused items.

### Pilot evaluation

A pilot with participating resale merchants could compare an optional wallet payout against an ordinary payout route and measure:

- Wallet activation rate among completed sellers.
- Average maintained balance and proceeds retained after 7 and 30 days.
- Percentage of sale proceeds spent using the wallet.
- Repeat selling and merchant transaction rates.
- Goal funding conversion: percentage of sellers choosing goal contributions, amounts reserved from resale, and goal completion.
- Time to sale, completion rates, disputes and partner unit economics.

These are proposed success metrics, not results from an actual pilot.

## Trust, privacy and responsible AI

- The customer confirms ownership and selects each offer.
- Valuations are indicative and depend on the available data and condition.
- Uploaded photos are used only for local preview in this version.
- All buyer offers, handovers, QR scan interactions, wallet and UPI payments are simulated. There is no camera access, actual QR decoding or payment processing.
- The prototype collects no bank credentials, UPI PINs or payment account information. Goal funds remain part of the simulated wallet; the ranking uses a lightweight text classifier and seeded comparables, not image recognition or a generative model; product discovery is informational only, with no loan approval, financial advice, policy, investment or real referral. Merchant and consumer roles share the same browser state and are not authenticated.
- A real deployment would require seller and buyer verification, fraud detection, secure settlement, dispute handling, privacy safeguards and applicable payment and wallet approvals.

## Current scope and future roadmap

The deployed version is a functional **browser-based concept prototype**. It is not a live Paytm Wallet integration or a production marketplace.

| Planned enhancement | Proposed technology or approach |
| --- | --- |
| Photo-based product identification | Gemini multimodal API, with user review |
| Market-informed valuation | Verified comparable listings and resale partner quotes |
| Persistent listings and accounts | Spring Boot REST APIs and MySQL |
| Buyer and merchant onboarding | Verified resale and refurbishment partners |
| Secure wallet integration | Authorized payment infrastructure and an auditable server-side ledger |
| Safe fulfilment | Pickup verification, dispute management and fraud prevention |

These roadmap items are planned, not implemented in the current prototype.

## Developer

**Anam Khan**  
[GitHub profile](https://github.com/Anamkhan29)

Built as an independent submission concept for the Paytm Build for India AI Hackathon, Gurugram. Not affiliated with or endorsed by Paytm. No live payments are processed.


