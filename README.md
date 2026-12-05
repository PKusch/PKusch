Most of my work here keeps a person in charge of AI agents: seeing what a tool call will do before it runs, approving what an agent remembers, setting what it may do without asking, and testing whether it can say what its next action will do. Alongside those are a Magic 8 Ball that answers only when a small model is sure, a skills-matching engine built at a hackathon, a visual study guide for the WSET Level 3 wine exam, and a few small toys.

Everything is MIT-licensed, most of it is tested on every push, and each README says what doesn't work yet.

---

### Selected work

| | What it does | Why it matters |
|---|---|---|
| **[sequela](https://github.com/PKusch/sequela)** | Tests whether an AI agent can say what its own next action will do, and then acts on what it said. | The right answer is worked out from the tool itself, so there is no judge to argue with. Two small models have been run on a laptop. Neither did better than a few lines of rules, and the bigger one played danger down more often, not less. No large hosted model has been run yet. |
| **[airlock](https://github.com/PKusch/airlock)** | Shows a person, in plain words, what an agent's tool call will do before it runs. | The words are built from the facts of the call, not written by the agent, so the agent cannot talk anyone into approving it. Tested against 36 real tools nobody here wrote, which found four defects the home-made tests never could. Attacking its own proxy later found calls that got through unjudged when batched or malformed; those are fixed, and the README says so. |
| **[keepsake](https://github.com/PKusch/keepsake)** | Lets a person approve what an AI agent remembers between sessions before it takes effect. | A note in memory runs in every session after it, including the ones nobody is watching. It keeps a copy of what you approved, shows each change in plain words, and holds an agent's write until you say yes. 20 of 21 planted changes shaped like this month's documented attacks score high or critical, and none of 21 ordinary notes do. A harmful line worded outside its vocabulary scores low, and the README says so. |
| **[remit](https://github.com/PKusch/remit)** | A rulebook for what an AI agent may do without asking a person, mapped to the EU AI Act, NIST AI RMF, ISO 42001 and DORA. | Two engineers looking at the same failure write it up the same way: four independent assessors agreed at 0.83, where 0.61 counts as good. |
| **[tendere-ai](https://github.com/PKusch/tendere-ai)** | Matches consultants to work by what they can do, how recently, and what proves it, instead of one score. | It can tell *never done it* from *did it years ago* from *can do it but cannot prove it*, and shows leaders which scarce skills people have but cannot yet prove. Built for a hackathon on made-up data, and the README says so. |
| **[eightball](https://github.com/PKusch/eightball)** | A Magic 8 Ball that answers from a small AI model on your own machine, and only ever with the 20 classic phrases. | It reads the model's odds rather than its words, so it can hand back "reply hazy" when it is not sure — safer, not smarter: it speaks far less often and is wrong far less often when it does. |
| **[terroir-study](https://pkusch.github.io/terroir-study/)** | Study wine for WSET Level 3 on a map. | Maps and diagrams that connect climate, grape and glass. |
