# Typed Debate Judge Scoring Example

**Classification:** Illustrative Example — Not Production Code  
**Date:** 2026-12-27  
**Repository:** VisionStack-404/AI-DEBATE-CHAMBER  
**Related Area:** `lib/debateEngine.ts` (conceptual extension)

## Overview

This standalone TypeScript example illustrates how a typed scoring rubric could evaluate PRO and CON arguments in a multi-agent debate. It is provided solely as a reference pattern and is not wired into the repository's runtime code.

## Code Example

```typescript
// Illustrative Example — Not Production Code

export type DebateStance = "PRO" | "CON";

export interface RubricScores {
  logic: number; // 1 to 10
  evidence: number; // 1 to 10
  rebuttal: number; // 1 to 10
}

export interface ArgumentEvaluation {
  agentId: string;
  stance: DebateStance;
  round: number;
  scores: RubricScores;
  weightedTotal: number;
}

const RUBRIC_WEIGHTS: Record<keyof RubricScores, number> = {
  logic: 0.4,
  evidence: 0.35,
  rebuttal: 0.25,
};

export function calculateWeightedScore(scores: RubricScores): number {
  const total =
    scores.logic * RUBRIC_WEIGHTS.logic +
    scores.evidence * RUBRIC_WEIGHTS.evidence +
    scores.rebuttal * RUBRIC_WEIGHTS.rebuttal;

  return Math.round(total * 100) / 100;
}

export function evaluateRound(
  proEval: Omit<ArgumentEvaluation, "weightedTotal">,
  conEval: Omit<ArgumentEvaluation, "weightedTotal">
): { winner: DebateStance | "DRAW"; margin: number } {
  const proTotal = calculateWeightedScore(proEval.scores);
  const conTotal = calculateWeightedScore(conEval.scores);
  const margin = Math.round(Math.abs(proTotal - conTotal) * 100) / 100;

  if (proTotal === conTotal) {
    return { winner: "DRAW", margin: 0 };
  }

  return {
    winner: proTotal > conTotal ? "PRO" : "CON",
    margin,
  };
}

// Example usage
const sampleResult = evaluateRound(
  {
    agentId: "llama-3.3",
    stance: "PRO",
    round: 1,
    scores: { logic: 8, evidence: 7, rebuttal: 9 },
  },
  {
    agentId: "claude-3",
    stance: "CON",
    round: 1,
    scores: { logic: 8, evidence: 8, rebuttal: 7 },
  }
);

// Output: { winner: "PRO", margin: 0.15 }
void sampleResult;
```

## Notes

- Keep rubric weights in a single typed record so updates stay consistent across rounds.
- Input validation (e.g., clamping scores between `1` and `10`) should be added before accepting untrusted LLM JSON output.
