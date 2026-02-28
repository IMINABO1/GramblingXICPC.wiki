# Welcome to the GramblingXICPC wiki!

# Lessons Learned — Building CF:ICPC (Gravenger)

What we learned building an ICPC training platform from a single 795-line JSX file to a full-stack app with ~36,800 lines of code in 12 days.

---

## 1. Start with a working prototype, even if it's ugly

The whole project began as a single 795-line JSX file (`icpc-trainer.jsx`) — a Claude artifact with hardcoded data and `window.storage` for persistence. No backend, no build tools, no project structure. But it *worked*. You could see the problems, track progress, and navigate topics. Having that tangible starting point made every subsequent decision concrete rather than theoretical. We never argued about what the app "should" do — we could point at it and say "make this better."

## 2. Decomposition is its own skill

Going from one file to a full Next.js + FastAPI stack with 17 routers, 12 services, 15 pages, and 40 components was the real engineering challenge. The hardest part wasn't writing new code — it was deciding what responsibilities belong where. Every time we split something out, we had to decide: does this logic live in the frontend or backend? Is this a service or does it belong in the router? The answer was usually "keep it simple, don't over-abstract" — and that principle saved us from building layers nobody needed.

## 3. Embeddings > LLMs for structured similarity tasks

One of the best early decisions was using `all-MiniLM-L6-v2` embeddings + FAISS instead of calling an LLM to classify or relate problems. We embedded 10,711 Codeforces problems, built a similarity graph with 214,220 edges, and it runs locally with zero API costs. The recommendation engine, the "similar problems" feature, the graph explorer — all powered by a 384-dimensional vector and cosine similarity. Cheaper, faster, deterministic, and more transparent than any LLM-based approach would have been.

## 4. Scraping is where the real time goes

We scraped 10,637 problem statements from Codeforces using `cloudscraper` to bypass Cloudflare protection, with parallel requests and rate limiting. This was the single most fragile part of the pipeline. Cloudflare changes, rate limits, failed requests, malformed HTML — all of it had to be handled. The lesson: budget 3x the time you think scraping will take, and cache aggressively. We cached everything to JSON files (`statements_cache.json`, `cf_problems_raw.json`) so we never had to re-scrape.

## 5. Pre-compute what you can, ship the artifacts

The Heroku deployment taught us a painful lesson. Heroku dynos are ephemeral — every restart wipes the filesystem. Our embeddings (`embeddings.npy`), similarity graph (`graph.json`), and problem data were generated at build time but not committed. When the dyno restarted, everything was gone. The fix was committing the pre-computed data files directly to the repo. It's not elegant, but it's reliable. For a small team tool, "it works every time" beats "it's architecturally pure."

That commit message — *"Fatal FIX: commit pre-computed data files to survive Heroku dyno restarts"* — tells the whole story.

## 6. The ML dependency trap on deployment platforms

We initially had `torch`, `sentence-transformers`, and `faiss-cpu` in `requirements.txt`. These are huge packages. They blew past Heroku's slug size limit and made deploys painfully slow. The solution was to move embedding generation to the Hugging Face Inference API for production and strip the ML libraries from the deployment requirements. Lesson: keep your production dependencies lean. Pre-compute locally, deploy the results, and only call external APIs for what you can't pre-compute.

## 7. Features compound — plan the data model first

Every new feature we added built on existing data:

- **Upsolving queue** = virtual contests + CF submission history
- **Recommendations** = similarity graph + solved progress + topic coverage
- **Spaced repetition** = solve timestamps + topic mapping
- **Leaderboard** = all of the above combined
- **Team composition** = topic strengths derived from solved problems

Because the core data model (problems, topics, members, solved states, timestamps) was designed well from the start, each new feature was mostly just a new *view* on existing data. If we'd gotten the data model wrong early, every feature would have required migrations and rewrites.

## 8. The Codeforces API is your friend (with patience)

The CF API (`codeforces.com/api/`) is surprisingly complete — problems, submissions, contests, user info — but it has a strict ~1 request per 2 seconds rate limit. We built a `CFClient` with built-in rate limiting and retry logic, and used it everywhere. The handle sync feature, the contest tracker, the regional analysis — all depend on the CF API being called correctly. Lesson: build a proper API client once with rate limiting baked in, then use it for everything.

## 9. Keep the scope honest

The CLAUDE.md said it clearly: *"this is a tool for 7 people, not a SaaS product."* That constraint was liberating. No auth system. No multi-tenancy. JSON files instead of a database for most things. A brute-force algorithm that checks all 280 possible team splits because with 8 people, that's totally fine. When you know your user count will never exceed single digits, you can make choices that would be irresponsible at scale but are perfect for the problem at hand.

## 10. Documentation as shared memory

The `project_context.md`, `TODO.md`, and `CLAUDE.md` files weren't just documentation — they were how we (human + AI) stayed aligned across sessions. Every feature that got built was spec'd in `TODO.md` first, with status, API endpoints, and artifact lists. When a new session started, those files told us exactly where we left off. Without them, we'd have spent half our time re-establishing context instead of building.

## 11. The "V1 on day one" approach works

Looking at the git history: the first commit was on February 16, 2026. By the end of that same day, we had a stable V1 deployed to Railway, responsive on mobile, with the full problem set and training timeline. Then over the next 12 days, we added the entire backend, frontend rewrite, similarity graph, handle sync, contests, upsolving, recommendations, spaced repetition, leaderboard, regionals analysis, and more. Starting with something shippable on day one meant every subsequent session was *improving* something real rather than working toward a theoretical launch.

## 12. AI-assisted development is a conversation, not a command line

The most productive pattern wasn't "write me X." It was iterative: describe what you want, explore the codebase, propose an approach, and refine it together. The CLAUDE.md gave guardrails ("don't add auth", "don't over-abstract", "keep it simple"), and the TODO.md gave us a shared roadmap. The best features came from back-and-forth — like when the team composition planner evolved from "split into teams" to a full brute-force optimizer with click-to-reassign UI.

---

## By the numbers

| Metric | Value |
|--------|-------|
| Starting point | 1 file, 795 lines |
| Final codebase | ~120 source files, ~36,800 lines |
| Backend routers | 17 |
| Backend services | 12 |
| Frontend pages | 15 |
| Frontend components | 40 |
| CF problems embedded | 10,711 |
| Graph edges | 214,220 |
| Curated problems | ~220 |
| Team members | 8 |
| Time from first commit to current state | 12 days |
| First commit to deployed V1 | Same day |
