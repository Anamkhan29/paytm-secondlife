# SecondLife — Paytm Build for India AI Hackathon, Gurugram
Independent, concept-stage demo for the wallet adoption problem statement.
## Run
Open index.html in any modern browser. To serve locally: python3 -m http.server 8080 --directory .
## Demo
Choose a sample item, confirm ownership, estimate its range, accept a seeded buyer offer, confirm handover, and spend proceeds with a sample merchant. Review impact metrics. Reset clears local demo state.
## Implementation and limits
Buildless HTML/CSS/JavaScript. Lightweight multinomial Naive Bayes-style text categorization uses a small seeded vocabulary; indicative values are deterministic condition-weighted sample comparables. Uploaded photos stay in the browser and are used for preview only. There is no Gemini multimodal image analysis in this version. Buyer offers, ledger and payments are simulated, and data persists only in localStorage. No live Paytm affiliation, API, payment processing, KYC, marketplace or backend. Real integration requires server-side authentication, verified offers, secure double-entry ledger, fraud protection and applicable regulatory authorisations. The planned full-stack version uses Spring Boot, MySQL, and Gemini.
