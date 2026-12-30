<a name="top"></a>

<img src="./assets/after-hours.webp" width="100%" alt="Ojass Bhatt — AI/ML and software engineering. A rooftop in Kanpur at dusk." />

<p align="center">
  <a href="#stack"><b>Tech stack</b></a> &nbsp; ✦ &nbsp;
  <a href="#leetcode"><b>LeetCode</b></a> &nbsp; ✦ &nbsp;
  <a href="#projects"><b>Projects</b></a> &nbsp; ✦ &nbsp;
  <a href="#activity"><b>GitHub activity</b></a> &nbsp; ✦ &nbsp;
  <a href="#after"><b>After hours</b></a>
</p>

I'm **Ojass Bhatt**, a third-year B.Tech student in Computer Science and Engineering (Data Science) at **PSIT Kanpur**. I build AI tools in Python and the interfaces around them in TypeScript.

Two questions keep me busy these days. Can an AI interviewer point to the exact lines of code behind its feedback? Can a small language model explain the difference between *guilt* and *remorse*? I'm exploring the first with **GrillMe** and the second with **Dostoevsky AI**.

I'm open to **AI/ML and software engineering internships**. [Connect on LinkedIn ↗](https://www.linkedin.com/in/ojass-bhatt-15a09a320/)

<a name="stack"></a>

<h2><img src="./assets/stack.svg" width="100%" alt="Tech stack" /></h2>

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,cpp,ts,js,react,nextjs,tailwind,vite&amp;perline=8" width="480" alt="Python, C++, TypeScript, JavaScript, React, Next.js, Tailwind CSS and Vite" /><br/>
  <img src="https://skillicons.dev/icons?i=fastapi,nodejs,supabase,firebase,sqlite,git,github,vercel&amp;perline=8" width="480" alt="FastAPI, Node.js, Supabase, Firebase, SQLite, Git, GitHub and Vercel" />
</p>

| What I work on | Tools I use |
| :--- | :--- |
| Languages | Python · C++ · TypeScript · JavaScript |
| Language models | Gemini API · Genkit · Ollama · Qwen2.5 · LangGraph |
| Retrieval and ML | ChromaDB · MiniLM embeddings · ONNX Runtime · scikit-learn · NumPy |
| Web and UI | React · Next.js · Vite · Tailwind CSS · Framer Motion · MapLibre |
| APIs and data | FastAPI · Node.js · Supabase · Firebase · SQLite |
| Testing and delivery | pytest · Playwright · Git · GitHub Actions · Vercel |

<a name="leetcode"></a>

<h2><img src="./assets/leetcode.svg" width="100%" alt="LeetCode" /></h2>

<p align="center">
  <a href="https://leetcode.com/u/ojassbhatt/"><img src="https://leetcard.jacoblin.cool/ojassbhatt?theme=dark&amp;font=Fira%20Code&amp;ext=heatmap" width="560" alt="Ojass Bhatt on LeetCode — total solved, easy, medium, hard, ranking and 52 weeks of activity" /></a>
  <br/>
  <a href="https://leetcode.com/u/ojassbhatt/"><b>LeetCode profile ↗</b></a> &nbsp; · &nbsp; <a href="https://github.com/obj8899/leecode-submissions"><b>My solutions on GitHub ↗</b></a>
</p>

### One idea, three C++ solutions

I like solving variations of the same problem. With parentheses, changing just the question changes how much state I need to keep.

| Problem | Approach |
| :--- | :--- |
| [20 · Valid Parentheses](https://github.com/obj8899/leecode-submissions/blob/main/0020-valid-parentheses/0020-valid-parentheses.cpp) | A stack remembers which bracket needs to close next. |
| [22 · Generate Parentheses](https://github.com/obj8899/leecode-submissions/blob/main/0022-generate-parentheses/0022-generate-parentheses.cpp) | Backtracking builds only prefixes that can still become valid. |
| [32 · Longest Valid Parentheses](https://github.com/obj8899/leecode-submissions/blob/main/0032-longest-valid-parentheses/0032-longest-valid-parentheses.cpp) | Two scans and two counters find the longest balanced substring in constant extra space. |

<a name="projects"></a>

<h2><img src="./assets/projects.svg" width="100%" alt="Project log" /></h2>

<img align="right" width="14%" src="./assets/grillme.svg" alt="" />

### [GrillMe](https://github.com/obj8899/GrillMe/tree/e4ac2ddfa3924fb160be9cdb42436a220b4ecfa2)

**Mock interviews on your own code**

Give GrillMe a public repository and practise defending the decisions behind it. It retrieves relevant functions, checks your answer against file and line references, and asks follow-ups when something doesn't add up.

In a small test on its own backend, the retriever ranked the expected file first for **8 of 8 queries** across 146 code chunks.

`Python` `FastAPI` `ChromaDB` `LangGraph` `SQLite`

[Repository](https://github.com/obj8899/GrillMe) · [Interview build](https://github.com/obj8899/GrillMe/tree/e4ac2ddfa3924fb160be9cdb42436a220b4ecfa2) · [Retrieval results](https://github.com/obj8899/GrillMe/blob/e4ac2ddfa3924fb160be9cdb42436a220b4ecfa2/EXPERIMENT_LOG.md#L103-L121)

<img align="right" width="14%" src="./assets/dostoevsky.svg" alt="" />

### [Dostoevsky AI](https://github.com/obj8899/dostoevsky-ai)

**A private writing desk**

A local 3B language model rewrites prose, compares nearby meanings in Word Cabinet and drafts a character's inner monologue. The text stays on the writer's machine.

One prompt revision returned every requested word, yet **both reviewers** scored its explanations lower in a blind comparison. I rolled it back.

`Qwen2.5 3B` `Ollama` `FastAPI` `React` `TypeScript`

[Repository](https://github.com/obj8899/dostoevsky-ai) · [Model instructions](https://github.com/obj8899/dostoevsky-ai/blob/main/Modelfile) · [Evaluation and rollback](https://github.com/obj8899/dostoevsky-ai/blob/main/evaluation/PHASE_8B_EVALUATION_INTEGRITY_RECONCILIATION.md)

<img align="right" width="14%" src="./assets/shortlister.svg" alt="" />

### [Shortlister](https://github.com/obj8899/shortlister)

**Explainable application review**

My first major AI project. A four-stage pipeline checks skills, compares embeddings, evaluates applications with Gemini and ranks the shortlist. Reviewers can inspect the reasoning, change scoring weights, override a result and track cost and bias indicators.

`Next.js` `TypeScript` `Supabase` `Gemini` `Tailwind CSS`

[Repository](https://github.com/obj8899/shortlister) · [Live demo ↗](https://shortlister-delta.vercel.app/) · [Ranking logic](https://github.com/obj8899/shortlister/blob/main/app/api/stage4/route.ts)

<img align="right" width="14%" src="./assets/cryo.svg" alt="" />

### [CryoGuard AI](https://github.com/obj8899/cryoguard-ai)

**Refrigerant leak prediction**

A dashboard for exploring which refrigeration units may need an inspection. I trained a random forest on **5,000 synthetic examples** using signals such as equipment age, compressor runtime and cooling efficiency. FastAPI serves the predictions to a Next.js frontend.

`Python` `scikit-learn` `NumPy` `FastAPI` `Next.js`

[Repository](https://github.com/obj8899/cryoguard-ai) · [Live demo ↗](https://sample1-eight-plum.vercel.app/) · [Training script](https://github.com/obj8899/cryoguard-ai/blob/main/model/train_model.py)

<img align="right" width="14%" src="./assets/playlist.svg" alt="" />

### [PlaylistPilot](https://github.com/obj8899/playlistpilot)

**A timetable for YouTube courses**

Paste a playlist, pick a deadline and enter your daily study hours. PlaylistPilot groups videos into modules, builds a day-by-day plan and tracks completed lessons. A sample course lets you try it locally without API keys.

`Next.js` `TypeScript` `Tailwind CSS` `YouTube API` `Gemini`

[Repository](https://github.com/obj8899/playlistpilot) · [Playlist processing](https://github.com/obj8899/playlistpilot/blob/main/app/api/playlist/route.ts)

<img align="right" width="14%" src="./assets/pulse.svg" alt="" />

### [PulsePoint](https://github.com/obj8899/pulsepointfinal)

**Finding a hackathon team**

Students can discover hackathons, create teams and request to join one. The Genkit flows use profile information to suggest teammates and support an AI mentor with chat translation and moderation.

`Next.js` `TypeScript` `Firebase` `Genkit` `Gemini`

[Repository](https://github.com/obj8899/pulsepointfinal) · [AI features](https://github.com/obj8899/pulsepointfinal/tree/main/studio-main/src/ai/flows) · [Team pages](https://github.com/obj8899/pulsepointfinal/tree/main/studio-main/src/app/%28app%29/teams)

<img align="right" width="14%" src="./assets/car.svg" alt="" />

### [CarAnalyser](https://github.com/obj8899/caranalyser)

**What does a car cost each month?**

Change your income, existing EMIs, down payment or loan term to see how the monthly budget changes. The app compares that budget with a catalogue built from CSV data and shows the trade-offs in interactive charts.

`Next.js` `TypeScript` `Tailwind CSS` `Framer Motion`

[Repository](https://github.com/obj8899/caranalyser) · [Live demo ↗](https://caranalyser.vercel.app/) · [Affordability calculations](https://github.com/obj8899/caranalyser/blob/main/lib/affordabilityEngine.ts)

<img align="right" width="14%" src="./assets/map.svg" alt="" />

### [Sudarshan Command Deck](https://github.com/obj8899/MILITARY-PS-26248-)

**Smart India Hackathon prototype**

An offline simulation about making decisions with incomplete information. A scripted scenario delivers late or conflicting reports on an interactive map. An after-action review lets players revisit what they knew when they made each choice.

`React` `TypeScript` `Vite` `MapLibre` `Playwright`

[Repository](https://github.com/obj8899/MILITARY-PS-26248-) · [Project brief](https://github.com/obj8899/MILITARY-PS-26248-/blob/main/docs/PROJECT_DESCRIPTION.md) · [Demo walkthrough](https://github.com/obj8899/MILITARY-PS-26248-/blob/main/docs/DEMO_SCRIPT.md)

<a name="activity"></a>

<h2><img src="./assets/activity.svg" width="100%" alt="GitHub activity" /></h2>

<p align="center">
  <img width="49%" src="./profile-summary-card-output/tokyonight/3-stats.svg" alt="GitHub statistics" />
  <img width="49%" src="./profile-summary-card-output/tokyonight/2-most-commit-language.svg" alt="Top languages by commit count" /><br/>
  <img width="49%" src="./profile-summary-card-output/tokyonight/1-repos-per-language.svg" alt="Top languages by repository" />
  <img width="49%" src="./profile-summary-card-output/tokyonight/4-productive-time.svg" alt="Commits by hour of day in UTC" />
</p>

### 🐍 Contribution orbit

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/obj8899/obj8899/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/obj8899/obj8899/output/github-snake.svg" />
  <img width="100%" alt="Animated snake moving through my GitHub contributions" src="https://raw.githubusercontent.com/obj8899/obj8899/output/github-snake.svg" />
</picture>

<a name="after"></a>

<h2><img src="./assets/after.svg" width="100%" alt="After hours" /></h2>

As **Secretary of Vyomnauts**, PSIT's aerospace club, I help organise solar observation and stargazing sessions. As **Club Head for IGNITIA**, I coordinate the student clubs behind our college festival.

Lately I've been working on how AI agents remember earlier answers, when they should ask a follow-up and how to check whether their feedback is useful.

<p align="center">
  <a href="https://www.linkedin.com/in/ojass-bhatt-15a09a320/"><img src="https://img.shields.io/badge/LinkedIn-0b1d3a?style=for-the-badge&amp;logo=linkedin&amp;logoColor=00c2ff" alt="LinkedIn" /></a>
  <a href="https://leetcode.com/u/ojassbhatt/"><img src="https://img.shields.io/badge/LeetCode-0b1d3a?style=for-the-badge&amp;logo=leetcode&amp;logoColor=ff7a1a" alt="LeetCode" /></a>
  <br/><br/>
  <a href="#top">Back to the rooftop ↑</a>
</p>
