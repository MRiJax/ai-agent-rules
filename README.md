# Running AI agents with real limits: how I set the rules for a home multi-agent system

## What this is

I run five AI projects, and the always-on side of all of them lives on one Linux server at home. There's a brokerage trading agent, a prediction-market system, a strategy research lab, an ML portfolio hub, and an admin agent that owns the server itself. Some of them act on their own inside fixed limits, and the rest only research and report back to me. I'm the owner and the one who makes the calls, and Claude agents write the code, tests and prompts at my direction. The short version is that I set the rules, the AI agents write the code, and I approve every change before it goes live.

## How the work is split: model tiers by job

Each job goes to the lowest tier that has proved it can do that job well. Plain code handles every number, because a count or a threshold shouldn't depend on a model. Open-weight local models take bulk text work like summaries, tagging and log triage. Smaller Claude models do the mechanical agent steps, and the middle tiers do the reading and building. The top tier only designs, decides and does the last check.

The morning pipeline on the ML hub shows how this fits together. Code screens the full list of stocks and funds first. A local model tags the best candidates, and code verifies every number it writes. A smaller Claude agent turns that into a ranked shortlist, and the top model makes the decision. The agents also share a map of every scheduled job and a booking calendar for the server's single GPU, so they don't run over each other.

## Judgment point 1: hard limits live in code, not in the prompt

A prompt can ask a model to follow a rule, but it can't make it. So the limits I care about most are enforced by code that the model can't talk its way past.

On the brokerage agent, the model that decides never holds an order tool. Code turns its decision into a plan, and a separate run places that plan. A hook checks every broker call against the approved plan and refuses anything that doesn't match. The model can't override a refusal.

```mermaid
flowchart LR
  A[Deciding model] -->|decision| B[Code builds the order plan]
  B --> C[Separate run places the plan]
  C -->|every broker call| D{Hook checks the call against the plan}
  D -->|matches| E[Order goes through]
  D -->|anything else| F[Refused]
```

A few rules hold across every project. Only one machine may ever trade. Local models never get order, send or delete tools. Research is read-only and paper-only. The strategy lab's research scout reaches brokerage data only through read-only tools on an allow-list that fails closed, so anything not on the list is refused.

## Judgment point 2: a cheaper model has to earn the job

Saving usage matters to me, but quality comes first. The rule, as I wrote it: "the local ai must provide the same quality or better than the claude call if it is to replace claude." Every move down a tier goes through a side-by-side test first. The result goes in a ledger so nobody runs the same test twice.

Sometimes the cheaper model earns it. A local triage model on the brokerage agent was only trusted after it passed the hard-catch test set. Sometimes it doesn't. A local research briefing on the ML hub went through a graded test with a plan that was registered before it ran. It failed on accuracy, so it was closed and never shipped.

Most of the studies in the strategy lab end with "nothing beats what runs now," and they're reported that way. I'd rather keep what works than ship a change that doesn't hold up.

## Judgment point 3: nothing goes live without my yes

Every live change needs my explicit approval in that project's own chat. A message from one agent to another never counts as approval. Strategy changes come to me with a before and after table, so I can see exactly what would move. The prediction-market bot may only lower its own limits, and I keep the ceilings. On the brokerage agent, a weekly post-mortem goes through the losses and turns them into proposed changes. I approve or turn down each one on its own.

## What broke, and who did what

In late November the server went down. It was rebuilt from a fresh OS install and every project was restored. The first encrypted backup was read back in full with no errors. I built the server myself, as I have built most of my computers, and the admin agent did the software rebuild under my direction.

When something breaks, we find the cause with controlled tests, not guesses. When one of the game servers on the same machine crashed, we removed plugins first and narrowed the crash down to specific maps.

To be clear about who did what: I set the requirements, the risk limits and the model policy. I verify the code, check the results and make the calls. The agents do the Python, Linux and testing work under my direction. My part is deciding what gets built, what it's allowed to do, and whether it's good enough to go live.

If you have questions about how any of this is set up, you can reach me on LinkedIn: linkedin.com/in/mrileyjacks
