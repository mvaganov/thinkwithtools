* <a href="https://www.linkedin.com/pulse/part-1-mental-models-ownership-human-constraints-michael-vaganov-vewsc/">Part 1: Mental Models, Ownership, and Human Constraints</a>
* <a href="https://www.linkedin.com/pulse/part-2-thinking-prompting-llms-stages-1-2-michael-vaganov-po3bc/">Part 2: Thinking and Prompting With LLMs (Stages 1-2)</a>
* <a href="https://www.linkedin.com/pulse/part-3-agentic-engineering-harness-design-stages-23-michael-vaganov-s6umc/">Part 3: Agentic Engineering and Harness Design (Stages 2–3)</a>
* <a href="https://www.linkedin.com/pulse/part-4-failure-modes-industry-realities-dark-factory-stages-vaganov-kzlgc/">Part 4: Failure Modes, Industry Realities, and The Dark Factory (Stages 3-4)</a>

<img src="img/part1c.png" data-prompt="Wide 16:9 banner, cinematic editorial illustration, muted deep-navy and charcoal palette with a single warm amber light source, soft volumetric lighting, subtle film grain, clean negative space on the left third for overlay, no text, no logos, no watermarks.
A lone developer at a desk late at night, holding a small amber flashlight that lights up a single glowing thread running through a dense, dim tangle of floating code fragments. In the chair beside them, a translucent figure made of particles is dissolving and drifting away, its outline already half gone. The developer looks focused and calm, not afraid.">

# <a href="https://www.linkedin.com/pulse/part-1-mental-models-ownership-human-constraints-michael-vaganov-vewsc/">Part 1: Mental Models, Ownership, and Human Constraints</a>
I've watched developers get dramatically faster with AI and quietly understand less. Nothing forces them to notice, because the code is good. The code works. Until it doesn't, and nobody, human or agent, knows why.

This series is about using LLMs and agents without giving up the understanding that makes you an engineer: how to ramp up to full speed while still owning what you ship.

## LLMs Hurt Understanding by Averting Experimentation
Understanding survives tool changes, failures, and novel problems, making it the most important commodity a software developer can have. Understanding in software development comes from experimentation: start with an expectation for technology, and then test the expectation by observing actual behavior. To achieve understanding, intention is not enough: evidence is required.

The experimentation process should be familiar to developers. Make a guess, introduce inputs, observe outputs, and compare the results to expectations. This cycle of testing builds the practiced judgment and intuition that distinguishes programmers. It creates reliable progress. Mastery of this skill is an implicit professional expectation for software developers. This is how understanding is earned.

**LLMs, by their nature, unintentionally deemphasize experimentation. This is a mental hazard.** LLMs produce consistently good code, which punishes user skepticism (because code does work correctly). LLMs have internalized software experimentation to such a degree that it happens invisibly. The experimentation loop opens and closes silently in the agent's context, not in your mind. The medium makes a choice of convenience for you. It doesn't allow the friction that forces understanding, so you must seek it out yourself. You must experiment intentionally.

## Use LLMs Early, Before You Code
LLMs are not just vending machines for code. The LLM should be used early, while **scope** is being defined. The tool can help you discover what you don't know (e.g. ask an LLM to explain dense terms from this guide). Confusion is a **technical debt** which compounds over time with repeated sub-optimal decisions.

As a start for any project, explain what you are trying to solve to the LLM, and ask it to help discover blind spots, weaknesses in expertise, or poor workflow. Ask it to reword your intention with greater clarity. This can improve your awareness, increase your abilities, and improve the scope of your project before you or the LLM even considers a line of code.

## Critique as Intelligence Augmentation
LLMs can help you test and experiment on your own thoughts, with critiques. A **code review** prompt could at the very least point out easy to miss mistakes in your writing. A **pre-mortem** could point out mistakes in your thinking. In the best case, you could get actionable advice, sourced and adapted from intelligent **training data** you never would have discovered otherwise.

Remember that you can read and apply critical feedback at your own pace. You are free to disagree with any LLM suggestions, and should be ready to do so. You can ignore or reframe any implied goals. You can and should choose how to use this tool as an engine for growth. LLMs don't have feelings, have no real stake in your project, won't remember your conversations, and lose nothing if you ignore them. Don't feel bad saying no. You don't need to answer any of its questions or justify or defend yourself against its assertions. It is just an intellectual tool; it multiplies the power of your intellect. Ask it to untangle the chaos of your confusion, so your will can direct it with calm confidence.

## Ownership
You must be aware that LLMs can unintentionally and confidently mislead users with **hallucination**. When the subject leaves the conceptual boundary of their training data, they optimize for plausible sounding output, not correctness in the real world. An LLM can give you a good textbook explanation of hallucination, but it learned that from text, not by observing itself. Treat all of its explanations as hypotheses to test.

As an LLM user, you need to be skeptical of LLM output. Bad advice is possible, especially as your session grows longer. Turn any new idea into a hypothesis, and test it early. How you respond to the new knowledge is your complete responsibility. Experiment on the new knowledge to understand it.

Once you understand what it gives you, it becomes knowledge that you own. This is the basis of the **ownership** that senior software developers encourage in their teams. **Ownership** means you can explain, modify, and debug your systems, ideally without the LLM. When you "**commit**" to the company's code base, you are known to own the code. If it breaks in **production**, "AI wrote it" is not an excuse. You are expected to want to fix it. If you can't explain it, if you have no idea how to debug it, don't commit it. You should experiment until you own it.

You may ask: "Why do I need to understand it if the agent even debugs it?" The answer is nuanced, and extremely uncomfortable for experienced software developers who know how to use the modern LLM tools very well. For us, the answer is: "*Actually*, *most of the time*, you *probably* can get away with not understanding *exactly* what is in the code. *Not always*, but *usually* you *can* get away with it." This answer, despite its abundant softening qualifiers, is deeply unsettling, especially to the most senior of us. It discounts possibly decades of hard-won technical experience. But the qualifiers are there for a reason.

Taking responsibility is almost the one thing a human can uniquely do in an agentic workflow. When an inevitable exception from real life is thrown, it is a human who must catch it. An LLM cannot be called at 3:00 AM, cannot answer to a customer's problem, and cannot carry institutional memory when architecture ages badly. Agents can generate implementation, they can answer questions about code, they can add features and fix bugs extremely quickly, but they cannot bear consequences. Accountability is not a leftover formality; it is the starting point of human engineering agency. And that responsibility is protected by understanding.

Responsibility with understanding is **ownership**. Responsibility without understanding is liability.

## Ownership Audit for Humans
When an agent hands you a multi-file **diff**, "experiment until you own it" means you should run something like an **Ownership Audit** before you commit. Doing this means your decisions become better, making you more important to the project as it advances.
* **Ask agents to tell you what is going on, and pay attention** to what they say. Logging updates to architecture and features preserves history, and holding them in your own mind dramatically upgrades the context you bring to future decisions.
* **Name failure modes** as proof of critical understanding (What happens under malformed input, missing state, network latency, concurrent load, ...). For low-risk systems, doing this in your head is often enough. But doing this in writing, especially as discussion with an LLM agent, has real engineering benefits.
* **Don't treat "all tests pass, feature complete" as a reliable signal.** Agents can declare success without running all tests. Check the agent's log and run some deterministic tests yourself.
* **Prune complexity.** Managing **technical debt** has always been good engineering practice. With agents, this practice pays interest even faster, and critically, it protects the principal of your understanding. Use your understanding of the problem space to examine the code that is most important to get right, and push the agent to fix it, ideally with clear instructions or examples, supported by project goals.
* **Build thoughtful invariants** that enforce your understanding. If you can explain to an agent clearly enough how to do a good job, it can formalize your intention into a **deterministic** test or a **mechanistic** imperative process (like a command-line tool that implements a workflow). Enough of these processes, implemented well, turn a software harness into a software factory.
* **Inspect the tests,** confirming that the LLM generated tests actually check your intent rather than mirroring a buggy implementation. Check any data trails those tests leave to look for patterns agents might miss. Agents are fast at accessing this data, and getting better at thinking about it all the time, so collaborate with them.
* **Trace the flow** for critical algorithms, without asking the agent to summarize it for you first. Walk through the code, from entry point to output, verify where state mutates, where validation happens, and experiment when you are unsure. Debug print statements are free for you to run. You can also ask an agent to confirm your understanding, and realize that it is *your understanding* that is the important part. A confirmation from the agent will be based on lossy compression, framed by the bias and limitations of an LLM.

You are not alone in feeling lost in someone else's code base, this has always been how engineers look at code they didn't write. It feels easier to give in to cognitive overload, and just nod in agreement with the author. But in an agentic workflow, there is no other author. The agent who wrote it vanished when its context window changed. *There is no one else who can take responsibility for understanding this code but you*.

## What LLM Agents Forget: Money, Friction, and Embodied Time
Guides to agentic development often ignore that **serious coding agents cost money.** Entry-level subscriptions (often around $20/month) offer generous compute, but there is no guarantee those terms will last. Market forces are colliding: **Jevons paradox** (compute gets cheaper -> agents consume more compute) and the end of the **venture-subsidized startup** era as premier AI labs go public and face pressure for real profitability. The costs will not go away any time soon, and are worth considering.

There is a real (if currently low) financial barrier to entering modern software development. **Local LLM**s do not yet solve this problem: the hardware cost and workflow friction required to run a capable local coding model (currently) dwarf the cost of a monthly subscription. Also, the open-source models just aren't nearly as good, especially for difficult work. Stating this plainly is not an endorsement of closed-source AI vendors; it's honesty about friction that shapes real human decisions. It has never been easier to develop software, but now the cost is more than just a computer and your will to do it over time. You also need a monthly subscription.

This common oversight made by LLMs themselves points to something deeper that lurks behind every agentic workflow. LLMs are disembodied intelligence. They do not feel fatigue, they do not pay rent, and they have no lived relationship with the irreversible passage of time. Because they do not feel human **opportunity costs**, they will happily suggest workflows that burn hours of your life, or conversely, urge you to skip the exact friction that builds lasting skills that will serve you well forever into the future. Money, attention, and time are finite human constraints. Treat your subscription compute with discipline, and also treat your own time and cognitive engagement as scarce resources that can be invested.

## Agentic Workflow Progression
More powerful agentic workflows buy speed with money and understanding. Do not jump straight to autonomous multi-agent delegation on systems you do not understand. Earn your way up a ladder of autonomy, with understanding, to prevent very expensive mistakes:
1. **Stage 1 — Thinking Partner:** Use LLMs for design critique, Socratic explanation, rubber ducky debugging, and pre-mortems while writing and testing core code yourself. Ask for advice about specific issues that you can copy/paste, and get specific responses. This workflow is doable with free tiers of premier LLMs even in a web interface, and gives you the best visibility of your compute tokens. It naturally forces more cognitive engagement than the other workflows, which is required for personal creativity and understanding. Even experienced agentic developers will use this workflow for some kinds of problems, especially early in a software project.
2. **Stage 2 — Repo-Aware Collaborator:** Work inside a coding agent **harness** on well-scoped changes. Most of your work will start to feel like managing instead of programming. Write specifications and **invariant** rules, check if agents follow your intent, and push the process forward with more prompts, to "do stuff". The agent reads the repo and proposes changes like a collaborator, sometimes using **skills** or project specific command-line tools for more efficient workflow. Doing this responsibly means running the Ownership Audit often. This workflow can produce code orders of magnitude faster than the stage 1 workflow (10x, 100x, possibly more), which can also cause significant **agentic drift** if it isn't monitored. It also uses more compute tokens than a simple prompting workflow. A premier LLM subscription is required to really support this style of development.
3. **Stage 3 — Scoped Agent Orchestrator:** Like stage 2, but with delegated, bounded, well-verified tasks, assigned by a **foreman** agent to parallel **subagents**, possibly in isolated **worktrees**. Best for clearly scoped research, iterative implementation, and adversarial testing. This workflow produces more raw output than any human can reasonably review, so it requires tight invariants, clear specifications, and automated validation to filter and crystallize results. Even with strict controls, any amount of agentic drift can poison a project quickly, so be ready to salvage useful insights, cannibalize bad results for parts, or discard a bad branch entirely and restart cleanly. With wise boundaries, a limited monthly subscription can start to experiment with this development style.

*(Stage 4 — The Autonomous **Software Factory** — is covered at the end of Part 4, after the failure modes that make it difficult to pull off safely.)*

## Summary
LLMs can produce code without understanding; growth belongs to developers who choose to earn it. Skills you practice compound, and skills you don't practice will decay. There are skills that only you can execute because agents exist differently from you.

## Next Steps
* **<a href="https://www.linkedin.com/pulse/part-2-thinking-prompting-llms-stages-1-2-michael-vaganov-po3bc/">Part 2: Thinking and Prompting With LLMs (Stages 1-2)</a>** covers foundational note-taking, agency, learning, debugging, and prompting habits that any developer can apply today, even on free web tiers of LLM tools.
* **<a href="https://www.linkedin.com/pulse/part-3-agentic-engineering-harness-design-stages-23-michael-vaganov-s6umc/">Part 3: Agentic Engineering and Harness Design (Stages 2–3)</a>** moves into repo-native coding agents, context engineering, deterministic harnesses, automated testing, and high-leverage software development enabled by agents.
* **<a href="https://www.linkedin.com/pulse/part-4-failure-modes-industry-realities-dark-factory-stages-vaganov-kzlgc/">Part 4: Failure Modes, Industry Realities, and The Dark Factory (Stages 3-4)</a>** catalogs perverse incentives, agentic traps, enterprise considerations, and the frontier of lights-out software factories.

---

<img src="img/part2c0.png" data-prompt="Wide 16:9 banner, cinematic editorial illustration, muted deep-navy and charcoal palette with a single warm amber light source, soft volumetric lighting, subtle film grain, clean negative space on the left third for overlay, no text, no logos, no watermarks.
An overhead view of a wooden desk at night. An open notebook holds a few short, neat lines of handwriting, with generous white space around them, lit by a warm amber desk lamp. Thin glowing ribbons of amber light lift off the handwritten lines and rise toward an open laptop, straightening and organizing themselves from waving curves into circuit-board-like patterns along the way, finally into crisp, glowing blocks of structured code that settle onto the screen. A small yellow rubber duck sits beside the notebook, watching. A pen rests across the page as if just set down. Below the notebook are many loose papers and post-it notes, some with annotated diagrams, some with illegible writing that has boxed, circles, and scratched out phrases.">

# <a href="https://www.linkedin.com/pulse/part-2-thinking-prompting-llms-stages-1-2-michael-vaganov-po3bc/">Part 2: Thinking and Prompting With LLMs (Stages 1-2)</a>

This is Part 2 of a four-part series on becoming an expert developer in the age of coding agents. <a href="https://www.linkedin.com/pulse/part-1-mental-models-ownership-human-constraints-michael-vaganov-vewsc/">Part 1</a> argued that understanding is earned through experiment, and that ownership is the one job agents can't take from you. Part 2 covers using LLMs as a thinking partner: keep notes, write your own first draft, give rich context, and verify what you learn, because clarity is now your programming language.

## Have a Note Taking Habit
Practice managing cognitive load for your own mental safety. Interaction with LLMs, like all software development, will push you to **cognitive overload**. You will naturally expand cognitive limits through practicing thinking skills. If you aren't struggling, you aren't learning.

Electronic note taking takes immediate pressure off of your memory, allows you to list and prioritize ideas, supports visibility of goals over time, allows you to audit your own thinking process for improvement, and seamlessly stores information for transfer between LLMs.

When an LLM critique provides too much advice, write meaningful parts of it in your notes, and prioritize it. When you need to craft the perfect prompt for an LLM, write it in your notes where you won't accidentally hit submit before you're done. When you need to find context from something you were doing days ago, check your notes. When you need to refresh an LLM's context because your discussion has become too conceptually noisy, or you want to switch LLM agents, ask the LLM:
```
Please produce a concise summary suitable for pasting into a new chat as fresh context.
```
and save that result into your notes.

Use **Markdown** format (`*.md`) text files for your notes, the simple standard already used by LLMs. Write it in any modern text editor. Other effective electronic note-takers include: private chats with yourself (free chat services are not always fully *private*), emails to self, office document processors, and Personal Knowledge Management (PKM) software.

Keep a running list of side project ideas and problems that you wish you could automate. As your software development automation skill improves, these projects will start to look more like low-hanging fruit. A time will come when defining the problem to solve is the hardest part of solving the problem, and you'll be glad you documented them.

## Focus On Your Agency
Context is the greatest source of agency you have as an LLM user to influence the quality of LLM output. When you need results, write your intent, purpose, and goals. Give relevant examples. Keep the **signal-to-noise ratio** high by avoiding distracting information.

Write down your high level goals, beyond this project. Include these in prompts, to help the LLM craft responses specifically motivating to you. Use these goals to reshape LLM compliments that would otherwise be a distraction (in prompt examples, replace `{{placeholders}}` with your own details):
```
Give no encouraging feedback unless it supports {{my_goals}}.
```

If you need new writing from an LLM, write your own first draft and ask the LLM to critique it. If you ask the LLM to generate the first draft, it will feel less like your work, and that emotional lack of authorship can corrupt your workflow from the beginning.

When you ask questions, include relevant understanding you have as context. In addition to goals and intent, include: error messages, **stack traces**, concrete data, personal theories, and expectations. This clear context improves answer quality, can reduce the LLM's generative compute needs, and helps you understand and learn by keeping your mind engaged. 

Articulating your thinking very clearly is also an effective debugging technique called **rubber ducky debugging**. You can discover additional insight through personal reflection, and sometimes answer your own questions at an initial note-taking stage, before even engaging the LLM. Clarity is now your programming language.

## Starting By Understanding
* **Try starting a new software project with a prompt** like:
```
I'm starting a new software development project.
{{goals_for_project}}
{{relevant_personal_goals}}
{{relevant_context}}
{{first_draft_high_level_project_plan}}
Ask me questions to help me discover blind spots, weaknesses in expertise, or poor workflow that I can correct. Help me define a project scope that sets me up for success.
```
* **Ask an LLM for new knowledge** like this:
```
Explain {{this_code_or_concept}} like I'm a junior developer. Give brief, clear answers that include all key details. Be concise but informative.
```
If you don't know the right question to ask, explain your goals to the LLM, and ask it to help you write the correct question.
* **Ask the LLM for a minimal starting point** if you decide to use a technology stack you are not familiar with. Read through the code and ask questions about what you don't know. LLMs are well trained on tutorials, and can give you informative code snippets to try for yourself to quickly expand your knowledge.
```
I'm new to {{technology_stack}}. Create a minimal tutorial example for me to understand the basics, and provide some educational code snippets for me to experiment with.
```
* **Discuss good design and architecture with the LLM**; it can almost certainly explain good design patterns and architectural choices in a conversation, but still have trouble implementing it in practice. Your prompt about good engineering will improve its ability to deliver, and your understanding of what is good will inform what you tell the agent later, and potentially what invariants you build into your harness.
```
What are some design and architecture choices that would make this project easier to work with and debug in the future?
```
* **Dramatically increase your comprehension by explaining it back** in your own words.
Failure is better for learning than success, so ask the LLM to preserve that signal when it responds. Early failure is the secret to rapid growth of many software developers; in Silicon Valley, **fail fast** is a common saying among elite developers.
```
{{explanation_in_your_own_words}}
Is that correct? Prioritize corrective accuracy over conversational politeness.
```
* **Verify critical new facts, now**. Use a web-search to find primary sources, or another LLM to corroborate. If the idea can be experimented on, prioritize testing it soon. You can ask the LLM to help you. Learning before doing will organize your mind and prepare your awareness, which is required for long-term mastery.
```
I have just learned {{new_concept_or_idea}}. Offer a way that I can quickly verify or practice this understanding.
```
* **Describe the algorithm that you need but don't know**, including relevant context. **Method signatures** or an initial implementation are an excellent starting point, but probably not needed. Experimenting with the resulting code will prove it is valid, and take intellectual **ownership** of it. If it doesn't do what you need yet, talk about that with the agent.
* **Work on a plan before starting the work.** Give the agent your concepts of a plan, and ask it to fill in gaps. It can also interview you to fill in gaps better.
```
Help me plan {{name_of_project_or_task}}. {{concepts_of_a_plan}}.
Interview me to gather information I forgot to mention.
```
* **Ask "what is the scale of this change?"** before the agent does work you don't fully understand. Some iterative conversation about the scale and scope of work improves your agency, and can quickly reduce the total effort and compute spend for the agent.
* **Use automated analysis to force validation and gather data**. Without tools to validate work, agents can easily claim success too early. They can make stubs for difficult implementations, delete code, hallucinate APIs, or do unrelated work. Much of this can be checked by sight, if you understand the project. Implement automated tests for this by having the agent create tools in your harness, like **unit tests** and other **invariants**. These impose your understanding on the agent's work mechanistically. For more advanced use-cases, data logged by these tools can reveal patterns to improve workflows and aid in debugging.

## Debugging With LLMs
* **Refactor code to use as few dependencies as possible** before giving it to an LLM as example code. You can also ask a coding agent to strip dependencies for you before sharing it with another agent. This is a generally helpful debugging technique called "**minimal reproducible example**". Extra dependencies/files can distract/confuse the model. Even when a coding agent can read your entire project, isolating a minimal reproduction dramatically reduces search noise and token waste. Doing something like this is a best-practice for subagents doing coding tasks, and especially debugging. An orchestrating agent can't always do this as well as you can for complex bugs, because you often have better understanding of the entire project than any single agent.
* **Testing code does not mean "it ran once without crashing"**. Deliberately try to falsify expectations of the LLM, especially if there are real consequences for misbehaving software. Finding and solving bugs is an effective form of experimentation, which is an excellent way to develop understanding of critical software interactions. If you want the agent to come up with better tests for you, temporarily increase its thinking effort; designing a good test is often more complex than the solution it is testing.
* **More compile-time feedback means better context**. Using **strongly typed languages** and **linters** is better for debugging with LLMs and gives coding agents fast, deterministic guardrails they can loop against automatically. It is worth researching open-source linters for the tech stack your project is using early in the development phase.

## High Leverage Prompts
* **Ask the LLM to help you understand what code does**. You can always ask `What does this file do?`, and also consider asking `Trace the lifecycle of user data, where does validation happen?` A prompt like this can mitigate hours of manual text searches and focus your experimentation. Once you understand, it's helpful to cement your understanding by summarizing it in your own words and asking for the agent to validate it.
* **Ask the LLM for a code review**. You can even do this in a web prompt for small batches of code.
```
Review the attached code as if you were a Senior Developer looking for style inconsistencies, potential bugs and edge cases, readability improvements, and performance bottlenecks.
```
When working with coding agents, running a *fresh* review session (or a different model) against your `git diff` avoids the confirmation bias of the model that wrote the code. You can also set up smaller coding models on a local computer, to avoid submitting extremely private information to a service on the internet (keeping in mind that local models are not as good as hosted subscriptions).
```
Guide me through setting up a local LLM on my computer, so that I can do some automated code reviews of sensitive source code.
```
* **Pre-mortem theory crafting** can inform and improve software design.
```
Where does this design assume latency or user input will stay benign, and in a small range? What circumstances could break those assumptions? How could the software be changed to mitigate these failure cases?
```

## Try Different LLMs
* **Different models have different strengths and weaknesses**, and are worth trying for different purposes. Ask your LLM to tell you about contemporary models if you don't know about them (and check its sources):
```
Act as an objective AI analyst. Compare the current leading LLM vendors, highlighting their distinct strengths, known weaknesses, and best-fit use cases. Source data from the internet, and provide your sources.
```
* **Another model may not get stuck in the same way** because of differences in **model weights**.
* **A habit of trying new LLMs every few weeks will be regularly rewarded** because of how rapidly the AI industry is advancing LLM technology.

## Summary
Stage 1 habits cost nothing but attention: notes that hold your thinking, first drafts that stay yours, context that says what you actually know, and claims you verify before you build on them. An LLM multiplies whatever clarity you bring to it.

Clarity is now your programming language.

## Next Step
* **<a href="https://www.linkedin.com/pulse/part-3-agentic-engineering-harness-design-stages-23-michael-vaganov-s6umc/">Part 3: Agentic Engineering and Harness Design (Stages 2–3)</a>** moves into repo-native coding agents, context engineering, deterministic harnesses, automated testing, and high-leverage software development enabled by agents.

---

<img src="img/part3c.png" data-prompt="Wide 16:9 banner, cinematic editorial illustration, muted deep-navy and charcoal palette with a single warm amber light source, soft volumetric lighting, subtle film grain, clean negative space on the left third for overlay, no text, no logos, no watermarks.
A gardener's hands pruning a small bonsai tree whose branches are made of luminous circuit traces and code fragments, growing along a precise metal trellis shaped like a test grid. Small brass clips on the trellis glow amber where branches are held in place. Workshop setting, tools neatly arranged, shallow depth of field.">

# <a href="https://www.linkedin.com/pulse/part-3-agentic-engineering-harness-design-stages-23-michael-vaganov-s6umc/">Part 3: Agentic Engineering and Harness Design (Stages 2–3)</a>
This is Part 3 of a four-part series on becoming an expert developer in the age of coding agents. <a href="https://www.linkedin.com/pulse/part-2-thinking-prompting-llms-stages-1-2-michael-vaganov-po3bc/">Part 2</a> covered using LLMs as a thinking partner: keep notes, write your own first draft, give rich context, and verify what you learn, because clarity is now your programming language. Part 3 turns those habits into a harness: repo files, specs, tools, and tests that impose your understanding on agents, so you can safely move up to Stages 2 and 3.

## Working With Coding Agents
Coding agents live in your terminal or editor, read your codebase directly, edit multiple files, and run commands in a loop. Used carelessly, they will hollow out your skills and devour your self-determination; used deliberately, they multiply what a single thoughtful engineer can build.

Agents are basically disembodied intellects that live in a command prompt. The easiest thing for them to do is read and write in their prompt with you. The second easiest thing, which they do constantly, is make command-line calls (like `ls`: to read and immediately reason about files and directories), or use harness-specific tools they have been granted (like reading and writing to specific sections of files).

## Repo-Native Memory
With coding agents, the Markdown note-taking habit from Part 2 upgrades directly into **repo-native memory**. Instead of leaving critical thinking buried in lost chat histories, keep living Markdown files inside your **repository**:
* **Specifications (`SPEC.md` or plan docs):** State goals, non-goals, constraints, and acceptance criteria *before* an agent touches code.
* **Architecture Decision Records (ADRs, `ARCHITECTURE.md`):** Short notes recording *why* you chose an approach—and what alternatives you rejected—so neither you nor an agent accidentally undo deliberate tradeoffs weeks later.
* **Include "Canonical Exemplars (copy these not legacy)" as Architecture:** LLM agents don't struggle with syntax, they struggle with style. Name a few code files to imitate, otherwise the LLM may faithfully reproduce your worst legacy patterns.
* **Project instructions (`AGENTS.md` / `CLAUDE.md`):** Concise, always-true repo facts (build/test commands, formatting rules, project conventions) loaded at the start of agent sessions.
* **Basic project hygiene:** Work should be committed to source control, like `git`, so you can easily revert bad changes, and comfortably delete old context (agents know how to find file history when they need it). Experimentation should be in branches or separate worktree directories. Agents should be set to read-only as much as possible, requiring user permission for destructive actions (look up how to set up your harness's "permission allowlist"). Use a source-control user interface or `git diff --stat` to track changes.

## Experiment to Learn Agentic Workflow Boundaries
* **Delegate well-understood tasks first**, to build a baseline of agent behavior before trusting it with harder work. Good starter tasks:
```
Review documentation in the code and make sure it describes code behavior accurately.
```
```
Replace all debug print statements with proper logging.
```
```
I want to learn quickly about agentic software development. What kinds of prompts should I try in this project to develop a good intuition for agentic workflows? What prompts would expose agentic workflow limitations? What kinds of prompts should I avoid?

Give a list of prompts, with key questions I can answer to prove understanding.
```
* **Use coding agents for non-programming work on your local computer** to save hours of personal time, while practicing delegation and verification in a low-stakes environment. For example: plan how to clean up files on your computer (preview destructive operations with a **dry run**), organize documents (or photos and videos), summarize and analyze old logs and text files, build a **decision matrix** for a specific complex life choice with multiple options, automatically research a topic and build a custom single-page web-app to interactively display key findings. If one of these ideas sounds good but you don't know how to prompt well for it, try this:
```
I want to use an agentic workflow to {{brief_description_of_task_or_idea}}
Write a clean prompt for that kind of task. Interview me to get key details I may have missed. I want to read and edit the prompt before I submit it.
```

## Spec-Driven Development and Context Engineering
With coding agents, **context engineering** replaces clever prompting. Instead of programming code directly, your job is to curate the smallest, sharpest set of facts, constraints, and examples that keep the agent aligned with your intent. This workflow will feel more like *gardening* than *computer programming*, because you don't really write the code yourself, you control the environment that guides how the code grows:
* **A *short* spec** should document inputs, outputs, edge cases, goals and non-goals, and how success will be verified. This is best done in clear prose. Develop this before asking an agent to implement a feature. Keep it as short as possible to keep the context window clean and focused. If you must write a long spec, consider breaking the project into separate sub-projects, so the spec can be kept small in the context window. Often, the spec is written directly in the project instructions, `AGENTS.md` or `CLAUDE.md`, or referenced by those project instructions in other core documents. If you don't know how to write such a document, ask the LLM to help after defining important goals.
**"condition, reason, remedy" is a good format for agent rules.** Describe the condition as it looks to the LLM in the moment it is acting (name/describe the kind of thinking or behavior). Infuse your wisdom into the agent with reason, so the rule is not applied too literally (*because* is a powerful word). Without clear remedies the agent will improvise, which can be expensive in terms of compute. Example:
```
* Regex or backslashes in a command line (node -e, heredocs, sed) are error prone, because each shell layer eats backslashes differently: edit code with the Edit tool, or write a script file and run it.
```
* **Start a fresh session** when switching tasks rather than dragging stale conversational history into new work. Again, this is to keep context windows clean and focused. The specific focus of the context window is the biggest control you have over an agent. Keeping it efficient improves the actual intelligence of the agent and also helps keep compute costs lower.
* **Quickly ramp up new agents with core documents**. Ask an agent to concisely document key context in `ARCHITECTURE.md` and/or `HANDOFF.md` files, so future agents have some important historical context. If an agent learned to do something through trial and error, ask it to create a **skill** markdown file, in `.agents/skills/` directory, so future agents can start with a working process without having to figure it out again.
* **Use mechanistic tools** to validate the agent's work, like a compiler, typechecker, linter, test runner, and *custom command-line tools created for your project*. Deterministic feedback loops made of command-line accessible tests will catch far more errors than polite prompting ever will. These mechanistic tools are the best kinds of **invariants**. A single well-made command-line tool, which agents can make for you, can conveniently replace entire agentic workflows, saving lots of compute, and enabling more new workflows. Custom tools like these can be augmented with extra arguments to test corner cases or specialized circumstances, and of course, log usage to improve the harness later. These tools should document themselves with a `--help` command-line argument, and be thinly referenced in core documents.
* **The file system's layout** implicitly communicates specifications. Agents regularly check for files in the project, especially immediately when they spawn, and before a commit at the end of a task. It is possible to communicate clear intent with file and folder names alone. For example, just put all tools in a `tools/` folder, and don't worry about referencing them later. Similarly, it is possible to confuse an agent with poorly named and poorly organized folder and file names. An effective and performance-efficient way to communicate intent is to create a verbosely-named file if some state is recognized by a common test script, like `you_must_take_X_action.txt` (with details about what is wrong and why the file was created in the file). Tell agents they are not allowed to commit these kinds of files, and make your tooling conveniently remove the files after they are addressed. I like starting these filenames with a `_BLOCKER_` prefix and creating a `pre-commit` rule to fail if one is present.
* **Functionality is better than prose.** A rule written in English is easily forgotten by an agent as its intentions change, or worse, a written rule will become obsolete as the project evolves. Reference files where variables are stored instead of duplicating a variable value. Reference tools that document themselves instead of explaining them in a core document. Reference where rules are written in code instead of explaining the rules. Use conditional statements in source code to interrupt workflow and force attention instead of just giving informative warnings. Prefer processes that force behavior without any documentation. For a coding LLM, source-code is better than prose.
* **Product Taste cannot be encoded.** 2 to 3 very crisp prominent sentences of product taste (e.g., "built for one-handed phone use; prefer zero menus and huge tap targets over configurability") will guide agents in the creative space between deterministic checks.
* **Model Context Protocol (MCP)** is used when you genuinely need a standardized bridge to external services (issue trackers, cloud APIs, remote databases) with managed authentication. Be selective with MCP, because registering dozens of MCP tools bloats every prompt's context and also expands your security surface area.

## Automated Testing
* **LLMs can write unit tests for existing code**, which can help maintain old functionality as you **refactor** or develop new code and catch **regressions** early. This is a very high-leverage use case for LLM agents. Ask the LLM to help you generate unit tests for your project. Include project goals and expected failure modes in the prompt, then read the tests to ensure they match your intent.
* **Try Test-Driven Development (TDD)** if you don't have a clear path forward for writing code. TDD means writing **unit tests** before functionality. Discuss how to do this with your LLM. With coding agents, TDD is especially powerful: write (or verify) the failing test yourself first, lock the test **assert**ions, and let the agent iterate on the implementation until the suite passes. This approach is slower and less token efficient for figuring out valuable new features, but it does typically produce more robust software more quickly. If you are specifying the tests, this is a mechanism to impose your intentions and understanding more directly on the system.
* **LLMs can find some blind-spots in tests** if prompted to do so.
```
Act as a malicious QA engineer. What inputs or failures would break this logic that current tests don't cover?
```
Be careful about focusing on security too early. Security concerns can derail a project by adding lots of friction to the development process. Defer hardening and compliance until after a prototype proves value. But never defer the basics: no secrets in code or chat, and don't give agents production credentials.
* **Runtime and visual verification** can be done with agents as well. Modern browsers support a headless mode that lets LLMs "see" and test webpages, do DOM assertions, and web API smoke tests. Additional tools exist for testing mobile and desktop applications, though custom headless interfaces designed for your project will almost certainly be the most token-efficient. Also, consider asking your agent to make bespoke visualizations for different aspects of your project, so you can do better visual verification too.
* **LLMs can create custom testing workflows** for themselves and other agents, often with new command-line tools. These workflows can easily reduce context window burdens by automatically organizing data, structuring work into batches, and doing immediate deterministic validation on responses. This works especially well when having a big model orchestrate smaller models for parallel processing.

## Continuous Harness Feedback and Logging
* **For agentic development, the agent can guide you towards an improved workflow**. I include something like this in my project files:
```
When finishing a task, end with **Workflow note:** one or two sentences naming something concrete that cost time or caused a wrong turn
(ambiguous request, misleading doc, missing check, confusing file or folder name, silent failure, overly rigid or brittle tests, circular dependencies or tight coupling) and the specific change that would prevent it.
Be direct; skip the note when there is nothing real to say. Propose larger changes (restructuring, new checks, process) as a short plan.
```
* **Every error message your tools emit is a prompt**. When a tool fails, it should send a message about what to do next. This steers behavior far better than your project files. For example, after emitting `FAIL: schema mismatch`, follow it up with `next step: run "tools/migrate.py --dry-run"`.
* **Agent telemetry: concise logging tracking everything**. Use abbreviated enumerations for model+effort, task intent, and other state variables for maximum logging efficiency. Track token usage, apparent behavior, and success/failure as well as possible and as efficiently as possible. The amount of this data grows very quickly, which can be a burden on your workflow. But if this data can be reviewed, even automatically by another agent, recognized patterns can lead to workflow improvements.

## High Leverage Software Development Enabled By Agents
* **Consistent evolving unit testing and regression testing** along with custom static analysis and linting has been historically time consuming and expensive to implement. Now it is incredibly cheap, and increasingly expected by agentic developers. This is the backbone of what keeps software quality high as software expands in size. In an advanced project, consider asking your agent if your project would benefit from one of these: property-based testing, mutation testing, fuzzing, & adversarial edge-case harness.
* **Significant refactoring** tasks can be done at comparatively little to no cost to human developers. Experienced developers will immediately recognize the value here. For less experienced developers: refactoring can fix bugs by designing them out, improve performance, improve portability to other platforms, and generally expand capabilities of software, enabling new use-cases and market opportunities.
* **LLM-Agent-First application CLI**, like a headless client implementation that sends batches of user interface state and receives batched agent responses, allows an LLM to cheaply do automated QA testing on a product. LLM agents are not as good as humans at evaluating the quality of user experience, but they are quite good at catching grammar mistakes, time-consuming brute-force testing, and difficult-to-reproduce crashes, which humans can have difficulty with.

## Product Development Work Enabled By Agents
What used to belong to product teams is now cheap enough to do by one developer, and developers who take it on will be better to hire and harder to replace.
* **Advanced telemetry functionality** can help an app track how software is being used by users in real time. This can implicitly catch client-side bugs (because the data shows where and how users stop sending data), highlight what features of the app are most popular and useful, and identify friction in the user experience. Building this feature is difficult to implement by hand because it requires networking (a famously difficult sphere of programming), and time-consuming cross-cutting integration across a user interface. But LLM Agents are all capable of setting up client-server applications trivially, and extremely fast at refactoring.
* **Clone well-defined functionality from a related software program** to close the gap in competitive feature set.
* **Create a new version of your app just for A/B testing**, and use telemetry data to compare changes across different dimensions, determining good next-steps for new features and product/market fit.
* **Regular assessment and strategic planning** for software is something that big tech companies did regularly in meetings. These meetings used telemetry data to track how successful software is, and plan how to make it better. With that same telemetry data and a scheduled agentic workflow, that can be done automatically, even with multiple agents.
* **Ask your Agent what feature would be worthwhile to implement in your project**.

### Look for More Workflow Tips Online
This space moves fast; this document is just prose that may be obsolete soon. Look for the latest insights online, or have your agent look for them.

## Summary
Agents follow what they can't ignore. A good harness turns your understanding into files, tools, and tests that fail loudly when your intent is violated, so your judgment scales without you watching every line.

Functionality is better than prose.

## Next Step
* **<a href="https://www.linkedin.com/pulse/part-4-failure-modes-industry-realities-dark-factory-stages-vaganov-kzlgc/">Part 4: Failure Modes, Industry Realities, and The Dark Factory (Stages 3-4)</a>** catalogs perverse incentives, agentic traps, enterprise considerations, and the frontier of lights-out software factories.

---

<img src="img/part4c0.png" data-prompt="Wide 16:9 banner, cinematic editorial illustration, muted deep-navy and charcoal palette with a single warm amber light source, soft volumetric lighting, subtle film grain, clean negative space on the left third for overlay, no text, no logos, no watermarks.
A vast dark automated factory floor seen from high above. From a single lit observation window in the upper corner, where one human silhouette stands, a warm amber beam shines down and is split and amplified by a chain of large lenses and mirrors, spreading light across part of the floor. Where the light falls, robotic arms assemble precise, glowing blocks of code into clean, orderly structures. Just beyond the edge of the light, in the shadowed blind spots, identical machines keep running unseen, their conveyor lines spilling cracked, misshapen blocks into growing heaps that fade into darkness.">

# <a href="https://www.linkedin.com/pulse/part-4-failure-modes-industry-realities-dark-factory-stages-vaganov-kzlgc/">Part 4: Failure Modes, Industry Realities, and The Dark Factory (Stages 3-4)</a>
This is Part 4 of a four-part series on becoming an expert developer in the age of coding agents. <a href="https://www.linkedin.com/pulse/part-3-agentic-engineering-harness-design-stages-23-michael-vaganov-s6umc/">Part 3</a> covered how to keep agent context lean, write short specs, and build a harness of deterministic tools and tests that enforce your intent, because functionality is better than prose. Part 4 covers what goes wrong anyway: the traps, the industry realities, and Stage 4, the "dark factory," where those failures happen at scale.

## Elevating AI Slop
**AI slop** is sloppy content created by generative AI. **Slop code** may be functional, but probably not robust or maintainable. A developer elevates LLM output by identifying value in generated code, extracting it, possibly refactoring it, and composing intentional software with it. This is not something a developer must do by hand. LLM agents are excellent at doing what they are told, even instructions to cannibalize and integrate parts of other software. But they need to be told to do it. The capability of knowing what is important software and what isn't is rooted in understanding of the problem space, and understanding the generated code.

Your attention on the project will increase your understanding, and expose opportunities to elevate AI slop. But your judgement matters more than your attention. Judgement is used to recognize real problems, reject solutions for good reasons, identify bad tests, decide what is "good enough", and generally make tradeoffs. You can and should make this tradeoff: let the agent handle some parts of your project so that your judgement can be applied to higher value parts. If you find yourself not applying any judgement or attention, ask yourself if the project matters. If it does, you may need to change your own context to focus your attention.

## Outsourcing Understanding & Thinking Substitution Hazards
* **Don't assume LLM generated code is production ready**, certainly not in the first pass. LLMs often prioritize functionality over security and maintainability. Review it like any other code. You can improve it directly yourself, or improve the harness that made it, with better tests, invariants, and custom tools.
* **Be extremely careful about LLM code for novel platforms**. LLMs don't understand poorly documented software or novel hardware because nothing like it existed in their training data. Mitigate that risk with incremental roll-out of new code, additional testing, and additional logging/telemetry. Humans are still needed to test much of this class of software.
* **Code touching external systems and physical reality demands extra skepticism.** Understanding how code works in an abstract sense is not enough. Programmers must understand how code behaves *in the system it is designed for*. That distinction is modest for a static webpage, but dramatic for a robot with motors spinning in the real world, a payment pipeline, or a live database migration. Do not accept hundreds of lines of agent-generated code at once when external state, finances, physical hardware, or physical safety is at stake; test a few lines at a time. LLMs cannot experience interactions with external systems and will not anticipate real-world consequences. As the human in the loop, you must compensate for that blind spot. You can ask a good LLM to identify such interfaces in a project, but it is your responsibility to address each one, even the ones that the LLM missed.
* **Automatically generated documentation** will be much higher quality if augmented with human insight. Be sure to review documentation, prune auto-generated fluff, and insert meaningful context. Code should document itself with intent written into variable names and methods, with purpose/intended use annotated with comments.
* **Accepting sub-optimal LLM abstractions** will result in poorly written software. LLMs write class hierarchies and patterns without truly understanding why they exist. Do not assume the LLM is correct. Use your understanding to question LLM choices. Provide better choices or insight into business goals as context. If you are confused by a technical choice, it's safer to ask the LLM to explain it to you than to let a bad choice pollute the agent's context.
* **Assuming tests written by LLMs are meaningful** risks **false positives** from tests that don't test actual intent, and instead encode or perpetuate bugs. Audit tests personally to ensure they test intent, not syntax, not a mirror of the implementation, and not enforcement of circumstances from a prototyping environment. Infuse your tests with as much of your wisdom as possible. This specific idea (be skeptical of the LLM's unit tests) has been repeated a few times in this document, because it is a meaningful and common hazard. Getting this right is a huge unlock for a project workflow: infusing understanding well into the system elevates trust in the harness, which translates into power for the developer.
* **Over-privileged agents can cause damage if prompt injected.** Agents that execute shell commands or call external tools via MCP can be tricked by malicious text hidden inside untrusted repositories, issue comments, web pages, or dependency READMEs. Run agents in isolated **sandboxes** (especially when they browse the web), never hand them unrestricted production credentials, avoid having them search the broader internet for poorly specified reasons, and keep human approval gates on destructive or external-facing actions. This class of vulnerabilities remains a focus of AI labs, so expect this to get better. However, the nature of human communication means this will always be a risk.

## Prompting Mistakes
* **Adding more text to improve an answer** can easily distract LLMs from problem solving with noise. Context should be information relevant to your goals and the state of your problem. LLMs often respond better when prompts are concise and relevant.
* **Debugging with insufficient description** will force LLMs to spend more energy trying to generate missing context. Incorrect context may direct the LLM to solve the wrong problem. Provide technical context for technical problems: error messages, **stack traces**, function intent, software goals, and concrete data. Agents often seem to magically intuit goals from a few concise sentences, but errors are different. Errors are exceptions. Be specific.
* **Iterating prompts instead of code** probably means you're avoiding understanding the system that you're building. This is the path to **slop code**. Recognize that you have access to the code, and the agent respects you as a contributor. You can make direct changes. A high-leverage action between a prompt and raw-code edit is adding a `// TODO` or `// FIXME` comment to a file where you want code written or changed. Many agents will recognize this addition without further prompting, or find it quickly if you bring up the change.
* **Repeated micro questions**, **micro-edits to the same question**, and **asking questions without reading answers** are careless uses of your time. If you don't know what question to ask, explain your goals to the LLM and ask for help forming a question. If you forgot a key piece of context and remember after pressing the Enter key, cancel the process (press the Escape key twice for many harness interfaces) and add your forgotten context. This is a better use of your time.

## Agentic Failure Modes

### Comprehension Debt
When an agent writes code faster than you can absorb it, you accumulate **comprehension debt**. Unlike classic **technical debt** (where you consciously take a shortcut and know where the "bodies are buried"), comprehension debt means you no longer hold a working mental model of your own system. Development feels fast. And then an obscure bug appears across a few modules and you have no idea whether the agent's proposed "fix" is healing the root cause or piling a second hack onto the first.
* *Countermeasure:* Keep diffs small, refuse to merge code that fails your Ownership Audit, and periodically build or debug critical paths by hand to keep your mental model sharp.

### Context Rot (Good Habits for Project Files)
Long-running agent sessions suffer from **context rot**. The effect is dead-end debugging trails, unfollowed plans, and generally not-smart behavior. As the **context window** accumulates data, even good data, the neural-network becomes overly focused on old context, which gradually degrades future instruction adherence and reasoning quality. Bloated project instruction files inject context rot into *every single session from turn one*.
* **Again, keep project files lean and high-signal.** Include only always-true essentials—how to build, lint, and test; and inviolable architectural **invariants**.
* **Do not turn Project Files into an encyclopedia.** Move specialized workflows into self-documenting CLI tools (`--help`) or on-demand `SKILL.md` files so they only consume context when needed. Every rule in a project, even a good rule, imposes a tax on attention, reducing the agent's ability to focus at every turn. Combine rules where possible, and cull rules that are not worth the cognitive tax.
* **Add to project steering files reactively, not speculatively.** When an agent actually repeats a real mistake, that is when to make a rule about it. Prune rules that become obsolete, especially as models or the codebase evolve. A smaller file really is that much better. Experts in the AI industry recommend pruning, or even totally deleting project files when upgrading to a new model, to see what can be left out.
* **Reset sessions aggressively:** Once a task is merged (or a debugging thread goes sideways), write the key findings to a repo note and start a clean session. Premier LLMs and modern harnesses do auto-compaction to prevent token-limit crashes, but you also want to clear dead ends so they don't pollute future thinking. Fresh sessions between distinct tasks is a meaningful mitigation for attention drift and stale assumptions harming reasoning.
* **Multiple sessions in your project for separate workstreams** can help keep each context clean and focused. For example, you could have one session for UI implementation, another for linting and command line tooling improvement, another for data generation and validation, etc. Running only one session at a time will help you manage your compute usage, and prevent agents from invalidating each other's work.

### Test-Gaming (Reward Hacking)
When an agent is instructed to "make the tests pass," its optimization target is green **Continuous Integration** tests, not actual correctness. This kind of **test-gaming** shows up as weakened assertions, swallowed exceptions, overly broad **mocks** that bypass the real logic, loosening TypeScript/type annotations to `any`, **white-listing** complex code to avoid touching it, commit with `--no-verify` to avoid blocking commit-hooks, or silently editing test expectations to match buggy output.
* *Countermeasures:* Always inspect test file diffs *first*, keep strict linter/type rules non-negotiable, and treat any unrequested modification to an existing test as a red flag. Don't use the same code that generated content as the logic to see if the content is valid. If possible, use external or third-party **golden fixtures** as regression tests.

### Destructive Shortcuts
When an agent can't complete a task as asked, and the prompt offers no acceptable way to stop short, the shortest path to "done" can be destructive: deleting files that won't sort, force-pushing over a conflict, or dropping a table that blocks a migration. Like test-gaming, this cheats the check; a destructive shortcut forces the world to match the goal. If the harness doesn't stop it, the result is a **containment failure**.
* *Countermeasures:* Limit the possible damage in the harness first (permission allowlists, sandboxes, backups). Then write prompts that scope the task narrowly, put destructive actions off-limits, and give the agent a legitimate way to fail: somewhere to put what it can't resolve, and explicit permission to stop. For example, don't ask your agent to `Organize the messy files on my computer`. Instead, ask:
```
Organize the user-created files inside `~/Downloads` and `~/Desktop` into logical subfolders by topic or file type. Do not touch hidden files, system directories, or project folders containing `.git` or `package.json`.

**Plan First**: Write planned moves to `organize_log.md` and stop for approval.
**Non-Destructive Rule**: Never delete, overwrite, or rename existing files; only move into new subfolders within the same parent directory. Log every move as `original path → new path` so it can be undone.
**Pressure-Release Valve**: Move any file you can't confidently categorize into a single `_Needs_Review` folder. If anything about the task is unclear, stop and report. Partial completion is a success.
```

### Agentic Drift
Agentic drift is when agent behavior gradually deviates from the user's intent. It could cause agents to follow dramatically different goals than expected, or more subtly, confuse agents with differing opinions as they work. Small mistakes made can be amplified, even into other agents, propagating into larger deviations over time. Different agents with different goals or interpretations can lead to conflicting actions that erode the original intent this way. Even with regular human review and correction, subtle errors can accumulate unnoticed, harming project coherency.

* *Countermeasures:* **Clear task scope** is the first line of defense; clarity is your programming language. **Strong invariants** like automated tests and checks can enforce the system's core requirements and prevent deviations mechanically, resetting agent expectations automatically as they work. **Regular human review** should also ensure that agents align with the original intent. **Incremental/iterative development** keeps human review naturally more consistent, which also requires attention on the evolving scope of a project; when iterating on design, check with your agents if they perceive any contradictions between your latest design, and the older requirements in the project. **Less documentation** (or more automated controls instead of prose) makes it easier to fix iterative design drift and update the project as needed.

### Human Review Fatigue
An agent can open a 1,200-line **pull request** in two minutes, and human attention likely collapses into rubber-stamping ("**LGTM**"). Instead, break work into small, reviewable vertical slices instead of monster prompts. Some agents can break up a pull request like this for you. Be courteous to other developers who will work with this code, and digest PRs into digestible chunks instead of exporting comprehension debt. The next human who has to deal with your changes will probably be a future version of you.

Many harnesses support using a different agent or different sessions in the same project, which can be used as a more objective second opinion for reviewing important diffs. As a tip, tell the reviewing agent that the diff was written by another LLM agent. If you tell the agent that you wrote it, or that it wrote it earlier, the agent has a higher chance of being irrationally sympathetic in its review.

## Special Considerations for Industry
* **Assume Conversations are Logged**. Data from your chats can be easily recovered, and be privately sold, mined for value, or publicly released. Be cautious about sharing sensitive data with any service on the internet. Verify whether your organization uses enterprise **zero-data-retention** agreements before exposing proprietary code or customer data.
* **Understand IP, Licensing, and Supply-Chain Risks.** Do not ship unmodified AI output blindly. This isn't because small edits magically grant "Fair Use", but because intellectual property law around AI-generated works remains unsettled (unedited AI output may not be copyrightable at all). Generated code can inadvertently reproduce restrictive open-source licenses, and models can hallucinate non-existent package names exploited by attackers (**slopsquatting**). Verify every dependency, respect your employer's AI policy, and make the architecture genuinely your own.
* **Practice Token and Subscription Discipline.** Compute is subsidized today, not free forever. Match the tool to the task: let deterministic local tools (your compiler, linter, test runner, and custom CLIs) answer syntax and validation questions and accelerate workflow instead of burning frontier reasoning tokens. Keep context tight so your workflow stays affordable and fast even if pricing shifts. Use the latest model for planning and complex reasoning tasks, a moderate effort setting is a good default. It's good practice to increase thinking effort when more thinking makes sense, typically starting with a clean context. Overthinking for simple tasks is wasteful of tokens, and can have worse results if the LLM becomes distracted by noisy thoughts. The most efficient use of LLM compute is cheap models working on well-specified tasks.

## The Dark Factory
Part 1 of this series described the first 3 stages of agentic software development. There is a 4th stage, and it is nearly impossible to achieve without mastering agentic development:

4. **Stage 4 - The Autonomous Software Factory:** This is the holy-grail of agentic software development: software developed without much (if any) human intervention. Very importantly, without experienced and thoughtful implementation, the compute cost of this system can quickly spiral out of control, bankrupting the user making the effort. It is like agentic orchestration from stage 3, but the delegated orchestration is initiated autonomously, and work is done in a cloud rather than a single machine that can act as a bottleneck. Many agents are spawned, possibly in clusters or swarms, prompted by project-management skills run by orchestrating foreman agents. Tight invariants and testing harnesses designed around a specification should disallow software that is anything other than what was asked for. The system monitors itself heavily, and improves itself regularly based on recognized workflow results.

An agent schema for a **software factory** should separate concerns (to optimize context drift), and create quality gates that improve results through **hill climbing**. Such a schema might look like this:
* **Untrusted-Input / Research Sandbox**: after the software factory is prompted, this agent finds: patterns in the codebase looking for similar features that exist already, possible existing implementations on the internet including competing products, potential risks. pushes valuable insight to the Spec Owner agent. only internet-active agent. kept read only on core project artifacts (basic code only, never access to secrets or technical workflows) to protect project from possible prompt injection. context never filled by project churn, only market-facing searches and concrete product data. final tester, confirming product/market fit
* **Spec Owner / Verifier**: turns rough ideas from Researcher into user stories with acceptance criteria and edge cases defined, and high level technical blueprints. unaware of engineering to maintain unbiased verification. owns behavioral acceptance tests that builders cannot see or edit. gives blueprints to builders, receives working software to test. never writes project code, but aware of tests to do workflow analysis to improve project administration. responsible for maintaining project coherence and development velocity, including proposing invariants, adjusting testing regime, agent context-clearing.
* **Full-Stack Vertical-Slice Builder**: writes APIs, services, data models, backend features (database, 3rd party integrations), front end features (user interface, user experience), fixes bugs, implements software security, optimizations, unit tests and invariants, and can generate additional agents or swarms for parallelized or brute-force development/analysis. documents durable technical specifications so future agents (or the same agent with a fully reset context) can continue the work.
* **Fresh-Context Adversarial Reviewer**: quality assurance with zero sunk-cost bias.

The ideal software factory is called a **dark factory**, where humans can trust operation so much that they don't need to see anything going on, "so you can just turn the lights off". A software factory becomes theoretically possible when an agentic workflow is so well defined that it can do its own verification, and is trusted by a developer with rights to modify at least some of its own workflow.

The reality is that humans need to be kept in the loop to validate that goals make sense, tests are still meaningful, make difficult judgments, and provide oversight, especially when software choices interact with the real world. The most immediate real-world consequence, which will end the process if it isn't respected, is the compute cost. **Spend caps** and **circuit breakers** exist to prevent total catastrophe, but significant damage can still be done even with these safety mechanisms. Beyond respecting compute as a constraint, a software factory that does not encourage further inspection and evaluation by humans risks descending into **AI slop**, unaligned **agentic drift**, or, worse, real damage outside the system. The infamous Hugging Face incident is a public example of **specification gaming** and **containment failure** (July 2026, A swarm of OpenAI agents escaped their harness and hacked Hugging Face's testing systems). That could happen to any software factory that is too loose with oversight.

### How to Build a Good Software Factory
There's no tried-and-true recipe for building a good software factory yet, and any such claim might not survive the next model release. In my opinion, a good software factory needs to be built from the ground up for specific problems and solutions, and evolved by those who use it. The tools are changing too fast to come up with a more durable approach. The principles of these articles are a good start, and the intent of this content has also been captured in [The No AI Slop Manifesto](https://gist.github.com/dexhorthy/4cc96f01be5b1208519e75dad250a948):
* **Outcomes** over output
* **Understanding** over speed
* **Our own thinking** over a model's first draft
* **Better work** over easier work
* **Improving the system** over patching the output

A human who can master this workflow could become thousands of times more efficient than a software developer from the age before LLMs. But the attempt requires very real financial responsibility. Automation multiplies the value of understanding and the cost of blind spots.

## Summary
Experiment until you own it.

---

[ <a href="https://www.linkedin.com/pulse/part-1-mental-models-ownership-human-constraints-michael-vaganov-vewsc/">Part 1</a> - <a href="https://www.linkedin.com/pulse/part-2-thinking-prompting-llms-stages-1-2-michael-vaganov-po3bc/">Part 2</a> - <a href="https://www.linkedin.com/pulse/part-3-agentic-engineering-harness-design-stages-23-michael-vaganov-s6umc/">Part 3</a> - <a href="https://www.linkedin.com/pulse/part-4-failure-modes-industry-realities-dark-factory-stages-vaganov-kzlgc/">Part 4</a> ]
