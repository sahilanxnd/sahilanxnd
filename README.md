## Sahil Anand

Senior Computer Science student at San Francisco State University (B.S. 2027). I work on AI
safety evaluation and explainable computer vision, and I build full-stack products end to end -
agent loops, REST APIs, Postgres schemas and the interfaces on top of them.

---

### Research

**Explainability in vortex boundary detection** — Grad-CAM study of flow-field segmentation models
*Undergraduate researcher · SFSU · Fall 2026 · advised by Prof. Akila de Silva*

Does the way a flow field is represented change where a segmentation model looks? Trained 18 CNN,
ResNet, and U-Net models (velocity components vs. speed, three seeds each) and used Grad-CAM to
measure how much attention falls on the vortex boundary. All models reached 0.99+ IoU, but
attention differed: the CNN's boundary focus rose from 23% to 36% with speed input, ResNet shifted
slightly, and U-Net didn't change. Checked across seeds, boundary widths, network layers, and a
randomization sanity check. First author on an extended abstract accepted at the IS&T Electronic
Imaging 2027 conference (Burlingame, CA, January 2027).
Paper in progress.

Python · TensorFlow/Keras · tf-keras-vis · NumPy · SciPy

**ASIMOV-Agentic Meta-Harness** — safety checks around a vision-language model
*Undergraduate researcher · SFSU · Fall 2026 · advised by Prof. Isabel Song*

Can a compact vision-language model act more safely as a robot's brain without any retraining?
I ran Qwen3-VL-8B locally through Ollama on Google's ASIMOV-Agentic benchmark (six robot-safety
tasks, from physical limits to gauge reading) and changed only the code and prompts around the
model - the harness - using search/test/held-out splits. My harness scored 585/708 (82.6%) on the
held-out split across five of six tasks, and 1216/1550 (78.5%) across all six, run once. I also
built a router that picks safety checks without seeing task labels and added it to our group's
main harness, cutting model calls by ~15% with no loss in accuracy. One of four students on a
shared setup.
Research in progress.

Python · Ollama · Kaggle (2×T4) · Hugging Face · Inspect AI

### Projects

**Admitly** — mentorship marketplace for grad applicants · [live demo](https://getadmitly.vercel.app/)
*Personal project · Dec 2026 – present*

Connects graduate-school applicants with mentors - grad students, PhD researchers, counselors and
professors. A rule-based weighted score ranks matches by field, target universities, research fit,
experience and budget. Students can book short sessions or build a three-mentor team. Postgres
row-level security keeps each user's data private, and a database constraint blocks double
bookings. V1 is live with demo data; currently surveying mentors on interest and pricing.
In progress.

TypeScript · React · Vite · Tailwind · PostgreSQL (Supabase) · Vercel · Vitest · Playwright

**Vantage** — AI agent that recommends real places · [live](https://vantage-places.vercel.app)
*Personal project · Aug 2026 – Dec 2026*

One plain-language request becomes several chained searches over OpenStreetMap, Nominatim and
Open-Meteo, each anchored to the last result. Six-tool agent loop on the Anthropic API, written
without a framework. The model may only name places a tool actually returned, and the final tool
requires an `unverified` field - so every answer states what it couldn't confirm. Sixteen routes
built solo, including auth with bcryptjs and signed JWTs in httpOnly cookies. A ten-prompt grounding check confirms every place it names came back from a search: 131 named, 0 invented.

Next.js · TypeScript · Drizzle ORM · Postgres (PGlite local, Neon hosted) · MapLibre GL

**Dartlas** — spin-the-globe travel roulette · [live](https://dartlas.netlify.app)
*Personal project · July 2026 · shipped*

Throw a dart at a spinning globe and it picks a real destination. Country borders and coastlines
render from Natural Earth GeoJSON onto a hand-built Canvas 2D globe - no map library - converted
offline by a Node script. Reverse-geocoding names wherever the tip lands, and geolocation gives
the distance from where you are. Web Audio for the throw, localStorage for past spins. No
frameworks: vanilla JS throughout.

HTML · CSS · JavaScript · Canvas 2D · Web Audio · Netlify

### Course projects

**Blood Donation Drive Database** — PostgreSQL schema with a Python ORM
*CSC 675 Intro to Database Systems · Fall 2026 · solo*

Donors, appointments, deferrals, waitlists and donations, normalized to 17 tables in 3NF. Defined
six business rules and enforced them with PL/pgSQL functions and triggers, added row locking
against overbooking plus least-privilege roles, and extended the instructor's ORM scaffold with
models and CRUD. A two-session test confirmed the lock holds: the second booking waited, then was
rejected, and the slot count stayed correct.
In progress.

PostgreSQL · PL/pgSQL · Python (psycopg 3) · Git

**StudyNest** — peer tutoring web app for SFSU students
*CSC 648 Software Engineering · Fall 2026 · team · backend, frontend, QA*

Teammates built auth, search, profiles, booking and messaging. As QA engineer I wrote 40+
automated tests across the frontend and search API, a live check against the deployed AWS site,
and a one-command report that runs tests, build and lint against every requirement. I also built
tutor availability and applications - eight REST endpoints with overlap checks and a MySQL
transaction with row locking to block duplicates - plus the Study Groups page.
In progress.

JavaScript · React · Node.js/Express · MySQL (AWS EC2) · Vitest · Git

**File System Manager** — file system built from scratch in C
*CSC 415 Operating Systems Principles · Spring 2026 · team*

A working file system with a POSIX-style interface. I owned the directory subsystem and wrote its
eleven core functions - `parsePath`, `fs_mkdir`, `fs_opendir` and the rest - then replaced the
path handling scattered across the codebase with one reusable `parsePath` routine, cutting
directory traversal time 35%. Also the team's main debugger: seventeen documented fixes, including
pointer aliasing and double-free errors.

C · Linux · VMware · Git

**Video platform** — full-stack video upload and discovery app · [live](https://computer-science-projects-two.vercel.app/)
*CSC 317 · Summer 2025 · solo*

Accounts, uploads, likes, comments, profiles and search over a six-table normalized MySQL schema,
built and deployed solo in under two months. Cut duplicate backend code 25% by consolidating
repeated logic into shared Express middleware and reusable route handlers. Deployed on Vercel
with GitHub-integrated CI/CD.

Node.js · Express · MySQL · Vercel

### Teaching and service

- Learning Assistant, CSC 220 Data Structures — Prof. Duc Ta
- MSTI Teacher Fellow
- President's Leadership Fellow
- Student Assistant, SFSU Department of Mathematics
