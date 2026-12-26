# Typed Multi-Agent Debate Request Example

> **Classification:** Illustrative Example — Not Production Code  
> **Date:** 2026-12-26

This snippet demonstrates a typed TypeScript helper for dispatching a PRO/CON debate request to an API route such as `app/api/debate/route.ts` and normalizing the response shape for UI components like `app/components/DebateEnvironment.tsx`.

## Code Example

```typescript
// Illustrative Example — Not Production Code
export type DebateStance = "PRO" | "CON";

export type ModelProvider = "llama-3.3" | "claude-3" | "gemini-2.5";

export interface DebateRequest {
  topic: string;
  rounds: number;
  proModel: ModelProvider;
  conModel: ModelProvider;
}

export interface DebateTurn {
  round: number;
  stance: DebateStance;
  model: ModelProvider;
  argument: string;
  createdAt: string;
}

export interface DebateResponse {
  topic: string;
  turns: DebateTurn[];
}

/**
 * Sends a debate prompt to the local Next.js debate endpoint.
 * Includes basic input validation and HTTP status checking.
 */
export async function requestDebate(
  payload: DebateRequest,
  signal?: AbortSignal
): Promise<DebateResponse> {
  const trimmedTopic = payload.topic.trim();
  if (!trimmedTopic) {
    throw new Error("Debate topic must not be empty.");
  }
  if (payload.rounds < 1 || payload.rounds > 5) {
    throw new Error("Rounds must be between 1 and 5.");
  }

  const response = await fetch("/api/debate", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ ...payload, topic: trimmedTopic }),
    signal,
  });

  if (!response.ok) {
    const detail = await response.text().catch(() => "");
    throw new Error(`Debate request failed (${response.status}): ${detail || response.statusText}`);
  }

  return (await response.json()) as DebateResponse;
}

// Example usage
async function demo(): Promise<void> {
  const controller = new AbortController();
  const result = await requestDebate(
    {
      topic: "Should open-weight models be regulated like frontier closed models?",
      rounds: 2,
      proModel: "claude-3",
      conModel: "llama-3.3",
    },
    controller.signal
  );

  for (const turn of result.turns) {
    console.log(`[Round ${turn.round} | ${turn.stance} | ${turn.model}] ${turn.argument}`);
  }
}

void demo;
```

## Notes
- Keeps request and response contracts explicit for client/server alignment.
- Supports request cancellation via `AbortSignal`, useful when users start a new debate topic in the UI.
- Runtime schema validation (e.g., Zod) should be used before treating external JSON as production-safe.
