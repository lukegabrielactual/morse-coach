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


## 🌍 Deploying

The site deploys to **GitHub Pages** via [`.github/workflows/deploy-pages.yml`](.github/workflows/deploy-pages.yml) on every push to `main`. To go live:

1. **Enable Pages:** repo **Settings → Pages → Build and deployment → Source: GitHub Actions**.
2. **Register the domain:** `morsecoach.com` (or edit the [`CNAME`](CNAME) file to your own).
3. **Point DNS** at GitHub Pages:
   - Apex (`morsecoach.com`) → four `A` records: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `www` → `CNAME` to `lukegabrielactual.github.io`
4. In **Settings → Pages**, set the custom domain to `morsecoach.com` and enable **Enforce HTTPS**.

> **Order matters:** register the domain and point DNS *before* merging the `CNAME` to `main`. A live `CNAME` for an unregistered domain will make the default `github.io` URL redirect to a domain that doesn't resolve yet. If you'd rather not use a custom domain at all, delete `CNAME` and the site stays at `https://lukegabrielactual.github.io/morse-coach/`.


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
