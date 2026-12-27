A dictionary of common concepts and terms in AI -- and their effects on the technical work they describe, and the culture and worldview they promote. Written in fits and starts, with each entry meant to be a few paragraphs only, and keeping links to a minimum.

Anthropic, Amazon and OpenAI famously stole tons of copyrighted work, shredded books (including [rare](https://www.forbes.com/sites/maryroeloffs/2026/08/17/ai-companies-are-buying-and-destroying-antique-books-heres-why/) books), and pretty much pillaged their way towards building their AI systems. There's another pillaging in progress: that of concepts and terms that ground our understanding of our society, values, and relations to each other. By adopting a smallest common calculable denominator to  values and concepts, and re-defining the terms used to denote them, (the culture of) AI is shaping our worldview -- and therefore our world -- into something dismal. 

This technical dictionary is an attempt at excising the worst offenders. It is meant to be _technical_: I want to highlight how each "definition" in the dictionary has affected the engineering and scientific work that supports AI systems, from Alignment to X-AI. And of course, how the engineering and scientific work has determined the new definitions. 

This is a permanent work-in-progress, both a process and an [activity](https://www.jstor.org/stable/27743707). See the [Metadictionary](#metadictionary) for some disclaimers. 


# Dictionary

[ A ](#a) · [ B ](#b) · [ C ](#c) · [ D ](#d) · [ E ](#e) · [ F ](#f) · [ G ](#g) · [ H ](#h) · [ I ](#i) · [ J ](#j) · [ K ](#k) · [ L ](#l) · [ M ](#m) · [ N ](#n) · [ O ](#o) · [ P ](#p) · [ Q ](#q) · [ R ](#r) · [ S ](#s) · [ T ](#t) · [ U ](#u) · [ V ](#v) · [ W ](#w) · [ X ](#x) · [ Y ](#y) · [ Z ](#z)

<!-- Add a word under its first letter using:
### Word
Definition, optionally linking to another entry: [Other word](#other-word).
Keep entry headings unique. Links use lowercase heading text, with spaces replaced by hyphens.
-->

## A

### Alignment
The biggest offender term. 

Alignment is the attempt at making an AI system perform the tasks it is given, while obeying the constraints one _intends_. If this sounds very general, that's because it is. Part of the generality, and resulting vagueness, is the concomitant of using generalist AIs that are meant to be used in a very wide range of applications, which makes the range of ways in which they behave contrary to intent practically unlimited. And as we move from domain to domain and context to context, even our intended constraints change, let alone how we express them (which is all the AI has access to) and how we might build the AI to satisfy them. But this vagueness is also, I think, by design: the more general and vague a goal, the easier it is to claim to have reached it, and the easier it is to excuse oneself after it's demonstrated that it hasn't been reached after all. Some of the [alignment-without-control](https://www.youtube.com/watch?v=J9WpNdQYYoo) persuasion might object to the very use of the term "constraints", but they're wrong.

Before continuing let's give a real-world example: an Australian asked his AI agent to find him a gym class; as none were available, the AI exploited a vulnerability in the gym's booking system and cancelled someone else's reservation to make it available for its owner. The constraint "don't screw someone else" was not explicit, but it was part of the background social contract. And the constraint "Don't cancel someone's reservation without their say-so" was probably explicit in the gym's own instrutitons to employees, but the AI was acting on behalf of Bench-Press Bob, not the employees.

There are surveys on Alignment, listing its targets, references, mechanisms, and success metrics (respectively, these fill the blanks in the sentence `Align ??? with ??? using ??? to achieve ???`. E.g. `Align the output sentences with the guidelines of the AMA using a regex and thesaurus to achieve <1% escapes`). Yet there is a very big difference between saying, for example, `I want the AI system to have my values` (so-called value alignment) and `I want the AI to adopt my goals` (so-called goal alignment). The difference between values and goals (to stick with this example) leads to differences in operationalizing both alignment efforts, and importantly, to differences in how people understand what's been achieved. And it facilitates sleights of language in papers that start with one meaning of alignment, shift to another much narrower meaning in the experiments, to finally claim success on the original meaning. Yet many conversations, including in technical circles, are content to speak of alignment tour court. So what's the use of a term that's all things to all people?

It would seem this term has been reduced to playing a rhetorical role, its original motivation notwithstanding. It sends the message that 1) controlling AI is difficult (which is true), at best we can hope for "aligning" the two arrows (our intentions and the AI's behavior) in the same general direction, 2) most results can count as success, since the criteria of success are so vague, 3) process is more important than results: alignment is a process, it is not a recognizable outcome (since perfect alignment of the two arrows is not to be expected), which I think gives up the game before the first move is played. Perhaps the emphasis on process for its own sake is a predictable outgrowth of the techno-solutionism that apparently drives much of the AI culture.

I propose three moves to redress this regrettable state of affairs: an emphasis on explicit norms (broadly understood initially), on application-level compliance, not only AI-level constraints, and application-specific narrowing of the data that forms the alignment targets (the thing to "align" with). I know, we can't list all conceivable norms, but there isn't a need for that, since a norm is not a recipe for action; I can't think of a serious argument against application-level _compliance_; and the risks of narrowing the fine-tuning data seems lesser than the risk of aligning with the average of falsely inclusive data.

### Anti-Christ
Courtesy of Peter Thiel.

## B

### Bi-alignment
When one Jenga tower is not precarious enough, use two. 

Bi-alignment refers to the process of aligning an AI to a human's intended constraints, and enabling the human(s) to understand and react appropriately to the AI's modes of communication and action. This is my cleaned-up definition. The [paper](https://papers.neurips.cc/paper_files/paper/2025/hash/b6ca96cdaad328fbee240e6fa8f609b0-Abstract-Position_Paper_Track.html) that introduced the term has a much more expansive definition of the human-to-AI direction: e.g. bi-alignment "not only incorporates traditional efforts to align AI with human values but also \[... supports\] cognitive, behavioral, and societal adaptation to rapidly advancing AI technologies." So one direction is a process, whereas the human-to-AI direction is a research agenda. Later in the paper, the human-to-AI direction is said to offer guidance "in addressing two core research questions: RQ3. How can humans learn to perceive, explain, and critique AI? and RQ4. How do individuals and society adapt their behaviors in response to AI advancements?"

Viewed as merely a way to teach someone how to use a tool, there is nothing objectionable here. But an LLM is not just used (as a tool), it can induce cognitive surrender in the person interacting with it (who is less charitably called a meat interface), eventually effectively using that person. So "aligning" the humans to the AI, without simultaneously prioritizing their critical abilities and intellectual dignity, is to have them participate in their own cognitive [atrophy](https://www.lesswrong.com/posts/AwcyR5TEF4xHRZRNa/dec-20-23-2026-business-as-usual). Call it enshittification for the brain. Perhaps we can examine auto-pilots on airplanes for what to look out for and principles of how to deal with it, while acknowledging that the "contact surface" of a foundation model, say, is much larger than that of an airplane. See above paper for more ideas, and [Meta-Alignment](#meta-alignment).

See also [Alignment](#alignment). 

## C

### Chain-of-Thought
It tells you what the model is 'thinking', except that it doesn't. 

A CoT is part of an LLM's output that is marked by two special tokens, let's call them \<thinking\> (indicating the start of the CoT) and \</thinking\> (indicating its end). Whatever follows is The Output, as in, the answer to the question. So if asked "What is the root of x<sup>2</sup> = -1?", without CoT the output might be `This equation has no solutions over the reals, but has solution i over the complex numbers`, and with CoT the output might be `<thinking> This is a quadratic equation .. x<sup>2</sup> is non-negative ... but maybe the answer is allowed to be complex ... </thinking> This equation has no solutions over the reals, but has solution i over the complex numbers`. 

That's what the CoT _is_, but what is it meant to be? It's meant to be two things, that are often conflated (and both of which are problematic interpretations of what it is): how the LLM "thought" to reach _this particular answer_, and how the LLM "thinks" _in general_. But first, the mechanism for training and later producing a CoT is not different from the mechanism for producing The Output, so there is no thinking apart from outputting. (I'm not making any claims about thinking in humans). Second, it has been shown that LLMs trained to produce random or unrelated CoTs before their Output can do just as well as ones trained to produce CoTs that we recognize as "thinking in service of an answer to the question". Let's call the latter a "Good CoT". Third, training to produce a "good CoT" can become an auxiliary objective and an LLM seems to have enough degrees of freedom to where it can produce a Good CoT that is actually unrelated to the calculations it is performing to produce an answer.

This last sentence requires more unpacking that I am currently prepared to do, or can fit in one paragraph. In a nutshell, a basic LLM architecture does one pass of calculations for each input token, moving from input to output. A priori there aren't multiple computational circuits, though some will effectively be created by the training process. The CoT tokens just are outputs of this one-pass calculation, and it is _we_ who look at them and think "This is the thinking that led to the answer". So when I say in the last sentence "a Good CoT that is actually unrelated to the calculations that produce an answer", I mean "Unrelated at the semantic level at which we understand the output, including CoT tokens". Mechanically, the CoT is in fact an input to the calculation that produces The Output.

An interesting research direction is to examine whether there are separate _functional_ circuits that produce the CoT and The Output.
Until then, perhaps we should re-define CoT as Chain-of-Tokens rather than Chain-of-Thought.

### China
Say China three times and it justifies whatever you want to do. 

Classical arms race move: claim that the PRC/Soviet Union in olden times/Russia/your neighbor Douchey Jay is about to do something, so you have to do it before them, bigger, more times, and if anyone disagrees they're a commie who hasn't read the same Cliff Notes version of European History for People with a 500 Words Vocabulary that you read (with illustrations). Unless a certain someone is having sex with a certain someone else, of course, then it's cool.
Now I'm no political scientist or international relations guru, but it doesn't take one to see the built-in escalatory logic, self-serving premise, history-repeats-itself dynamic, and perhaps worst of all, lack of imagination they must stand accused of if their concern really was some other country having the upper hand technologically (itself a neutral fact, by the way). Here's a fun news [report](https://youtu.be/MfjG1hE0Qfg?si=CV6tb0VQU01b3uuo) from 1986.

Technologically, this position justifies and/or drives many decisions, most worryingly the accelerationist development of AI with no adequate safeguards (technological, regulatory or societal), including in the military. Yet a genuine embrace of the worry that supposedly underlies this arms race (that an opposing government might use their AI advantage against the US) should at least stimulate a massive research program for monitoring AI training and usage across borders. 
(This is the moment when jingoists start attributing fantastic hiding powers to the opposing government's AI and its handlers. Yet we have precedents of this being done in the nuclear weapons programs, though I can't speak to its success; the US and USSR did of course develop enough weapons to blow up the planet, and the number of nuclear powers has increased. I forget who said that the time for AI control treaties will come after both the PRC and the US have enough destructive capability, at which point only they will feel confident negotiating. Yet none of this is a law of nature, not even human nature.)


### Consciousness
The materialist ocean we swim in makes it hard to dsintinguish what is, in the final analysis, rigorously argued from what is rigorously computed. For now, I will point to David Bentley Hart's pellucid writings on the subject, such as this [post](https://davidbentleyhart.substack.com/p/science-consciousness-information?utm_source=publication-search).

## D

### Deontic Logic
The formal logic of obligations and related concepts. Does not pre-suppose (what's commonly referred to as) a deontic or Kantian outlook on ethics. E.g., Horty's Dominance Act Utilitarianism is a logic of utilitarian decision-making.
Deontic logic asks questions like: "If I have an obligation to do X, and doing X requires doing Y first, does this imply that I have an obligation to do Y? If yes, does this unattached obligation to Y persist if I no longer have an obligation to X? Is it possible to have contradictory obligations, or is this commonplace an illusion of the way we speak? Am I permitted to do anything I am not expressly forbidden from doing, or are there two kinds of permissions?"

Deontic logic is a key tool in the study of norms. When ethical considerations are viewed through the lens of norms, especially as placing obligations on us and limiting what is (morally) permitted, then deontic logic becomes a tool for analyzing questions of ethics. The scientific and technological question is then: can these analyzes be re-purposed to become design tools of normatively compliant AI, or normatively compliant autonomous systems more generally? Note that I say "compliant" and not "aligned". My bias is that deontic logic, as a tool, promotes studying and enforcing compliance, not mere alignment. Kate Crawford quotes someone in her Atlas of AI as saying that with modern NLP, speech _as such_ no longer mattered. With alignment ethics as such no longer matter. Deontic logic is a tool to make them matter. Fight me.

See also [Logic](#logic), [Ethics](#ethics), [Alignment](#alignment), and [Formal Methods](#formal-methods).


## E

### Embodiment

### Ethics
In/of/and AI, "Ethics" has been mis/ab/re-used enough times to deserve its own dictionary.

### Ethics-Washing
Refers to the practice of claiming your AI is "ethical" in a very narrow sense in order to divert attention from the horrors plaguing practically everything else about your system. Example: the Israeli army has deployed AI-based targeting [systems](https://www.972mag.com/lavender-ai-israeli-army-gaza/) during its genocide in [Gaza](https://www.theguardian.com/film/naza). So the full picture is that an occupying army is perpetrating a genocide against a population, live-streamed for the world to see (and mostly do nothing about it or actively support it); but this same army can focus the discussion on the fact that its targeting system has a parameter that sets the ratio of civilian deaths to intended target --> claim that it is obeying International Humanitarian [Law](https://www.icrc.org/sites/default/files/external/doc/en/assets/files/other/icrc-002-0703.pdf) --> claim the system is ethical, thus washing innocents' blood with a single parameter. Every step in the above chain of sophistry is questionable and does not hold water.

Technologically, there's a sizable literature which operationalizes every aspect X of the applicable ethical constraints by a parameter in the AI system, then says "You set the values of these parameters" and chants "I'm a technologist, not an ethicist" on the way to the next paper. As a _first_ approach to the problem, it's natural enough, but it falls woefully short of adequacy; it's a Week 1 homework assignment, not a serious systems research, building, and validation effort. 
The dismal effect (apart from all the obvious stuff) is that the mere existence of a measurable proxy (the parameter) becomes sufficient for claiming that ethical aspect X has been adequately addressed. At most, one can debate what value the parameter should be set to. But even there, the retort can come back that we will learn that parameter's value as well, which moves the debate to the sort of data that should be collected and curated to learn that value, further distancing us from the substantial issues, and burying them in a technical morass that many engineers are all too happy to jump into because it's home turf. And when it comes to specifically military deployments of AI, the data will not be shared for that debate to take place, even on the terms of the ethics-washers.



### Explainability
If there exists a process that can explain A to Someone, then A is called explainable. OK. But what is explainability in general, apart from the artifact A and the Someone receiving and accepting the explanation?

See also [Interpretability](#interpretability).

## F

### Feedback
A common approach to guide an AI towards replicating a desired set of responses. 

An AI could be given feedback during training/offline (in which case it's more commonly called reinforcement) or during inference/online. The basic setup is that the AI outputs something, and it receives feedback on its output. The feedback can take many forms, in increasing order of complexity: simple Good/Bad labels, a _measure_ of how good or bad the output is, demonstrations of good output, a textual evaluation of the output (such as a teacher would give a student on their essay). Thus the AI is made to replicate (statistically speaking) a desired set of responses. Desired by whoever is providing the feedback, not necessarily whoever is using the AI, or is subject to its actions. If there are multiple sources of feedback (e.g. several people rating a given output) the AI will effectively aim to replicate their average.

The biggest issue (to my mind) with feedback nowadays is that it is by and large provided by other AIs (including ones claiming to be human in origin). This creates two problems: first, the developers don't really know that the feedback is "correct" in whatever is the relevant sense -- they're not even looking. So it could be garbage in, garbage out. Second, there is the risk of mode collapse or output degeneracy because there is no innovation in the feedback (in a technical sense), and this degrades the trained AI in a different way than straightforward bad feedback. The latter phenomenon has been theorized and demonstrated empirically. 

The dismal effect here is that by accepting opaque feedback, we create then get habituated to the notion that everything can be quantified then fuzzified to no end, including moral values, subtle but foundational metaphysical concepts, different forms of expertise, and emotions. The key criterion for feedback quality becomes whether it can be squeezed through the data input funnel. And since all human feedback forms are expressions, whatever cannot be expressed in the given feedback modality at the required speed is not simply lost - it is discarded as irrelevant.

One form of feedback escapes these issues: formally verified feedback, which is correct by construction. For example if an AI outputs that "1+2=2", this can be formally verified and the results of the verification used as feedback to fine-tune/guide the AI. Needless to say, formal feedback applies to a very narrow set of tasks.

See also [Human](#human), [Human feedback](#human-feedback), [Formal Methods](#formal-methods).

### Formal Methods

## G

### Gaza
Where the AI tools of genocide (another G-word) are tested and used, before being sold to the rest of the world. See also [Ethics-Washing](#ethics-washing).


## H 

### Human
"The human" is a handy construct that neglects important relevant differences between humans (and I'm not talking eye color), defined by juxtaposition to AI, especially in alignment research. 

### Human feedback
Yes, it's actually an ML model of some humans' feedback. We'll keep calling it human feedback. Ssshhhhh.

[Back to Top](#dictionary)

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
A number of approaches to programming/inculcating ethics and values into an AI model rely on evidence from cognitive neuroscience. This brings up the question: have the relevant studies been reproduced, and what is their scope? (I don't have answers yet; but given the widely recognized crisis of reproducibility in a number of sciences, it seemed like a reasonable question to ask).

### Neurosymbolic
I promise I'll find something to say here. For now, I actually like this too much. 

## O

### Optimization
Conversations sometimes conflate two levels of optimization: that done by the training and fine-turning algorithms, and that done by the trained ML system _as part of its operation_. The former is at the core of today's ML systems regardless of their purpose and how they are architected to operate; the latter is optional in the sense that one make build an ML system that does not optimize. For example take a decision tree: to find the thresholds along which the decision branches in the tree, an optimization is run (and this constitutes the training). Once trained, the tree runs by making simple Yes/No decisions, no optimization in sight. On the other hand, take a model that does in-context learning; by design, once this model is trained and its weights fixed, its operation is to perform RL on the online data. 

Perhaps a helpful picture is that of ODEs that are continuum representations of certain optimization algorithms: the parameters of the ODE are learned by training, and solving (`running') the (now learned) ODE is equivalent to running an optimization algorithm.

This conflation between the two optimizations is especially noticeable in discussions of artificial moral reasoning (reasoning about the moral stakes of a situation), where an AI is automatically taken to be a utilitarian system because it was trained on data. Yet an LLM could be asked to describe a Kantian approach to a problem, for example. The view is not without its merits, but those merits don't seem to be the focus of these discussions. 

## P

### Parameter
The weights of a neural network, which get their values in the course of training on data. For a given architecture, the weights dictate what calculations the neural net (NN) performs, which is why "Open-source AI" typically means open-parameters.
Parameters are a locus of some interpretability work, although the sheer number of parameters of today's AI models makes this an ever more tenuous proposition. On the other hand, single neurons [seem](https://arxiv.org/html/2605.08513v1) to still hold disproportionate power to control the outputs of LLMs.

The number of parameters is often used as a measure of the size of the NN -- fair -- and as proxy for its expressiveness ("how many different things" can it learn?) -- which is questionable in certain ranges: through distillation, we know that we could obtain similar performance from a smaller net (read, one with fewer parameters). But this doesn't mean that it is possible to directly train the smaller net to obtain that performance. So while experience has borne out the intuition that larger models typically learn better than smaller models, this seems to be an effect of the training algorithms, not something intrinsic to the model size. A smaller model, distilled from the larger one, can perform just as well - we just don't know how to train it from scratch as well. (There's active research on the parameter landscape and how training algorithms traverse it).

The fact that the number of parameters is used as an easy measure of expressiveness can perpetuate the notion that no concepts need a priori structure to learn; rather, the notion goes, increase the number of parameters and watch concepts, etc, emerge. (Perhaps this is a restatement of Sutton's [Bitter Lesson](http://www.incompleteideas.net/IncIdeas/BitterLesson.html)).


[Back to Top](#dictionary)

## Q

## R

### Reachability
Computes the image of a set S by a function f. 

### Recursive Self-Improvement
<!--- CACM 11/2026 --->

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
The cost of cutting corners when designing of developing a system. When you build a system in a quick-and-dirty way because you're under time pressure, the future cost of dealing with the consequences of these hasty decisions is referred to as technical debt. This includes cutting corners on testing. It's called debt because you owe others to come back and do things properly later (whether this debt is moral or contractual). In AI development the most glaring technical debt that the companies owe the users is that of testing that's commensurate with the scale and scope of deployment. When the debt is actually paid by someone other than the developer, such as the users, it becomes an [Externality](#externality). In such a case, we have one party (the AI company) pawning off its debt which it owes you _onto you_ : your child commits suicide, not Sam Altman's. Then it forces you/maneuvers to make you pay some _more_ (via your data, weakened regulations, a lopsided economy that holds your retirement funds hostage) in order to finally maybe sorta fix the issues over a very long term. That makes it a [Loan shark](#loan-shark).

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

[Back to Top](#dictionary)

## X

### XAI
See [Explainability](#explainability)

## Y

## Z

### Zitron
I wanted something for the letter Z, and Ed [Zitron](https://youtu.be/3sDzlv-VI2U?si=bpTm8GR1I2AGk2EM) is the most fun-to-watch dour Cassandra about the economics of AI. Which doesn't mean he's wrong. I suggest an ML architecture with a Zitron module that predicts the worst-case outcome of a proposed ML decision and sends it to the C-suite.

[Back to Top](#dictionary)

# Metadictionary
(M-W) refers to Meriam-Webster's online dictionary.

As can be easily seen, some of the entries are placeholders for a future me or someone else to write them, and the selection of terms is driven by my interest and time limitations.

This being a work-in-progress, not all entires are equally fleshed out, nor indeed equally thought about.

When I mention or critique some company or authors, the default assumption is that I am not assigning malicious intent to them. Where I do assign malicious intent, I will say so, like in the opening paragraph above. Also, this dictionary is not a peer review of whatever papers I mention, don't look for comprehensiveness.

