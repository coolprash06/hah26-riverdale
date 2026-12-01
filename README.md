# Ahead

**See the crunch before it hits.**

Three deadlines next week. A quiz you haven't revised for. Yesterday's work still unfinished. Ahead helps university students work out what to do today and how to catch up before the week gets out of hand.

Built by **Team Riverdale** for **Hack After Hours 2026** · **EdTech / Future of Learning**.

## Why we built it

Keeping track of deadlines is only part of the problem. Students also need to know whether the work fits into their week, what to move when they fall behind, and which topics deserve more time.

Ahead brings those decisions into one study plan. It uses deadlines, available hours, actual progress, and a subject-specific student profile called **Your Twin**.

## What you can do

| Feature | How it helps |
| --- | --- |
| Import a course handout | Upload a PDF and review the extracted dates, assessments, weightages, and syllabus before adding them. Dates marked TBA stay unset. |
| Get a daily plan | Break work into smaller tasks that fit your available hours. Log time spent or choose **Not today** to reschedule. Missed work rolls forward. |
| See busy weeks ahead | Compare eight weeks of workload with available study time across subjects. |
| Catch slipping deadlines | See the assessments at risk, the reasons, and a recovery plan you can apply. |
| Build Your Twin | Review and edit your strengths, weak topics, goals, and study preferences for each subject. Ahead also learns from task history and time logs. |
| Ask about course material | Get explanations with cited passages from indexed lectures and other course material. Ask for another approach when something doesn't click. |
| Adjust revision | Give weak topics more time and fit revision to your usual session length. Review proposed profile changes from chat before accepting them. |

For example, if you keep postponing an assignment, Ahead moves the remaining work, recalculates its risk, and offers recovery steps. If a chat reveals that you're struggling with a topic, an accepted profile update gives it more revision time. Your level in one subject does not set your level in another, and automatic updates cannot overwrite fields you've set yourself.

### Exam-topic ranking

The predictor uses past papers and taught material to suggest revision priorities. Its score combines **40% frequency, 20% recency, 30% lecture emphasis, and 10% notes coverage**. It can explain rankings and generate practice questions with cited AI answers. When prediction data is available, those scores feed the revision plan.

**Current status:** the pipeline and interface are implemented, but the saved prediction files are empty. There are no published prediction results yet; scores should not be read as guarantees of exam content.

## How it works

| Part | Role |
| --- | --- |
| Next.js + React | The interface and server routes for AI requests. |
| Browser localStorage | Student profile, tasks, progress, and uploaded past-paper records. No account needed. |
| TypeScript planning engine | Scheduling, workload forecasts, risk scores, and recovery plans. |
| Groq + Gemini | Read documents, generate task steps, adapt explanations, and propose profile changes. Zod checks the response structure. |
| Qdrant Cloud | Search course passages using semantic and keyword search, then return sources for the answer. Each subject has its own collection and query filter. |
| Ingestion scripts | Split course material into cited passages, index it, and build topic maps with prerequisites. |

We use language models for documents and explanations because their wording varies. Scheduling and scoring use ordinary code so we can inspect the calculations and explain what changed.

<details>
<summary>Models and request handling</summary>

| Job | Configured model / service |
| --- | --- |
| Chat, handout extraction, onboarding, task steps | `openai/gpt-oss-120b` through Groq. |
| Twin Curator and profile summary | `openai/gpt-oss-20b` through Groq. |
| Topic mapping, offline prediction, past-paper extraction | Gemini Flash by default, with configurable model IDs. |
| Figure captions during ingestion | `qwen/qwen3.8-27b` through Groq by default. |
| Retrieval | `sentence-transformers/all-minilm-l6-v2` and `qdrant/bm25` through Qdrant Cloud Inference, combined with reciprocal rank fusion. |

Model overrides are listed in the setup section below. The app reports rate-limit retries and labels fallback results. It supports saved demo answers, although that cache is currently empty. Not every provider path has been evaluated.

</details>

## What we tested

We compared handout extraction against hand-checked answers for **Operating Systems, Principles of Programming Languages, and Theory of Computation**. Each handout was tested three times: 14 assessment rows per round, 42 checks in total. Both the date and weightage had to match, and TBA dates had to stay unset.

| Model | Correct rows | Failed calls | Average successful response |
| --- | --- | --- | --- |
| gpt-oss-120b | 42 / 42 | 0 / 9 | 4.84 seconds |
| gpt-oss-20b | 27 / 42 | 3 / 9 | 4.51 seconds |

The smaller model had structured-output and truncation failures; failed calls count as missed rows. This is why we chose the larger model for extraction. These results cover three handouts, not all university documents. The generated sample handout was tested separately and is excluded here.

Full reports: [main model](eval/results/extraction.md) · [smaller model](eval/results/extraction-gpt-oss-20b.md).

The repository also includes subject-isolation checks and an exam-predictor evaluation script. No predictor accuracy report or real-student outcome study is included yet. Risk scores use fixed weights over pace, workload pressure, postponements, and weekly load; they have not been calibrated against real student outcomes.

## Try it in a few minutes

1. Open **Today** and expand a risk warning to see its reasons and recovery steps.
2. Choose **Not today** on a task, or **Skip to next day** in the footer. Check how the plan changes.
3. In **Your Twin**, edit a subject's strength or weak topics, then inspect the revision adjustments in **Plan**.
4. With course material indexed, open **Subjects**, ask a course question, and inspect its citations.
5. Use **Add course** to review and import a sample or uploaded handout.

**Reset demo** replaces the current browser state with the seeded student.

## Run locally

Install Node.js and npm, then:

```bash
git clone https://github.com/coolprash06/hah26-riverdale.git
cd hah26-riverdale
npm ci
cp .env.example .env.local
npm run dev
```

Open [localhost:3000](http://localhost:3000). The seeded demo provides courses, deadlines, and study history so the planning screens have something to show immediately. AI requests need valid provider credentials; live course chat also needs an indexed Qdrant collection.

<details>
<summary>Environment variables, course material, and checks</summary>

Set these values in `.env.local`:

| Variable | Used for |
| --- | --- |
| `GROQ_API_KEY` | Live AI features through [Groq](https://console.groq.com/keys). |
| `GROQ_MODEL` | Main model; defaults to `openai/gpt-oss-120b`. |
| `GROQ_FALLBACK_MODEL` | Small jobs and Groq fallback; defaults to `openai/gpt-oss-20b`. |
| `QDRANT_URL`, `QDRANT_API_KEY` | A [Qdrant Cloud](https://cloud.qdrant.io/) cluster with Cloud Inference available. |
| `GEMINI_API_KEY` | Gemini build jobs, past-paper extraction, and cross-provider fallback; obtain through [Google AI Studio](https://aistudio.google.com/apikey). |
| `GEMINI_MODEL` | Optional Gemini model override. The code defaults to `gemini-3.8-flash`; set an available model ID for your account if needed. |
| `BUILD_MODEL` | Optional model override for ingestion, offline predictions, and demo-cache generation. |
| `GROQ_VISION_MODEL` | Optional model override for figure captions. |

Keys stay on the server. `.env.local` is ignored by Git.

### Add course material

The configured subjects are `llm`, `os`, `ppl`, and `toc`. Their folders under `data/courses/` are `intro-to-llms`, `os`, `popl`, and `toc` respectively.

Put lecture transcripts in `transcripts/` (`.txt`), slides in `slides/` (`.pdf`), tutorial sheets in `tutorials/` (`.pdf`), notes in `notes/` (`.md`, with referenced images), research papers in `papers/` (`.pdf`), and past exams in `past-papers/` (`.pdf`). See the [sample transcript](data/courses/intro-to-llms/transcripts/sample-lecture.txt) for formatting; files named with `sample` are skipped during ingestion.

```bash
# Inspect material without model calls or Qdrant writes.
npm run ingest -- llm --dry-run

# Build the subject's search index and topic map.
npm run ingest -- llm

# Extract past exams, score topics, and generate practice questions.
npm run predict -- llm
```

Ingestion rebuilds the selected subject's collection. These jobs require credentials and consume provider quota. Real course PDFs and most source material are excluded from Git, so a fresh clone does not reproduce the original course index. The committed LLM topic map describes four lectures; the other three subject maps are empty.

### Try the demo

1. Open **Today** and inspect a risk warning and its recovery steps.
2. Choose **Not today** on a task, or **Skip to next day** in the footer, then inspect the revised plan.
3. Open **Your Twin**, edit a subject's strength or weak topics, and inspect the revision adjustments in **Plan**.
4. With material indexed, open **Subjects**, select that course, and ask a question. Inspect its citations and try a follow-up explanation.
5. Open **Add course** to try the sample handout or upload a course PDF. Review extracted fields before importing.

**Reset demo** replaces the current browser state with the seeded student.

### Checks

```bash
npm run lint
npx tsc --noEmit
npx tsx eval/isolation-check.mts
npm run build
npm start
```

Live evaluations require credentials and their source documents:

```bash
npx tsx --env-file=.env.local eval/extract-eval.mts
npx tsx --env-file=.env.local eval/isolation-check.mts --live
npx tsx eval/predict-eval.mts
```

For extraction evaluation, place each original PDF beside its matching `data/handouts/*.truth.json`. Predictor evaluation requires populated prediction output first.

</details>

## Data, credits, and licenses

The demo uses seeded student records, BITS course-handout evaluation schemes, and a generated sample handout. Course-material retrieval uses supplied lecture transcripts, with ingestion support for slides, tutorials, notes, and papers. No public student dataset or trained student-outcome model is included. Course documents remain the property of their authors; no redistribution license is asserted for them.

| Dependency / service | Credit and license / terms |
| --- | --- |
| Next.js, React, Tailwind CSS | Vercel, Meta, and Tailwind Labs; MIT. |
| Three.js, React Three Fiber, React Three Postprocessing | Three.js contributors and Poimandres; MIT. The `postprocessing` dependency uses Zlib. |
| TypeScript, Groq SDK | Microsoft and Groq; Apache-2.0. |
| unpdf, Zod, tsx, ESLint | Respective open-source contributors; MIT. |
| Hosted generation | OpenAI gpt-oss models served by Groq; Google Gemini; the configured Qwen vision model served by Groq. Hosted use is subject to the providers' terms and applicable model licenses. No model weights are redistributed here. |
| Retrieval and embeddings | Qdrant Cloud, Sentence Transformers MiniLM, and Qdrant BM25. Hosted use is subject to service terms and applicable model licenses. |

Exact dependency versions and package license declarations are recorded in [package-lock.json](package-lock.json). This repository does not currently include a license for the team's own code.

## Privacy and limits

Student state stays in this browser, with no server-side student database or cross-device sync. AI requests send the relevant profile fields and text to the selected provider. Course retrieval sends queries to Qdrant; ingestion uploads course passages to its index.

Notes coverage checks which topics appear in notes, not whether those notes are correct. Screenshot verification, audio transcription, and reinforcement learning from final grades are not implemented. Figures can be captioned during ingestion, but this version does not serve the original images in chat.

## Team


**Riverdale** — Hack After Hours 2026, BITS Pilani Dubai Campus.

| Member | Contribution |
| --- | --- |
| Prashanth Ananthakrishnan | Lead developer. Built most of the application and led the technical implementation. |
| Krish Anand | Contributed to topic discussions and helped shape the project idea and feature direction. |
| Sanjit Madankumar | Helped explore potential topics and identify the problem the project should address. |
| Dharan Chamarthi | Helped find and discuss project topics and contributed to the initial idea selection. |
