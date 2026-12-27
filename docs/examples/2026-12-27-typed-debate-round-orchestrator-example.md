# Typed Debate Round Orchestrator Example

> **Classification:** Illustrative Example — Not Production Code  
> **Date:** 2026-12-27  
> **Repository:** VisionStack-404/AI-DEBATE-CHAMBER

## Overview

This illustrative TypeScript example shows how a debate orchestrator can coordinate alternating `PRO` and `CON` turns across multiple rounds using a shared history array. It is inspired by the multi-agent debate structure (`lib/debateEngine.ts` and `app/api/debate/route.ts`) but uses simplified, self-contained interfaces and mock generation logic.

## Example Code

```typescript
// Illustrative Example — Not Production Code

export type DebateStance = "PRO" | "CON";

export interface AgentConfig {
  id: string;
  model: "llama-3.3" | "claude-3" | "gemini-2.5";
  stance: DebateStance;
}

export interface DebateTurn {
  round: number;
  agentId: string;
  model: AgentConfig["model"];
  stance: DebateStance;
  argument: string;
  timestamp: string;
}

export interface RoundOrchestratorOptions {
  topic: string;
  rounds: number;
  proAgent: AgentConfig;
  conAgent: AgentConfig;
  generateArgument: (
    agent: AgentConfig,
    topic: string,
    history: readonly DebateTurn[]
  ) => Promise<string>;
}

/**
 * Runs alternating PRO and CON turns for the specified number of rounds.
 * Each agent receives the full prior transcript as context.
 */
export async function orchestrateDebateRounds(
  options: RoundOrchestratorOptions
): Promise<DebateTurn[]> {
  const { topic, rounds, proAgent, conAgent, generateArgument } = options;
  const transcript: DebateTurn[] = [];
  const turnOrder: AgentConfig[] = [proAgent, conAgent];

  for (let round = 1; round <= rounds; round++) {
    for (const agent of turnOrder) {
      const argument = await generateArgument(agent, topic, transcript);

      transcript.push({
        round,
        agentId: agent.id,
        model: agent.model,
        stance: agent.stance,
        argument,
        timestamp: new Date().toISOString(),
      });
    }
  }

  return transcript;
}
```

## Key Patterns Demonstrated

- **Dependency injection for model calls:** Passing `generateArgument` decouples turn scheduling from specific provider SDKs.
- **Readonly context passing:** Supplying `readonly DebateTurn[]` discourages unintended mutation of prior turns inside model adapters.
- **Deterministic turn ordering:** Nested loops guarantee alternating `PRO` and `CON` turns per round before advancing.

## Notes

This snippet is for documentation and learning only. It is not wired into the repository's runtime code and omits error handling, retries, timeouts, and token-budget enforcement.
