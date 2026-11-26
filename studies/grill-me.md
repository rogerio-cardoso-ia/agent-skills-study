# Study: grill-me / grilling (Matt Pocock)

Source: [`skills/mattpocock-grill-me`](../skills/mattpocock-grill-me)

## What it does
Flips the conversation: instead of the human prompting the agent, the agent interviews the human until both share the same understanding of a plan, decision or idea.

## How it works
- **Design tree:** every decision branches into the decisions that depend on it.
- **Frontier:** only the questions whose prerequisites are already settled. A question that depends on another open question waits for a later round.
- **Rounds:** the whole frontier is asked at once, numbered, each with a recommended answer, worded so "yes" accepts the recommendation.
- **Facts vs decisions:** facts are the agent's job (it looks them up, even with a sub-agent, without blocking the other questions). Decisions belong to the user.
- **Done when:** the frontier is empty and the user confirms the shared understanding. No action before that.

## Strengths
- Tiny and composable: the whole behavior fits in a short file, easy to adapt.
- The frontier rule avoids the classic failure of asking 20 questions at once, half of which depend on answers not given yet.
- Recommended answers make each round fast: the user mostly says yes and only argues where it matters.
- Separating facts from decisions saves the user's time.

## Limitations
- Generic by design: it does not know which questions matter for a given domain (security, cost, data privacy, regulation).
- No explicit anti-bias step: it sharpens the plan but does not ask whether the plan should exist at all.
- No stop criterion beyond an empty frontier, so on big topics the tree can grow for a long time.
- No output artifact defined: the shared understanding lives only in the conversation unless another skill writes it down.

## How I would adapt it
- Use it as the **interview engine** and keep domain questions in a separate checklist skill that seeds the first frontier.
- Add a **round zero** with anti-bias questions (pre-mortem, real user, cheapest test, kill criterion) before the design tree.
- Cap the session by an **investment level**: a small experiment gets one or two rounds, a product gets the full tree.
- End by writing the result to a file (discovery record or ADR) so the understanding survives the conversation.

## Verdict
Adopt as a building block. Its value is the interview discipline, not the content, which is exactly the part worth keeping generic.
