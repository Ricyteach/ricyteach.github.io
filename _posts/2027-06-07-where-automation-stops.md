---
layout: article
title: "Where I Stop Automating"
description: "This closing article on tooling describes the specific decisions that remain with the engineer: what the structure is, which soil model to use, whether a result is believable, and who is responsible for the result. The tooling has not made those decisions faster, and they are the service that a client engages an engineer to provide."
related:
  - "ai-toolkit"
  - "calculation-package"
service_page: "/sap2000-ai-automation/"
---

The articles in this series have described many tools: tools that generate model input, operate programs that cannot be scripted, run analyses across ranges of inputs, produce drawings from code, and read calculation sheets that nobody wants to change.

This closing article describes the specific work that I do not automate. My use of the tooling is defensible only if that limit exists in practice, and a reader can judge that only from a specific description.

## Deciding what the structure is

None of the tools I have built is used in this decision, and I do not expect to build a tool that makes this decision.

Before I build a model, I have to decide what is being modeled. A contractor sends photographs, a partial set of drawings from 1974, and a description of the intended work. Between receiving that information and running an analysis, I make a judgment about what the structure actually is: which elements resist load, which elements are present but resist none, what path the load follows, what supports the structure now, and whether that support mechanism will still exist after the work.

That judgment determines every later step of the analysis. I frequently have to make it with incomplete information, and it cannot be reduced to a calculation. Two competent engineers can examine the same building and identify different load paths, and they resolve the difference through discussion and engineering judgment.

## Choosing the soil model

Geotechnical work requires a similar decision, and in geotechnical work the choice is explicit and its consequences are large.

A finite element analysis of soil requires a constitutive model and its parameters. A simple model is appropriate for some problems and gives badly misleading results for others. An advanced model represents stiffness behavior more accurately and requires parameters that the geotechnical report may not contain. Choosing between the models, and justifying the parameters against the data that actually exists, is the engineer's work in the analysis. After the engineer has made those choices, the software solves the resulting system of equations.

I cannot automate that choice, because it depends on what the soil data supports, which results the design is sensitive to, and how much conservatism the situation warrants. Each of those is a separate judgment, and the third depends partly on consequences that are unrelated to the soil.

## Deciding whether a result is believable

Of the decisions described in this article, this one is the most important in daily practice, and it is the one people underestimate.

Every program I use produces a result whether the input is sound or unsound. A program will display a well rendered deflected shape for a model with a support in the wrong place, a plausible thrust for a buried structure whose backfill modulus is substantially wrong, and a set of member ratios that all appear acceptable for a frame that was never loaded in the governing direction.

The program gives no indication that such a result is wrong. The error is detected only when an engineer examines the answer and checks it against the physics: whether the deflection is possible, whether the total of the reactions equals the applied load, whether the moment diagram has the correct shape for the loading, and whether failure occurred where it should occur. That check takes little time.

Automation increases the importance of that check. When a batch produces eighty results overnight, nobody reads all eighty results carefully. I therefore make the check a fixed part of the procedure. I check the physics on a sample from every batch, I verify extracted numbers against what the program displays, and when the sample disagrees I treat every result in that batch as untrustworthy. I described that procedure throughout this series because the other tools are usable only when it is followed.

## Taking responsibility for the result

The remaining limit concerns professional responsibility, and it is separate from the technical limits described above.

When I sign a drawing or a calculation package, I am stating that I am professionally responsible for it. That responsibility covers the whole document, including the parts that the tools generated. An explanation of how the software works is not a defense for an error in the work. If the work contains an error, I am responsible for it to a licensing board and to anyone else who asks about it.

I consider that the correct arrangement, and it is the reason I build the tools the way I do. I design every tool so that its output can be checked independently, because I check that output before I sign the work. A tool whose results I could not verify independently would be useless to me however good its results were, because I would have no basis for signing the answer.

## What a client hires

The tooling has made the mechanical part of engineering considerably faster. Model assembly, file format handling, repeated runs, report formatting, and cross-referencing all take a fraction of the time they used to take, and that benefit appears in schedules and in fees.

The tooling has not changed the other part of the work. Deciding what the structure is, choosing how to represent the soil, recognizing that an answer is wrong, knowing which limit state actually governs, and taking responsibility for the result all take as long as they did before, and I do not expect them to become faster.

A client who engages me is paying for these decisions. The faster mechanical part is the reason I can accept the [smaller bounded work](/articles/small-projects/) that larger firms decline, and the reason a client can afford a parametric study. The deliverable documents my engineering judgment in enough detail for another engineer to [check it](/articles/calculation-package/), and I sign it as the engineer responsible.

I made the same argument near the start of this series, in [Beyond SAP2000: Building an AI Toolkit Across the Whole Deliverable](/articles/ai-toolkit/), and I apply it in my [analysis automation](/sap2000-ai-automation/) work and in every other part of the practice.
