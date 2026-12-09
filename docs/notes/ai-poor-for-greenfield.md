# AI is not reliable for novel scientific software (without experienced software engineers)

In a previous post I referenced the following (paraphrased) observation from Casey Muratori:  

> If you hand an LLM a complete working program, and ask it to rewrite
> the program in another well-known and well-defined programming language,
> you are giving the LLM the most complete spec you possibly could.
> From the perspective of the LLM, this is essentially trivial since
> it is largely a case of (advanced) find-and-replace between the
> syntax of the two languages. As such, it's much less impressive
> than one might initially suspect.

I didn't expand on this much on the original post, so I wanted to herein briefly:  
  
It's easy to be impressed by the ability of Claude and Co. to rewrite, for example, bwa-mem into Rust.
And it absolutely is impressive. My concern though is that a fairly obvious extrapolation would be that
LLMs are in general reliable for writing new scientific software. In my experience, this is absolutely not
the case. Scientific software is a small niche in the wider software world. It requires
specific considerations and does not form more than a tiny sliver of the datasets upon which coding LLMs
were trained. Given the task of implementing a high-performance algorithm for a scientific problem, I would
say that LLMs struggle even when the problem is well-specified. They tend to favour web-dev and enterprise oriented
solutions and concern themselves with trivial or entirely irrelevant problems. This can be mitigated by the supervision
of a good software engineer who is able to fully specify the design, the coding style, and continually nudge the AI to
code more appropriately. And that can be a productive combination. However without those skills, it is not reasonable
to expect the AI to come up with a well-expressed solution when given a prompt that ultimately amounts to "I need extract feature X from data structures like Y", and I think this gap is not being sufficiently highlighted.  
  
I'm increasingly hearing the sentiment expressed that AI enables any biologist to code the tools they need.
This is often said by those who have the preexisting skills embedded to make effective use of LLM assistance (like the great Heng Li for one - https://lh3.github.io/2026/04/17/the-ai-rewrite-dilemma).
I think greater consideration needs to be paid to the skillset of those likely to be encouraged to use AI for greenfield research software by these statements. Otherwise I'm going to keep seeing horrendously convoluted, encapsulation-focused implementations of what could otherwise be a clear procedural algorithm, which will cost us both in performance and in maintenance burden. The combined skillsets of good biologists and good software engineers are essential for good research - you can't just drop one and hope for the best.  

---

Written late 2026. If you're interested in discussing this post, please feel free to email me!
