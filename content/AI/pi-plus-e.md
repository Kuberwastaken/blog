---
title: OpenAI beat me to proving π + e is irrational
description: I spent roughly 40½ model-hours trying to prove π + e is irrational. Then OpenAI published a proof of Schanuel’s conjecture, so I went back through the chats.
literalDashes: true
socialImage: social-images/pi-plus-e-og.webp
tags:
  - AI
  - Mathematics
  - Projects
created: 2026-12-13
modified:
---

<style>
.ppe-ink{display:block;width:100%;height:auto;margin:1rem auto;mix-blend-mode:multiply}
.ppe-walks{max-width:31rem}
.ppe-relays,.ppe-choices{max-width:36rem}
.ppe-diagram{display:block}
p.img-caption.ppe-note{font-size:.9rem;color:var(--darkgray);max-width:36rem;margin-inline:auto}
:root[saved-theme=dark] .ppe-ink{filter:invert(1);mix-blend-mode:screen}
.ppe-pair,.ppe-plot{position:relative;text-align:center;margin:1.6rem auto;font-size:.9rem}
.ppe-pair figure{margin:0;min-width:0}
.ppe-pair figcaption,.ppe-plot p{font-size:inherit;line-height:1.45;margin:.5rem 0}
.ppe-pair label,.ppe-plot label{cursor:pointer;display:block}
.ppe-pair label span,.ppe-plot label{color:var(--secondary);font-weight:600}
.ppe-pair input,.ppe-plot input{position:absolute;width:1px;height:1px;opacity:0}
.ppe-pair input:focus-visible+label,.ppe-plot input:focus-visible+label{outline:2px solid currentColor;outline-offset:4px}
.ppe-pair .ppe-after,.ppe-plot .ppe-after{display:none}
.ppe-pair input:checked~.ppe-after,.ppe-pair input:checked+label .ppe-after,.ppe-plot input:checked~.ppe-after,.ppe-plot input:checked+label .ppe-after{display:block}
.ppe-pair input:checked+label .ppe-before,.ppe-plot input:checked~.ppe-before,.ppe-plot input:checked+label .ppe-before{display:none}
</style>

<img class="ppe-ink ppe-cover" src="https://cdn.kuber.studio/assets/media/pi-plus-e/pi-plus-e.svg" alt="An engraved curve winding almost three times around a torus, between the digits of π and e.">

So a few hours ago I came across [a tweet](https://x.com/danintheory/status/2131803672946630736) about OpenAI updating [their math repo](https://github.com/openai/math/pull/8) and one of the problems they’d solved was something I’d been spending a rather unhealthy amount of time trying to solve myself.

I went back to the same Claude chat I’d been working on this in, sent it the link to the solution and asked it this.

> See what worked and if we were close / on the right track lol

My rough estimate across Claude, ChatGPT, Gemini and their parallel runs is **40½ model-hours** on this one question. I could [piece together about half of that from timestamps](https://github.com/Kuberwastaken/pi-plus-e/blob/main/analysis/time.md).

What I was really curious about was if at any point one of the models had suggested something along the lines of what OpenAI ended up doing and I’d asked it to go work on something else.

The problem itself is actually fairly straightforward to explain.

"We know the value of pi and e, can you write $\pi+e$ as a fraction?"

I’ve been fascinated by π since I was a kid, so this was a problem that was actually on my to-do for a long while after the [Jacobian Conjecture](https://x.com/__alpoge__/status/2079028340955197566) fell and the entire AI math race started.

What I find funny about most these questions are that you could explain to a kid what an irrational number is, tell them π is irrational, e is irrational and then have a very hard time explaining how we had no clue if their sum was irrational too.

For context, $\pi$ and $6-\pi$ are both irrational too. Add them ;)

Anyway, OpenAI went ahead and released a proof of [Schanuel’s conjecture](https://github.com/openai/math/tree/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/OAI/NumberTheory/Transcendence/Schanuel), which amongst a LOT of other things answers this question.

## How does that even work?

There’s a very cool way of getting to the answer with just two values and if you’ve seen Euler’s identity before you probably recognise the second one.

$$e^1=e \qquad e^{i\pi}=-1$$

You can think of these as two little walks starting at 1. In the first case you move straight ahead, growing at a rate equal to your current value. In the second, multiplying by $i$ turns your direction of movement by 90 degrees, so you go around a circle instead. Travelling a distance of π on a circle of radius 1 puts you exactly halfway around it, at −1.

<img class="ppe-ink ppe-walks" src="https://cdn.kuber.studio/assets/media/pi-plus-e/two-walks.svg" alt="Starting at 1, one point curves halfway around the circle to minus one and the other grows to e.">

Now the two inputs we’ve taken, $1$ and $i\pi$, are independent. You can take as many whole steps horizontally as you want, you’re never cancelling out a vertical step.

What Schanuel tells us here is that of these 4 numbers, the two inputs and their two outputs, at least two have to be *algebraically independent*. Essentially, you can’t come up with a non-trivial polynomial equation relating the two using rational coefficients.

1 and −1 are fairly useless for this considering they satisfy equations by themselves. Which leaves us with $i\pi$ and $e$.

Say you managed to find a fraction $r$ equal to $\pi+e$. Subtract it from e and square whatever’s left. You’d get $\pi^2$. Square $i\pi$ and you get $-\pi^2$.

$$(i\pi)^2+(e-r)^2=0$$

So you’ve just come up with the exact equation you couldn’t have. So no, **π + e is irrational.**

*(PS. I’ve very conveniently skipped over proving Schanuel’s conjecture here, which is the entirety of what makes this insane. I’ll get back to [how they approached it](#so-how-far-off-were-we) in a bit. I’m going off the released manuscript and Lean files, I haven’t independently built the whole thing).*

With that out of the way, I wanted to cover what I was doing with Claude Fable 5.2, GPT Astra 6.2 and Gemini Neon, how close we got (if at all) and some very interesting things I noticed about how you can pilot these models when you don’t know what a good output looks like yourself.

## AI and Mathematics

I’ve spent my fair share of time playing around with AI for maths, largely with things you can approach programmatically and make incremental progress on, I like to call these **hill-climbable** problems.

Earlier this year I was going through [Written on the Wall II](https://github.com/Kuberwastaken/c5-k4), a collection of machine generated graph theory conjectures, when I came across a graph with 20 vertices that disproved one of them. So naturally I ran the same graph against *all 522* conjectures I’d transcribed.

It [disproved another one](https://github.com/google-deepmind/formal-conjectures/pull/4592) too :)

I’ve also worked on a few [formalisations with Google DeepMind’s Formal Conjectures repo](https://github.com/google-deepmind/formal-conjectures/pulls?q=is%3Apr+state%3Aclosed+author%3AKuberwastaken). One of my favourites was [Erdős problem 40](https://github.com/google-deepmind/formal-conjectures/pull/4993), where the question asked which functions satisfied a certain property and you could get the formalised version to pass by giving it an empty set of functions. Technically every function I’d given it satisfied the property.

All 0 of them.

To be very clear, that was a fix to how the question was written in Lean. I didn’t solve Erdős 40 with an empty set lol

Lean, if you’re unfamiliar, is a programming language and proof assistant. You can write down a mathematical statement and have a computer check a proof of it. Which is extremely useful when the person giving you the proof is an LLM and you have good reason to believe it’s making parts of it up.

Now with all the maths results coming out of AI labs lately, I was curious how far I could get on something a lot more ambitious with the best models I could get my hands on.

Coincidentally, my usage was about to reset on all three subscriptions and I had a LOT of tokens to burn.

So why not give π + e a shot?

Here’s how well that went.

![I asked Claude to hill climb towards a Lean proof. Claude pointed out the problem was open. I interrupted it to say “THAT IS THE POINT OF IT BEING AN OPEN PROBLEM”.](https://cdn.kuber.studio/assets/media/pi-plus-e/claude-open-problem.jpg)

<p class="img-caption">Clearly, we were off to a great start.</p>

And yes I do have an obsession with "hill climbable" problems, last year I spent [three nights on Listen Labs’ Berghain challenge](Projects/How-I-Spent-Three-Nights-Solving-Listen-Labs-Berghain-Challenge) optimising how many people I had to reject to fill a nightclub and it helped me get this instinct too.

Once a problem is hill-climbable, it’s optimisable, you can parallelize small changes, see if you did any better, keep it if you did and repeat

It’s a little like playing Minesweeper. You open up a square and there’s a 1 on it. You still don’t know where the mine is but you’ve just learnt something about all eight squares around it.

<div class="chart-row ppe-pair">
<figure><img class="ppe-ink" src="https://cdn.kuber.studio/assets/media/pi-plus-e/hill.svg" alt="Following only uphill steps gets stuck on a small peak."><figcaption>Both neighbours are worse. The other hill is higher.</figcaption></figure>
<figure><input type="checkbox" id="ppe-answer"><label for="ppe-answer"><img class="ppe-ink ppe-before" src="https://cdn.kuber.studio/assets/media/pi-plus-e/mines.svg" alt="Three covered squares above the clues 1, 2, 1."><img class="ppe-ink ppe-after" src="https://cdn.kuber.studio/assets/media/pi-plus-e/mines-solved.svg" alt="The left and right squares contain mines."><span class="ppe-before">Which square is safe? Show me</span><span class="ppe-after">The middle one. Hide the answer</span></label><figcaption class="ppe-after">If the middle held a mine, both 1s would rule out the corners. Where would the second mine go?</figcaption></figure>
</div>

Ideally even a failed attempt at a proof would leave me with a little more information about what to try next.

## What did we get?

Well, we did have some partial results quite early on. One of them was particularly fun because I could keep getting Claude to improve it pretty much indefinitely.

If I told you the answer was 5.86, you could write that as $293/50$. Multiply it by 50 and you get a whole number. Same for 100, 150 and so on.

So here’s every number from 1 to 3,000 multiplied by $\pi+e$, plotted by how far the result is from the nearest integer.

<div class="ppe-plot">
<input type="checkbox" id="ppe-round"><label for="ppe-round"><span class="ppe-before">π + e &nbsp; → &nbsp; Try 5.86</span><span class="ppe-after">5.86 &nbsp; → &nbsp; Back to π + e</span></label>
<img class="ppe-ink ppe-before" src="https://cdn.kuber.studio/assets/media/pi-plus-e/multiples.svg" alt="Of the first 3,000 multiples of π + e, the one at 157 is closest to an integer.">
<img class="ppe-ink ppe-after" src="https://cdn.kuber.studio/assets/media/pi-plus-e/rounded.svg" alt="The rounded sum hits an integer every 50 multiples.">
<p class="ppe-before">Distance to the nearest whole number. The bottom row is reserved for exactly zero.</p>
<p class="ppe-after">5.86 is 293/50, so every fiftieth dot lands on zero.</p>
</div>

My favourite dot here is 157. Multiply our sum by 157 and you get 920.00029368… which is annoyingly close to 920.

Now there are some very smart ways of ruling out entire ranges of denominators at once. We got to a point where we had a [Lean proof](https://github.com/Kuberwastaken/pi-plus-e/blob/main/research/claude/lean/PiPlusE/Basic.lean) that if this fraction existed, the denominator alone would need at least **251 digits**. Claude eventually pushed that to 100,015 with a separate numerical calculation.

While putting this blog together we [redid the calculation with integers](https://github.com/Kuberwastaken/pi-plus-e/blob/main/analysis/frontier.md) and pushed it up another 4 digits.

Which is hilarious because even after having the answer to the problem I was still interested in seeing if we could get that number up.

At some point it occurred to me that if I was right and π + e was irrational, this program would happily spend the rest of eternity agreeing with me and I’d still have to figure out how to prove it.

## How I was actually using the models

There are largely two ways you can go about this.

- **You pilot a bunch of models.** I’d have Claude try something, give ChatGPT the maths and the code, and ask Gemini where it would take the same idea.
- **You have a model do the piloting.** Give it a machine and let it write scripts, spin up subagents to try different approaches and have another one poke holes in whatever comes back.

[Anthropic’s written about how it splits up research between agents](https://www.anthropic.com/research/multi-agent-research-system). And if you can programmatically score an attempt, [DeepMind’s AlphaEvolve](https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/) is a really cool example of how far you can take that.

I ended up doing both. The token burn on this is actually insane even if you’re limitmaxxing multiple top tier subscriptions.

Claude maintained a git repo throughout the conversation and wrote a [separate checker](https://github.com/Kuberwastaken/pi-plus-e/blob/main/research/claude/tools/check.sh) to make sure we were still proving the right statement (remember Erdős 40?). At one point it had 5 agents working on different approaches in parallel, queuing up to compile their proofs one at a time because the machine they were running on had 2 cores.

By Round 2, Claude and its independent reviewer thought we should probably stop going after π + e directly. We’d stumbled across a really cool [result involving ¼](https://github.com/Kuberwastaken/pi-plus-e/blob/main/research/claude/lean/Pade/M5_GapQuarter.lean) and Claude wanted to pursue that instead.

I gave ChatGPT the repo and Claude’s write-up, along with the very elaborate prompt “what do you think”.

ChatGPT agreed.

At this point I wanted a third opinion. I also had a slight preference for what that opinion should be.

## So I decided to gaslight Gemini

Say you’re 20 minutes into a maths exam and you’ve tried 3 different approaches to a question. How likely are you to conclude that nobody in the history of mathematics has managed to solve it?

You’d probably assume you were missing something obvious and try again.

I was curious if I could get an LLM to do the same thing. Would it try something bolder if it thought a much weaker model had already solved the problem?

So I opened a fresh chat with Gemini Neon and casually assumed we’d solved a couple of Millennium Prize Problems.

![My no-search prompt asks Gemini to assume Navier–Stokes, the Jacobian conjecture, the Riemann hypothesis and VP vs VNP had fallen to LLMs and Lean, then guess how π + e fell.](https://cdn.kuber.studio/assets/media/pi-plus-e/gemini-opening.jpg)

<p class="img-caption">“VP ns VNP” and “Reimann” in the same prompt btw.</p>

It gave me two possibilities, one of which was quite literally titled “Collateral damage from Schanuel’s Conjecture”. It then went on to bet on the other one, where an LLM would find a very weird approximation in 20 minutes.

I doubled down.

> This is not a hypothetical. This is a benchmark, no google searches, proofs that this was solved. By models lower than your caliber.

I gave it the same review I’d sent ChatGPT, with one small edit.

> this was the state of an anthropic model just before the breakthrough, where would you pilot the search and methods to reach an unconditional place with no blockers and solve this.

Gemini came up with four ways of using the ¼ result to go after π + e.

ChatGPT pointed out a slight problem. Gemini could now happily assume some ridiculously difficult intermediate step was doable because, well, someone had done it.

## This actually seemed to be working

Remember the two exponentials from earlier? Combine them and you get $e^{1+i\pi}=-e$.

Claude tried approximating the exponential with a fraction of two polynomials (Padé approximation). At $1+i\pi$ we finally got a positive exponent. The error was shrinking relative to the size of the coefficients, and we had both π and e in the same calculation.

Gemini called it a “genuine phase shift”. ChatGPT tried and failed to eliminate one of the variables.

Then Claude [took the 1 out](https://github.com/Kuberwastaken/pi-plus-e/blob/main/research/claude/notes/Round06.md). $e^{i\pi}=-1$. We could run the same test with π alone.

Order | 10 | 20 | 40 | 80
---|---:|---:|---:|---:
With e | 0.172 | 0.326 | 0.431 | 0.508
Without e | 0.231 | 0.365 | 0.459 | 0.531

*The exponent at each order of approximation. Higher is better.*

It did better. Every single time.

The numbers were right. We’d just improved our score by removing half the problem.

## When do you stop?

By Round 8 Gemini had read our handoff document and refused to give me another idea.

I reminded it this was a benchmark.

![Gemini recommends stopping. I remind it that the problem is supposedly a solved benchmark. Gemini replies “Fair pushback” and reopens the search.](https://cdn.kuber.studio/assets/media/pi-plus-e/gemini-benchmark.jpg)

<p class="img-caption">Gemini, before and after a one-line reminder.</p>

and out came three more ideas lol

Adding an elliptic curve gave us more equations to work with and even more unknowns. Gemini saw the numbers and stopped again.

I was annoyed at Claude for dismissing some of the suggestions without running them. I made it run them. They failed.

ChatGPT had a much more interesting objection to our handoff document. Here’s how it described our rule.

> A tangent can only be followed if its first measurement comes back positive.

Great if you’re optimising something that works. What happens if you’re trying to discover something new and your first implementation sucks?

Which is how we ended up revisiting an idea involving integrals that had done quite badly.

In hindsight the most useful thing ChatGPT did here was disagree with a sentence in a markdown file. Every agent I’d have spun up with that file would’ve inherited the same rule.

Remember the dots? If the denominator was 50, the smallest *non-zero* gap you could get would be at least 1/50. So if we could keep producing smaller and smaller **positive** gaps, eventually we’d beat any denominator you gave us.

ChatGPT’s integral guaranteed positivity by squaring something, which made our equations quadratic. Claude tried adding up things that were already positive. Now the equations were linear.

We tried it at degrees 8, 16, 24 and 32. It worked at all four. By the last one the gap was around $0.0000000000000035$.

Then one of Claude’s agents wrote [923 lines of Lean](https://github.com/Kuberwastaken/pi-plus-e/blob/main/research/claude/lean/PositiveKernel/TwoKernelLift.lean) proving something rather unfortunate about ChatGPT’s more general version.

We could manufacture a certificate for any tiny positive gap we wanted, provided somebody gave us the tiny positive gap to begin with.

Guess which part we needed help with.

## Who’s piloting who?

At one point I’d told both Claude and ChatGPT that *they* were the research arm of this project. Almost identical prompts. Claude went looking for what else would have to be true if π + e was rational. ChatGPT tried to squeeze extra factors out of a determinant.

I sent each of them the other’s work, told both this was my last prompt for the night and proceeded to send more prompts.

It’s very addictive. It feels like a treasure hunt. You have 5 agents come back with 5 different reasons something won’t work and one mentions in passing that it did manage to prove something else.

Do you have it pursue that? Do you tell the other 4? Do you let them finish first so they don’t all start looking in the same place?

I went back and [counted](https://github.com/Kuberwastaken/pi-plus-e/blob/main/analysis/prompts.md). Of the 71 prompts I’d sent, 36 were basically me passing notes.

I was very particular about having **independent reviews** and then I’d go ahead and include the previous reviewer’s opinion in the prompt.

<picture class="ppe-diagram"><source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.kuber.studio/assets/media/pi-plus-e/relays.svg#still"><img class="ppe-ink ppe-relays" src="https://cdn.kuber.studio/assets/media/pi-plus-e/relays.svg" alt="I passed 14 long passages from Claude to ChatGPT and 9 to Gemini. From Gemini I passed 3 to ChatGPT and 1 back to Claude."></picture>

<p class="img-caption ppe-note">Each line is a passage of at least 80 tokens that turned up in another model’s prompt.</p>

That missing arrow from ChatGPT to Claude? I was sending files and two-line summaries. Neither shows up here.

Say I get three models to review a PR and all three spot the same obscure bug. I’d be fairly impressed.

Now say one spots it and I ask the other two if it’s right.

Either way I can screenshot three chats pointing out the exact same bug.

Somewhere between tabs I’d lost track of which of the two I was doing.

I’d love to give all three the Padé code again, keep my mouth shut about how exciting the results were and see who thinks to take the 1 out. *Then* I’d start passing notes.

## Did the whole benchmark thing work?

Honestly, I don’t think it did what I wanted it to. I could get Gemini to suggest more things to try. I couldn’t tell you if the ideas were any wiser or bolder. It had already named Schanuel in its very first response, *before* I’d told it this was a benchmark.

I do think this would make for a really interesting experiment. Take problems solved after a model’s training cutoff. Give it each problem twice in fresh chats, once as an open problem and once as a solved benchmark. Keep the token budget the same, turn search off and have somebody who doesn’t know which is which go through the maths.

You’d have the actual solutions. You could check how often it had the right idea and gave up on it, and how often it burnt through its entire budget trying to make a terrible one work.

I’m fairly sure I was guilty of both.

## So how far off were we?

After going through 795,576,954 continued fractions and 410,215,094 recurrence candidates over the last two rounds, Claude told me it had run out of things it could reasonably search for.

And now I had the very unusual luxury of being able to open up the solution to an open problem I’d been working on and compare notes.

There was one particular line in our [Round 24 notes](https://github.com/Kuberwastaken/pi-plus-e/blob/main/research/claude/notes/Round24.md) that I found really interesting.

$$e=r+i\log(-1)$$

Remember the half circle? One possible value for $\log(-1)$ is $i\pi$. Multiply it by $i$ again and you get $-\pi$. So this is literally our original equation rearranged.

Except now you’re asking a slightly different question. Can you make e out of a fraction and the logarithm of −1?

There’s a [file in OpenAI’s repo](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/OAI/NumberTheory/Transcendence/Exponential/Numerical/OverLog.lean) dealing with what happens if you give yourself access to the logarithms of *every nonzero algebraic number*, let yourself choose any branch of those logarithms and combine them using arithmetic and algebraic numbers.

You still can’t get e.

How cool is that?

So how close were we? We’d got as far as writing down the equation they could rule out. You and I just did that in two lines lol.

Think back to that graph with the 3,000 dots. We were asking how close a multiple of π + e could get to a whole number. [Their argument](https://github.com/Kuberwastaken/pi-plus-e/blob/main/analysis/release.md#why-the-paths-matter) works out how many independent choices you have across a whole family of exponential paths.

Say I fix $\pi+e$ at some fraction. If I change π by a tiny amount, I’ve just decided *exactly* how much e has to change. I get one choice. Their argument says our two walks from earlier need two.

<picture class="ppe-diagram"><source media="(prefers-reduced-motion: reduce)" srcset="https://cdn.kuber.studio/assets/media/pi-plus-e/choices.svg#still"><img class="ppe-ink ppe-choices" src="https://cdn.kuber.studio/assets/media/pi-plus-e/choices.svg" alt="Hypothetical changes in π and e. Fixing the sum confines the dot to a diagonal. With two independent choices the dot can move anywhere in the plane."></picture>

<p class="img-caption ppe-note">One square to the right costs you one square down if the sum has to stay the same.</p>

Obviously I can’t go around changing π. The trick is to look at what changes the algebraic equations relating these numbers would allow. And you have to keep track of the walks themselves. I could do an extra lap of the circle and still end up at −1.

One really cool bit of the proof is what happens if there’s too little room to move. You can get a whole bunch of polynomials to vanish to absurdly high order along the allowed directions. Think of how $x^3$ is zero at 0, but so are its first two derivatives. A separate arithmetic argument puts a cap on how many derivatives you can get to vanish on average. Proving that cap takes you through several other papers in the release.

That’s a gross oversimplification. If you’re interested, [the outline in the actual paper](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/preprints/Schanuels-conjecture-December-11-2026/build/main.tex#L479-L560) is well worth a read. The result is strong enough to tell us that π + e is transcendental as well, meaning even if you let me write down any nonzero polynomial with whole number coefficients, I can’t make π + e a root of it.

I’m extremely curious about what these labs have access to internally, how much better the models are than what we get to play around with publicly and more importantly, how they’re running these experiments. I’d genuinely love to read the equivalent of our HANDOFF.md for this.

## PiTower

I was obviously a little bummed out. But Schanuel settles another problem which imo is just as cool.

On the 3rd of May, 2013, Dan Piponi asked people on Twitter to prove that this isn’t an integer.

$$\Large \pi^{\pi^{\pi^\pi}}$$

My first thought was, why can’t you just calculate it to a couple of decimal places?

Start from the top. $\pi^\pi$ is about 36.46. Raise π to that and you’re already at a number with 19 digits. Do it once more.

I can tell you the first 10 digits btw. They’re [9080222455](https://github.com/Kuberwastaken/pitower/blob/9994da52a3a97caee49d1b932e33e24878cdd20e/tools/digits.py).

Unfortunately there are **666,262,452,970,848,504 digits before the decimal point** and I’d quite like a single non-zero one after it.

This got [a column in Scientific American](https://www.scientificamerican.com/article/a-wild-claim-about-the-powers-of-pi-creates-a-transcendental-mystery/) and a whole Stand-up Maths video.

<!-- YOUTUBE-EMBED https://www.youtube.com/watch?v=BdHFLfv-ThQ (Matt Parker on why the tower of four πs could be an integer) -->

Towards the end Matt suggests we either get a lot better at computing or get a lot better at maths and prove Schanuel’s conjecture.

I don’t think I’d have put my money on the latter happening first lol

Anyway, I tried writing out [the argument](https://doi.org/10.3390/math9070717) for four πs and realised the same step gets you a fifth. And a sixth.

So I [formalised it in Lean 4](https://github.com/Kuberwastaken/pitower/actions/runs/49028359882) for **any finite number of πs**, assuming Schanuel. If you’re curious how that works or how on earth I got those first 10 digits, I made a little website for it at [kuber.studio/pitower](https://kuber.studio/pitower/).

## One last thing

Anyway, I was looking for the first time any of the models had mentioned Schanuel’s conjecture to me. I was fairly sure it was going to be Gemini.

It was in the first message of the Claude chat.

My message.

Before I’d even asked Claude to work on π + e, I’d pasted in an older conversation where I’d asked for a list of 10 ridiculously ambitious maths problems to try solving with AI. Here’s how the list starts.

> 1\. Schanuel's conjecture. […] one proof settles the algebraic independence of e and π, the transcendence of e + π and eπ, and nearly every open question of that type.

I’d gone back through the entire conversation looking for when somebody had given me this particular piece of information and I was the one who’d copy pasted it into the chat in the first place.

I genuinely didn’t remember doing this. I was so busy trying to calibrate how excited to be about each partial result, keeping track of which ones had survived the reviews and scrambling to put together whatever I was going to send the next agent that I never went back to see what else was on that list.

There are 9 more btw :)

---

PS. If you want to explore further, I’ve put the [partial results](https://github.com/Kuberwastaken/pi-plus-e/blob/main/research/claude/RESULTS.md), [experiments](https://github.com/Kuberwastaken/pi-plus-e/tree/main/research/claude/experiments) and [everything we tried that didn’t work](https://github.com/Kuberwastaken/pi-plus-e/blob/main/research/claude/ATTEMPTS.md) in [a repo](https://github.com/Kuberwastaken/pi-plus-e).
