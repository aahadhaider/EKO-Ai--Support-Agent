# EKO AI Support Agent 🤖

An AI-powered customer support agent for EKO micro-entrepreneurs — built with Claude AI and OpenClaw. It answers FAQs instantly, logs every query, and automatically escalates critical cases to human agents.


---

## What it does

EKO serves thousands of micro-entrepreneurs across India. When they have questions about transactions, accounts, or services — they need fast, accurate answers. This agent handles that automatically.

- Answers support queries instantly using EKO's real FAQ knowledge base
- Categorises every question into Account, Transactions, Services, Technical, or Commissions
- Detects high-risk situations and escalates them to human agents automatically
- Logs every interaction with category and timestamp in real-time
- Maintains full conversation context across the session

---

## Features

### AI-powered chat
The agent is trained on EKO's complete FAQ knowledge base and answers questions about MPIN reset, AePS availability, daily transaction limits, commission rates, wallet withdrawals, micro-loans, and more.

### Smart escalation engine
The agent automatically detects cases that need a human and escalates with a clear reason:
- Transaction disputes above ₹10,000
- Account suspended for fraud investigation
- Aadhaar misuse or data privacy concerns
- Loan application rejection disputes
- Customer threatening legal action
- System-wide outage reports

### FAQ log
Every question is logged with its category and timestamp so you can track what your customers are asking most.

### Live stats
Real-time counters show total questions handled, AI-resolved count, and escalations raised.

---

## Tech stack

| Layer | Technology |
|---|---|
| AI Model | Claude Sonnet (Anthropic) |
| Platform | OpenClaw AI |
| Frontend | HTML, CSS, JavaScript |
| API | Anthropic `/v1/messages` |
| Hosting | GitHub Pages |

---

## Project structure

```
eko-ai-support-agent/
│
├── index.html          # Main app — chat UI, FAQ log, escalation panel
├── faqs.md             # EKO knowledge base (source of truth for the agent)
└── README.md           # This file
```

---

## Getting started

### 1. Clone the repo

```bash
git clone https://github.com/YOUR_USERNAME/eko-ai-support-agent.git
cd eko-ai-support-agent
```

### 2. Add your Anthropic API key

The app calls the Anthropic API. For local development, you can add your key directly. For production, use a backend proxy to keep it secure — never expose API keys in frontend code.

Open `index.html` and find the fetch call:

```javascript
const response = await fetch("https://api.anthropic.com/v1/messages", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "x-api-key": "YOUR_API_KEY_HERE",   // add your key here for local use only
    "anthropic-version": "2023-06-01"
  },
  ...
});
```

Get your API key at [console.anthropic.com](https://console.anthropic.com).

### 3. Open in browser

```bash
open index.html
```

Or simply drag `index.html` into your browser.

---

## Customising the knowledge base

All FAQ content lives in the system prompt inside `index.html`. To update it with your own FAQs:

1. Open `index.html`
2. Find the `SYSTEM` constant near the top of the `<script>` block
3. Edit the FAQ content between the backticks
4. Add or remove escalation rules in the `ESCALATION RULES` section

Example escalation rule format:
```
- Transaction dispute involving amount > ₹10,000
- Account suspended for fraud investigation
- Customer threatening legal action
```

---

## Deploying to GitHub Pages

1. Push your code to GitHub
2. Go to your repo → Settings → Pages
3. Set source to `main` branch → `/root` folder
4. Save — your app goes live at:

```
https://YOUR_USERNAME.github.io/eko-ai-support-agent
```

> **Note:** For production use, set up a backend proxy (Node.js/Express or serverless function) to protect your Anthropic API key. Never expose it in client-side code on a public site.

---

## Screenshots

| Chat + FAQ Log | Escalation triggered |
|---|---|
| Agent answers MPIN reset query | Agent escalates ₹18,000 dispute |

---

## Roadmap

- [ ] Hindi / bilingual support
- [ ] Export FAQ log as CSV
- [ ] WhatsApp integration
- [ ] Backend proxy for secure API key handling
- [ ] Analytics dashboard for most-asked questions
- [ ] Multi-agent handoff (AI → human → AI)

---

## Contributing

Pull requests are welcome. For major changes, open an issue first to discuss what you'd like to change.

1. Fork the repo
2. Create your feature branch (`git checkout -b feature/hindi-support`)
3. Commit your changes (`git commit -m 'Add Hindi language support'`)
4. Push to the branch (`git push origin feature/hindi-support`)
5. Open a pull request

---

## License

MIT — free to use, modify, and distribute.

---

## Built by

Made with Claude AI + OpenClaw · For India's micro-entrepreneur fintech ecosystem 🇮🇳

---

> If this project helped you, give it a ⭐ on GitHub — it helps others find it too.
