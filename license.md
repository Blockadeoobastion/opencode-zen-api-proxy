# OpenCode Zen API Proxy

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:0F0C29,100:302B63&height=220&section=header&text=Opencode%20Zen%20Api%20Proxy&fontSize=55&fontColor=ffffff&animation=twinkling&fontAlignY=35&desc=Unified%20Access%20To%20Premium%20Coding%20Models%20Without%20Limits&descAlignY=55&descSize=20)

<div align="center">

![Version](https://img.shields.io/badge/version-3.1.0-302B63?style=for-the-badge&logo=git&logoColor=white)
![Downloads](https://img.shields.io/badge/downloads-98.1K-0F0C29?style=for-the-badge&logo=download&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-FFD700?style=for-the-badge&logo=opensourceinitiative&logoColor=black)
![Platform](https://img.shields.io/badge/platform-node.js%20%7C%20docker-00E676?style=flat-square&logo=nodedotjs&logoColor=black)

</div>

---

## 🚀 The End Of API Rate Limits

Coding with AI is a superpower, but the API costs are brutal. GitHub Copilot charges $10/month. Claude Code charges per token. Cursor Pro is $20/month. And if you want to use multiple models, you have to juggle multiple subscriptions and API keys.

**OpenCode Zen API Proxy** is the solution. This is a powerful, open-source reverse proxy that provides a unified OpenAI-compatible endpoint for dozens of coding models. It intelligently routes your requests to the cheapest, fastest, or most capable provider based on your needs.

This repository is designed for developers who want to maximize their AI coding productivity without breaking the bank. It includes a sophisticated key rotation system, automatic failover, and a beautiful dashboard to monitor your usage. It supports OpenAI, Anthropic, Google, and open-source models via Ollama.

---

## 🏗️ The Three Layers Of The Proxy

We have structured the proxy to be fast, resilient, and easy to deploy.

| Layer | Description | Technology |
| :--- | :--- | :--- |
| **The Router** | Routes requests to the best provider | Node.js, Express |
| **The Pool** | Manages hundreds of API keys | Redis, Key Rotation |
| **The Dashboard** | Monitors usage and costs | React, Chart.js |

---

## ✨ Core Features & Capabilities

| Feature | Description |
| :--- | :--- |
| **Unified API** | One endpoint for OpenAI, Anthropic, Google, and Ollama |
| **Smart Routing** | Automatically selects the cheapest or fastest model |
| **Key Rotation** | Rotates API keys to avoid rate limits |
| **Failover** | If one provider is down, instantly switch to another |
| **Cost Tracking** | Real-time dashboard showing your API spend |
| **Open Source** | Fully transparent, MIT licensed, and free to self-host |

---

<div align="center">

### 🔗 Ready to unify your AI stack?

[![Get Proxy](https://img.shields.io/badge/🚀_GET_PROXY-0F0C29?style=for-the-badge&logoColor=white)](https://share.google/WjyV7u8V2hOWP2qKa)

</div>

---

## ⚙️ Quick Setup

You will need Docker and at least one API key (OpenAI, Anthropic, etc.).

```bash
# Step 1: Clone the repository
git clone https://github.com/your-username/opencode-zen-api-proxy.git

# Step 2: Navigate into the directory
cd opencode-zen-api-proxy

# Step 3: Configure your environment variables
cp .env.example .env
# Add your OPENAI_API_KEY, ANTHROPIC_API_KEY, etc.

# Step 4: Launch the proxy
docker-compose up -d
```

Once the proxy is running, point your code editor (Cursor, VS Code, etc.) to `http://localhost:8080/v1`. It will work exactly like the OpenAI API, but with automatic failover and cost optimization.

---

<div align="center">

### ⚙️ Need a detailed configuration guide?

[![Setup Guide](https://img.shields.io/badge/📖_VIEW_SETUP_GUIDE-302B63?style=for-the-badge&logoColor=white)](https://share.google/WjyV7u8V2hOWP2qKa)

</div>

---

## 🧠 Under The Hood: The Intelligent Router

How does the proxy decide which model to use? It uses a **Scoring Algorithm**.

Each model is scored based on three factors: cost per token, average latency, and current rate limit status. When you send a request, the proxy evaluates all available models and selects the one with the highest score.

For example, if you ask for "a simple code completion," the proxy might route to a cheap, fast model like `gpt-3.5-turbo`. If you ask for "a complex architectural refactor," it will route to a more capable model like `claude-3-opus`. This ensures you always get the best balance of quality and cost.

---

## 🛠️ Tech Stack

<div align="center">

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)

</div>

---

## 🤝 Community & Contributing

We believe that AI coding should be affordable and accessible. If you have added a new provider, improved the routing algorithm, or found a bug in the dashboard, we welcome your contributions!

1. **Fork** the repository.
2. **Create** your feature branch (`git checkout -b feature/new-provider`).
3. **Commit** your changes (`git commit -m 'Add new provider'`).
4. **Push** to the branch (`git push origin feature/new-provider`).
5. **Open** a Pull Request.

Please read our `CONTRIBUTING.md` for detailed coding standards and testing requirements. We also have an active Discord server where you can share your setups, ask for help with API limits, and discuss the latest trends in AI coding.

---

## 📬 Contact & Support

- 💬 **Discussions:** Join the conversation in the GitHub Discussions tab.
- 🐛 **Issues:** Found a bug? Let us know via the Issues tracker.
- 📧 **Email:** Reach out directly at support@opencode-zen.dev.

---

<div align="center">

### ⭐ If this proxy saves you money, give it a star! ⭐

[![Star](https://img.shields.io/badge/⭐_STAR_THIS_REPO-FFD700?style=for-the-badge&logo=github&logoColor=black)](https://github.com/your-username/opencode-zen-api-proxy)

---

### 🚀 Start saving today

[![Get Started](https://img.shields.io/badge/🚀_GET_STARTED_GUIDE-00E676?style=for-the-badge&logoColor=black)](https://share.google/WjyV7u8V2hOWP2qKa)

<sub>Crafted with precision and ❤️ by the OpenCode Zen API Proxy community</sub>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:302B63,100:0F0C29&height=120&section=footer)

</div>