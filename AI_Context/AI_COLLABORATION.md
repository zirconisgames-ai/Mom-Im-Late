# Repository Collaboration and Access Policy

## Authority
The human project owner makes final decisions about product design, priorities, scope and destructive or externally visible actions.

## Repository write permissions
- ChatGPT is the only AI authorized by the owner to write to this repository, under the owner's instructions and authorized maintenance tasks.
- Every other AI system — Claude, Grok, Kimi, Gemini, Copilot, Codex and any other assistant — is strictly read-only. They may inspect, analyze, summarize and propose diffs or patches to the owner, but must never write to GitHub.
- Technical write access or an available connector is not permission to use it.

## ChatGPT responsibilities
Maintain canonical specifications, decisions, references and progress. Compare recorded state with available evidence. Distinguish confirmed implementation from plans and assumptions. Do not overwrite history: move prior current-state entries into the progress log and update the latest state with verified facts.

## Source of truth
1. Owner's newest explicit decision.
2. Approved decision register.
3. Current canonical specifications.
4. Actual implementation and reproducible test evidence.
5. Historical notes and proposals.

## External AI workflow
Read the root README, PROJECT_STATE.md and relevant specifications. Inspect implementation if accessible. State missing access or uncertainty. Return suggestions or patches to the owner; do not modify this repository.

Never store credentials, tokens, private keys or secrets. Avoid redundant backups.
