# Hi, I'm Michael 👋

CS senior at Penn State and Customer Success Engineer co-op at IBM. I build AI agents that do real things, and the part I care about most is what happens when they get it wrong.

**[Portfolio](https://mightym215.github.io)** · **[LinkedIn](https://www.linkedin.com/in/michaelkwasimensah/)** · **michaelmensah274@gmail.com**

## What I've built

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/mightym215/marquee"><img src="images/marquee.jpg" alt="Marquee home page asking what are you in the mood for"></a>

### 🎬 [Marquee](https://github.com/mightym215/marquee)
Tell it your mood and an AI agent finds movies that fit, then shows every step it took.

- Every pick has to come from a real search
- Has its own GraphQL API, which a Salesforce agent uses too
- 21 graded requests and 106 tests

`TypeScript` `React` `GraphQL` `MCP` `Claude API` `Apex`

**[Live demo](https://marquee-rdgp.onrender.com)** · [How I built it](https://mightym215.github.io/work/marquee.html)

</td>
<td width="50%" valign="top">
<a href="https://github.com/mightym215/turncoat"><img src="images/turncoat.jpg" alt="Turncoat home page: you told the model to follow the rules. What if it doesn't?"></a>

### 🎭 [Turncoat](https://github.com/mightym215/turncoat)
Takes the place of your agent's AI, works against your code, and shows what gets through.

- Found real bugs in two of my own apps
- Also tests what happens when the AI goes down
- Works with the Claude and OpenAI APIs, in any language

`JavaScript` `Node` `Property based testing`

**[See it work](https://mightym215.github.io/turncoat/)** · [How I built it](https://mightym215.github.io/work/turncoat.html)

</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/mightym215/steadyme"><img src="images/steadyme.jpg" alt="SteadyMe showing what moves in a student's week after a new shift"></a>

### 🕒 [SteadyMe](https://github.com/mightym215/steadyme)
A planner for college students. Type "I picked up a shift Thursday 5 to 9" and it fixes your week.

- 95% of study sessions stay put, across 500 simulated weeks
- Tells you exactly how short you are when work won't fit
- Works offline, with no account

`JavaScript` `Constraint scheduling` `Simulated annealing`

**[Try it](https://mightym215.github.io/steadyme/)** · [How I built it](https://mightym215.github.io/work/steadyme.html)

</td>
<td width="50%" valign="top">
<a href="https://github.com/mightym215/matchpoint"><img src="images/matchpoint.jpg" alt="MatchPoint coordinator dashboard with proposed mentor and mentee pairs"></a>

### 🤝 [MatchPoint](https://github.com/mightym215/matchpoint)
Three AI agents that match mentors with students, plan their first meeting, and check in later.

- A person approves every match and every email
- Logs every agent run, so you can see why it chose a pair
- 59 tests, plus a check against pairs I labeled by hand

`Python` `FastAPI` `PostgreSQL` `Next.js` `Docker`

**[See the code](https://github.com/mightym215/matchpoint)**

</td>
</tr>
</table>

I also ran Salesforce's open xLAM model through Marquee's agent and found that the software serving it was throwing away good tool calls before my agent ever saw them. **[Read what I found](https://mightym215.github.io/work/xlam.html)**
