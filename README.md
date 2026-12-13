# Shipwright — AI Copilot for Solo Game Devs

Shipwright is a hireable AI agent on ASI:One that helps solo and indie game developers actually finish and ship their games.

Try it: https://asi1.ai/ai/agent1qwq04hwh9z8lwvnykakmstw4u49pjeey4pxmnq6lnk8m36tm458t7m42yuy
Agentverse: https://agentverse.ai/agents/details/agent1qwq04hwh9z8lwvnykakmstw4u49pjeey4pxmnq6lnk8m36tm458t7m42yuy/profile

Give Shipwright a game idea and it returns: 1) a one-line core loop; 2) a 7-day prototype plan, one concrete build task per day sized for a single evening session; 3) starter code for the riskiest mechanic (Unity C# by default); 4) an asset checklist, free sources first; 5) a shipping checklist. It tracks what you finished and adapts the plan. Scope gets cut before quality does.

## Why
Most solo devs don't quit because the idea is bad — they quit because the next step is unclear and the scope is unbounded. Shipwright turns "make my game" into "tonight, build exactly this."

## How it was built
Hosted agent on Agentverse (Fetch.ai), available on ASI:One. Structured output contract (core loop, daily tasks, code, assets, shipping), one-clarifying-question limit, scope-cutting rules. Built during Merry Shipmas, Fetch.ai challenge.

## Example
Input: "A 2D platformer where you play a cat delivering mail in a flooded city, Unity, evenings only." Shipwright returns the core loop, a 7-evening build plan, starter PlayerController code, free asset sources, and a shipping checklist.

## What's next
Progress tracking across sessions, engine presets (Godot, Unreal, web), and a playtest feedback loop.
