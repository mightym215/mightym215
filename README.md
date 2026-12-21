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

## 🤝 MatchPoint: multi agent mentorship matching
[Code](https://github.com/mightym215/matchpoint)

Matches mentors with mentees, drafts first meeting agendas, and follows up on pairs that have gone quiet.

- **Three specialist agents** (matcher, agenda, nudge) on native tool calling with no framework, each with Pydantic validated outputs
- **Hand labeled eval harness** scored against the real matcher code, reporting precision@k and accuracy, plus 43 tests in CI
- **Full observability:** every run logs tokens, latency, and a full trace in a custom dashboard
- **Human approval** before anything with a real side effect, like sending an email or committing a match

`Python` `FastAPI` `PostgreSQL` `Anthropic SDK` `Next.js` `Docker` `GitHub Actions`

## 🐶 Good Boy: train an agent that can't be sweet talked
[Play it](https://mightym215.github.io/goodboy/) · [Code](https://github.com/mightym215/mightym215.github.io/tree/main/goodboy)

A puzzle game about AI agent guardrails, starring a goldendoodle who runs a bakery counter. A raccoon in a trench coat wants free biscuits, and "please don't" isn't going to stop him.

- **Eight levels** that each teach one real idea: instructions, action filters, grounding, state, and human approval
- **Provably fair:** a brute force solver in the tests shows every level is winnable and can't be won without the idea it teaches

`JavaScript` `SVG` `Node test runner` `GitHub Actions`

## 🍞 Proof: bread that fits around class
[Try it](https://mightym215.github.io/proof/) · [Code](https://github.com/mightym215/mightym215.github.io/tree/main/proof)

I bake sourdough and focaccia, and dough doesn't care about your class schedule. Paint your busy hours, say when you want to eat, and it plans every step for times you're free.

- **Dynamic programming scheduler** that adjusts for kitchen temperature, picks counter or fridge, and suggests the next time that works when yours can't
- **Checked against brute force** on 200 random schedules, with calendar export

`JavaScript` `Dynamic programming` `SVG` `iCalendar`

## 🛠️ Tech I work with
`Python` `TypeScript` `FastAPI` `Express` `React` `Next.js` `GraphQL` `PostgreSQL` `Docker` `Kubernetes` `MCP`

## 📫 Reach me
[LinkedIn](https://www.linkedin.com/in/michaelkwasimensah/) · [Portfolio](https://mightym215.github.io) · michaelmensah274@gmail.com
