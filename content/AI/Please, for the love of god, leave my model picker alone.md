---
title: "Please, for the love of god, leave my model picker alone"
literalDashes: true
tags:
  - AI
  - Artificial-Intelligence
  - GenerativeAI
created: 2026-11-30
modified:
---
There's a particular frustration that's been bugging me with most implementations of "auto" modes and fallbacks in AI harnesses.

It was the one thing I swore never to touch when working on [Claurst](https://github.com/Kuberwastaken/claurst) with exception of an auto-balancer implementation for free models, and even that was strictly about getting a reliable response, instead the "perfect" model.

Watching third-party harnesses roll out their own version of _"we'll pick the best model for your task, based on availability"_ has started to almost feel like a canon event and every time I see it, my eyes roll for one simple reason.

## It's a flawed concept

You *CANNOT* treat the average user of a developer product like the average user of AI -- most people using your harness were already in the know enough to find it, set it up, and adopt it in the first place.

It works for OpenAI or Anthropic *(and anthropic doesn't even do it)* because of a simple reason

here's a snippet from [a blog I wrote over a year ago](https://kuber.studio/blog/AI/How-People-use-ChatGPT-and-Why-You-Should-Care) analysing ChatGPT's audience from OpenAI's own numbers:

![Treemap chart from the earlier post: OpenAI classified conversations into categories - Practical Guidance 28.3%, Writing 28.1% and Seeking Information 21.3% make up nearly 80% of usage, while Computer Programming is a 4.2% sliver](https://cdn.kuber.studio/assets/media/model-picker/chatgpt-usage.jpg)

80% of ChatGPT's usage is Practical Guidance, Writing and Seeking Information.

That is *not* your audience, your user base _is_ that 4.2-7.5% sliver.

Anyone that pays for your tool, goes into the model picker to select a model (with scattered naming schemes, checkpoints and versions, no less) already has a good sense of the stakes and depth of their own query. They know when they want speed and when they want horsepower.

This goes double for web harnesses that switch models on timeouts for _paid_ subscriptions.

If someone pays you every month for model access, however scrappy the setup, don't silently reroute their queries. Genuinely throw an error or let them retry, a timeout is annoying but a worse output is just not acceptable.

## The Routing Dance is Broken by Context

Even setting user intent aside, the way we try to estimate prompt complexity is just as broken. Over the past couple of years, I've mostly seen two ways teams attempt this:

- **A classifier or model** inspecting the prompt's length, potential and surface ask, then routes it to a tier that supposedly fits.

- **A fast System 1 decision model** (the more recent trend) scores the prompt across task type, complexity, length, and other signals before dispatching it.

And both of them fail completely because of **context**.

Say if I lead with `"Hey go to kuber.studio/blog and follow the llms txt to set up the reader"`

the decision model has no context on how easy or complex that task is, if that llms.txt asks it to install or log into something specific or is it just implemented and a simple addition.

Or if I'm in a hurry for a meeting and I need a quick, high level answer to a work query

`"How many tickets were unresolved in the past month? Just give me the most common reason."`

The router has no context on how big our ticketing system is, so it's just as likely to spend a giant model on it as it is to under-allocate.

Or if I'm studying for an exam with multiple sources and attachments that's on my disk, on surface it's basic questions but I may be referring to very specific notes from a very specific book that a smaller model may completely miss.

It doesn't have that context when routing over the model.

and these aren't edge cases I'm cherry-picking or making up, they're everyday workflows that expose the core failure mode of every "auto" router with taking too few steps when precision matters, or burning time on too many steps when you just need an answer.

## Leave my Defaults Alone

Auto-routing makes sense for a general consumer chat box where nobody knows (or wants to know) what a checkpoint is. Load balancing makes sense on free tiers and that scenario.

For everyone else, the simple solution is right there: if I'm picking a model and I have default preferences, just... don't try to pull me into auto at all. Don't default me back into it after updates, and don't swap the model out from under me mid-request.
