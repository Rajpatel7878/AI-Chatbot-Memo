# 🧠 Memo AI

A sleek, dark-themed AI chat assistant powered by **Groq** (LLaMA, Mixtral, Gemma models) — built as a single HTML file with zero dependencies to install. Fully responsive across desktop, tablet, and mobile.

🔗 **Live Demo:** [https://superlative-crostata-83c6ea.netlify.app](https://superlative-crostata-83c6ea.netlify.app)

---

## ✨ Features

| Feature | Details |
|---|---|
| 🤖 **Multiple AI Models** | Switch between LLaMA 3.1 8B, LLaMA 3.1 70B, Mixtral 8x7B, Gemma 2 9B |
| 🧠 **Smart Memory** | Automatically extracts and remembers your name, job, location, interests, age, and tech stack from conversation |
| 💬 **Chat History** | Stores up to 20 sessions in `localStorage` — persists across page reloads |
| 📝 **Markdown Rendering** | Full markdown support via `marked.js` — code blocks, tables, lists, bold, italics |
| 📋 **Copy to Clipboard** | Copy any message or code block with one click |
| 🔄 **Regenerate** | Resend the last user message to get a fresh AI response |
| 📤 **Export Chat** | Download any conversation as a `.txt` file |
| 📱 **Fully Responsive** | Works on desktop, tablet, and mobile with an adaptive sidebar |
| ⌨️ **Keyboard Shortcuts** | `Enter` to send, `Shift+Enter` for new line |

---

## 🛠️ Tech Stack

- **Frontend:** Vanilla HTML, CSS, JavaScript (no frameworks)
- **AI Backend:** [Groq API](https://groq.com) via a Cloudflare Worker proxy
- **Icons:** [Tabler Icons](https://tabler-icons.io)
- **Fonts:** Inter (Google Fonts)
- **Markdown:** [marked.js](https://marked.js.org)
- **Storage:** Browser `localStorage` (no backend/database needed)
- **Hosting:** Netlify (static site)

---

## 🧠 Memory System

Memo automatically picks up personal details from your messages using regex pattern matching:

| What it detects | Example phrase |
|---|---|
| **Name** | "My name is Raj" / "Call me Raj" |
| **Job** | "I'm a developer" / "I work as a designer" |
| **Interests** | "I love music" / "I enjoy cooking" |
| **Tech stack** | "I'm learning Python" / "My favourite language is React" |
| **Location** | "I'm from Kanpur" / "I live in Delhi" |
| **Age** | "I'm 22 years old" |

Remembered items appear as chips in the sidebar and are injected into every AI system prompt automatically. You can delete any memory chip at any time.

---

## 🤖 AI Models

| Model | Best For |
|---|---|
| `llama-3.1-8b-instant` | Fast, everyday questions |
| `llama-3.1-70b-versatile` | Complex reasoning, longer answers |
| `mixtral-8x7b-32768` | Long context, document tasks |
| `gemma2-9b-it` | Lightweight, efficient responses |

All models are served via **Groq** — known for extremely fast inference speeds.

---

## 🚀 Setup & Deployment

### Run Locally
No build step needed. Just open `index.html` in your browser:

```bash
git clone https://github.com/YOUR_USERNAME/memobot.git
cd memobot
open index.html
```

### Deploy to Netlify
1. Fork or clone this repo
2. Go to [netlify.com](https://netlify.com) → **Add new site** → **Import from Git**
3. Select your repo — Netlify will auto-detect it as a static site
4. Click **Deploy** ✓

### Deploy to GitHub Pages
1. Go to your repo → **Settings** → **Pages**
2. Set source to `main` branch, `/ (root)`
3. Save — your site will be live at `https://YOUR_USERNAME.github.io/memobot`

---

## ⚙️ Architecture

```
User Browser
     │
     ▼
index.html  (UI + Logic)
     │
     ▼
Cloudflare Worker (proxy)
     │
     ▼
Groq API  (LLM inference)
```

The Cloudflare Worker acts as a proxy to:
- Keep the Groq API key server-side (not exposed in browser)
- Handle CORS for the browser fetch requests

---

## 📁 Project Structure

```
memobot/
├── index.html     # Entire app — HTML, CSS, JS in one file
└── README.md      # This file
```

---

## 📱 Responsive Breakpoints

| Breakpoint | Behaviour |
|---|---|
| `> 680px` | Full layout with persistent sidebar |
| `≤ 680px` | Sidebar hidden, hamburger menu to toggle |
| `≤ 480px` | Status pill hidden, buttons icon-only |
| `≤ 380px` | Avatars hidden for maximum message width |

---

## 🔮 Possible Improvements

- [ ] User authentication + cloud sync for chat history
- [ ] File/image upload support
- [ ] Voice input via Web Speech API
- [ ] Themes (light mode toggle)
- [ ] Conversation search
- [ ] Custom system prompt editor
- [ ] PWA support (installable on mobile)

---

## 📄 License

MIT — free to use, modify, and deploy.

---

Built with ❤️ using Groq + Vanilla JS
