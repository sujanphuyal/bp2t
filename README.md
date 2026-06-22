# BP2T — Business Proposal to Tickets

Transform vague business proposals into structured, approved requirements and Jira-ready engineering tickets using AI with mandatory human approval at every stage.

## Features

- **Multi-format input**: free-form text, PDF, Word (.docx), voice recording (transcribed via Whisper)
- **7-phase workflow** with human approval gates:
  1. Input Analysis
  2. Business Requirements Document (BRD)
  3. Epics & Capabilities
  4. User Stories (Gherkin acceptance criteria)
  5. Task Decomposition (Frontend, Backend, DB, API, Security, etc.)
  6. Validation & Gap Analysis
  7. Jira Export & Engineer Templates
- **AI-powered** structuring via NVIDIA Nemotron (with demo mock data when no API key is set)
- **Export formats**: Jira CSV, JSON, REST API payload, Markdown with engineer work templates
- **Requirements traceability matrix** from business goal → epic → story → task
- **Persistent state** in browser localStorage

## Quick Start

```bash
npm install
cp .env.example .env.local
# Add your NVIDIA_API_KEY to .env.local
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `NVIDIA_API_KEY` | No* | NVIDIA Integrate API key for Nemotron analysis |
| `NVIDIA_API_BASE_URL` | No | API base URL (default: `https://integrate.api.nvidia.com/v1`) |
| `NVIDIA_MODEL` | No | Model ID (default: `nvidia/nemotron-3-ultra-550b-a55b`) |
| `NVIDIA_REASONING_BUDGET` | No | Thinking token budget (default: `16384`) |
| `OPENAI_API_KEY` | No | Optional — Whisper voice transcription only |

\* Without `NVIDIA_API_KEY`, the app runs in **demo mode** with realistic mock outputs so you can test the full workflow.

## Workflow

1. Paste a vague business proposal, upload documents, or record voice
2. AI analyzes input and surfaces clarification questions
3. **Approve** or **Request Revision** at each phase
4. Progress through BRD → Epics → Stories → Tasks → Validation
5. Download Jira exports and engineer work templates

## Tech Stack

- Next.js 16 (App Router)
- TypeScript
- Tailwind CSS
- NVIDIA Integrate API (Nemotron 3 Ultra) + optional OpenAI Whisper
- mammoth (DOCX), pdf-parse (PDF)

## Project Structure

```
src/
├── app/
│   ├── api/
│   │   ├── parse/       # Document text extraction
│   │   ├── process/     # AI phase processing
│   │   └── transcribe/  # Voice → text
│   └── page.tsx
├── components/          # UI workflow components
└── lib/
    ├── ai.ts            # NVIDIA Nemotron client + demo mocks
    ├── export.ts        # Jira CSV/JSON/REST/Markdown
    ├── parse-input.ts   # File parsing
    ├── prompts.ts       # Phase-specific AI prompts
    and types.ts         # Domain types
```

## License

MIT
