# Hi, I'm Michael 👋

CS senior at Penn State and Customer Success Engineer co-op at IBM. I build AI agents that call real tools and take real actions, and I care most about what makes them trustworthy: grounded answers, real evals, and a human in the loop.

🌐 **Portfolio:** [mightym215.github.io](https://mightym215.github.io)

## 🎬 Marquee: AI movie concierge
[Live demo](https://marquee-rdgp.onrender.com) · [Code](https://github.com/mightym215/marquee)

Tell it your mood, like *"something like Parasite but funnier, under 2 hours,"* and an agent finds real movies through an MCP server I wrote for TMDB and Letterboxd. Add a friend's Letterboxd and it plans movie night for both of you. I built it because I love movies.

- **8 tool MCP server** in TypeScript that works in the app and in any MCP client
- **Grounded picks:** if the agent recommends a movie it never actually retrieved, the code drops it
- **21 case eval harness** that checks every pick against real TMDB data for runtime, year, genre, language, rating, and watch history, plus 101 automated tests in CI
- **Model benchmark:** ran the same agent on Salesforce's open xLAM action model and traced its failures to a serving runtime that discarded valid tool calls ([results](https://github.com/mightym215/marquee/blob/main/apps/api/eval-reports/RESULTS.md))
- **GraphQL API and Agentforce:** a real time WebSocket subscription streams each agent step, and an Apex action lets a Salesforce agent search movies through the same API ([how it works](https://github.com/mightym215/marquee/tree/main/integrations/salesforce))

`TypeScript` `MCP` `Claude API` `React` `Express` `GraphQL` `WebSockets` `Apex` `Vitest` `Render`

## 🎭 Turncoat: a model that works against your agent
[See it work](https://mightym215.github.io/turncoat/) · [Code](https://github.com/mightym215/turncoat)

Most agents keep their rules in the prompt. Turncoat takes the model's place, asks for the worst things your tools allow, and shows what your code lets through.

- **Found real bugs in my own apps:** one cut off reply made MatchPoint email the same people twice, with all 40 tests passing ([fix](https://github.com/mightym215/matchpoint/pull/1))
- **The fixes take Marquee from 3 of 7 safety rules held to 7 of 7** over 2,000 hostile runs ([fix](https://github.com/mightym215/marquee/pull/1))
- **Works with any language:** it speaks the Claude and OpenAI API formats, so the agent runs unmodified
- **Shrinks every break** to the shortest version that still works, then replays it in CI

`JavaScript` `Node` `Property based testing` `Delta debugging` `GitHub Actions`

## 🕒 SteadyMe: fixes your week when plans change
[Try it](https://mightym215.github.io/steadyme/) · [Code](https://github.com/mightym215/steadyme)

Type *"I picked up a shift Thursday 5 to 9"* and it shows what has to move and why, then waits for your yes. It started as a class startup project built on student interviews.

- **Moves very little:** 95% of sessions stay put after a surprise shift, across 500 simulated weeks. Planning over from scratch keeps 16%
- **Exact about what fits:** it tells you how short you are and offers fixes it already checked, tested against brute force
- **Private:** reads Canvas and Google calendar files right in the browser, with no account and no server

`JavaScript` `Constraint scheduling` `Simulated annealing` `iCalendar` `GitHub Actions`

## 🤝 MatchPoint: multi agent mentorship matching
[Code](https://github.com/mightym215/matchpoint)

Matches mentors with mentees, drafts first meeting agendas, and follows up on pairs that have gone quiet.

- **Three specialist agents** (matcher, agenda, nudge) on native tool calling with no framework, each with Pydantic validated outputs
- **Hand labeled eval harness** scored against the real matcher code, reporting precision@k and accuracy, plus 43 tests in CI
- **Full observability:** every run logs tokens, latency, and a full trace in a custom dashboard
- **Human approval** before any match is committed, and dry runs by default for everything the agents would send

`Python` `FastAPI` `PostgreSQL` `Anthropic SDK` `Next.js` `Docker` `GitHub Actions`

## 🛠️ Tech I work with
`Python` `TypeScript` `FastAPI` `Express` `React` `Next.js` `GraphQL` `PostgreSQL` `Docker` `Kubernetes` `MCP`

## 📫 Reach me
[LinkedIn](https://www.linkedin.com/in/michaelkwasimensah/) · [Portfolio](https://mightym215.github.io) · michaelmensah274@gmail.com
