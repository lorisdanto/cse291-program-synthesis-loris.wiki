Here are some project ideas, roughly in the order of increasing difficulty / scope. For all projects that involve applying synthesis in a new domain, the default is to use an existing synthesis framework such as Sketch, Rosette, or PROSE, but you can also implement a synthesizer from scratch if you feel up to task. You can also take a look at the [completed projects](https://github.com/lorisdanto/cs703-program-synthesis/wiki/Completed-Projects) and implement an alternative solution for one of them. 

Here is a list of [synthesis papers](https://docs.google.com/spreadsheets/d/1F0MH949En1wn-iCDS6dunkIs8YdwxZjLkXsY7Xy2iro/edit?usp=sharing) for a number of application areas (e.g., HCI, databases)

Please talk to me before deciding on your project topic.

* **LLM for code**: This is where currently most of the excitement is. How can we force LLMs to produce outputs that satisfy complex properties? Project in this area could include:
    * Interfacing LLMs with a static analyzer to produce valid code that satisfies interesting properties
    * LLMs for synthesis: Use LLMs to bias a synthesizer towards likely programs, see [this paper](https://arxiv.org/abs/2405.15880)
    * LLMs for testing: Use LLMs to generate tests for finding bugs in programs, see [this paper](https://arxiv.org/abs/2506.05754)
    * Constrained Decoding: Force LLMs to produce outputs that satisfy some semantic properties, see [this paper](https://arxiv.org/abs/2509.00360) and [this paper](https://arxiv.org/abs/2504.09246).
    * Automating program verification with LLMs (e.g., generating proofs like in [this blog](https://www.galois.com/articles/claude-can-sometimes-prove-it))

* **SemGuS**: Build a [SemGuS](https://www.semgus.org/) solver. 

* **Synthesis-powered linter** Say there's a method private int foo(String msg, Settings settings) in my code, and I need to add some logging inside foo, so I change the signature to private int foo(String msg, Settings settings, Logger logger). But what I didn't realize is that the logger objects could actually be reached from settings, e.g. via settings.global.logger. The goal of this project is to build a linter that, given a change like the one above, tries to synthesize an expression of type Logger from the arguments already at hand (in this case, settings.global.logger is the solution), and if the solution is found, flags the change as potentially superfluous.

* **ARC2**: Implement a synthesizer that solves (a simple subset of) tasks from the [Abstraction and Reasoning Challenge](https://arcprize.org/blog/arc-agi-2-technical-report).

* Reproduce experimental results from any paper we read or any other synthesis-related paper