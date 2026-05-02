# 14. Vibe Coding Guide for Beginners — Build KesarVadi from Zero

> **Who this is for:** A college student building their first real website.
> **What "vibe coding" means here:** You don't write the code by hand. You give an AI agent (Cursor, Copilot, Windsurf, Claude Code, Cline, etc.) the spec docs in this folder, run the prompt from [AI_DEVELOPMENT_PROMPTS.md](./AI_DEVELOPMENT_PROMPTS.md), and review/test what it produces. Your job is to be the **pilot**: set up tools, give clear instructions, verify output, fix when it breaks.
> **Promise:** If you follow this doc top-to-bottom, you will end with a live, working e-commerce website on a real domain.

**This guide is organized into 5 parts:**
1. **Part A — Mindset & Tools** (what you need to install and understand before writing a single prompt)
2. **Part B — Account Setup** (Razorpay, Cloudinary, Gmail SMTP, GitHub, domain, VPS)
3. **Part C — Local Development Run** (boot the project on your laptop)
4. **Part D — Phase-by-Phase Execution** (how to actually drive the AI through the 7 phases)
5. **Part E — Going Live** (push to a real server, hook up a real domain, take a real payment)

A **Glossary** is at the end. If a word looks scary, jump there first.

---

## PART A — MINDSET & TOOLS

### A.1 The Vibe Coding Mindset (read this twice)

1. **You are the senior engineer.** The AI is a fast junior who reads exactly what you give it. If you give it vague stuff, you get vague code. If you give it the spec docs in this repo, you get production code.
2. **Small steps, verify each step.** Never tell the AI "build the whole site". Tell it "do Phase 1". Then test Phase 1 works. Then Phase 2. Etc.
3. **Read the error.** When something breaks (it will), copy the **exact error message** and paste it back to the AI with the question "what's wrong and how do we fix it?". 90% of bugs die that way.
4. **The spec docs are the law.** When the AI invents something not in the docs, push back: *"Re-read [03_DATABASE_DESIGN.md](./03_DATABASE_DESIGN.md) — you're using `float` for money but RULE 2 says int64 paise."*
5. **Don't panic on red text.** Red lines in a terminal usually mean "I noticed something", not "the world is ending".

### A.2 Tools to Install on Your Laptop (do this first)

You need **all** of these. Time to install: ~45 minutes.

| # | Tool | Why | Where to get it |
|---|------|-----|-----------------|
| 1 | **Git** | Version control | https://git-scm.com/downloads |
| 2 | **Docker Desktop** | Runs Postgres, Redis, the backend, and the frontend in containers so you don't have to install them one by one | https://www.docker.com/products/docker-desktop/ |
| 3 | **VS Code** | Code editor | https://code.visualstudio.com/ |
| 4 | **Node.js (LTS)** | Required by the Next.js frontend if you ever run it outside Docker; also required by VS Code extensions | https://nodejs.org/ — pick the **LTS** button |
| 5 | **Go** | Required by the backend if you ever run it outside Docker | https://go.dev/dl/ — install the version pinned in [02_TECHNOLOGY_STACK.md](./02_TECHNOLOGY_STACK.md) |
| 6 | **An AI coding agent** | The one that will actually write the code | Pick **one**: Cursor (https://cursor.com), GitHub Copilot in VS Code, Windsurf, Claude Code, or Cline. This guide assumes you have one set up and you know how to chat with it. |
| 7 | **A modern browser** | To test the site | Chrome or Edge (has good DevTools) |
| 8 | **Postman** *(optional but recommended)* | To poke at the backend API directly | https://www.postman.com/downloads/ |

**Verify each install.** Open a fresh terminal (PowerShell on Windows) and paste these one at a time:

```powershell
git --version          # should print git version 2.x
docker --version       # should print Docker version 27.x or newer
docker compose version # should print Docker Compose v2.x
node --version         # should print v20.x or v22.x
go version             # should print go1.26.x
code --version         # should print 1.x.x
```

If any one of these says "not recognized", that tool didn't install correctly. Re-install it before moving on. **Do not skip this.**

### A.3 Start Docker Desktop

After installing Docker Desktop:
1. Launch it from the Start menu.
2. Wait for the whale icon in the system tray to **stop animating** — that means Docker is ready.
3. In a terminal: `docker run hello-world` — should print "Hello from Docker!". If it does, you're good.

> **Windows note:** Docker Desktop may ask you to enable WSL 2. Click "Yes" to everything it asks. If it complains about virtualization, you need to enable **Virtualization** in your BIOS — Google "enable virtualization [your laptop model]".

### A.4 The Spec Docs (your AI's textbook)

This folder has 14 documents (00–13 + this one + AI_DEVELOPMENT_PROMPTS.md). **You don't need to memorize them.** The AI will read them. But you should at least **skim** the first three so you understand what you're building:

- [00_INDEX.md](./00_INDEX.md) — the 12 business rules
- [01_SYSTEM_DESIGN.md](./01_SYSTEM_DESIGN.md) — the big picture
- [05_PROJECT_STRUCTURE.md](./05_PROJECT_STRUCTURE.md) — what folders will exist

Spend 15 minutes here. Then move on.

---

## PART B — ACCOUNT SETUP (do this BEFORE writing any code)

You need accounts and credentials from 5–6 services. Get them all first so you don't have to stop midway. Total time: ~1 hour.

> **Where do credentials go?** Into a single file at the root of the project called `.env`. The AI will create `.env.example` (a template with empty values) in Phase 1. You will then copy it to `.env` and fill in the values you collected here.

### B.1 GitHub (free)

**Why:** Store your code, run CI, deploy from.

1. Sign up at https://github.com if you don't have an account.
2. Create a **new private repository** named `kesarvadi`. Do **not** initialize with a README — we'll push our own.
3. Install the GitHub CLI (https://cli.github.com/) and run `gh auth login` so pushing later is one command.

**You'll need:** Your GitHub username + the repo URL.

### B.2 Razorpay (free test mode)

**Why:** Accept payments. India-only. Test mode is free; only real payouts cost.

1. Sign up at https://razorpay.com → click **Sign Up**.
2. After login, you start in **Test Mode** (top-right toggle says "Test Mode"). Stay there for now.
3. Go to **Settings → API Keys → Generate Test Key**.
4. Copy these two values into a notes file:
   - `RAZORPAY_KEY_ID` — looks like `rzp_test_AbCdEfGh1234`
   - `RAZORPAY_KEY_SECRET` — a longer random string. **Treat this like a password.**
5. Also generate a **Webhook Secret**: **Settings → Webhooks** → **Add New Webhook**.
   - URL: leave as `http://localhost/api/v1/webhooks/razorpay` for now (we'll change to your real domain later).
   - Active Events: tick `payment.captured`, `payment.failed`, `order.paid`, `refund.processed`.
   - Set a secret (any random 32-char string you make up). Save it as `RAZORPAY_WEBHOOK_SECRET`.

**Test card numbers** (use these in test mode — never use real cards):
- Success: `4111 1111 1111 1111`, any future expiry, any CVV, any name.
- Email shortcuts: `success@razorpay` (always succeeds), `failure@razorpay` (always fails).

> **Going live later:** You'll need to complete KYC on Razorpay and switch the dashboard to **Live Mode**. That generates new `LIVE` keys. Replace test keys with live keys in your production `.env` only.

### B.3 Cloudinary (free tier, very generous)

**Why:** Store all product images and videos. We never store media on our server.

1. Sign up at https://cloudinary.com — pick the **Free** plan.
2. After login, on the **Dashboard** you'll see a card called **Account Details** with three values:
   - `CLOUDINARY_CLOUD_NAME` (e.g. `dxyz123abc`)
   - `CLOUDINARY_API_KEY` (numeric)
   - `CLOUDINARY_API_SECRET` (alphanumeric — **treat like a password**)
3. (Optional) Go to **Settings → Upload → Upload presets** and check "Signed" mode is enabled. The Go backend will sign every upload.

### B.4 Gmail SMTP (free, simplest email option)

**Why:** Send order confirmations, password resets, etc.

1. You need a Google account with **2-Step Verification** enabled. Turn it on at https://myaccount.google.com/security if it isn't.
2. Go to https://myaccount.google.com/apppasswords → create a new app password named "KesarVadi".
3. Google gives you a **16-character password** (looks like `abcd efgh ijkl mnop`). **Copy it without spaces** → that's your `SMTP_PASSWORD`.
4. Save:
   - `SMTP_HOST=smtp.gmail.com`
   - `SMTP_PORT=587`
   - `SMTP_USER=youraddress@gmail.com`
   - `SMTP_PASSWORD=abcdefghijklmnop` (no spaces)
   - `SMTP_FROM_EMAIL=youraddress@gmail.com`
   - `SMTP_FROM_NAME=KesarVadi`

> **Limit:** Gmail allows ~500 emails/day. Fine for MVP. Switch to a transactional provider (Resend, SendGrid, AWS SES) before scaling.

### B.5 PostgreSQL & Redis — DO NOT INSTALL

You don't install these. Docker Desktop will run them in containers based on `docker-compose.yml`. The AI will write that file in Phase 1.

You **do** need to invent two passwords now (just type 20+ random characters):

- `DB_PASSWORD=` (e.g. `K3sarV4di_DB_p@ss_9X2mLq8nT4` — invent your own)
- `REDIS_PASSWORD=` (e.g. `R3dis_K3sar_p@ss_8Yt2Nq7Mc1` — invent your own)

Save them. The first time Docker boots Postgres/Redis, these will be set as the passwords. Don't change them later or you'll lock yourself out.

### B.6 JWT Secret

The backend signs tokens with a long random secret. Make one now (any 64+ char random string):

- `JWT_SECRET=` use https://www.random.org/strings/ (generate 4 strings of 20 alphanumeric chars and concatenate).

### B.7 (Optional, only for Going Live) A Domain + a VPS

Skip this part until **Part E**. You don't need it for development.

- **Domain:** Buy from Namecheap, GoDaddy, or Porkbun. Cost: ~₹800/year for `.com`, ~₹600 for `.in`.
- **VPS:** Hetzner CX22 (€4.5/mo, 2 vCPU / 4GB), DigitalOcean basic droplet ($6/mo), or Contabo VPS S (~₹450/mo). All work. The spec assumes Ubuntu 24.04 LTS.

### B.8 Your Credentials Master List (fill before Phase 1)

Open Notepad / a notes app and prepare this checklist. **Don't put it in Git. Don't post in Discord. Don't share screenshots.**

```text
GITHUB
  Username: ______
  Repo URL: ______

RAZORPAY (test)
  RAZORPAY_KEY_ID:        ______
  RAZORPAY_KEY_SECRET:    ______
  RAZORPAY_WEBHOOK_SECRET:______

CLOUDINARY
  CLOUDINARY_CLOUD_NAME:  ______
  CLOUDINARY_API_KEY:     ______
  CLOUDINARY_API_SECRET:  ______

EMAIL (Gmail SMTP)
  SMTP_USER:              ______
  SMTP_PASSWORD:          ______ (16-char app password, no spaces)

INVENTED SECRETS (random strings)
  DB_PASSWORD:            ______
  REDIS_PASSWORD:         ______
  JWT_SECRET:             ______

ADMIN ACCOUNT (for the website itself)
  ADMIN_EMAIL:            you@example.com
  ADMIN_PASSWORD:         ______ (8+ chars, upper, lower, digit, special)
  ADMIN_PHONE:            9999999999  (or your real number)
```

When you have **every blank above filled in**, you're ready for Part C.

---

## PART C — LOCAL DEVELOPMENT (first run)

### C.1 Create the Project Folder

```powershell
cd $HOME
mkdir kesarvadi
cd kesarvadi
git init
```

Now **copy this entire spec folder** (`KesarVadi`) into `kesarvadi/docs/` so the AI agent can read it:

```powershell
# Adjust the source path to wherever you keep these spec files
Copy-Item -Recurse "C:\Users\YOU\Music\KesarVadi" .\docs
```

Open the project in VS Code:

```powershell
code .
```

### C.2 Open Your AI Agent and Give It the System Prompt

In your AI chat panel (Copilot Chat / Cursor Chat / Claude Code / etc.), paste this **exact** opening message and replace the bracketed parts:

```
You are a Senior Full-Stack Engineer building the KesarVadi e-commerce platform.

The complete specification is in the folder ./docs.
Your operating manual is ./docs/AI_DEVELOPMENT_PROMPTS.md — read it end-to-end first.

Rules:
1. The 12 CANONICAL RULES in ./docs/00_INDEX.md are non-negotiable.
2. Use exactly the library versions in ./docs/02_TECHNOLOGY_STACK.md.
3. Follow the folder layout in ./docs/05_PROJECT_STRUCTURE.md exactly.
4. After every phase, run the verification checklist in section 5 of AI_DEVELOPMENT_PROMPTS.md.

Begin with Phase 1 (Foundation). Do not start Phase 2 until I confirm Phase 1 acceptance criteria pass. Ask zero questions — every answer is in the docs. Start now.
```

Press Enter. The AI will start creating files. **Watch what it creates.**

### C.3 What Phase 1 Should Produce

You should see these top-level items appear in the explorer (left sidebar of VS Code):

```
backend/
frontend/
nginx/
migrations/
docker-compose.yml
docker-compose.dev.yml
.env.example
.gitignore
Makefile
README.md
docs/                  (your spec docs)
```

If the AI tries to create files **outside** this layout, stop it and say: *"Stop. [05_PROJECT_STRUCTURE.md](./docs/05_PROJECT_STRUCTURE.md) defines the exact folders. Move what you just created into the correct folder."*

### C.4 Create Your `.env` File

Once `.env.example` exists, in PowerShell at the project root:

```powershell
Copy-Item .env.example .env
code .env
```

Now **paste in every value from your Credentials Master List** (Part B.8). Save the file.

> **Critical:** `.env` must be in `.gitignore`. Open `.gitignore` and verify `.env` is listed. If it isn't, add a line `.env` and save. If you accidentally commit `.env`, your secrets are public — rotate them all immediately.

### C.5 First Boot

In a terminal at the project root:

```powershell
docker compose up --build
```

The first run takes 5–15 minutes (downloads Postgres, Redis, builds Go and Next.js images). Watch the logs scroll. You're looking for these lines (order may vary):

- `db_1       | database system is ready to accept connections`
- `redis_1    | Ready to accept connections`
- `backend_1  | Server starting on :8080`
- `frontend_1 | Ready in <some time>`
- `nginx_1    | start worker processes`

If all 5 services say something like "ready" / "started" / "listening", you're up.

### C.6 Run Migrations + Seed

Open a **second** terminal (leave the first running with `docker compose up`):

```powershell
docker compose exec backend ./server migrate up
docker compose exec backend ./server seed
```

The seed command creates your admin user using `ADMIN_EMAIL` / `ADMIN_PASSWORD` from `.env`.

### C.7 Verify Phase 1 Works (Acceptance Tests)

Open these URLs in your browser one at a time:

| URL | Expected |
|-----|----------|
| http://localhost | Homepage skeleton — no crash |
| http://localhost/api/v1/health | `{"status":"ok"}` JSON |
| http://localhost/login | Login form |
| http://localhost/register | Register form |

**Manual smoke test:**
1. Go to `/register` → fill the form with a test email → submit.
2. You should be redirected to `/` and see your name in the header.
3. Open browser DevTools → **Application** → **Cookies** → confirm a cookie named `KesarVadi-role` exists with value `customer`.
4. Visit `/admin` → you should be **redirected** to `/` (because you're not admin).
5. Log out, then log in with the admin email/password from `.env` → visit `/admin` → it loads.

If **any** of those fail, paste the error to the AI: *"Acceptance test X failed with this error: <paste>. Fix it."*

### C.8 Commit Your Progress (do this after every phase)

```powershell
git add .
git status                          # double-check .env is NOT listed
git commit -m "Phase 1: foundation, auth, docker"
git remote add origin https://github.com/<your-username>/kesarvadi.git
git push -u origin main
```

After the first push, future commits are just `git add . && git commit -m "..." && git push`.

---

## PART D — DRIVING THE AI THROUGH PHASES 2–7

The pattern is **identical** for every phase. Memorize it:

```
1. Tell AI: "Begin Phase N. Read its section in AI_DEVELOPMENT_PROMPTS.md and ./docs/<linked docs>."
2. Watch the files it creates / edits. If anything looks off, push back immediately.
3. Reboot Docker:   docker compose down && docker compose up --build
4. Re-run migrations if a new one was added: docker compose exec backend ./server migrate up
5. Walk through the phase's Acceptance Criteria one by one in the browser / Postman.
6. If a test fails, paste the error to the AI and ask it to fix.
7. When all criteria pass, commit + push.
8. Move to Phase N+1.
```

### D.1 Phase 2 — Catalog (Quick Walkthrough)

**Prompt:**
> "Begin Phase 2 (Catalog). Implement category + product CRUD, Cloudinary upload, the homepage, product list/detail/category/search pages, and the admin product manager. Follow Phase 2 deliverables in [AI_DEVELOPMENT_PROMPTS.md](./AI_DEVELOPMENT_PROMPTS.md) exactly."

**Verify (in browser):**
- Log in as admin → `/admin/products/new` → fill the form, upload a 2 MB JPG → submit. Should appear in the list.
- Visit `/products/<the-slug>` (slug shown after creation) → product page renders, image loads from `res.cloudinary.com/...`.
- Visit `/products?q=<part-of-name>` → search works.
- Try uploading a 6 MB image → error toast (limit is 5 MB).
- Open browser DevTools → **Network** tab → reload `/products` → response should come back in <500 ms (first hit) and <100 ms on second hit (Redis cache).

### D.2 Phase 3 — Cart, Checkout, Razorpay

**Before you start:** Make sure your Razorpay **test** keys in `.env` are correct. Restart Docker after changing `.env`: `docker compose down && docker compose up -d`.

**Prompt:**
> "Begin Phase 3 (Commerce). Implement cart (guest + user + merge), checkout, Razorpay order create + verify + webhook, and the cancel-order endpoint with the RULE 8 matrix."

**Verify the payment flow (most important test of the project):**
1. As a logged-in user, add a product to cart.
2. Go to `/checkout` → pick an address → pick delivery method → click "Pay".
3. Razorpay popup appears. Use card `4111 1111 1111 1111`, expiry `12/30`, CVV `123`, name `Test`.
4. Payment succeeds → you land on `/orders/success`.
5. Go to `/orders` → your order is listed as `confirmed`.

**The webhook problem (read carefully):**
Razorpay needs to call `http://your-site/api/v1/webhooks/razorpay` after payment. On localhost, Razorpay can't reach your machine. Use **ngrok** to expose it:

```powershell
# install ngrok from https://ngrok.com/download (free signup)
ngrok http 80
```

Ngrok prints a URL like `https://abcd-1234.ngrok-free.app`. In Razorpay dashboard → **Webhooks** → edit your webhook → set URL to `https://abcd-1234.ngrok-free.app/api/v1/webhooks/razorpay`. Now do another test payment — you should see "Webhook received" in your `docker compose` logs and stock should decrement.

**Idempotency test:** In Razorpay → Webhooks → your webhook → click **Replay** on the last event 4 times. Stock should decrement only once (the other 4 should hit the Redis idempotency guard). If stock decrements 5 times, the AI didn't implement RULE 7 / SETNX correctly — push back.

### D.3 Phase 4 — Account, Reviews, Returns

**Prompt:** *"Begin Phase 4."*

**Verify:**
- Try to write a review for a product you haven't bought → 403 error.
- Mark an order delivered (use `docker compose exec db psql -U postgres kesarvadi -c "UPDATE orders SET status='delivered', delivered_at=NOW() WHERE id=1;"`) → review form now appears.
- Submit a return request within 7 days → success message.
- Try a return on a product where `is_returnable=false` → blocked with error.

### D.4 Phase 5 — Admin Dashboard

**Verify:**
- Visit `/admin` → stats cards show real numbers (not zeros after you've placed an order).
- Visit `/admin/return-requests` → your test return appears as `pending`. Click "Approve & Refund" → check Razorpay dashboard → you should see a refund created.
- Visit `/admin/orders/<id>` → confirm there is **NO refund button** here (only Return Request approval triggers refunds — RULE 6).

### D.5 Phase 6 — Polish, SEO, Tests

**Verify:**
- Run `docker compose exec backend go test ./... -race -cover` → all green.
- Run `docker compose exec frontend npm test` → all green.
- Run Lighthouse in Chrome DevTools on the homepage (mobile mode, "Analyze page load") → Performance ≥ 85, Accessibility ≥ 95.

### D.6 Phase 7 — Production Hardening

**Verify:**
- `curl http://localhost/api/v1/health/ready` returns `{"status":"ready","db":"ok","redis":"ok"}`.
- `docker compose stop db` then re-curl `/health/ready` → returns 503. Restart with `docker compose start db`.
- Visit `http://localhost/admin/jobs` (asynqmon UI behind basic auth) → you can see job queues.
- Trigger a password reset → check your Gmail inbox → email arrived.

After Phase 7 you have a complete, tested, observable, production-ready app **running locally**. Commit + push.

---

## PART E — GOING LIVE (deploying to a real server)

Skip this entirely if you just want a local demo. Do it when you're ready to share the URL with real people.

### E.1 Buy a Domain and Point It at Your VPS

1. Buy a domain (e.g. `kesarvadi.in`) from Namecheap/GoDaddy/Porkbun.
2. Buy a VPS (Hetzner CX22 recommended for value: 2 vCPU / 4 GB RAM / 40 GB SSD / €4.50 mo). Choose **Ubuntu 24.04 LTS**.
3. After the VPS is provisioned, copy its **IPv4 address** (e.g. `203.0.113.42`).
4. In your domain registrar's DNS panel, add **two A records**:
   - `@` → `203.0.113.42`
   - `www` → `203.0.113.42`
5. Wait 5–30 minutes for DNS to propagate. Verify: `nslookup kesarvadi.in` → returns your VPS IP.

### E.2 Initial VPS Setup

SSH into your VPS:

```powershell
ssh root@203.0.113.42
```

Then on the server:

```bash
# create a non-root user (replace 'deploy' with any name you like)
adduser deploy
usermod -aG sudo deploy
# install docker per https://docs.docker.com/engine/install/ubuntu/
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker deploy
# install git
sudo apt install -y git
# log out and back in as the 'deploy' user
exit
ssh deploy@203.0.113.42
```

### E.3 Pull Your Repo and Configure for Production

```bash
git clone https://github.com/<your-username>/kesarvadi.git
cd kesarvadi
cp .env.example .env
nano .env
```

In `.env`, change these values:
- `APP_ENV=production`
- `APP_BASE_URL=https://kesarvadi.in`
- `LOG_FORMAT=json`
- All Razorpay keys → switch to your **LIVE** keys (you must complete KYC in Razorpay dashboard first).
- `RAZORPAY_WEBHOOK_SECRET` → set in Razorpay dashboard with URL `https://kesarvadi.in/api/v1/webhooks/razorpay`.
- All other secrets — re-generate fresh ones (don't reuse your dev secrets).

Save (`Ctrl+O`, Enter, `Ctrl+X`).

### E.4 Get a Free SSL Certificate (Let's Encrypt)

The spec docs ([09_DOCKER_AND_DEPLOYMENT.md](./09_DOCKER_AND_DEPLOYMENT.md)) describe the exact certbot + nginx setup. The short version:

```bash
sudo apt install -y certbot
sudo certbot certonly --standalone -d kesarvadi.in -d www.kesarvadi.in --agree-tos -m you@gmail.com
```

Certificates land in `/etc/letsencrypt/live/kesarvadi.in/`. The `nginx/nginx.conf` the AI generated should already mount these — if not, ask the AI: *"Update [nginx/nginx.conf](./nginx/nginx.conf) to use the Let's Encrypt certs at /etc/letsencrypt/live/kesarvadi.in/{fullchain.pem,privkey.pem} and redirect HTTP→HTTPS."*

### E.5 First Production Boot

```bash
docker compose up -d --build
docker compose exec backend ./server migrate up
docker compose exec backend ./server seed
```

Then in a browser: https://kesarvadi.in

You should see the homepage with a green padlock 🔒 in the address bar. **Done. You shipped a website.**

### E.6 Make a Real Payment (smoke test)

Use your own credit card and buy something for ₹1 (set up a "Test Item" product priced at ₹1). The money will go to your Razorpay account (minus their 2% fee). When the order shows `confirmed` in `/admin/orders` and you got the email, **you have a real, working, money-collecting e-commerce business**.

### E.7 Set Up Auto-Renew for SSL

```bash
sudo crontab -e
# add this line, save:
0 3 * * * certbot renew --quiet --deploy-hook "docker compose -f /home/deploy/kesarvadi/docker-compose.yml restart nginx"
```

### E.8 Set Up CI/CD (optional but very nice)

The AI created `.github/workflows/ci.yml` and `deploy.yml` in Phase 7. To enable auto-deploy on `git push`:

1. On GitHub → your repo → **Settings → Secrets and variables → Actions → New repository secret**.
2. Add: `SSH_HOST` (your VPS IP), `SSH_USER` (`deploy`), `SSH_PRIVATE_KEY` (contents of `~/.ssh/id_ed25519` from your laptop — generate with `ssh-keygen -t ed25519` if needed, then add the matching `.pub` key to `~/.ssh/authorized_keys` on the VPS).
3. Push to `main` → GitHub Actions runs tests, then SSHes into your VPS and redeploys. Watch progress under the **Actions** tab.

---

## TROUBLESHOOTING (common beginner issues)

| Symptom | Likely cause | Fix |
|---|---|---|
| `docker compose up` fails: "port 80 already in use" | Another web server on your laptop (IIS, Skype, Apache) | Stop it, or change the nginx port mapping in `docker-compose.yml` from `80:80` to `8080:80` and use http://localhost:8080 |
| `docker compose up` fails: "no space left on device" | Too many old Docker images | `docker system prune -a` (clears everything) |
| Login works but immediately logs me out | `.env` `JWT_SECRET` changed since the token was issued | Log out, clear cookies, log in again |
| Razorpay popup says "Invalid key id" | Wrong/missing `NEXT_PUBLIC_RAZORPAY_KEY_ID` in frontend env | Check `.env`, restart frontend container: `docker compose restart frontend` |
| Webhook never fires on localhost | Razorpay can't reach your laptop | Use ngrok (D.2 above) |
| Image upload returns 422 | File > 5 MB, wrong MIME type, or Cloudinary creds wrong | Check the file; re-check Cloudinary creds in `.env`; restart backend |
| Email never arrives | Gmail blocked the app password, or SMTP password has spaces | Re-create app password, paste **without** spaces |
| `docker compose exec backend ...` says "service not running" | Container crashed | `docker compose ps` to see status, `docker compose logs backend` to see why |
| Push to GitHub rejected: "Repository contains secrets" | You committed `.env` | Remove with `git rm --cached .env`, commit, **rotate every secret in that file immediately** |
| Site loads but images broken | `next.config.ts` doesn't whitelist Cloudinary | Ask AI: *"Add `res.cloudinary.com` to remotePatterns in next.config.ts"* |
| "CORS error" in browser console | Backend `ALLOWED_ORIGINS` doesn't include your frontend URL | Update `.env` `ALLOWED_ORIGINS`, restart backend |

When stuck, the universal recipe is:

1. **Read the error fully.** It almost always tells you what's wrong.
2. **Check the relevant container's logs:** `docker compose logs --tail 100 backend` (or `frontend`, `db`, `redis`, `nginx`).
3. **Paste the error to the AI** with the question: *"This happened. Here's the relevant code [paste file]. Fix it."*
4. If still stuck after 3 tries, search the **exact** error message on Google + Stack Overflow.

---

## SAFETY HABITS (do not skip)

- **Never commit `.env`.** Verify it's in `.gitignore` *before* your first commit.
- **Rotate any secret you ever paste into a chat, Discord, screenshot, or pastebin.**
- **Use Razorpay test mode for everything until launch day.** A real customer card in test mode = no charge but you'll think it succeeded.
- **Back up your database before every production deploy:** `docker compose exec db pg_dump -U postgres kesarvadi > backup-$(date +%F).sql`.
- **Don't run `docker compose down -v`** unless you mean it — the `-v` flag deletes volumes (= deletes your database).
- **Keep your VPS's `deploy` user with sudo, but disable root SSH login** (edit `/etc/ssh/sshd_config`, set `PermitRootLogin no`, `sudo systemctl restart ssh`).

---

## GLOSSARY (jargon decoder)

- **API** — the backend's HTTP endpoints (`/api/v1/...`). The frontend calls these to read/write data.
- **CI/CD** — Continuous Integration / Deployment. Automation that tests and deploys your code when you push to GitHub.
- **Container** — a packaged, isolated runtime for one program. Docker runs containers.
- **CORS** — browser security rule. The backend must explicitly allow the frontend's domain to call it.
- **DNS** — the internet's phonebook. Maps `kesarvadi.in` → `203.0.113.42`.
- **Docker Compose** — runs multiple containers together as one app (defined in `docker-compose.yml`).
- **Env var** — a configurable value loaded at runtime from `.env`. Lets you change behavior (DB password, API keys) without changing code.
- **Idempotent** — calling something 5 times has the same effect as calling it once. Critical for webhooks.
- **JWT** — a signed token proving you're logged in. Stored in browser, sent on every request.
- **Migration** — a versioned database schema change (`CREATE TABLE`, `ALTER TABLE`, etc.).
- **Paise** — 1/100 of a rupee. ₹1 = 100 paise. We store all money as integer paise to avoid float bugs.
- **Razorpay webhook** — Razorpay's HTTP callback to your server confirming a payment really happened. The most reliable proof of payment — never trust the browser alone.
- **Redis** — fast in-memory key-value store. Used for caching, sessions, rate limits, job queues.
- **Seed** — insert starting data (admin user, sample categories) into a fresh DB.
- **SSH** — encrypted remote shell. How you log into your VPS.
- **SSL / TLS / HTTPS** — encryption between browser and server. The 🔒 in the address bar.
- **VPS** — Virtual Private Server. A computer in a data center you rent by the month.

---

## YOU'RE READY

If you got this far without quitting, you can do this. Take it one phase at a time. When stuck, read the error, then read the relevant spec doc, then ask the AI. Build something you'd be proud to demo to your parents.

Ship it.

*Spec docs: [00 Index](./00_INDEX.md) · [01 System](./01_SYSTEM_DESIGN.md) · [02 Stack](./02_TECHNOLOGY_STACK.md) · [03 DB](./03_DATABASE_DESIGN.md) · [04 API](./04_API_DESIGN.md) · [05 Structure](./05_PROJECT_STRUCTURE.md) · [06 Auth](./06_AUTH_AND_SECURITY.md) · [07 Payment](./07_PAYMENT_INTEGRATION.md) · [08 Cache](./08_REDIS_CACHING.md) · [09 Deploy](./09_DOCKER_AND_DEPLOYMENT.md) · [10 Workflow](./10_DEVELOPMENT_WORKFLOW.md) · [11 Env](./11_ENVIRONMENT_VARIABLES.md) · [12 Tests](./12_TESTING_STRATEGY.md) · [13 Ops](./13_OBSERVABILITY_OPS_CICD.md) · [Prompts](./AI_DEVELOPMENT_PROMPTS.md)*
