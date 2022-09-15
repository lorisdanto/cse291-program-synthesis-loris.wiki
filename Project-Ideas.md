Here are some project ideas, roughly in the order of increasing difficulty / scope. For all projects that involve applying synthesis in a new domain, the default is to use an existing synthesis framework such as Sketch, Rosette, or PROSE, but you can also implement a synthesizer from scratch if you feel up to task. You can also take a look at the [completed projects](https://github.com/lorisdanto/cs703-program-synthesis/wiki/Completed-Projects) and implement an alternative solution for one of them. 

Here is a list of [synthesis papers](https://docs.google.com/spreadsheets/d/1F0MH949En1wn-iCDS6dunkIs8YdwxZjLkXsY7Xy2iro/edit?usp=sharing) for a number of application areas (e.g., HCI, databases)

Please talk to me before deciding on your project topic.

* Reproduce experimental results from any paper we read.

* **CEGIS**: Re-implement a symbolic program synthesizer based on a CEGIS loop. Your synthesizer must accept input in the [Sygus](http://sygus.org/) format.

* **SemGuS**: Build a [SemGuS](https://www.semgus.org/) solver. You can try to adapt any of the techniques we learned in class for SyGuS and expressions to this new domain. You can build on top of the existing solvers in the SemGuS github repository or build your own solver on top of the given parser. It is ok to target a somewhat specific domain and contribute SemGuS benchmarks in that domain in the SemGuS repository. 
Possible synthesis algorithms to implement are [Frangel](https://dl.acm.org/doi/10.1145/3290386), MCMC, Symbolic solvers (e.g., Brahma, Linear, Tree encodings), Neural solvers, Advanced Enumeration techniques.

* **Invariant learning** Figure out how to encode invariant synthesis problems in SemGuS and build a solver for them. Techniques can involve [ICE learning](https://madhu.cs.illinois.edu/CAV14ice.pdf), [visible inductiveness](https://www.cs.utexas.edu/~amiltner/hanoi.pdf), [MaxSynthesis](https://arxiv.org/abs/2105.00493).

* **Synthesis via inductive logic programming** particularly whether any techniques from the recent synthesis literature can be used to speed up synthesis via [ILP](https://en.wikipedia.org/wiki/Inductive_logic_programming)

* **Synthesis via constructive logic:** pick some appropriate synthesis algorithm, and adapt it for synthesizing a proof in a constructive logic extract code from the proof

* **Example discrimination synthesis** Synthesize examples that maximally discriminate a set of programs (i.e., a set of examples on which a given set of programs disagrees most). This is useful for using such examples to guide synthesis as most programs will be proven distinguishable. Similarly, they can be used to prefer what inputs a counterexample-guided synthesis algorithm produces.
More formally: Given a set of programs (this can be a grammar up to a depth), find smallest set of examples such that all programs in the set are mutually different on at least one example--E.g., Find smallest set of strings that discriminates all regexes up to size k.

* **Decompiling images to CSS/SVG**: Given an image (e.g., a logo) can we synthesize CSS that renders it? (CSS can do crazy things these days https://codepen.io/dazulu/pen/aOzqvz).
Because CSS is more portable, maybe smaller, wouldn’t cause loading untrusted images etc. While it easy to encode the decompilation on a pixel by pixel basis, the goal would be to obtain something constructive instead (e.g., see this paper https://arxiv.org/pdf/2206.06164.pdf)

* **Synthesis-powered linter** Say there's a method private int foo(String msg, Settings settings) in my code, and I need to add some logging inside foo, so I change the signature to private int foo(String msg, Settings settings, Logger logger). But what I didn't realize is that the logger objects could actually be reached from settings, e.g. via settings.global.logger. The goal of this project is to build a linter that, given a change like the one above, tries to synthesize an expression of type Logger from the arguments already at hand (in this case, settings.global.logger is the solution), and if the solution is found, flags the change as potentially superfluous.
* **Pragmatic communication** There's recent work on [synthesis with pragmatic communication](https://arxiv.org/pdf/2007.05060.pdf), where informally the main idea is to extract more information from positive examples of program behavior using the observation that the user is likely to provide the "simplest" examples or "corner cases". In the original paper, they consider a simple graphical language. In this project the goal would be to explore applications of this idea to other domain, for example, synthesizing regular expressions from only positive examples.
* **ARC**: Implement a synthesizer that solves (a simple subset of) tasks from the [Abstraction and Reasoning Challenge](https://www.kaggle.com/c/abstraction-and-reasoning-challenge).