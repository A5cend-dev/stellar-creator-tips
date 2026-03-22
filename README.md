# stellar-creator-tips
Instant, borderless fan-to-creator tipping platform powered by the Stellar network
mpowering creators to receive instant, borderless tips from their fans — with zero middlemen and near-zero fees using the Stellar network.

![Stellar](https://img.shields.io/badge/Stellar-Network-blue?logo=stellar)
![License](https://img.shields.io/badge/license-MIT-green)

---

## 📌 Overview

Traditional creator monetization platforms take 20–50% in fees and delay payouts for weeks. This platform lets fans send microtips directly to creators' Stellar wallets — instantly, globally, for fractions of a cent in fees.

### Key Features
- **Instant Tip Delivery** — Fans tip, creators receive in seconds
- **Tip Buttons & Widgets** — Embeddable tip button for any website
- **Creator Profiles** — Public pages with tip history & support leaderboard
- **Custom Messages** — Fans attach notes to their tips
- **Goal Setting** — Creators set funding goals (album, course, etc.)
- **Multi-Asset Tips** — Accept XLM, USDC, or custom fan tokens
- **Top Supporter Badges** — Gamify fan engagement
- **Monthly Recap** — Earnings summary with analytics

---

## 📁 Folder Structure

```
stellar-creator-tips/
├── backend/
│   ├── src/
│   │   ├── routes/
│   │   │   ├── creators.js        # Creator profile management
│   │   │   ├── tips.js            # Tip submission & history
│   │   │   ├── goals.js           # Funding goal tracking
│   │   │   └── analytics.js       # Earnings dashboard data
│   │   ├── services/
│   │   │   ├── stellarService.js  # Payment processing
│   │   │   ├── webhookService.js  # Real-time tip notifications
│   │   │   ├── analyticsService.js
│   │   │   └── emailService.js    # Tip notification emails
│   │   ├── models/
│   │   │   ├── Creator.js
│   │   │   ├── Fan.js
│   │   │   ├── Tip.js
│   │   │   ├── Goal.js
│   │   │   └── Badge.js
│   │   └── middleware/
│   │       ├── creatorAuth.js
│   │       └── rateLimit.js       # Prevent tip spam
│   └── config/
│
├── frontend/
│   └── src/
│       ├── components/
│       │   ├── TipButton/         # Embeddable widget
│       │   ├── CreatorCard/
│       │   ├── GoalProgress/
│       │   ├── SupporterWall/     # Top fans leaderboard
│       │   ├── TipModal/
│       │   └── EarningsSummary/
│       ├── pages/
│       │   ├── CreatorProfile.jsx # Public creator page
│       │   ├── Dashboard.jsx      # Creator earnings view
│       │   ├── Explore.jsx        # Discover creators
│       │   └── Onboarding.jsx
│       ├── hooks/
│       │   ├── useTip.js
│       │   ├── useCreator.js
│       │   └── useGoal.js
│       └── utils/
│           ├── stellar.js
│           └── embedWidget.js     # Embed code generator
│
├── docs/
│   ├── CREATOR_ONBOARDING.md
│   ├── EMBED_GUIDE.md             # How to add tip button to websites
│   └── API.md
│
└── tests/
```

---

## 🚀 Getting Started

```bash
git clone https://github.com/your-org/stellar-creator-tips.git
cd stellar-creator-tips && npm install
cp .env.example .env && npm run dev
```

---

## 🔗 Embed Your Tip Button

```html
<!-- Add this to any webpage -->
<script src="https://stellar-tips.app/widget.js"></script>
<stellar-tip-button creator="@yourhandle" asset="USDC" />
```

---

## 📄 License

MIT © 2025 — Built on the Stellar Network
