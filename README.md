# Ahead

**See the crunch before it hits.**

Ahead helps university students decide what to study today, spot overloaded weeks, and catch up when a plan slips. It connects a student's deadlines, available time, course material, and learning difficulties in one place.

Built by **Team Riverdale** for **Hack After Hours 2026**, in the **EdTech / Future of Learning** track.

## The problem

A deadline calendar tells you when work is due. It doesn't tell you whether you have enough time to finish it, what to move when you miss a day, or which topics need more attention. During assignment and exam season, those decisions pile up across several subjects at once.

Ahead turns that workload into a daily plan and keeps adjusting it as the student works. Its student profile, called **Your Twin**, also connects what happens while studying to what gets scheduled next.

## What the prototype does

| Feature | What the student can do |
| --- | --- |
| Course handout import | Upload a PDF, review extracted assessments, dates, weightages, and syllabus topics, then add them to the plan. Unannounced dates stay TBA. |
| Daily planning | Get tasks sized to available study hours. Mark work done, log actual time, or choose **Not today** to reschedule it. Missed work rolls forward. |
| Crunch forecast | See eight weeks of upcoming workload, comparing hours of work against available study time across subjects. |
| Early warnings | See which assessments are at risk, why, and a recovery plan that can add study time and rebalance the schedule. |
| Your Twin | Review and edit subject strengths, weak topics, grades, goals, explanation preferences, and study habits. Student edits are protected from automatic updates. |
| Course-material chat | Ask questions against indexed course material, read cited passages, and get explanations adapted to the subject profile. Follow-up checks help identify what is still unclear. |
| Twin Curator | Review proposed profile changes from a chat session before accepting them. |
| Revision priorities | Give weak topics more revision time and adjust session length and internal deadlines to the student's habits. Exam-topic scores also affect revision when prediction data is available. |

The interface includes a voxel student character, an editable character sheet, subject pages, and a topic map with prerequisites.

### Exam-topic ranking: implemented, awaiting populated results

The predictor extracts question references from past papers and ranks topics using **40% past-paper frequency, 20% recency, 30% lecture emphasis, and 10% notes coverage**. It explains each ranking and can generate practice questions with cited AI model answers. Students can also upload past papers from a subject page.

These are revision priorities, not guarantees about an upcoming exam. In this checkout, every committed prediction file is empty: there are no saved rankings, generated questions, or measured prediction results yet.

## How the pieces connect

If a student repeatedly postpones an assignment, Ahead reschedules the remaining tasks, updates the risk warning, and offers a recovery plan. If a student struggles with a topic in chat, they can accept a profile update; that topic then receives more revision time. The profile is separate for each subject, so needing simpler explanations in one course does not set the level for every course.

## Architecture

| Layer | Responsibility |
| --- | --- |
| Next.js App Router + React | Today, Plan, Subjects, Your Twin, and course import screens; server API routes for AI requests. |
| Browser localStorage | Student profile, assessments, tasks, progress, chat-derived profile updates, and uploaded past-paper records. No account is required. |
| TypeScript planning engine | Task breakdown, scheduling, time-estimate correction, crunch forecasts, risk scores, and recovery plans. These calculations run without an LLM. |
| Groq / Gemini | Structured extraction, task steps, adapted explanations, profile proposals, and generated questions. Outputs are checked with Zod schemas. |
| Qdrant Cloud | Course-material retrieval using dense semantic search and BM25 keyword search, combined with reciprocal rank fusion. |
| Ingestion scripts | Read material, split it into cited passages, build topic maps, and index each subject in its own collection. Queries also filter by subject. |

The LLM handles unstructured documents and explanations. Scheduling and scoring stay in ordinary code so the same inputs produce the same plan and the reasons can be inspected.

### Model routing

| Job | Configured model / service |
| --- | --- |
| Live chat, handout extraction, onboarding, task steps | `openai/gpt-oss-120b` through Groq, unless overridden by `GROQ_MODEL`. |
| Twin Curator and profile summary | `openai/gpt-oss-20b` through Groq, unless overridden by `GROQ_FALLBACK_MODEL`. |
| Ingestion topic mapping, offline prediction, in-app past-paper extraction | Gemini Flash by default; the model ID is configurable. Build jobs can use `BUILD_MODEL` or `GROQ_BUILD_MODEL`. |
| Figure captions during ingestion | `qwen/qwen3.8-27b` through Groq by default, configurable with `GROQ_VISION_MODEL`. |
| Retrieval | `sentence-transformers/all-minilm-l6-v2` and `qdrant/bm25` through Qdrant Cloud Inference. |

Rate-limit handling reports retries and labels fallback results. Saved demo answers are supported, but the committed demo-answer cache is currently empty. The routes above describe the implementation; they do not imply that every model path has been evaluated.

## What we tested

The committed [handout extraction report](eval/results/extraction.md) compares extracted rows with hand-checked answers for three BITS course handouts: Operating Systems, Principles of Programming Languages, and Theory of Computation. Each handout was run three times. A row counts as correct only when both its date and weightage match; TBA must remain unset.

| Model | Correct rows across repeated runs | Failed calls | Average latency of successful calls |
| --- | --- | --- | --- |
| gpt-oss-120b | 42 / 42 | 0 / 9 | 4.84 seconds |
| gpt-oss-20b | 27 / 42 | 3 / 9 | 4.51 seconds |

The [smaller-model report](eval/results/extraction-gpt-oss-20b.md) records structured-output and truncation failures. Failed calls count as missed rows. A synthetic sample handout was tested separately and is excluded from these totals. This small test supports the choice of the larger extraction model; it does not establish accuracy on arbitrary university documents.

The repository also contains a subject-isolation check and an exam-predictor evaluation script. The latter supports leave-one-exam-out and chronological comparisons against baselines, but there is no committed result report yet. There is also no committed risk-prediction accuracy report or student outcome study. Risk percentages currently come from fixed logistic weights over pace, workload pressure, postponements, and deadline-week load; they are not validated probabilities of a real student missing a deadline.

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

## Privacy and current limits

The student state lives in this browser's localStorage, with no server-side student database or cross-device sync. AI features send the relevant profile fields and request text to the selected provider. Course retrieval sends queries to Qdrant, and ingestion uploads course passages to the index. This is not an entirely offline application.

The prototype does not include submission-screenshot verification, lecture-audio transcription, or reinforcement learning from final grades. Notes coverage measures whether topics appear in indexed notes; it does not verify that the notes are factually correct. Figures can be captioned during ingestion, but there is no course-image serving route in this checkout.

## Team

**Riverdale** — Hack After Hours 2026, BITS Pilani Dubai Campus.

Member names and individual roles are awaiting confirmation from the team.
