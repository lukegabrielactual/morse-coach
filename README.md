# ⚡ Morse Coach


**~Duolingo for Morse Code**


A vibecoding project to learn Morse code the right way. I kept blowing up my friends in *Keep Talking and Nobody Explodes* because I couldn't handle the Morse modules. Existing trainers online didnt work for me —  So I built this.


## 🌐 Website

Live at **[morsecoach.com](https://morsecoach.com)** *(once the domain is configured — see [Deploying](#-deploying))*.

The site is two static files, no build step:

- `index.html` — landing page (features, how it works, the research)
- `app.html` — the trainer itself


## 🚀 Try It


- **Frequency-based learning** — Start with E and T (dot and dash), add more letter and build into words and short phrases as you master them
- **Learning based progression** — 90% accuracy over 50 attempts to unlock new letters
- **Audio-learning** — Hear the code, type what you heard, learn the difference
- **Visual learning dots & dashes** — See patterns animate as they play
- **Instant feedback** — Hear what you typed vs. the correct answer
- **Auto-replay** — Sound repeats if you don't answer, reveals after 10 replays
- **Words at 3+ letters** — Once you know enough letters, practice with real words
- **Full control** — Click any letter to jump to that level
- **Struggle detection** — Suggests going back if you're having trouble
-


## 🧠 Based on Research


This trainer incorporates features based on studies about how we learn and an adaptation of the Koch method for learning More Code :


- **Multi-modal learning** — Combining audio + visual + motor/tactile (typing) creates stronger neural pathways
- **Retrieval practice** — Being tested on material improves retention (testing effect)
- **Spaced repetition** — Struggling letters get more practice
- **Immediate feedback** — Know right away if you're correct, classic studies on reinforcement show the sooner the
- **Optimal challenge** — Difficulty adjusts to keep you in the learning zone


## 🚀 Getting Started


Just visit **[morsecoach.com](https://morsecoach.com)** — or run it locally. No server, no build, no dependencies:


```bash
git clone https://github.com/lukegabrielactual/morse-coach.git
open morse-coach/index.html   # landing page
open morse-coach/app.html     # jump straight to the trainer
```


## 🌍 Deploying (Cloudflare Pages)

The site is plain static files, so it deploys to **Cloudflare Pages** with no build step. Everything — hosting, DNS, and SSL — lives in one Cloudflare account.

**1. Register the domain** (one-time, dashboard only): in Cloudflare, **Domain Registration → Register Domains**, search `morsecoach.com`, and complete checkout (~$10/yr for `.com`). This adds the zone to your account automatically.

**2. Create the Pages project** — connect this repo:

- Cloudflare dashboard → **Workers & Pages → Create → Pages → Connect to Git**
- Pick `lukegabrielactual/morse-coach`, production branch `main`
- Build settings:
  - **Framework preset:** `None`
  - **Build command:** *(leave empty)*
  - **Build output directory:** `/`

Cloudflare rebuilds and redeploys on every push to `main`.

**3. Add the custom domain** — in the Pages project → **Custom domains → Set up a domain** → `morsecoach.com` (and `www.morsecoach.com`). Because the domain is in the same account, Cloudflare creates the DNS records and provisions SSL for you.

Until the custom domain is attached, the site is live at the project's `*.pages.dev` URL.

<details>
<summary>Alternative: deploy from GitHub Actions with Wrangler</summary>

Instead of Cloudflare's Git integration, you can deploy from CI via
[`.github/workflows/deploy-cloudflare.yml`](.github/workflows/deploy-cloudflare.yml).
It runs on every push to `main` and uses [`cloudflare/wrangler-action`](https://github.com/cloudflare/wrangler-action)
to `pages deploy`. Add two repo secrets (**Settings → Secrets and variables → Actions**):

- `CLOUDFLARE_API_TOKEN` — scoped token with **Account → Cloudflare Pages → Edit** (add **Zone → DNS → Edit** + **Zone → Zone → Read** if you also manage DNS from CI)
- `CLOUDFLARE_ACCOUNT_ID` — your account ID (Cloudflare dashboard → any domain → **API → Account ID**)

The token lives only in GitHub secrets — never in the repo or logs. Pick **one** path: the dashboard Git integration above *or* this workflow, not both.
</details>


## 🎮 How It Works


1. Start with **E** (·) and **T** (—)s
2. Listen → Type → Get feedback (chime for correct, buzz for wrong)
3. Reach 90% accuracy over 50 attempts → unlock the next letter
4. Progress to words and phrases as you learn more letters


**Helpful features:**
- Sound loops continuously until you answer
- Hints reveal letters after 15 seconds if you're stuck 
- Auto-pauses after 60 seconds of inactivity
- Click any letter in the reference to hear it


## 🛠️ Tech


Single HTML file, vanilla JS, Web Audio API. No dependencies, works offline.


## 📝 License


MIT


---


*Built with Claude and frustration at virtual bombs.*
