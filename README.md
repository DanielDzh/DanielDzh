### Hi, I'm Daniel 👋

**Frontend, Mobile & AI Fullstack Developer** · React · React Native · Next.js · TypeScript · Supabase · Vinnytsia, Ukraine 🇺🇦

For about 5 years I've been shipping production web and mobile apps: a Nordic social network
with 200,000+ users, a crypto wallet and exchange, and websites for companies and a charity
foundation. Now I also build AI products end to end, from the database to the interface. I care about interfaces that feel fast and polished, and about
codebases the next developer is happy to open.

**AI is my everyday colleague.** I work side by side with Claude Code, and together we
build projects of any size, from a weekend mobile game to a product heading for a paid launch.

---

#### 🤖 Working with AI

I don't use AI as fancy autocomplete. I work with it the way I'd work with a teammate:
we discuss the approach, split the work and review each other. What that looks like day to day:

- 📝 **Specs and plans first.** We brainstorm a feature, write a design spec and a step-by-step plan, and only then write code
- 🧪 **Test-driven.** Tests come first, and the agent implements until they pass
- 🧠 **Project memory.** `CLAUDE.md` / `AGENTS.md` hold conventions, styling rules, git strategy and library versions
- 🎨 **Figma → code** through the Figma MCP server
- 📚 **Up-to-date docs** for any library through Context7, so no outdated APIs
- 🌐 **Real-browser checks** with Playwright: the agent opens the page and checks the UI itself
- 👥 **Custom subagents** for code review, QA (writes and runs tests) and research
- ⚙️ **Custom skills** for commits in the team format, Docker deploys to a VPS, and git worktrees for running several agents in parallel
- 🔒 **Secret scanning** of the full git history before any repo goes public

---

#### 💼 Production work

**In a product team**

- **Paradigma AI** (current, part-time) — multi-tenant B2B platform for sales teams, already used
  by client companies. I work on the module system that switches paid features on per company,
  email invitations and access roles, the platform admin panel, an internal CRM module with
  warehouses and products, and the design system. *Next.js · TypeScript · Supabase*
- **Hudd** — Nordic neighbourhood social network with 200,000+ users, verified by Nordic eID,
  and a chronological, algorithm-free feed. I built 20+ screens of the React Native app:
  onboarding, chats, posts, events and business accounts.
  [App Store](https://apps.apple.com/no/app/hudd-nordic-social-media/id6503947586) ·
  [Google Play](https://play.google.com/store/apps/details?id=com.hudd.hudd) ·
  [Web](https://hudd.no/auth)
- **[EEX Wallet](https://eexwallet.eu/)** — digital wallet for crypto: storage, exchange
  between crypto and UAH / EUR / USD, fast transfers and business payments. I was one of the
  main developers in a team of four frontend engineers and mentored a junior: biometrics,
  transactions, and a native Android module that hides the screen in the background and blocks
  screenshots.

**Built solo**

- **[Mercy Chain](https://www.mercychain.org/)** — multilingual website for a charity
  foundation with PayPal donations. Next.js · i18n · SCSS ·
  [source](https://github.com/DanielDzh/mercy_next)
- **[Hudd landing](https://joinhudd.com/en)** — marketing website for the Hudd app.
- **[RubiDT](https://rubidt.com/)** — website for a software development company. Next.js

---

#### 🧪 Own products

- **[Drive CRM](https://github.com/DanielDzh/drive-crm-showcase)** — CRM for car salespeople that
  keeps in touch with customers for years: scheduled follow-ups, two-way SMS, AI replies and
  mandatory two-step sign-in. In daily use by a real salesperson.
  *Next.js · TypeScript · Supabase (RLS, MFA) · Twilio · OpenAI · Web Push*
- **[Jarvis](https://github.com/DanielDzh/jarvis-showcase)** — my personal AI assistant and daily
  planner: goals, habits, iCloud calendar sync, a morning brief, and a chat with memory and voice.
  I use it every day.
  *Next.js · TypeScript · Supabase · Claude API · CalDAV · Web Push*
- **[TalkMate](https://github.com/DanielDzh/talkmate-showcase)** — AI English conversation
  partner in Telegram. Talk by voice or text, get natural replies adapted to your level,
  plus corrections with explanations, role-play missions and spaced-repetition vocabulary.
  Heading to a public launch.
  *TypeScript · Node.js · grammY · OpenAI (gpt-4o-mini, Whisper) · Cartesia TTS · SQLite · Docker*
  **[→ Try the bot](https://t.me/talkmate_practice_bot)**
- **[Anonymous Voting](https://github.com/DanielDzh/anonymous-voting)** — anonymous elections
  for live events: people join by QR from their phones, vote in one of 22 themes (incl. 3D
  mini-games: bowling, darts, hoops), and the results are revealed on the projector with an
  animated 3D show. Only aggregate counts are stored, never who voted for whom.
  *Next.js 16 · React 19 · TypeScript · Three.js · Web Audio · PostgreSQL (Neon) · Drizzle · Vercel*
  **[→ Live demo](https://anonymous-voting-rouge.vercel.app)**
- **[Wordle UA](https://github.com/DanielDzh/wordle-ukr)** — Wordle in Ukrainian for
  iOS and Android, built test-first and in the open, AI workflow included.
  *Expo · React Native · TypeScript · NativeWind · Reanimated · Jest + RNTL*
- **[Moodle Deadlines](https://github.com/DanielDzh/moodle-deadlines)** — every assignment
  from every Moodle course on one page, from the most urgent to the furthest away: days-left
  counters, "burning" deadlines, real submission status, course filters. A static site that
  talks to Moodle straight from the browser, plus optional Telegram reminders (a Cloudflare
  Worker with a database) that ping you 24 h and 3 h before a deadline.
  *React 19 · TypeScript · Vite · Moodle Web Services · Cloudflare Workers + D1 · grammY · Vitest · Playwright*
  **[→ Live site](https://moodle-dedlainy.tinyapp.workers.dev)**
- **Taxi Journal** — shift journal for taxi drivers in Telegram and on the web: a live shift
  timer, net income per hour and per kilometre, charging costs for electric cars, daily goals
  and Excel export.
  *Next.js 16 · TypeScript · Supabase · Telegram Mini App · grammY*
  **[→ Open the bot](https://t.me/taxi_journal_bot)** · **[Website](https://taxi-journal.vercel.app)**

---

#### 🛠 Toolbox

| | |
|---|---|
| **Mobile** | React Native · Expo · Reanimated · NativeWind |
| **Web** | Next.js · React · TypeScript · Redux · React Query · Tailwind CSS · i18n · SCSS |
| **3D & motion** | Three.js · Web Animations · Web Audio |
| **Testing** | Vitest · Jest · React Native Testing Library |
| **Backend & infra** | Node.js · PostgreSQL · Supabase · Drizzle · SQLite · Cloudflare Workers · Docker · GitHub Actions · Turborepo · Vercel |
| **AI** | Claude Code · Claude API · OpenAI API (structured outputs, Whisper) · TTS |

---

#### 📫 Let's talk

Open to **Frontend / React Native / AI Fullstack** roles, remote.
[LinkedIn](https://www.linkedin.com/in/daniel-dzhyzhula-b26817210/)
