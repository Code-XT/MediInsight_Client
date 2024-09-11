# MediInsight

A Next.js app that summarizes an uploaded clinical report with Gemini and answers questions about it using retrieval over a Pinecone index of clinical findings.

Live demo: https://medi-insight4u.vercel.app

## Features

- Upload a lab report as an image (JPEG, PNG, WebP) or PDF. Images are re-encoded as JPEG in the browser to reduce size before upload.
- Gemini extracts a short summary of the report, focusing on abnormal biomarkers and their values, and leaves out the patient name and dates.
- The summary is editable, so you can add patient history or symptoms before confirming it.
- Chat with the confirmed report: answers stream into the UI, and the retrieved clinical findings used for the answer are shown in a "Relevant Info" panel.
- Light and dark themes; responsive layout with the report panel in a drawer on small screens.

## How it works

1. **Report extraction** (`app/api/extractreportgemini`): the browser sends the file as a base64 data URL. The route passes it to `gemini-1.5-pro` as inline data together with a summarization prompt and returns the text.
2. **Retrieval** (`utils.ts`): for each chat message, the report summary and the user question are combined into a query and embedded with `mixedbread-ai/mxbai-embed-large-v1` through the Hugging Face Inference API. The vector is used to query the Pinecone index `index-one` (namespace `med-1`) for the top 5 matches, and each match's `chunk` metadata is collected as a "clinical finding". This repo only queries the index; it does not populate it.
3. **Answering** (`app/api/medichatgemini`): the report summary, the question and the retrieved findings go into one prompt for `gemini-1.5-pro-latest` (via the Vercel AI SDK Google provider). The response is sent with `streamText` / `toDataStreamResponse`, with the retrievals attached as stream data.
4. **UI**: `useChat` from `ai/react` renders the streamed tokens and reads the attached retrievals for the "Relevant Info" accordion.

## Stack

- Next.js 14 (App Router), React 18, TypeScript
- Vercel AI SDK (`ai`, `@ai-sdk/google`), `@google/generative-ai`
- Pinecone (`@pinecone-database/pinecone`), Hugging Face Inference (`@huggingface/inference`)
- Tailwind CSS, shadcn/ui (Radix UI), `next-themes`, `markdown-it`, DOMPurify

## Running locally

```bash
npm install
npm run dev      # http://localhost:3000
npm run build && npm start
```

You need a Pinecone index named `index-one` with a `med-1` namespace whose vectors were created with the same embedding model and carry the text in a `chunk` metadata field (see `app/config.ts`).

## Environment variables

Create `.env.local` with:

| Variable | Used for |
| --- | --- |
| `GEMINI_API_KEY` | Google Gemini API, for report extraction and chat answers |
| `PINECONE_API_KEY` | Querying the Pinecone vector index |
| `HF_TOKEN` | Hugging Face Inference API, for query embeddings |
