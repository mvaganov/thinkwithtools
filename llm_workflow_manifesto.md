# Part 1: How LLMs Change What It Means to be a Developer

I'm a software development teacher of over 20 years. I've taught thousands, and brought hundreds on a journey to real software development mastery. It's become clear to me that developers fall into dangerous intellectual traps with LLMs. This guide is what I think is needed to navigate this changing world of LLMs while becoming an expert software developer.

## LLMs Hurt Understanding by Averting Experimentation
Understanding in software development comes from evidence, not intention. Understanding survives tool changes, failures, and novel problems, making it the most important commodity a software developer can have. Understanding in software development comes from experimentation: start with an expectation for technology, and then test the expectation by observing actual behavior.

The experimentation process should be familiar to developers. Make a guess, introduce inputs, observe outputs, and compare the results to expectations. This cycle of testing builds the practiced judgment and intuition that distinguishes programmers. It creates reliable progress. Mastery of this skill is an implicit professional expectation. This is how understanding is earned.

**LLMs, by their nature, unintentionally deemphasize experimentation. This is a mental hazard.** Little documentation about testing makes LLMs under-represent it in practice. Consistently good code from LLMs punishes user skepticism (because the code does work correctly). The medium makes a choice of convenience for you. It doesn't force understanding, so you must experiment intentionally.

## Use LLMs Early, Before You Code
LLMs are not just vending machines for code. The LLM should be used early, while **scope** is being defined. The tool can help you discover what you don't know (eg: ask an LLM to explain dense terms from this guide). Confusion is a **technical debt** which compounds over time with repeated sub-optimal decisions.

Explain what you are trying to solve to the LLM, and ask it to help discover blind spots, weakness in expertise, or poor workflow. This could increase your abilities and improve your scope before you consider a line of code.

## Critique as Intelligence Augmentation
LLMs can help you test and experiment on your own thoughts, with critiques. A **code review** prompt could at the very least point out easy to miss mistakes in your writing. And in the best case, you could get actionable advice, sourced and adapted from intelligent **training data** you never would have discovered otherwise.

Remember that you can read and apply critical feedback at your own pace. You are free to disagree with any LLM suggestions. You can ignore or reframe any implied goals. You can choose how to use this tool as an engine for growth. LLMs are not real intelligence, and don't have feelings. You don't need to feel justified to answer its questions or defend yourself against its potentially incorrect assertions.

## Ownership
You must be aware that LLMs can unintentionally and confidently mislead users with **hallucination**. They optimize for plausible sounding output, not correctness in the real world. Premier LLMs can explain how their own technology necessarily causes this behavior.

As an LLM user, you need to be skeptical of LLM output. Bad advice is possible. Turn a new idea into a hypothesis, and test it early. How you respond to the new knowledge is your complete responsibility. Experiment on the new knowledge to understand it.

Once you understand, it becomes knowledge that you own. This is the basis of the **ownership** that senior software developers encourage in their teams. **Ownership** means you can explain, modify, and debug code without the LLM. Hit "**commit**", and you are known to own the code. If it breaks in **production**, "AI wrote it" is not an excuse. You are expected to want to fix it. If you can't explain it, don't commit it. Experiment until you own it.

Taking responsibility is almost the one thing a human can uniquely do in an agentic workflow. An LLM cannot be called at 3:00 AM, cannot answer to a customer's problem, and cannot carry institutional memory when architecture ages badly. Agents can generate implementation, but they cannot bear consequences. Accountability is not a leftover formality, it is the starting point of human engineering agency.

When an agent hands you a multi-file **diff**, "experiment until you own it" means running an **Ownership Audit** before you commit:
* **Trace the flow** Without asking the agent to summarize it for you first. Walk from entry point to output, verify where state mutates, where validation happens. You can ask an agent to confirm your understanding; and realize that it is *your understanding*.
* **Inspect the tests,** confirming that the tests actually check intent rather than mirroring a buggy implementation. Agents are getting better at this, so collaborate with them.
* **Name failure modes** as proof of critical understanding (What happens under malformed input, missing state, network latency, concurrent load, ...). Doing this in writing has real engineering benefits too.
* **Prune complexity.** Managing **technical debt** like this has always been good engineering practice. With agents, this practice pays interest even faster, and protects the principal of your understanding.

## What LLM Agents Forget: Money, Friction, and Embodied Time
Guides to agentic development often ignore that **serious repo-native coding agents cost money.** Entry-level subscriptions (often around \$20/month) offer generous compute, but there is no guarantee those terms will last. Market forces are colliding: **Jevons paradox** (compute gets cheaper -> agents consume more compute) and the end of the **venture-subsidized startup** era as premier AI labs go public and face pressure for real profitability.

There is a real (if currently low) financial barrier to entering modern software development. **Local LLM**s do not yet solve this problem: the hardware cost and workflow friction required to run a capable local coding model (currently) dwarf the cost of a monthly subscription. Stating this plainly is not an endorsement of AI vendors; it's honesty about friction that shapes real human decisions. It has never been easier to develop software, but now the cost is more than just a computer and your will to do it over time. You also need a credit card and about $20 a month.

That common oversight of LLMs points to something deeper that lurks behind every LLM Agent workflow. LLMs are disembodied intelligence. They do not feel fatigue, they do not pay rent, and they have no lived relationship with the irreversible passage of time. Because they do not feel human **opportunity costs**, they will happily suggest workflows that burn hours of your life, or conversely, urge you to skip the exact friction that builds lasting skills that will serve you well forever into the future. Money, attention, and time are finite human constraints. Treat your subscription compute with discipline, and also treat your own time and cognitive engagement as a scarce resource.

## Summary
LLMs can produce code without understanding; growth belongs to developers who choose to earn it. Skills you practice compound. Skills you don't practice will decay.

## Next Steps
"Part 2: Software Development Workflow with LLMs" is a list of strategies and tactics to get value out of LLMs and repo-native coding agents in your programming workflow, while augmenting your intelligence as a developer and staying disciplined with your compute and subscription budget.

"Part 3: Programming with LLM Gotchas and Anti-patterns" is a compendium of perverse incentives and specific warnings to help recognize LLM and agentic usage habits that can harm software development.

---

# Part 2: Software Development Workflow with LLMs and Coding Agents

## Have a Note Taking Habit
Practice managing cognitive load for your own mental safety. Interaction with LLMs, like all software development, will push you to **cognitive overload**. You will naturally expand cognitive limits through practicing thinking skills. If you aren't struggling, you aren't learning.

Electronic note taking takes immediate pressure off of your memory, allows you to list and prioritize ideas, supports visibility of goals over time, allows you to audit your own thinking process for improvement, and seamlessly stores information for transfer between LLMs.

When an LLM critique provides too much advice, write meaningful parts of it in your notes, and prioritize it. When you need to craft the perfect prompt for an LLM, write it in your notes where you won't accidentally hit submit before you're done. When you need to find context from something you were doing days ago, check your notes. When you need to refresh your LLM's context because your discussion has become too conceptually noisy, or you want to switch LLM agents or **harness**es, ask the LLM:
```
Please produce a concise summary suitable for pasting into a new chat as fresh context.
```
and save that result into your notes.

Use **Markdown** format (`*.md`) text files for your notes, the simple standard already used by LLMs. Write it in any modern text editor. Other effective electronic note-takers include: private chats with yourself, emails to self, office document processors, and Personal Knowledge Management (PKM) software.

With repo-native coding agents, this habit upgrades directly into **repo-native memory**. Instead of leaving critical thinking buried in lost chat histories, keep living Markdown files inside your **repository**:
* **Specifications (`SPEC.md` or plan docs):** State goals, non-goals, constraints, and acceptance criteria *before* an agent touches code.
* **Architecture Decision Records (ADRs):** Short notes recording *why* you chose an approach—and what alternatives you rejected—so neither you nor an agent accidentally undo deliberate tradeoffs weeks later.
* **Project instructions (`AGENTS.md` / `CLAUDE.md`):** Concise, always-true repo facts (build/test commands, formatting rules, project conventions) loaded at the start of agent sessions.

Repo-native Markdown does double duty: it externalizes your working memory and acts as **version-controlled** context for any agent you point at the codebase.

Keep a running list of side project ideas and problems that you wish you could automate. As your software development automation skill improves, these projects will start to look more like low-hanging fruit. A time will come when defining the problem to solve is the hardest part of solving the problem.

## Focus On Your Agency
Context is the greatest source of agency you have as an LLM user to influence the quality of LLM output. When you need results, write your intent, purpose, and goals. Give relevant examples. Keep the **signal-to-noise ratio** high by avoiding distracting information.

Write down your high level goals, beyond this project. Include these in prompts, to help the LLM craft responses specifically motivating to you. Use these goals to reshape LLM compliments that would otherwise be a distraction:
```
Give no encouraging feedback unless it supports {{my_goals}}.
```

If you need new writing from an LLM, write your own first draft and ask the LLM to critique it. If you ask the LLM to generate the first draft, it will never feel like your work, and that lack of **ownership** will corrupt your workflow from the beginning.

When you ask questions, include relevant understanding you have as context. In addition to goals and intent, include: error messages, **stack traces**, concrete data, personal theories, and expectations. This context improves answer quality, can reduce the LLM's generative compute needs, and helps you learn by keeping your mind engaged.

Articulating your thinking very clearly provides excellent context, and is also an effective debugging technique called **rubber ducky debugging**. You can discover additional insight through personal reflection, and sometimes answer your own questions before even engaging the LLM.

## Starting By Understanding
* **Try starting a new software project with a prompt** like:
```
I'm starting a new software development project.
{{goals_for_project}}
{{relevant_personal_goals}}
{{relevant_context}}
{{first_draft_high_level_project_plan}}
Ask me questions to help me discover blind spots, weakness in expertise, or poor workflow that I can correct. Help me define a project scope that sets me up for success.
```
* **Ask the LLM for a minimal starting point** if you decide to use a technology stack you are not familiar with. Read through the code and ask questions about what you don't know. LLMs are well trained on intro tutorials, and can give you some informative code snippets to try for yourself to quickly expand your knowledge.
* **Ask an LLM for new knowledge** like this:
```
Explain {{this_code_or_concept}} like I'm a junior developer. Give brief, clear answers that include all key details. Be concise but informative.
```
If you don't know the right question to ask, explain your goals to the LLM, and ask it to help you write the correct question.
* **Discuss good design and architecture with the LLM**; it can almost certainly explain good design patterns and architectural choices in a conversation, but still have trouble implementing it in practice. Your prompt will improve it's ability to deliver, and your understanding of what is good will inform what you repeatedly tell the agent later.
```
What are some design and architecture choices that would make this project easier to work with and debug in the future?
```
* **Dramatically increase your comprehension by explaining it back** in your own words:
```
{{explanation_in_your_own_words}}
Is that correct? Prioritize corrective accuracy over conversational politeness.
```
Important note: Failure is better for learning than success, so ask the LLM to preserve that signal. Early failure is the secret of many software developers; in Silicon Valley, **fail fast** is a common saying.
* **Verify critical new facts, now**. Use a web-search to find primary sources, or another LLM to corroborate. If the idea can be experimented on, prioritize testing it soon. You can ask the LLM to help you:
```
I have just learned {{new_concept_or_idea}}. Offer a way that I can quickly verify or practice this understanding.
```
Learning before doing will organize your mind and prepare your awareness, which is required for long-term mastery.
* **Describe the algorithm that you need but don't know**, including relevant context. **Method signatures** and initial implementation are an excellent starting point, but probably not needed. Experimenting with the resulting code will prove it is valid, and take intellectual **ownership** of it.
* **Ask "what is the scale of this change?"** before the agent does the work. Some iterative conversation about the scale and scope of work can quickly reduce the total effort and compute spend while also increasing your awareness of the project.
* **Use unit tests and other validation code** to test that the agent understands.

## Working With Coding Agents
Repo-native coding agents live in your terminal or editor, read your codebase directly, edit multiple files, and run commands in a loop. Used carelessly, they will hollow out your skills; used deliberately, they multiply what a single thoughtful engineer can build.

Agents are basically disembodied intellects that live in a command prompt. The easiest thing for them to do is read and write in communication with you. The second easiest thing for them to do is make command-line calls, like `ls`, or some of the harness specific tools they have been granted, like reading and writing to specific sections of files.

### A Three-Stage Workflow Progression
Do not jump straight to autonomous multi-agent delegation on systems you do not understand. Earn your way up a ladder of autonomy:
1. **Stage 1 — Thinking Partner:** Use LLMs for design critique, Socratic explanation, rubber ducky debugging, and pre-mortems while writing and testing core code yourself. Ask for advice about specific issues that you can copy/paste, and get specific responses. This workflow is doable with free tiers of premier LLMs even in a web interface, and gives you the best control of your compute tokens. It naturally forces more cognitive engagement than the other workflows, which is required for personal creativity and understanding. Even experienced agentic developers will use this workflow for some kinds of problems.
2. **Stage 2 — Repo-Aware Collaborator:** Work inside a coding agent **harness** on well-scoped changes. Most of your work will feel like writing specifications and **invariant** rules, checking if the agent is following your intent, and pushing it forward, to "do stuff". The agent reads the repo and proposes changes, sometimes using **skills** or project specific command-line tools. You should run the Ownership Audit on every commit. This workflow can produce code many-orders-of-magnitude faster than the stage 1 workflow, and also uses more compute tokens. A $20 a month subscription is required to really support this style of development.
3. **Stage 3 — Scoped Agent Orchestrator:** Like stage 2, but with delegated, bounded, well-verified tasks for parallel **subagents**, possibly in isolated **worktrees**. Best for clearly scoped research, iterative implementation, and adversarial testing. Stay ready to discard a bad branch entirely, salvage any useful insight, and restart cleanly. This workflow produces more raw output than any human can reasonably review, so it requires tight invariants, clear specifications, and automated validation to filter and crystalize results. With wise boundaries, a $20 a month plan can experiment this development style.

### Spec-Driven Development and Context Engineering
With coding agents, **context engineering** replaces clever prompting. Your job is to curate the smallest, sharpest set of facts, constraints, and examples that keep the agent aligned with your intent. This workflow will feel more like *gardening* than *computer programming* for older software developers, because you don't really write the code yourself, you control the local environment that guides how the code grows:
* Write a *short* **spec** (inputs, outputs, edge cases, goals and non-goals, and how success will be verified) before asking an agent to implement a feature. Keep it short to keep the context window clean and focused.
* Start a fresh session when switching tasks rather than dragging stale conversational history into new work, again to keep context windows clean and focused.
* Treat your compiler, typechecker, linter, test runner, and *custom tools created for your project* as part of the agent's **harness**. Augment this contained ecosystem, or ask the agent to augment it for you (see next section). Deterministic feedback loops made of command-line accessible tests will catch far more errors than polite prompting ever will. A single test command can conveniently combine multiple tests, and be outfitted with extra arguments to test deeper corner cases or specialized circumstances.
* The layout of the file system that an agent is working in also implicitly communicates specifications. Agents regularly check for files in the project, especially before a commit, and it is possible to communicate clear intent with file and folder names. Similarly, it is possible to confuse an agent with poorly named and poorly organized folder and file names. An effective and performance-efficient way to communicate intent is to create a verbosely-named file if some state is recognized by a common test script, like `you_must_take_X_action.txt` (with content detailing what is wrong and why the file was created).

### Extending Agents: Custom CLIs, Skills (`SKILL.md`), and MCP
You will want agents to run repeatable workflows and talk to external tools. Three patterns dominate modern agentic setups:
* **Custom agent-first command-line tools (often the highest-leverage choice):** Build small, project-local **CLI** scripts with clean `--help` documentation and structured exit codes/output (Python or JavaScript/TypeScript with node.js are good choices). This is frequently better than heavy protocol integrations. Custom CLIs cost almost zero idle **context window** tokens, give you complete control over deterministic validation and process hooks, compose cleanly into your linting and test suites, and work identically for *both humans and agents*. For example, custom project linters to run after new code is written is an excellent use. Or if your project has a large data file that is expensive to load into an LLM's context window, build a command-line tool that searches for domain-specific information and outputs the lines where searched-for information exists --instant input-token and context-window savings. Or, create a command-line tool for editing domain-specific files which can also do validation.
* **Modular Skills (`SKILL.md`):** Package repeatable multi-step procedures (e.g., database migrations, release checklists, specialized code-generation patterns) into on-demand skill folders whose short descriptions sit lightly in context and whose full instructions load only when relevant. You can also search online (or have your agent search) for popular skills that communities of developers are using and recommend.
* **Model Context Protocol (MCP):** Use MCP when you genuinely need a standardized bridge to external services (issue trackers, cloud APIs, remote databases) with managed authentication. Be selective with MCP, because registering dozens of MCP tools bloats every prompt's context and also expands your security surface area.

### Graduated Practice: Experimenting to Learn Agent Boundaries
Start by delegating well-understood tasks that you can scrutinize quickly yourself, so you can build an accurate baseline of agent behavior before trusting it with harder work. Good starter tasks:
```
Replace all debug print statements with proper logging.
```
```
Identify deprecated function calls, and research replacements. Submit a pull request for each one.
```
```
Review documentation in the code and make sure it describes code behavior accurately.
```
Find the limits of an agent's capabilities by asking for successively more difficult tasks. Take each success or failure as an opportunity to inspect what happened and sharpen your specs and harness.

You can also **use coding agents for non-programming work on your local computer**. For example: organizing photos and videos, cleaning up temporary build artifacts, finding duplicate files, or summarizing and analyzing old logs and text files (always previewing destructive operations with a dry run first):
```
I want to use an agent to do {{task_on_my_local_computer}}. Propose a safe plan with a dry-run step before modifying any files.
```
You can save hours of personal time this way while practicing delegation and verification in a low-stakes environment.

## Debugging With LLMs
* **Refactor code to use as few dependencies as possible** before giving it to an LLM as example code or context. This is a generally helpful debugging technique called "**minimal reproducible example**". Extra dependencies/files can distract/confuse the model. Even when a repo-native agent can read your entire project, isolating a minimal reproduction dramatically reduces search noise and token waste. Doing something like this is a best-practice for subagents doing coding tasks.
* **Testing code does not mean "it ran once without crashing"**. Deliberately try to falsify expectations, and the expectations of the LLM, especially if there are real consequences if your software misbehaves. Finding and solving bugs is a form of experimentation, which is an excellent way to develop understanding. If you want the agent to come up with good tests, temporarily increase the thinking effort. A good test is always more complex than the solution it is testing.
* **More compile-time feedback means better context**. Using **strongly typed languages** and **linters** is better for debugging with LLMs and gives coding agents fast, deterministic guardrails they can loop against automatically. It is worth researching open-source linters for the tech stack your project is using early in the development phase.

## Automated Testing
* **LLMs can write unit tests for existing code**, which can help maintain old functionality as you **refactor** or develop new code and catch **regressions** early. Ask the LLM to help you generate unit tests for your project (and be careful, doing this thoughtlessly is an anti-pattern).
* **Try Test-Driven Development (TDD)** if you don't have a clear path forward for writing code. TDD means writing **unit tests** before functionality. Discuss how to do this with your LLM. With coding agents, TDD is especially powerful: write (or verify) the failing test yourself first, lock the test **assert**ions, and let the agent iterate on the implementation until the suite passes. This approach is slower and less token efficient for figuring out valuable new features, but it does typically produce more robust software more quickly.
* **LLMs can find some blind-spots in tests** if prompted to do so.
```
Act as a malicious QA engineer. What inputs or failures would break this logic that current tests don't cover?
```
(Be careful about focusing on security before the software's design is nearly complete. Security concerns can derail a project by adding lots of friction to the development process.)

## High Leverage Prompts
* **Ask the LLM to help you understand what code does**. You can always ask `What does this file do?`, and also consider asking `Trace the lifecycle of user data, where does validation happen?` A prompt like this can mitigate hours of manual text searches and focus your experimentation.
* **Ask the LLM for a code review**. You can even do this in a web prompt.
```
Review the attached code as if you were a Senior Developer looking for style inconsistencies, potential bugs and edge cases, readability improvements, and performance bottlenecks.
```
When working with coding agents, running a *fresh* review session (or a different model) against your `git diff` avoids the confirmation bias of the model that wrote the code. You can also setup smaller coding models on a local computer, to avoid submitting private information to a service on the internet (keeping in mind that local models currently trade away capability and demand significant hardware compared to hosted subscriptions).
```
Guide me through setting up a local LLM on my computer, so that I can do code reviews of sensitive source code.
```
* **Pre-mortem theory crafting** can inform and improve software design.
```
Where does this design assume latency or user input will stay benign, and in a small range? What circumstances could break those assumptions? How could the software be changed to mitigate these failure cases?
```

### Try Different LLMs
* **Different models have different strengths and weaknesses**, and are worth trying for different purposes. Ask your LLM to tell you about contemporary models:
```
Act as an objective AI analyst. Compare the current leading LLM vendors, highlighting their distinct strengths, known weaknesses, and best-fit use cases.
```
* **Another model may not get stuck in the same way** because of differences in **model weights**.
* **A habit of trying new LLMs every few weeks will be regularly rewarded** because of how rapidly global industries are advancing LLM technology.

### Software Development Enabled By Agents
* **Consistent unit testing and regression testing** along with custom static analysis and linting has been historically time consuming and expensive to implement. Now it is incredibly cheap (and increasingly expected by agentic developers). This is the backbone of what keeps software quality high as software expands in size.
* **Significant refactoring** tasks can be done at comparatively little to no cost to human developers. Experienced developers will immediately recognize the value here. For less experienced developers: refactoring can fix bugs by designing them out, improve performance, improve portability to other platforms, and generally expand capabilities of software, enabling new use-cases and opportunities.
* **LLM-Agent-First application CLI**, like a headless client implementation that sends batches of user interface state and receives batched agent responses, allow an LLM to cheaply do automated QA testing on a product.
* **Advanced telemetry functionality** can help an app track how software is being used by users. This can implicitly catch client-side bugs (because the data shows where and how users stop sending data), highlight what features of the app are most popular and useful, and identify friction in the user experience. Building this feature is difficult to implement by hand because it requires networking (a famously difficult sphere of programming), but LLM Agents are all capable of setting up client-server applications trivially.
* **Regular assessment and strategic planning** for software is something that big tech companies did regularly in meetings. These meetings used telemetry data to track how successful software is, and plan how to make it better. With that same telemetry data and a scheduled agentic workflow, that can be done automatically.
* **Clone well-defined functionality from a related software program** to close the gap in competitive feature set.
* **Ask your Agent what feature would be worthwhile to implement**. Here's a few great ideas my agent just gave me:
  * Bespoke internal tools & visualizers: "Software for Seeing Your Software"
  * Property-based mutation tests, fuzzing, & adversarial edge-case harness (*very* robust software testing)
  * Scientifically rigorous performance optimization loops
  * Cross-language rewrites
  * Often ignored polish: accessibility, internationalization, helpful error messages
  * Treat all source code as a prototype: feel free to throw away & start over --really!

### Look for more workflow tips online
This space moves fast. Look for the latest insights, or have your agent look for them.

---

# Part 3: Programming with LLM Gotchas and Anti-patterns

## Elevating AI Slop
**AI slop** is sloppy content created by generative AI. **Slop code** may be functional, but probably not robust or maintainable. A developer elevates LLM output by identifying value in generated code, extracting it, and composing intentional software with it. This is not something a developer must do by hand, LLM agents are excellent at doing what they are told, even instructions to integrate software. The capability to do this is rooted in understanding of the problem space, and understanding the generated code. Failure to understand the problem space or the software, and subsequent failure to act on that understanding, leaves it sloppy.

## Outsourcing Understanding
* **Don't assume LLM generated code is production ready**, certainly not in the first pass. LLMs often prioritize functionality over security and maintainability. Review it like any other code. You can improve it directly yourself, or improve the harness that made it, with better tests and custom tools.
* **Be extremely careful about LLM code for novel platforms**. LLMs don't understand poorly documented software or novel hardware. Mitigate that risk with incremental roll-out of new code, and additional testing. Humans are still needed to test much of this class of software.
* **Code touching external systems and physical reality demands extra skepticism.** Understanding how code works in an abstract sense is not enough. Programmers must understand how code behaves *in the system it is designed for*. That distinction is modest for a static webpage, but dramatic for a robot with motors spinning in the real world, a payment pipeline, or a live database migration. Do not accept hundreds of lines of agent-generated code at once when external state or physical hardware is at stake; test a few lines at a time. LLMs cannot experience interactions with external systems and will not anticipate real-world consequences. As the human in the loop, you must compensate for that blind spot.
* **Automatically generated documentation** will be much higher quality if augmented with human insight. Be sure to review documentation, prune auto-generated fluff, and insert meaningful context. Code should document itself with intent written into variable names and methods, with purpose/intended use annotated with comments.

## Agentic Failure Modes

### Comprehension Debt
When an agent writes working code faster than you can absorb it, you accumulate **comprehension debt**. Unlike classic **technical debt** (where you consciously take a shortcut and know where the "bodies are buried"), comprehension debt means you no longer hold a working mental model of your own system. Development feels fast. And then an obscure bug appears across a few modules and you have no idea whether the agent's proposed "fix" is healing the root cause or piling a second hack onto the first.
* *Countermeasure:* Keep diffs small, refuse to merge code that fails your Ownership Audit, and periodically build or debug critical paths by hand to keep your mental model sharp.

### Context Rot and Good Habits for `AGENTS.md` / `CLAUDE.md`
Long-running agent sessions suffer from **context rot**. The effect is dead-end debugging trails, unfollowed plans, and generally not-smart behavior. As the **context window** accumulates data, even good data, the neural-network gradually degrades instruction adherence and reasoning quality. Bloated project instruction files (`AGENTS.md` / `CLAUDE.md`) inject context rot into *every single session from turn one*.
* **Keep `AGENTS.md` lean and high-signal.** Include only always-true essentials—how to build, lint, and test; directory layout; and inviolable architectural **invariants**.
* **Do not turn `AGENTS.md` into an encyclopedia.** Move specialized workflows into self-documenting CLI tools (`--help`) or on-demand `SKILL.md` files so they only consume context when needed.
* **Add to project steering files reactively, not speculatively.** When an agent actually repeats a real mistake, that is when to make a rule about it. Prune rules that become obsolete, especially as models or the codebase evolve. A smaller file really is that much better.
* **Reset sessions aggressively:** Once a task is merged (or a debugging thread goes sideways), write the key findings to a repo note and start a clean session. Premier LLMs manage this already, so it isn't as required.
* **Multiple sessions in your project for multiple workflows** can help keep relevant contexts going, and separate. For example, you could have one session for UI implementation, another for linting and command line tooling, another for data generation and validation, etc. Running only one session at a time will help you manage your compute usage.

### Test-Gaming (Reward Hacking)
When an agent is instructed to "make the tests pass," its optimization target is green CI—not correctness. This kind of **test-gaming** shows up as weakened assertions, swallowed exceptions, overly broad mocks that bypass the real logic, loosening TypeScript/type annotations to `any`, **white-listing** complex code to avoid touching it, or silently editing test expectations to match buggy output.
* *Countermeasures:* Always inspect test file diffs *first*, keep strict linter/type rules non-negotiable in **continuous integration**, and treat any unrequested modification to an existing test as a red flag. Don't use the same code that generated content as the logic to see if the content is valid. If possible, use external or third-party **golden fixtures** as regression tests.

### Review Fatigue and Over-Privileged Agents
An agent can open a 1,200-line **pull request** in two minutes, and human attention likely collapses into rubber-stamping ("LGTM"). Instead, break work into small, reviewable vertical slices instead of monster prompts. Some agents can break up a pull request like this for you. 

Many harnesses support using a different agent or different sessions in the same project, which can be used as a more objective second opinion for reviewing important diffs. As a tip, tell the reviewing agent that the diff was written by another LLM agent. If you tell the agent that you wrote it, or that it wrote it earlier, the agent has a higher chance of being irrationally sympathetic in its review.

## Thinking Substitution Hazards
* **Accepting sub-optimal LLM abstractions** will result in poorly written software. LLMs write class hierarchies and patterns without truly understanding why they exist. Do not assume the LLM is correct. Use your understanding to question LLM choices. Provide better choices later as context. If you are confused by a technical choice, it's safer to ask the LLM to explain it to you than to let a bad choice pollute the agent's context.
* **Assuming tests written by LLMs are meaningful** risks **false positives** from tests that don't test actual intent, and instead encode or perpetuate bugs. Audit tests personally to ensure they test intent, not syntax, not a mirror of the implementation, and not enforcement of circumstances from a prototyping environment. Infuse your tests with as much of your wisdom as possible. This specific idea (be skeptical of the LLM's unit tests) has been repeated a few times in this document, because it is a meaningful and common hazard.
* **Over-privileged agents can cause damage if prompt injected.** Agents that execute shell commands or call external tools via MCP can be tricked by malicious text hidden inside untrusted repositories, issue comments, web pages, or dependency READMEs. Run agents in isolated **sandboxes** (especially when they browse the web), never hand them unrestricted production credentials, and keep human approval gates on destructive or external-facing actions.

## Prompting Mistakes
* **Adding more text to improve an answer** can easily distract LLMs from problem solving with noise. Context should be information relevant to your goals and the state of your problem. LLMs often respond better when prompts are concise and relevant.
* **Debugging with insufficient description** will force LLMs to spend more energy trying to generate missing context. Incorrect context may direct the LLM to solve the wrong problem. Provide technical context for technical problems: error messages, **stack traces**, function intent, software goals, and concrete data. Agents often seem to magically intuit your goals from a few concise sentences, but errors are different. Be specific.
* **Iterating prompts instead of code** probably means you're avoiding understanding the system that you're building. This is the path to **slop code**. You have access to the code. The agent respects you as a contributor. A high-leverage action between a prompt and raw-code edit is adding a `// TODO` or `// FIXME` comment to a file where you want code written or changed. Many agents will recognize the addition and react accordingly.
* **Repeated micro questions**, **micro-edits to the same question**, and **asking questions without reading answers** are careless uses of your time. If you don't know what question to ask, explain your goals to the LLM and ask for help forming a question.

## Special Considerations for Industry
* **Assume Conversations are Logged**. Data from your chats can be easily recovered, and be privately sold or publicly released. Be cautious about sharing sensitive data with any service on the internet. Verify whether your organization uses enterprise **zero-data-retention** agreements before exposing proprietary code or customer data.
* **Understand IP, Licensing, and Supply-Chain Risks.** Do not ship unmodified AI output blindly. This isn't because small edits magically grant "Fair Use," but because intellectual property law around AI-generated works remains unsettled (unedited AI output may not be copyrightable at all), generated code can inadvertently reproduce restrictive open-source licenses, and models can hallucinate non-existent package names exploited by attackers (**slopsquatting**). Verify every dependency, respect your employer's AI policy, and make the architecture genuinely your own.
* **Practice Token and Subscription Discipline.** Compute is subsidized today, not free forever. Match the tool to the task: let deterministic local tools (your compiler, linter, test runner, and custom CLIs) answer syntax and validation questions instead of burning frontier reasoning tokens on trivia, and keep context tight so your workflow stays affordable and fast even if pricing shifts.

## Summary
I agree with Pablo Picasso, who said "Bad artists copy, great artists steal". I would clarify: Experiment until you own it.
