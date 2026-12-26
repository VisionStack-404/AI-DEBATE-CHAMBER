# Follow-Up Chat Streaming Handler Example

> **Classification:** Illustrative Example — Not Production Code  
> **Date:** 2026-12-26  
> **Repository Context:** `VisionStack-404/AI-DEBATE-CHAMBER` (`app/api/chat/route.ts`, `app/components/ChatBox.tsx`)

## Overview

This TypeScript snippet illustrates a minimal pattern for forwarding an interactive follow-up question from a debate UI (`ChatBox`) to a Next.js App Router API route (`POST /api/chat`) and reading a streamed plain-text response.

## Illustrative Example — Not Production Code

```ts
// Example client helper (illustrative only; adapt types and error handling to your repo).
export interface FollowUpPayload {
  topic: string;
  stance: "PRO" | "CON";
  question: string;
  previousTurnIds?: string[];
}

export async function streamFollowUpReply(
  payload: FollowUpPayload,
  onChunk: (text: string) => void,
  signal?: AbortSignal
): Promise<void> {
  const response = await fetch("/api/chat", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(payload),
    signal,
  });

  if (!response.ok) {
    throw new Error(`Follow-up request failed with status ${response.status}`);
  }

  if (!response.body) {
    throw new Error("Response body is empty; expected a readable stream.");
  }

  const reader = response.body.getReader();
  const decoder = new TextDecoder();

  try {
    while (true) {
      const { done, value } = await reader.read();
      if (done) break;
      onChunk(decoder.decode(value, { stream: true }));
    }
    // Flush any remaining buffered bytes.
    const tail = decoder.decode();
    if (tail) onChunk(tail);
  } finally {
    reader.releaseLock();
  }
}
```

## Usage Sketch

```ts
const controller = new AbortController();
let buffer = "";

await streamFollowUpReply(
  {
    topic: "Open-source models vs. closed frontier models",
    stance: "CON",
    question: "What governance risks remain if weights are fully open?",
  },
  (chunk) => {
    buffer += chunk;
    // Update component state here.
  },
  controller.signal
);
```

## Notes

- Uses `AbortSignal` so callers can cancel an in-flight stream when a user switches debate topics or unmounts `ChatBox`.
- Assumes `POST /api/chat` returns a UTF-8 readable stream; if the actual route returns JSON or Server-Sent Events (SSE), replace the decoder loop with the corresponding parser.
