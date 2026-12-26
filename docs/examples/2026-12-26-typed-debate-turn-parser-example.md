# Typed Debate Turn Parser Example

**Classification:** Illustrative Example — Not Production Code  
**Date:** 2026-12-26  
**Repository:** VisionStack-404/AI-DEBATE-CHAMBER

This snippet demonstrates a lightweight TypeScript helper for validating and normalizing structured PRO/CON turn payloads returned by a multi-agent debate backend (e.g., alongside `lib/debateEngine.ts` or `app/components/DebateEnvironment.tsx`). It is an illustrative example only and is not wired into the repository's production routes.

```typescript
// Illustrative Example — Not Production Code

export type DebateStance = 'PRO' | 'CON';
export type DebateModel = 'llama-3.3' | 'claude-3' | 'gemini-2.5';

export interface DebateTurn {
  id: string;
  round: number;
  stance: DebateStance;
  model: DebateModel;
  argument: string;
  timestamp: string;
}

const VALID_STANCES = new Set<string>(['PRO', 'CON']);
const VALID_MODELS = new Set<string>(['llama-3.3', 'claude-3', 'gemini-2.5']);

/**
 * Safely parses an unknown API payload into a typed DebateTurn.
 * Returns null when required fields are missing or invalid.
 */
export function parseDebateTurn(raw: unknown): DebateTurn | null {
  if (typeof raw !== 'object' || raw === null) {
    return null;
  }

  const record = raw as Record<string, unknown>;
  const { id, round, stance, model, argument, timestamp } = record;

  if (
    typeof id !== 'string' ||
    typeof round !== 'number' ||
    !Number.isInteger(round) ||
    round < 1 ||
    typeof stance !== 'string' ||
    !VALID_STANCES.has(stance) ||
    typeof model !== 'string' ||
    !VALID_MODELS.has(model) ||
    typeof argument !== 'string' ||
    argument.trim().length === 0 ||
    typeof timestamp !== 'string'
  ) {
    return null;
  }

  return {
    id,
    round,
    stance: stance as DebateStance,
    model: model as DebateModel,
    argument: argument.trim(),
    timestamp,
  };
}

/**
 * Filters an array of unknown items into valid, round-ordered DebateTurn entries.
 */
export function normalizeDebateTranscript(payload: unknown): DebateTurn[] {
  if (!Array.isArray(payload)) {
    return [];
  }

  return payload
    .map(parseDebateTurn)
    .filter((turn): turn is DebateTurn => turn !== null)
    .sort((a, b) => a.round - b.round);
}
```

## Notes

- In a production Next.js app, consider pairing runtime validation with a schema library if payloads grow more nested.
- Keeping `stance` and `model` checks explicit avoids unexpected UI rendering states inside components such as `DebateCard.tsx`.
