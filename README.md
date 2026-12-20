# AI/ML Roadmap

A complete, structured AI/ML learning roadmap app — A to Z, nothing skipped.
Built for anyone who wants to learn AI/ML deeply, in the right order.

## Download (Windows)

Go to the [Releases](../../releases) page and download **AIML-Roadmap.exe**.
It is a portable app: no installation, just double-click and run.

## Features

- **16 phases** in learning order: Setup, Python, CS Fundamentals & DSA, Maths,
  Data & SQL, Machine Learning, Deep Learning (PyTorch, CV, Transformers),
  NLP & LLMs, RAG, Agents / MCP / Evals, Multimodal, Small & On-Device Models,
  Deployment / MLOps / LLMOps, AI Security, System Design, Portfolio & Career —
  plus 2027–28 trends.
- **616 tickable topics** nested folder-style: Topic > Subtopics > Sub-subtopics.
- **A diagram with every phase** (ML pipeline, neural network, RAG pipeline,
  agent loop, security layers, and more).
- **Progress tracking**: tick what you learn; overall percentage ring, per-phase
  percentage, done/remaining counts and "Next up" update automatically.
- Search, All / Remaining / Done filters, expand/collapse all, reset with confirmation.
- Clean white theme, works on desktop and mobile sizes.

## Your progress stays yours

Progress is saved **locally on your own device/browser** (localStorage).
Nothing is uploaded anywhere. Each person who uses the app has their own
separate progress. Note: progress does not sync between devices, and clearing
browser/app data resets it.

## Run in a browser

Open `index.html` in any modern browser — it is a single self-contained file,
no internet needed.

## Build the EXE yourself

```bash
npm install
npm run build:win
```

The portable EXE is created in `dist/`. A GitHub Actions workflow
(`.github/workflows/build-exe.yml`) also builds it automatically on every push
to `main` and publishes it to the Release.

## License

MIT
