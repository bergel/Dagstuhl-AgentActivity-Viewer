# Agent Activity Viewer

## Contributors
- Alexandre Bergel, German Aerospace Agency Center, Germany
- Thomas D. LaToza, George Mason University, USA

## Problem Statement
Conversing with agents is now becoming the modern way to build software systems. Tools such as Codex, Claude Code are now playing a very important role in the way code is produced. However, understanding what these tools are doing and how agents work is challenging. Agents quickly execute many steps but can also quickly consume many tokens and other resources. Developers often wish to understand why agent performance is slow, how it may vary with prompting differences, and what they can do to improve it. 
Contribution 
We built two inspectors to inspect agents trajectories: one focuses on a single set of trajectories, and another to compare multiple sets of trajectories. Our tool provides visualizations summarizing trajectory steps, including wall clock time, execution time, and token use, and helping developers identify and explore hotspots to diagnose issues. Developers begin with a visual overview, identify high resource use hotspots, and then dig into the detailed agent thinking and outputs. By comparing trajectories from similar prompts, developers can understand how variations in how agents are prompted, as well as the stochastic character of agents, impacts the varying steps agents may choose to take and the impact of these differences on performance outcomes. Our prototypes as well as a set of ready-to-be-inspected trajectories can be found at https://github.com/bergel/Dagstuhl-AgentActivity-Viewer

The data provided in the github were obtained from using Codex to generate a set of unit tests for a software. We had two versions of this task, one using a single agent, and a second where we explicitly requested multiple agents to generate unit tests. Our prototypes and the produced trajectories helped reveal several insights into agent behavior:

- Discovery #1: The agents consistently generated erroneous commands. Reasons for this are not clear, but consequences are obvious: tokens and resources were wasted.
- Discovery #2: It is reasonable to expect that using more agents to generate unit tests should reduce the time to generate unit tests. However, our initial investigation suggests the opposite: using more agents consumes more tokens and is slower. The tasks did not require explicit synchronization between the agents. As a consequence, it is not clear why using more agents is not immediately beneficial.
- Discovery #3: Our inspectors reveal some interesting facts about the scheduling of the agents. Our prompt explicitly said to create one agent per function, however, only 3 agents were created. It seems that Codex has a maximum number of concurrently running agents it can support. This may be obvious for an harness engineer, but it was not transparent to us that Codex will limit our experiments that way.
- Discovery #4: We repeated the unit test generation a number of times, on a fresh github repository clone and a fresh Codex session. All of the agent trajectories were substantially different and could not be immediately related: time, resources consumptions (CPU, tokens), number of commands, number of failed commands all different across multiple generations, despite our (probably superficial) effort to replicate the generation.
- Discovery #5: An agent harness executes commands intended to read, modify, or create files. The set of commands generated differed. We have not yet analyzed whether they are semantically equivalent, however syntactically they are not. 

We used a very simple and representative task: generating unit tests for an application of a few hundred functions. We found that having multiple subagents consumes significantly more resources (CPU, network, tokens) than using a single agent. Furthermore, repeating the same task on the same software, in a few agentic sessions, leads to radically different behavior. Even such a small experiment strongly suggests the need for better tools to understand variabilities across multiple runs, and monitor agents' behaviors at a fine grain.

## Outlook
Understanding the underlying reason for performance issues, to a level of detail that is actionable to address these issues, can sometimes remain challenging and may require better support for deeper root cause analysis of why errors occur. Comparing trajectories between executions can offer interesting insights, but can require ways to understand how differences in the agent prompt or execution context led to observed differences.
