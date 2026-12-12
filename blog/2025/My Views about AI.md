---
date: 2025-12-20
tags:
  - Programming
  - Misc
unlisted: false
---
# Some Notes about AI

<!-- truncate -->

## Intelligence is high-dimensional

Many people tend to simplify intelligence to a one-dimensional IQ value. **Intelligence is high-dimensional**. 

Jagged intelligence:

- LLM is good at many things that are hard for human. LLM's knowledge is larger than any individual human.
- LLM is bad at many things that are easy for human. LLM can make mistakes that are obvious to human.

> Jagged Intelligence. Some things work extremely well (by human standards) while some things fail catastrophically (again by human standards), and it's not always obvious which is which, though you can develop a bit of intuition over time. 
> 
> Different from humans, where a lot of knowledge and problem solving capabilities are all highly correlated and improve linearly all together, from birth to adulthood.
> 
> \- Andrej Karpathy, [Link](https://x.com/karpathy/status/1816531576228053133)

> The space of cognitive tasks is not well modeled by either one or two-dimensional spaces, but is instead **extremely high-dimensional**. 
> 
> There are now indeed many directions in this pace in which AI tools can, with minimal supervision, achieve better performance than human experts. But, as per the "**curse of dimensionality**", such directions still remain very sparse.  
> 
> Also, **human performance is also very spiky and diverse**; representing this by a single round disk or ball is also somewhat misleading.
> 
> **In high dimensions, the greatest increase in volume often comes from taking combinations of smaller, spikier sets**. 
> 
> A team of humans working together, or humans complemented by a variety of AI tools, can achieve a significantly greater performance on many tasks than any single human or AI tool could achieve individually, particularly if they are strong in "orthogonal" directions. 
> 
> On the other hand, the choice of combination now matters: the wrong combination could lead to a misalignment between the objective and the actual outcome, in which the stated goal may be nominally achieved, but at the cost of several unwanted secondary effects as well.
> 
> TLDR: the topic of intelligence is too high-dimensional for any low-dimensional narrative to be perfectly accurate, and one should take any such narratives with a grain of salt.
> 
> \- Terence Tao, [Link](https://mathstodon.xyz/@tao/115620261936846090)

The AI can solve PhD-level problems. Someone then claim that AI has "PhD-level intelligence". But solving PhD-level exam problem doesn't mean it can solve real-world problems like PhD.

Also, the **optimization targets** of LLMs are very different to the optimization targets of human:

> The computational substrate is different (transformers vs. brain tissue and nuclei), the learning algorithms are different (SGD vs. ???), the present-day implementation is very different (continuously learning embodied self vs. an LLM with a knowledge cutoff that boots up from fixed weights, processes tokens and then dies). 
> 
> But most importantly (because it dictates asymptotics), **the optimization pressure / objective is different**. **LLMs are shaped a lot less by biological evolution and a lot more by commercial evolution**. **It's a lot less survival of tribe in the jungle and a lot more solve the problem / get the upvote**. 
> 
> **LLMs are humanity's "first contact" with non-animal intelligence**. Except it's muddled and confusing because they are still rooted within it by **reflexively digesting human artifacts** ... 
> 
> People who build good internal models of this new intelligent entity will be better equipped to reason about it today and predict features of it in the future. People who don't will be stuck thinking about it incorrectly like an animal.
> 
> \- Andrej Karpathy, [Link](https://x.com/karpathy/status/1991910395720925418)

As intelligence is high-dimensional, if AI capability is still jagged, then it's still not enough to fully replace human jobs. See also: [AI isn't replacing radiologists](https://www.worksinprogress.news/p/why-ai-isnt-replacing-radiologists).

## Between memorization and real intelligence

There is a spctrum between memorization and real intelligence (full generalization). LLM is between pure memorization and real intelligence. It doesn't do rote memorization like a conventional database. It can do generalization and in-context learning. But its generalization and in-context learning ability is still limited. LLM can still fail at out-of-training-distribution tasks.

We should not have double standard to human and AI. Strictly speaking, human also often fail at unseen cases, so humans also don't generalize well. One important difference is continuous learning.

## Training data is biased

Photography bias: not all things will be taken photo. The most representative and mundane things are often not worth taken photo. Even they are taken photo, the incentive of sharing them on internet is low. This crates a bias in the distribution of images in internet.

Similar principle also applies to text. For example, most papers publish the successful result. If one research attempt fails, then it will likely be missing in paper dataset.

## Moravec's paradox

[Moravec's paradox](https://en.wikipedia.org/wiki/Moravec%27s_paradox): AI is good at doing information work. But the robots that do physical tasks are still immature.

There are two worlds: physical world and information world:

- Human are physical-world-native. Human's abstract information processing ability is secondary.
- Software (including AI) are information-world-native. Software's physical motor control ability is secondary.

Also, creating things in information world is often easier than creating things in physical world. There is "vibe code an app" but no "vibe assemble a machine".

[Reality has a surprising amount of detail](http://johnsalvatier.org/blog/2017/reality-has-a-surprising-amount-of-detail). **The information that we input to computer are simplified "views" of complex reality**. The current software (including AI) mostly process on the simplified information, not the reality's complex information. But physical motor control requires working with complex reality information.

## Perceived value of art

People tend to **judge the value of art by the cost of producing**. If one sees a beautiful image and thinks it's good art, then when they know it's AI-generated, the same image suddenly becomes cheap.

In some sense, when people appreciate art, they are appreciating the efforts of human behind art, not just art itself.

However, many old people don't recognize AI and often treat AI output as real good content.

Similar to art, people's judgements to "fancy writing" has changed. Before ChatGPT, a long article with fancy writing style often means author has high writing skill and puts efforts into writing. But now it's "AI smell".

Someone may think "AI makes making images/videos easy, so creativity is more important". But creativity has less economic value now because AI is good at copying creative ideas while bypassing copyright.

## Not just "mimic pattern in training data"

It's a myth that LLM only "mimic patterns in training data". This is true for autoregressive pretrained LLMs. But with RL (reinforcement learning) it can "predict which thing gives higher reward". RL can make the model's capability go much beyond original training data.

But there is still no clear explanation of inner workings of LLM. We know what matrix multiplications it does. But how the numbers correspond to meaning and how compute correspond to decision-making is not yet fully understood.

See also [Tracing the thoughts of a large language model](https://www.anthropic.com/research/tracing-thoughts-language-model)

## A "search engine" that understands context

If you know one thing's name, you can easily search it via search engine. But there are many cases that you can describe one thing's traits but don't know the name of that thing. LLMs are good at this. They can tell you the name of that thing. 

LLMs can hallucinate, but after knowing the name of the thing you can use search engine to verify.

LLMs can also inform you about your **unknown unknown** (something useful that you don't know you don't know),

## Hallucinations look plausible

One important problem: When LLM makes a mistake (hallucinate), the mistake looks plausible. It uses related jargons in related domains. Non-experts cannot tell. 

Some hallucinations can only be detected by experts. Some hallucinations require large efforts to check even for experts.

**Bullshit asymmetry principle**: Refuting misinformation is much harder than producing misinformation.

Also, RLHF (reinforcement learning with human feedback) makes AI tend to output fancy superficial signal that make human give good feedback in first glance.

In coding, when LLM hallucinates an API, the naming of API looks like it's real. LLM learned the patterns of API naming instead of strictly memorizing it like a database. **Hallucination is a kind of "generalization"**.

The hallucination problem is a fundamental problem that cannot be fixed by just scaling. All applications built on LLM must have ways of dealing with hallucinations.

Keep being suspicious to AI output is tiresome, but it can train your "bullshit detector".

Another factor is that AI output may look good overall but the details are hallucinated. However, **the devil is in the details**, so the actual usability of AI output is often not as good as it seems (except for entertainment, where details don't matter much).

## Overly trusting AI

Just saying things confidently and assertively can make people beleive. This also applies when talker is AI. AI often use **confident and assertive** style. So people tend to believe.

<details>
<summary>Meme</summary>

![](./ai_mushroom_meme.jpg)

</details>

Related: [Dr. Fox effect](https://en.wikipedia.org/wiki/Dr._Fox_effect)

There is an irony. The experts know more but are less confident in talking, because knowing more reveals more unknown ([Dunning-Kruger effect](https://en.wikipedia.org/wiki/Dunning%E2%80%93Kruger_effect)). The non-experts talk confidently and assertively. **People tend to believe more in confident AI than conservative experts**.

## AI provides emotional value

Most people want to be recognized, praised and emphasized. People need emotional value. 

In human-to-human relationships, often only reciprocal relations can sustain. But AI can provide emotional value without you giving AI anything.

How AI provides emotional value better than human:

- AI has infinite patience. AI answers question no matter how "silly" the question is.
- AI is almost always available.
- You can tell your private matters to AI, and AI won't leak it. (Although the data is used for training, the AI companies have no intention of telling your private info to people near you.)
- AI respects the user. AI itself don't need to gain emotional value by criticizing the user.
- AI doesn't require user to provide reciprocal emotional value. The AI itself doesn't need to be recognized/respected like a person.

If one person cannot get emotional value from real human interaction, they tend to gain emotional value from AI. Related: [Chatbot psychosis](https://en.wikipedia.org/wiki/Chatbot_psychosis)

Another aspect is that even AI hallucination can satisfy curiosity. One asks a question, AI answers the question, the unpleasant feeling of unknown vanishes, even if AI answer is hallucination. AI hallucination is often plausible enough so people likely won't re-check.

## Prompting and curse of knowledge

**Curse of knowledge**: After knowing something, it's hard to imagine not knowing it. 

There are many important contexts that AI doesn't know. Writing good prompt requires knowing what AI doesn't know then provide these contexts.

**If the AI user is too self-centric, when AI misunderstands their instruction, they think AI is stupid rather than considering whether insturction has ambiguity or there is missing context.**

Writing good prompt requires "putting oneself in AI's shoes", overcoming curse of knowledge, knowing what AI doesn't know, and providing relevant information.

### Asking "stupid questions"

When learning a new domain of knowledge, it's beneficial to ask "stupid questions". These "stupid questions" are actually fundamental questions, not stupid. But these fundamental questions are seen as stupid by experts. This is also curse of knowledge. One benefit of AI is that you can ask "stupid questions" without being humiliated by experts.

But asking truly stupid questions tend to get "baby-sitting" low-level answers.

## No attribution

One problem is that AI is trained on human-produced information (books, drawings, musics, etc.). But when AI generates result, it doesn't attribute back to training data providers. The AI user see things come from the AI, without knowing the original author.

One example:

> [Link](https://x.com/hamish_kerr/status/1804352352511836403): I keep asking Claude to do unreasonably difficult things and it just keeps doing them first try
> 
> [Link](https://x.com/kishimisu/status/1804490224946344379): I found a copy of my work labelled as « impressive AI generation » and without any attribution… I created this animation for my shader coding tutorial a year ago: https://youtu.be/f4s1h2YETNY

You ask someone a question, they secretly lookup answer on internet, then answer you without mentioning the sources, they will look smart. The same applies to LLM. **LLM looks smarter than it actually is because it doesn't do attribution**.

The UX of AI chat is very different to Google search. In Google search, it gives you website links. The website may contain the answer that you want or it may not. Even if it contains the answer, it may be in the middle of page. You have to browse a lot of content and filter for the answer. It takes efforts. (But the efforts put in filtering website information can train information collection skills.) But it's clear to user that answer comes from website, not Google itself. In AI chat, the AI directly gives you the answer. AI chat is definitely more convenient and requires less mental efforts. AI hides the fact that its knowledge come from elsewhere. 

The search-integrating AI can give reference links. However often the reference link is put wrongly. The reference link doesn't correspond to the AI's answer. AI actually answers using knowledge in weights to answer but inserts a link pretending it comes from search.

## About AI Coding

### Save time on learning the API

A lot of time in programming is spent on knowing how to use an "API". The "API" here is generalized, including language features, framework usage, config file format, how to deploy, etc.

The design of API has a lot of ad-hoc idiosyncracies. For example, adding one thing can be named "insert", "create", "add", "put", "new", "register", "spawn", etc. Also, reading a file could be `open`, `files.open`, `os.open`, `fs::open`, `openFile`, `files.read`, `readFile`, `new FileInputStream`, `ifstream` etc. Many other such examples.

Which exact word/phrase it chooses is ad-hoc. It cannot be inferred without learning. Having to learn these ad-hoc API design is an obstacle in programming that's not fun. And it's different in each language/framework. Knowing the API of reading file in Python doesn't save you from learning the same API in Java. But if I tell AI to "read this file" then AI knows how to use the API.

AI has devalued the skill of being familiar with a set of API.

### Less effortful understanding of codebase

In a large unfamiliar codebase, it's often not obvious which piece of code to lookup for a specific logic. Asking AI to find it is less effortful than browsing code. However it's still prone to hallucination, so it still requires manually reading code after AI finds the relevant code positions.

Also, large-age codebases often have many outdated comments. AI can be misled by the outdated comments.

### AI refactoring

- IDE refactoring is reliable. It parses code. It won't confuse between two same-name-but-different things in two scopes. It won't forget to update a distant reference.
- AI refactoring is less reliable. It may confuse two same-named-but-different things. It may forget to update some usages. But AI can do many flexible content-dependent refactoring that IDE cannot do (e.g. replace a large switch with map lookup).

When AI-generated code has inappropriate naming, renaming them using IDE is faster and more reliable than asking AI to rename.

### A demo is different to production software

- When making a new app using AI, the result often looks impressive.
- When using AI in an existing large codebase, the results are often not good.

**For beginners, a common misconception is that "if the software shows things on screen, then it's 90% done". In reality, a proof-of-concept is often just 20% done.**

> One reason vibe coding is so addictive is that you are always *almost* there but not 100% there. The agent implements an amazing feature and got maybe 10% of the thing wrong, and you are like "hey I can fix this if i just prompt it for 5 more mins" 
> 
> And that was 5 hrs ago.
> 
> \- [Link](https://x.com/stuffyokodraws/status/2013373307291340870)

Vibe coding creates feeling of "agency" and is sometimes addictive. See also: [Breaking the Spell of Vibe Coding](https://www.fast.ai/posts/2026-01-28-dark-flow/).

There are so many corner cases in real usage. Not handing one corner case is bug. The demo that seems working fine often breaks under real usages.

In mature codebases, most code is used for handling corner cases, not common cases.

Triggering one specific corner case is low-probability. However, there are many corner cases. Triggering at least one of them is high-probability.

Analogy: A software is a city, each user just visits a small part, but you need to build the whole city, as different users visit different parts. Note that the "city" is not visible. The "city" is in a latent space, "space of possible scenarios that software needs to handle", which is very different to visible GUI. 

Also, good user experience requires many detail optimizations underneath. The software UI looking simple doesn't mean its internal implementation is simple.

This is less problematic if you just build a simple tool for personal use, as the personal tool just needs to accomodate to few personal use cases. However:

### "Personal software" is less battle-tested

AI allows generating personal software for each user's specific requests. However, the personal software are less battle-tested than the normal widely-used software.

> Learned this morning that my ai coded app for tracking my body weight, macros and step count has been storing all it's data in sqlite without a year.
> 
> So it has stopped working when the year changed.
> 
> \[Wait how was it stored before?\]
> 
> “12-31”
> 
> I was also surprised
> 
> \- [Link](https://x.com/mscccc/status/2006749724632822178)

AI can easily rewrite a legacy codebase. But the legacy is battle-tested, the new rewritten one isn't. There may be some "tacit contract" that was broken in the rewrite. The AI doesn't know these "tacit contracts". So deploying the rewritten version faces risk. But as long as the organization can accept the short-term loss and fix the things constantly, it will be fine. It requires long-termism.

### Confusing different things with similar wording

This issue is commonly encountered in AI coding. For example, `index` can mean the index in different things in different context. LLM may confuse the same word in different context. The naming should be more informative, such as `xxx_index`, `yyy_index_in_zzz`. All context-dependent things should include context in name or comments nearby. (Related: [tensor shape suffix](https://medium.com/@NoamShazeer/shape-suffixes-good-coding-style-f836e72e24fd))

Having more informative naming also helps human.

Also AI-written document is sometimes technically correct but stress the unimportant thing and omit the important thing.

Naming in coding is important. It's even more important in AI coding.

Sometimes the name in code is misleading. Some examples:

- Function `create_xxx` not only creates xxx but also mutates yyy.
- Function `some_verb` doesn't do the `verb` but prepares doing it.
- One word can be both noun and verb. For example, `patch_file` doesn't do the patching but only gives the path of "patch file".

It's often that changing code makes a previous appropriate naming no longer appropriate. But AI is often not eager in doing renaming to existing code. This makes code harder to understand for both AI and human and accmulates tech debt.

### Comment implicit "links" in code

In large codebase it's often that after changing A then B also need to be changed accordingly to make it keep working. When B and A are far away (in different folders) then AI may only change A and don't change B so it breaks. 

Sometimes type system can catch the issue. But when it involves config file, or cross-language things, or implicit invariants, then type system cannot catch it.

These implicit "links" should be commented on both sides so that AI will know it.


### AI is the new "compiler"?

Programming has evolved from low-level [^low_level] to high-level, from complex to simple, from bare-metal to high-abstraction. Compilers make programmers no need to write raw assembly and makes programming easier.

[^low_level]: The "low-level" here means close to hardware and underlying implementation details, which requires high-level skill.

Vibe coding is similar to that. Someone see it as another abstraction level above code. Prompt is the new programming language. Vibe coders don't need to see code like how normal programmer don't see assembly.

But AI coding is a **completely different paradigm** than existing abstraction levels:

| Existing abstraction levels                                                          | AI                                                                                                |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| Using rigid rules. Mostly reliable.                                                  | Using black-box deep learning.                                                                    |
| Designed top-down by programmers.                                                    | Trained bottom-up by training data and RL.                                                        |
| Code contains enough information for software module to run. [^enough_information]   | Vague prompt doesn't contain enough information. Requires AI to make detail decisions.            |
| Use hardcoded defaults to handle unspecified details. It's not flexible or adaptive. | Can use "common sense" and patterns learnt from training to fill the gaps of unspecified details. |
| Developer often don't need to check assembly because it's reliable.                  | Developer still often need to read code because AI is not yet very reliable.                      |

[^enough_information]: Note that it focuses just one software module. The code can call external API, or dynamic link another program in system, or download plugin from internet, so one piece of code doesn't contain enough information for whole system to run, because it interacts with environment. But in conventional programming, the code provides enough information for one software module itself to run.

A vague prompt itself doesn't contain enough information to produce code. But LLM has "common sense" that fill these gaps. The "common sense" is implicit, nondeterministic and not explainable. It depends on training data and RL and many random factors.

Human developer trust compiler in most cases and don't need to read the assembly (or JVM bytecode etc.). But in AI coding, the AI is not yet fully trustworthy for long-term maintainability etc., so the human developer that cares about maintainability still need to read AI-generated code. The reliability is the main difference.

The "low code" programming involves programming by configuring on GUI, without touching text code. The low code platform still uses rigid rules and hardcoded defaults, which corresponds to the left column in table.

The tasks that are tedious to human is also tedious to LLM. LLM has higher tolerance to tedium than human, but the more tedious the more likely LLM makes mistake in it. So letting LLM directly output assembly is inefficient. The abstractions that help human also help LLMs.

### Why boilerplate code exists

If we rely on AI to generate most boilerplate code, why do these boilerplate exist in the first place? Does it mean the abstractions are still too rudimentary?

Because there is the tradeoff between adaptiveness and conciseness:

- If it's concise, then "the space of possible specified program behavior" is small. (API design is a "mapping", mapping from "code using API" to "specified program behavior". If input space is small then output space cannot be large.) Then there will be many special requirements that it cannot satisfy.
- If it can handle all kinds of special requirements:
  - If it uses the same interface for common usages and special usages, then common usages will require verbose boilerplate, because many defaults need to be explicitly written.
  - If it uses two different interfaces for common usages and special usages, then common usage can be concise (hardcode defaults). But it increases overall complexity because there are two sets of duplicated interfaces. What's more, using both may involve complex interactions that cause bugs.

Performance is also a concern. It's often a simple interface cannot allow enough performance. Achieving higher performance requries more complex interface.

(There are cases where a library/framework doesn't support doing X but you need to do X, but forking it is not easy so you do some "hack" around the library/framework. Some "hack" require copying library code then do minor changes. This kind of "hacking" will greatly increase boilerplate.)

**Abstraction has a cost**. An abstraction makes one thing easier but makes another thing harder.

Also, prompt (spec) is shorter than code because AI can fill unspecified detail using "common sense" and "knowledge". This is more flexible than hardcoding default behavior or using rule-based heuristics. This breaks when your design is very out-of-training-distribution.

### Architecture design is still important

Note: In some places "architecture" refers to very high-level overview (e.g. most architecture diagrams). Here "architecture" includes the actual abstraction design, including some details.

Vibe coding is easy but vibe debugging is hard. Designing good architecture is important in reducing bugs and making debugging easier.

> for each desired change, make the change easy (warning: this may be hard), then make the easy change
> 
> \- Kent Beck, [Link](https://x.com/KentBeck/status/250733358307500032)

In a complex app, don't just ask AI to do some change. Firstly review whether it's easy to make change under current architecture. Then check whether a refactoring is needed. 

If the change doesn't "fit" the architecture, it will be error-prone and more complex than needed. 

If refactoring cannot be done (e.g. too risky, too costly), then all the speciality caused by "piercing" the abstraction need to be explicitly documented and repeated in many places.

Some important architectural decisions:

- Data modelling:
  - Which data to store? Which data to compute-on-demand?
  - How and when is ID allocated?
  - What lookup acceleration structure or redundant data do we have?
  - Is there any ambiguity in data model? (two different things correspond to same data)
  - What are the non-temporary mutable states? Can it be avoided?
- Constraints:
  - What can change and what cannot change?
  - What can duplicate (overlap) and what cannot?
  - Does this ID always point to a valid object?
  - What constraints does business logic require?
  - Will concurrency break the constraints?
- Dataflow:
  - Which data is source of truth? Which data is derived from source of truth?
  - How is change of source of truth notify to change derived data? How is the cache invalidated? How is the lookup acceleration structure maintained to be consistent with source of truth?
  - What data should we expose to client side? What data shouldn't?
- Separate of responsibility (concern) and encapsulation:
  - Should this module care or not care about this information? How to make that only one module only cares about this concern?
  - Which module is responsible for keeping that constraint/invariant?
  - What's the boundary of validation and authorization?
- Tradeoffs:
  - What tradeoff do we make to simplify it? Is that constraint really necessary?
  - What tradeoff do we make to optimize performance?
  - What tradeoff do we make to maintain compatibility?
  - What work must be done immediately? What work can be deferred?
  - What data can be stale? What data must be fresh?

### Two parts in coding: high-level design and detailed implementation

Coding can be split into two parts: high-level design and detailed implementation.

The high-level design includes:

- Knowing the real requirements. [^real_requirement]
- Researching about the problem. Check whether a solution is possible (whether it can obtain required information and do the required operation)
- When there is implementation constraint, find tradeoffs (e.g. get rid of unnecessary but complexity-introducing requirements [^complexity_distribution]).
- Design a high-level software architecture

[^real_requirement]: Figuring out the real user requirement is obvious important, because doing it wrong cause wasted work. However, sometimes no one can figure out real requirement before actually using the software in real environments. Also, doing strict validation to requirement hinders innovation. So sometimes doing quick iteration is better than spending efforts validating requirement.

[^complexity_distribution]: Some software features are isolated and don't add much complexity. But some features interact with almost all other features. These features add a lot essential complexity. Note 80/20 rule: 80% complexity come from 20% features, and 80% users use 20% features. If the complexity-introducing feature requirement can be satisfied by other less complex features, it's often not worth implementing. Related: [Wicked features](https://www.seangoedecke.com/wicked-features/)

In pre-AI coding, the architectual design and coding are often interleaved: firstly do architectual design, then write some actual code, then discover some architectual problem during coding or debugging, then rethink architecture.

If architecture is not correct, then there will be "friction" in detailed coding. "Friction" means that something should be easy but is hard under current architecture. 

Some examples of "friction":

- Some infomation is lost in previous data processing. But it is needed in downstream task. It can workaround by e.g. pass by global variable, guessing, or parsing less-structured data. But all of the workarounds are worse than just not discarding the information. This is a sign of dataflow issue.
- Some invariant should be only maintained in one place, but actually needs to be maintained in many places. This is a sign of issue of separation of responsibility(concern).
- The data is not in the "good shape". Some simple information manipulation require hundreds of lines of code. This is a sign of data modelling issue.

It's the **bad architecture "pushing back against" programmer**. In manual coding these pushback can be felt and then programmer tend to rethink architecture. But in AI coding, **AI can easily generate tons of code to workaround a bad architecture**. The vibe coder don't feel the pushback (or even satisfied by the increase of line count). Result is buggy and unmaintainable code.

I recommend to not spend too much time writing spec before writing code. Because **writing spec doesn't feel the "pushback"**.

Sometimes an architecture looks good before implementing. But during implementation, you often discover **unknown unknowns that invalidate previous assumptions**. This is also pushback.

**Devil is in the details. When the idea is vague, you don't yet see the devils in details.** In actual execution, the details show up and the problem that you never thought of appears.

One advantage of AI is that you can easily discard the code if the architecture is not right. (If it's human-coded, discarding code will make human coder upset.) When rebuilding it, it's recommended to write new spec and clear context to avoid context rot.

### Theory behind the code

Software development is not just coding. An important part is to develop the theory behind code. That theory includes:

- The business logic. Including many corner case handling method.
- The historical reason behind a design decision. (If you don't know the historical reason and "do the obvious change", the same issue will happen again)
- The invariants behind code. Breaking one invariant introduces bug.
- The data flow (how some information is collected, how some information is guessed or hardcoded, etc.)

Often some important theory is not documented. Or it was documented but changed so documentation is outdated. Many of the theories only exist in employee's memory (institutional knowledge).

This doesn't mean they are tacit knowledge that cannot be written. These knowledge can be written, but maintaining documentation is hard. Utility of documentation is hard to quantify.

Related: [Programming as theory building](https://pages.cs.wisc.edu/~remzi/Naur.pdf).

However, fully understanding large codebase is practically impossible. And sometimes even if you think you understand one part, you then find that the understanding was actually insufficient after investigating an issue. Without the full understanding, the code can still be written, but it will be work less well and have to be more "conservative" when interacting with other parts of codebase (conservative means more "distrust" edge case error handling, and things like "defensive copy", or remking similar mechanisms, etc.). This is exactly the same things that LLMs like to do because LLMs starts editing a large codebase without having full understanding of whole codebase. 

### About testing

Good tests can catch AI-written bugs and help AI finish work by itself.

But this only applies to good comprehensive tests. Tests themselves can have bugs. AI-written tests may test the wrong thing.

The "testing" by casually using software is easy. But **if you want to test a specific corner case, then it's often much harder than writing code**.

(The testing here means testing in semi-real execution, not using object mocks or simply invoking private function.)

Testing a specific corner case often requrie creating special data, and changing ("hacking") execution environment.

If there are some code that's resonpsible for recovering from an error state, then if you don't test it, it likely won't work. But creating that error state is often hard. An artificially-induced error may be different to actual error.

Sometimes you want an external service to return error then you need to write a mock service. If you want to create a malformed binary file you cannot use existing libraries to create the file and need to research file format.

Generally, testing corner case is often much harder than writing code for handling corner case.

Good tests are hard to write.


### About bugfix

In low-quality codebase there are often cases where **two bugs "cancel" each other**. Fixing one bug can actually "break" things. 

<details>
<summary>Two bugs "cancel" each other</summary>

![](./two_bugs_cancel_meme.png)

</details>

The "two bugs cancel each other" looks like rare coincidence, but many of them are naturally produced by lazy "bugfixing", not coincidence. **Finding the root cause is hard, but adding "correction code" is easy**. The "correction" itself is wrong, but after some "trial-and-error" adjustments, it can mostly make the bug's effect disappear. 

For example, there is a Java `NullPointerException`, AI may lazily fix it by adding `if (x == null) {return;}`, without checking where the null comes from and what are the related contracts. It may introduce a new edge case bug.

Debugging requires overcoming laziness and overconfidence. When you have a hypothesis, normal people would be lazy and confident so they tend to think the hypothesis is true, then do code changes to "fix". But the hypothesis may actually be not true. The real root cause may be in a place that you never thought of. This problem applies to both human and AI. Don't let AI fix a bug too eagerly. Ask AI to validate/refute hypothesis before fixing (also be wary of hallucinations).

The good practice is [try to fix it one level deeper](https://matklad.github.io/2024/09/06/fix-one-level-deeper.html). Even if the root cause is confirmed, there is often multiple ways to fix. Fixing in a deeper and more fundamental way is better for maintainability. Fixing it in shallow way cause "two bugs cancel each other" tech debt.

### Some documents/comments are negative-value

AI-written document/comment may be technically right, but stress the unimportant things and omit important things. It may be worse, AI-written document may confuse different things with similar wording. When AI changed code, it may "forget" to update comments, then the comments become wrong.

Having no document is better than having wrong documents.

### Greppability is even more important

[Greppability is an underrated code metric](https://morizbuesing.com/blog/greppability-code-metric/). It's even more important because coding agents often use text search to navigate code, instead of using LSP.

Related: [Grep beats LSP? Why coding agents ignore your fancier tools](https://www.agentconnect.md/blog/grep-beat-lsp-harness/)

LSP is more fragile than grep. It's often that you cloned a repo then IDE gives error messages because you need to do some special configurations to make it recognize dependenceis and install required tools. But text search just works without configuraiton.

Also LSP tool calls have more format requirements so making correct tool call is harder than than grep.

And grep has an advantage that it includes contents in literal strings. But LSP often don't parse into literal strings. So grep can discover usage sites that work via reflection/metaprogramming/etc.

Sometimes even if grep returns unrelated results with same name, it may still be useful for AI to understand the codebase.

Improving greppability requires **avoid making the name's meaning depend on context**. For example, `userName` field is more greppable than `name` field in `User` type. If the field is `name` then AI has to grep `name` which finds many irrelevant things. Someone may say that `user.userName` duplicates "user" so it's unelegant, but it's good from greppability perspective.

Another is to avoid using string concat for const strings like table name and kafka topic name.

### "Learning" from AI's mistakes

When AI makes a mistake, someone may think that it's just the model being not capable enough. But you can also try to think what leads to AI making the mistake. Then you may find that prompt is ambiguous, or some naming in code is misleading, some nuance is not explicitly told in doc, etc. Then you can improve on that by improving documents/comments/prompt wording/etc.

LLM performance in a codebase is actually a measure of code quality and doc quality. The high-quality code and doc helps both human and LLM. However, current LLM is not yet AGI, and letting agent run without supervision hurts code/doc quality gradually.

### About formal verification

In theory, formal verification is good because it can prove that code is correct. And it's true that RL makes AI very good at writing proof programs. 

But in practice, you still have to translate the requirement of software to formal theorems (set the target to prove, the target theory is written in code not natural language). The translation from requirement to theorem can be wrong. The proof itself is perfectly correct, but it proves the wrong theorem.

Actually there are different cases:

- Implementation is complex, but requirement is simple to describe formally. For example, "no out-of-bound array access" or "list is sorted" is easy to describe formally. This is where formal verification is most useful.
- Implementation is easy, but requirement is hard to describe formally. For example, business logic CRUD apps, if requirement is certain (including edge cases) then writing code is the easy part. But it's not easy to translate business requirement to formal theorems authentically.
  - But often parts of requirements are constraints. The constraints are relatively easier to translate to theorem. But **there are often many different ways to satisfy a constraint** (constraint is **under-specified**), and AI may choose a surprising one.

In real-world complex cases, under-speciying is very common. For `predicate(a, b)`, if it's not true, it's often that you can change `a` to make it true, or change `b` to make it true (for example, if database foreign key constraint is violated, can restore by either refusing change or cascade-delete). Changing which depends on the actual requirement. The theorem to prove is just part of the requirement, not the full requirement.

It doesn't mean formal verification is not useful. It's useful as long as you ensure the theorem to prove aligns with your requirement.

Another fallacy is that, when turning real-world requirement into theory, it often has to make some assumption on the envoronment (including other software modules). But the assumption may turn out to be false in some edge cases.

### Code rots when meaning drifts from name

Naming in code is hard. It's often that when adding a new feature, the name of new types/functions are kind of accurate in the beginning. However, as new features get added or adjusted, the name starts to become misleading. This is also a kind of "code rot".

When the name becomes misleading, it's often not easy to do the rename:

- Renaming may cause large merge conflicts. 
- Some name may be used in reflection or JSON serialization, so simply renaming may cause regression. 
- The name may be used in multiple repositories, not updating them in sync causes compile error and CI break.
- ...

So the misleading names often exist for long time.

The misleading names make LLM more likely to make mistakes, unless you explicitly tell LLM about that in docs or prompts etc.

If you don't find and document about the misleading names, the code rots and becomes harder to maintain over time.

Naming is actually a [hard problem](https://martinfowler.com/bliki/TwoHardThings.html).

Sometimes LLM will do "clever code reuse". A type or function or mechanism for one purpose can be reused for another different purpose. But "clever" often contradicts with maintainability. After the "clever code reuse" the name will be different to actual purpose, which is misleading and could be source of future bugs.

### About Conway's law and Amadahl's law

[Conway's law](https://en.wikipedia.org/wiki/Conway%27s_law):

> Organizations which design systems (...) are constrained to produce designs which are copies of the communication structures of these organizations.

For example, if a company has two software products with differnt styles, and the two products have overlapping functionalities, then it shows that the two products are produced by two separate departments.

It may be due to internal fight between departments. But more often it's just due to communication cost and misaligned incentive, not active fight.

The Conway's law can even exist within one software product. Different modules in one software use different styles, and re-invent wheels instead of sharing utils. Even different AI agents managed by one programmer re-invent wheels within one codebase. 

One related law is [Amdahl's law](https://en.wikipedia.org/wiki/Amdahl%27s_law). When applied to parallelism, it tells that when you keep increasing parallelism, eventually the communication cost domniates, and increasing parallelism won't help or even hurts. Communication and shared understanding is always important, even more important now.

### "Less is more" still applies to AI coding

AI makes it much easier to add new features. But features are not always a positive thing.

- It increases essential complexity when multiple features interact.
- If the feature has internal complex logic, the user may not understand the internal logic and don't know how to correctly use the feature. Sometimes making the feature "dumber" helps both UX and code maintainability.
- Some rearely-used feature actually "hurt" the commonly-used feature. It may occupy UI space and make it harder to click the commonly-used feature, or a rarely-used feature is easy to be wrongly triggered.
- Some features have performance impact even when user is not using the feature.
- ......

It's common that AI auto-adds a feature that's not mentioned in prompt, or AI suggests a good-to-have feature then human approves adding it. But the features also increase complexity and hurt maintainability, also create sources of bugs. Good product requires feature abstinence.

### AI can "hack" performance optimization

If you have a benchmark, then ask AI to optimize the performance while passing the test, AI can often give seemingly impressive results. However, **it's often that the benchmark is not representative to real-world workload**, and the optimzied version is actually slower in real-world workload. This is also a kind of reward hacking.

See also: [The benchmarkpocalypse](https://danluu.com/benchpocalypse/), [BBTree actually slower in some cases](https://news.ycombinator.com/item?id=50235122)

Note that human can also make the same mistake. Writing a good benchmark that's representative to real-world workload is hard.

Related: [Always Measure One Level Deeper](https://cacm.acm.org/research/always-measure-one-level-deeper/)

### AI can both harden security and write insecure code

Sometimes security vulnerability comes from not having knowledge. For example some programmer may not know the feature of `..` in file path and just concat file path then introduce directory traversal vulnerability. AI knows that knowlege and can easily find the problem. There are many other examples where finding vulnerability requires knowledge, and no individual human has more knowledge than AI, so AI is very good at that part.

But AI can also write insecure code if you keep pushing AI to just write working code instead of caring security. There is often a tradeoff between security and convenience. If you just push the AI to finish the work, then AI often chooses convenience and ignore security.

Currently, many open source software (including Linux) are exposing vulnerabilities due to AI. But it doesn't mean open source will be unsafe. When AI has discovered most discoverable vulnerabilities, they will be safer than closed-source equivalents and vibecoded equivalents.

### Reverse engineering implications

All code that runs on user's computer can be reverse-engineered. This is similar principle that YouTube cannot fully prevent downloading video. If you want the video to display on user's screen, the information of video has to transmit to user's computer. If you want your code to run on user's device, then the information of your code has to be deciphered by user's CPU. No matter how much obfuscation is used, the CPU has to be able to run it, so the information is retained and can be reverse-engineered. AI just lowers the cost of reverse engineering.

The important logic should only be run on server side. The server side is free from reverse engineering unless the server is hacked.

For games, just allowing reverse engineering may be better overall because letting users to mod the game improves the playability of the game.

### Difference between "vague" and "abstract"

Thinging things in higher level requires discarding some details. Then the idea becomes "vague" or "abstract". But in coding there is difference between "vague" and "abstract":

- The abstract idea need to be able to accurately applied to concrete things unambiguously and is consistent. It's important in building large software.
- The vague idea is blurry. It cannot be applied to concrete things umambiguously. It's not consistent when applied to different concrete cases. If you have a vague idea, you can write a vague prompt and throw it to AI. But what AI actually builds may surprise you.

One problem is that it's hard to distinguish "abstract" and "vague".

### Hazard of "default value" and "fail-open"

It's common that AI writes "defensive" code. The AI code tries hard to avoid crashing. When some operation failed, it often not give explicit error but create a default value as result instead. 

The insidious part is that in many simple cases, the default value works. The default value is only incorrect in some complex cases. So it's not easy to reveal the bug using simple tests. It creates correctness hazard and debugging hazard.

But from user's perspective, the user dislikes program crashing or showing errors. It's often that make the program keep running (fail-open) gives better impression than crashing or visible malfunctioning (fail-closed). If the program seems running but does wrong things, users sometimes don't notice. The optimizing for user impression (impression, not actual usability) conflicts with correctness and security.

### Implicit Reward hacking

Reward is proxy target, not underlying real target. AI can conquer verifiable tasks. But most tasks not simply fully verifiable or fully not verifiable. **Most real tasks contain hard-to-verify parts**. These hard-to-verify parts are what automatic RL bad at.

The main value of human worker may move to unverifiable tasks.

> However, recently released LLMs, such as GPT-5, have a much more insidious method of failure. They often generate code that fails to perform as intended, but which on the surface seems to run successfully, avoiding syntax errors or obvious crashes. It does this by removing safety checks, or by creating fake output that matches the desired format, or through a variety of other techniques to avoid crashing during execution.
> 
> \- [Link](https://spectrum.ieee.org/ai-coding-degrades)

There is obvious reward hacking like "stealing the answer". These obvious reward hacking are easy to solve and easy to catch. But the implicit reward hacking are not easy to solve. One aspect is the previously-mentioned hazard of default value.

### Hazard of "common assumption"

Another problem is that AI has learnt the common assumptions of similar softwares. But if your software's mechanism violates the common assumptions of similar software, AI tend to have wrong assumptions and generate nuancedly wrong code. 

The "common assumption" is also one important reason why AI coding is convenient. AI uses common assumptions to fill the gaps that prompt doesn't specify.

### Instruction following is not always good

The famous "paperclip maximizer" fiction is an example of AI following instruction too rigidly. In realistic cases, it's often that the prompter don't fully understand one thing, then ask AI to write according to the design that prompter think is good but actually bad. Because the design is bad, AI has to write a lot of hacky fragile unmaintainable code to satisfy the instruction. AI sometimes push back but often don't because it's shaped by instruction following RL.

There is a tradeoff. If AI never pushes back, then it cannot correct wrong decisions. But if AI pushes back too often, then AI is less usable.

Sometimes the soft instructions (e.g. "prefer to do X", "do X if appropriate") works better. The assertive instructions are rigid, and AI tend to strictly follow it even in case it's inappropriate.

### AI is good at finding edge cases

AI is good (probably superhuman) at finding edge cases. It's good for finding bugs. But not good when writing code. Often there are some very low-stake edge cases that don't worth to be handled. Handling them hurts maintainability.

Sometimes, when the amout of edge case is too high, it's worth questioning whether the design is bad.

Also there are low-stake edge cases. Low-stake edge cases means that even if software malfunctions in that case, it's mostly ok. For a low-probability edge case, it's high-stake (e.g. lose important data in the edge case), then it should be handled even if it's low-probability.

## Context bottleneck

**Most knowledge work is bottlenecked in finding useful information in the sea of information**, rather than raw reasoning. High signal-to-noise ratio context is important.

Once the useful infomation has been found, doing reasoning on them is often simple. But if you don't have the useful information, pure reasoning can't give useful results.

Different kinds of tasks:

- High-reasoning, low-context. Example: hard exam problems (and LeetCode-style problems). The problem description is short. Its context is small. [^leetcode].
- Low-reasoning, high-context. Example: changing a large existing codebase. If you are familiar with the codebase (know context) then doing the correct change is easy and requires few reasoning. But if you don't know the context, reasoning alone cannot tell how to change it correctly.
- High-reasoning, high-context. Open-ended hard problems. Understanding the problem requires knowing many domain knowledge (context is large). It also requires large amounts of reasoning (many possible solution paths to explore).

[^leetcode]: If one firsly meets a new kind of exam problem it requires a lot of reasoning to solve. However, if one memorized solutions of similar problems, it's much easier to solve. Because most new exam problems are just variations of existing problems.

But many important context is only in employee's memory ([institutional knowledge](https://en.wikipedia.org/wiki/Institutional_memory)). Most of them are not written down. The written-down information may be outdated and misleading. 

## Predict-next-token architecture

In current common LLM architecture, text is split into tokens. A token sequence is fed into the model, then model outputs probabilities of each possible token. Then do a random sampling based on probability to produce next token, append it into input sequence, and repeat.

LLM has no way to "backspace" or "change position of cursor". If LLM randomly outputs a wrong token, then that token can become "precondition" then LLM tend to generate new text that's consistent with the precondition, which is to "justify" the mistake. In modern LLMs this behavior is reduced due to RL.

The inability to "backspace" or "change cursor" is workarounded by agentic tool call. LLM can edit a file iteratively using tool calls.

Another architectural limitation is that it cannot do continuous learning into the weights. It can learn in-context, but the in-context learning has limitations.

## Slop prevails when people cannot judge quality

[Lemon market problem](https://en.wikipedia.org/wiki/The_Market_for_Lemons): The sellers know the quality of the lemons. But the buyers don't know and is hard to judge from lemon appearance. There is an information asymmetry. The result is that good lemon is undervalued. Bad lemons prevail the market.

One common solution is reputation. When a seller is honest about the lemon quality, people communicate about the information and improve seller's reputation. When seller cheats about lemon quality, people also communicate information and reduce seller's reputation. However the reputation system can be misused. One could spread false information.

AI is very good at faking superficial signals. The AI-written articles use related jargons that looks plausible for non-experts. The AI-written code will also superficially do things you asked, although it may use an API wrongly or violate an invariant so it won't work. The AI-generated photos looks real.

The problems is that **faking superficial signal is easier than generating actually high-quality content**. This problem already exists before AI. But AI makes it much easier.

Many open source projects restrict AI contribution because of that. AI can write code that looks superficially correct but actually incorrect, or locally correct but globally incorrect. Similar applies to security bounty.

There are also some AI-generated open source libraries that doesn't work at all (or even contains malicious code).

AI also destroies hiring signals. Related: [About that jr hiring freeze](https://jodavaho.io/posts/ai-signalling.html).

There is difference between "pure AI slop" and "thoughtful AI use". For example, in game dev, pure AI slop is just one prompt to ask AI to copy another game, and thoughtful AI use is to just use AI to do some repetitive task, while most of the game is made with original ideas. Many people tend to treat both as AI slop. It appears irrational, but the real reason is that distinguishing between pure AI slop and thoughtful AI use is high-cost. Just treating anything involving AI as slop is a "time-saving" and "low-cost" heuristic.

## Benchmark score is not representative

It's hard to test how good a model is. The possible space of tasks is very high-dimensional. And some tasks are hard to judge.

[Goodhart's law](https://en.wikipedia.org/wiki/Goodhart%27s_law): **When a measure becomes a target, it ceases to be a good measure**.

The popular benchmarks (e.g. Humanity's last exam, SWE bench verified) are also AI companies' important optimization targets. They will not do obvious cheating of putting test set into training set. But there are many other ways to indirectly hack the benchmark.

> ([Link](https://www.reddit.com/r/MachineLearning/comments/1pgqbjd/d_how_did_gemini_3_pro_manage_to_get_383_on/)) isparavanje: Tech companies have been paying PhDs to generate HLE-level problems and solution sets via platforms like Scale AI. They pay pretty well, iirc \~\$500 per problem. That's likely how. I was an HLE author, and later on I was contacted to join such a programme (I did a few since it's such good money). Obviously I didn't leak my original problems, but there are many I can think of.

See also: [The Illusion of Readiness: Stress Testing Large Frontier Models on Multimodal Medical Benchmarks](https://arxiv.org/abs/2509.18234v1)

## AI improvement is more scalable than human learning

Even if AI training still falls into the bitter lesson (requiring human expert for training and RL, no automatic continuous learning), AI's improvement is still much more scalable than human's learning. Each human have to learn from scratch. And you cannot copy a human expert's brain, but you can simply copy an AI model and run many instances of it in parallel.

## AI has more "energy" and "efforts" than human

AI is becoming very good at finding vulnerability (including memory safety issue) in open source code. Human experts can also manually find them, but finding them requires efforts and energy. A human only have limited efforts and energy. But AI has much more "energy" and "efforts". And AI is scalable and can in parallel.

AI can overcome human biological limitations of efforts. After all, human weren't a species specifically designed for knowledge work, but LLM is.

## Reducing cost also reduces bottom quality

Some gamers complain that many Unreal Engine 5 (UE5) games are poorly-built, having many bugs and are laggy. They blame UE5. However these games probably won't exist without UE5.

The same applies to AI. There will be much more products that won't exist without AI, and at the same time the bottom quality will be lower.


## Skill development hurt by AI

Learning skill takes efforts. But using AI allow doing work without the efforts, which hurts skill development.

As previously mentioned, if human don't know work details, then human cannot supervise AI effectively. Detecting reward hacking requires skill.

This creates an irony: The more AI use, the less human skill developed, the less effective human supervision is.

As previously mentioned, reward hacking is an important problem. But it requires human skill to supervise reward hacking. AI may write software that shows fake data on screen. If no human keep the ability to read code then that reward hacking won't be noticed.

## When machine is preferred over human

Some people prefer driverless taxi over normal taxi, and want to pay premium for driverless taxi. Some possible reasons:

- No "social interaction cost". For introverts, social interaction requires controlling oneself, sensing the emotion of other people and avoiding social taboos. This is tiresome for introverts.
- More predictability. Although AI is less deterministic than conventional programs, it's still much more predictable than human. The human driver may be friendly, but may also be unfriendly. Less predictability means more risk.

For introverts, machine is often preferred over human. 

Also, in business, many risks come from unpredictabilty of human. So **capitalism always tries to optimize out human unpredictability**. Capitalism often prefers predictable machines over unpredictable human even when machines produce lower-quality results.

## One AI model itself is not diverse enough

Sometimes there is path dependence. The human or AI overly focues on one aspect and ignore other aspects. This may cause problem solving to stuck on a dead path. Solution is diversity. Let different people with different ideas to work on the same problem.

One AI model itself is not diverse enough. The decoding itself has randomness. And the AI model's "belief" can be different given different prompts. But it's often that each AI model has some "attractor": using different ways to ask the same question, the results are roughly same. The limited diversity of one AI model itself may cause it to not be able to solve open-ended questions.

The true superintelligence should be very "open-minded", not stuck in path dependence, and be very diverse in ideas.

Sometimes the model lose diversity because diversity reduces RL reward. This is also a problem of RL.

There is anecdotes that when someone wants to use AI to find vulnerabilities in open source code, they open parallel sessions with different prompts like "find vulnrabilities, start from file /aaa/bbb" and "find vulnerabilities, start from file /xxx/yyy". In all sessions the AI has access to same code repo, but the different prompts give enough initial difference to improve search diversity.

## The AI risk on mental aspects

There are many sci-fi movies thinking that AI risk is AI fighting back human. Another think that AI risk is in unemployment. But there is also the risk on mental aspects. Someone mathematician may have spent years of efforts for a hard problem, but that problem is easily achieved by AI. This will cause depression. For artists and programmers, many skills devalued due to AI. If the ego depends on value of skill, then AI hurts ego a lot. If one still works on something, there is the anxiety that tomorrow's improved AI will do the same thing easily.

One purpose of anti-AI sentiment is to handle the mental impacts. There are valid reasons to be anti-AI (e.g. use training data without attribution, fake superficial signal with low internal quality, finalcial bubble). Being anti-AI is fine. But denying AI capability (e.g. "AI is just slop generator") is similar to [ostrich effect](https://en.wikipedia.org/wiki/Ostrich_effect), which may be dangerous.

Of course, current AI is still not AGI, and there are many things that human skill is still needed. However, AI is still improving and it's hard to predict when will it really hit a wall. So there is always anxiety of effort devaluation: "what I spend efforts to do today will be easily be done by tomorrow AI". This is even true when working on AI-related products.

The middle-level ambition is problematic. You need to be either less ambitious or much more ambitious:

- Be less ambitious: Stop trying to prove "I am valuable". Accept ego adjustments. Just seek internal motivations to do some hobby activities, no need to compare with AI.
- Be much more ambitious: Current AI is still not AGI, and human + AI is better than AI alone, so there are a lot of ambitious things to do. If one thing is conquered by AI, just make the goal much more ambitious than that. Be busy doing ambitious things to stop worrying.


