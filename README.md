A dictionary of common concepts and terms in AI -- and their effects on the technical work they describe, and the culture and worldview they promote. Written in fits and starts, with each entry meant to be 1-2 paragraphs max, and keeping links to a minimum.

Anthropic and OpenAI famously stole tons of copyrighted work, burned books, and pretty much pillaged their way towards building their AI systems. There's another pillaging in progress: that of concepts and terms that ground our understanding of our society, values, and relations to each other. By adopting a smallest common calculable denominator to  values and concepts, and re-defining the terms used to denote them, (the culture of) AI is shaping our worldview -- and therefore our world -- into something dismal. 

This technical dictionary is an attempt at excising the worst offenders. It is meant to be _technical_: I want to highlight how each `definition' in the dictionary has affected the engineering and scientific work that supports AI systems, from Alignment to X-AI. And of course, how the engineering and scientific work has determined the new definitions. 

This is a permanent work-in-progress, both a process and an [activity](https://www.jstor.org/stable/27743707). As can be easily seen, some of the entries are placeholders for a future me or someone else to write them, and the selection of terms is driven by my interest and time limitations.


# Dictionary

[ A ](#a) · [ B ](#b) · [ C ](#c) · [ D ](#d) · [ E ](#e) · [ F ](#f) · [ G ](#g) · [ H ](#h) · [ I ](#i) · [ J ](#j) · [ K ](#k) · [ L ](#l) · [ M ](#m) · [ N ](#n) · [ O ](#o) · [ P ](#p) · [ Q ](#q) · [ R ](#r) · [ S ](#s) · [ T ](#t) · [ U ](#u) · [ V ](#v) · [ W ](#w) · [ X ](#x) · [ Y ](#y) · [ Z ](#z)

<!-- Add a word under its first letter using:
### Word
Definition, optionally linking to another entry: [Other word](#other-word).
Keep entry headings unique. Links use lowercase heading text, with spaces replaced by hyphens.
-->

## A

### Alignment
Perhaps the biggest offender term. Alignment is the attempt at making an AI system perform the tasks it is given, while obeying the constraints one _intends_. If this sounds very general, that's because it is. Part of the generality, and resulting vagueness, is the concomitant of using generalist AIs that are meant to be used in a very wide range of applications, which makes the range of ways in which they behave contrary to intent practically unlimited. But this is also, I think, by design: the more general and vague a goal, the easier it is to claim to have reached it, and the easier it is to excuse oneself after it's demonstrated that it hasn't been reached after all.  As we move from domain to domain and context to context, even our intended constraints change, let alone how we express them (which is all the AI has access to) and how we might build the AI to satisfy them -- see [Drift](#drift). 

Before continuing let's give a simple example: I ask an LLM-based agent

There are surveys on Alignment, listing its targets, references, mechanisms, and success metrics (respectively, these fill the blanks in the sentence `Align ??? with ??? using ??? to achieve ???'). And, indeed, surveys of surveys. (And with AI, it will become easy to generate n<sup>th</sup> order surveys). Yet there is a very big difference between saying, for example, `I want the AI system to have my values' (so-called value alignment) and `I want the AI to adopt my goals' (so-called goal alignment). The difference between values and goals (to stick with this example) leads to differences in operationalizing both alignment efforts, and importantly, to differences in how people understand what's been achieved. And it facilitates sleights of language in papers that start with one meaning of alignment, and shift to another much narrower meaning in the experiments, to finally claim success on the original meaning. Yet many conversations, including in technical circles, are content to speak of alignment tour court. So what's the use of a term that's all things to all people?

It would seem this term has been reduced to playing a rhetorical role, its original motivation notwithstanding. It sends the message that 1) controlling AI is difficult, at best we can hope for `aligning' the two arrows (our intentions and the AI's behavior) in the same general direction, 2) most results can count as success, since the criteria of success are so vague, 3) process is more important than results: alignment is a process, it is not a recognizable outcome (since perfect alignment of the two arrows is not to be expected), which I think gives up the game before the first move is played. Perhaps the emphasis on process for its own sake is a predictable outgrowth of the techno-solutionism that apparently drives much of the AI culture.

I propose three moves to redress this regrettable state of affairs: an emphasis on explicit norms (broadly understood initially), on application-level compliance, not only AI-level constraints, and application-specific narrowing of the data that forms the alignment targets (the thing to `align' with). I know, we can't list all conceivable norms, but there isn't a need for that, since a norm is not a recipe for action; I can't think of a serious argument against application-level _compliance_; and the risks of narrowing the fine-tuning data is lesser than the risk of aligning with the average of falsely inclusive data).

### Anti-Christ
Courtesy of Peter Thiel.

## B

### Bi-alignment
When one Jenga tower is not precarious enough, use two. See [Alignment](#alignment).

## C

### Chain-of-Thought
It tells you what the model is 'thinking', except that it doesn't. 

### China
Say China three times and it justifies whatever you want to do. 

### Consciousness
The materialist ocean we swim in makes it hard to dsintinguish what is, in the final analysis, rigorously argued from what is rigorously computed.

## D

### Deontic logic
The logic of obligations and related concepts. Does not pre-suppose (what's commonly referred to as) a deontic or Kantian outlook on ethics. E.g., Horty's Dominance Act Utilitarianism is (as the name suggests) a logic of utilitarian decision-making.

### Drift
It's hard to measure drift when the baseline is also drifting. Or defend the use of the term.

## E

### Embodiment

### Ethics
Deserving of its own dictionary, `Ethics in/of/and AI' is all things to all people. 

### Explainability
If there exists a process that can explain A to Someone, then A is called explainable. OK. But what is explainability in general, apart from the artifact A and the Someone receiving and accepting the explanation?

## F

### Feedback
A common approach to fine-tune an AI's parameters towards replicating (statistically speaking) a desired set of responses. (Desired by whoever is doing the fine-tuning, not  necessarily whoever is using the AI, or is subject to its actions).

### Formal Methods

## G

### Gaza
Where the AI tools of genocide (another G-word) are tested and used, before being sold to the rest of the world. See [Ethics](#ethics).


## H

### Human feedback
Yes, it's actually an ML model of some humans' feedback. We'll keep calling it human feedback. Ssshhhhh.

## I

### Intelligence
I'm not touching this one.

### Interpretability


## J

### JEPA
Joint Embedding Predictive Architecture

## K

## L

### Language
Of the natural kind.

### Logic
Of the formal kind.

### Loan shark
When an AI company predicts death and destruction unless we let them have \<what they want on that day\>.

### Luddite
Lets start by reading Brian Merchant's [book](https://www.newyorker.com/books/page-turner/rethinking-the-luddites-in-the-age-of-ai), ``Blood in the Machine''. 

## M

### Materialism 

### Meta-alignment
The study of when, how and with whom an AI system should align with.

### Moral Reasoning

## N

### Neuroscience
A number of approaches to programming/inculcating ethics and values into an AI model rely on evidence from cognitive neuroscience. This brings up the question: have the relevant studies been reproduced, and what is their scope? (I don't have answers yet; but the given the widely recognized crisis of reproducibility in a number of sciences, it seemed like a reasonable question to ask).

### Neurosymbolic
I promise I'll find something to say here. For now, I actually like this too much. 

## O

### Optimization
Conversations sometimes conflate two levels of optimization: that done by the training and fine-turning algorithms, and that done by the trained ML system _as part of its operation_. The former is at the core of today's ML systems regardless of their purpose and how they are architected to operate; the latter is optional in the sense that one make build an ML system that does not optimize. For example take a decision tree: to find the thresholds along which the decision branches in the tree, an optimization is run (and this constitutes the training). Once trained, the tree runs by making simple Yes/No decisions, no optimization in sight. On the other hand, take a model that does in-context learning; by design, once this model is trained and its weights fixed, its operation is to perform RL on the online data. 

Perhaps a helpful picture is that of ODEs that are continuum representations of certain optimization algorithms: the parameters of the ODE are learned by training, and solving (`running') the (now learned) ODE is equivalent to running an optimization algorithm.

This conflation between the two optimizations is especially noticeable in discussions of artificial moral reasoning (reasoning about the moral stakes of a situation), where an AI is automatically taken to be a utilitarian system because it was trained on data. Yet an LLM could be asked to describe a Kantian approach to a problem, for example. The view is not without its merits, but those merits don't seem to be the focus of these discussions. 

## P

### Parameter
The weights and bias terms of a neural network. A locus of some interpretability work, although the sheer number of parameters of today's AI models makes this an ever more tenuous proposition. On the other hand, single neurons [seem](https://arxiv.org/html/2605.08513v1) to still hold disproportionate power to control the outputs of LLMs.

## Q

## R

### Reachability
Computes the image of a set S by a function f.

### Refusal 

### Reinforcement Learning from Human Feedbackk (RLHF)
See [Human feedback](#Human-feedback)

### Reproducibility 
See [Neuroscience](#neuroscience).

## S

### Sentience
1. Bring up Sentience whenever the economics of your company don't look good.
2. Often used interchangeably with [Consciousness](#consciousness), though distinct from it, X is sentient if it is `capable of sensing or feeling' (M-W). By definition, requires a leap of faith to establish, and leaps of faith are, by definition, not available to the scientific method.

### Surrender
Of the cognitive variety.

### Super Intelligence
The most orange term in the dictionary. 

## T

### Technical debt
The cost of cutting corners when designing of developing a system. When you build a system in a quick-and-dirty way because you're under time pressure, the future cost of dealing with the consequences of these hasty decisions is referred to as technical debt. This includes cutting corners on testing. It's called debt because you owe others to come back and do things properly later (whether this debt is moral or contractual). In AI development the most glaring technical debt that the companies owe the users is that of testing that's commensurate with the scale and scope of deployment. When the debt is actually paid by someone other than the developer, such as the users, it becomes an [Externality](#externality). In such a case, we have party X (the AI company) pawning off its debt which it owes you _onto you_. Then it forces you/maneuvers to make you pay some more (via your data, weakened regulations, a lopsided economy that holds your retirement funds hostage) in order to finally maybe sorta fix the issues over a very long term. That makes it a [Loan shark](#loan-shark).

### Token-maxxing
Playing the law of large numbers.

### Trans-humanism
Shuffling off this mortal coil in the most zombie-esque way possible. Also, an occasion for radical misunderstandings of some religious traditions, courtesy of P-man Thiel.

### Trolley Problem
Apparently one of the most misunderstood, and most misused, thought experiments in philosophy.

## U

### Unlearning
Making an ML model `forget' a data point or a concept. 

### Utilitarian


## V

### Value lock-in
Can stochasticity save us from determinism?

### Virtue

## W

### War
The pursuit of economic [viability](https://www.ohchr.org/en/press-releases/2025/07/forever-occupation-genocide-and-profit-special-rapporteurs-report-exposes) by other means.

## X

### XAI
See [Explainability](#explainability)

## Y

## Z

### Zitron
I wanted something for the letter Z, and Ed [Zitron](https://youtu.be/3sDzlv-VI2U?si=bpTm8GR1I2AGk2EM) is the most fun-to-watch dour Cassandra about the economics of AI. Which doesn't mean he's wrong. I suggest an ML architecture with a Zitron module that predicts the worst-case outcome of a proposed ML decision and sends it to the C-suite.

# Metadictionary Notes
(M-W) refers to Meriam-Webster's online dictionary.

This being a work-in-progress, not all entires are equally fleshed out, nor indeed equally thought about.
