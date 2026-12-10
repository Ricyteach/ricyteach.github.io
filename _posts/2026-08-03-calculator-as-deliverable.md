---
layout: article
title: "Sometimes the Calculator Is the Deliverable"
description: "Some clients need a design tool that their staff can run for every order. This article describes what a parametric structural calculator is, why it is harder to build than a one-off analysis, and when a client should have one built."
related:
  - "ai-toolkit"
  - "sap2000-ai-tool"
service_page: "/structural-engineering/"
---

Most engineering engagements end with a stamped set of calculations for one specific project. Some of my engagements end with a different deliverable: a design tool that the client and the client's own customers run for each new order without returning to me each time.

## The idea

Consider a company that sells the same kind of structure in many variations, such as a carport line, a sign or scoreboard product, or a racking system. Each order has different dimensions, a different site, different wind and snow loads, and a different jurisdiction, but the engineering for every order is the same set of checks applied to different numbers. Paying an engineer to repeat that analysis by hand for every order is slow and expensive. The alternative is for the engineer to do the engineering once, thoroughly, and record it in a calculator that produces a correct, defensible design for any valid combination of inputs.

I have built several of these calculators. Each one takes a configuration, which consists of the geometry, the loads, and the applicable code, and returns the member sizes, the connections, and the foundations. The calculator performs the checks of a full structural analysis, and the user enters the configuration on a simple input screen. The client's sales or engineering staff can quote and design in minutes instead of waiting days for a one-off analysis.

## Why a calculator is harder to build than a single design

A calculator that anyone can run is much more demanding to build than a single stamped calculation, for the following reasons.

When I design one structure, I apply judgment at every step. A calculator has to apply that judgment automatically to inputs that I have not personally seen. I therefore have to bound and validate every input, and I have to program the calculator to reject any case outside the range it was designed for, so that it does not produce a wrong answer without warning. The most difficult engineering task is to define the limits within which the calculator is permitted to operate and to confirm that it stays within them. Encoding the relevant code provisions correctly across an entire market, with different wind, snow, and seismic conditions, is a substantial effort in itself. I also keep the calculator under version control and document it, because a calculator whose answers change between revisions without a record is a liability to the client.

When the calculator is built correctly, it performs the engineering within clearly defined limits, and I am professionally responsible for its results within those limits in the same way that I am for any other deliverable.

## Where the automation work contributes

The tooling I have built for my own practice is most useful on this kind of project. My [SAP2000 and broader automation work](/articles/ai-toolkit/) allows me to produce a verified structural model from a design description quickly and reliably, and that same capability makes it practical to build and validate a parametric calculator across an entire product line. To confirm that the calculator agrees with first-principles models at the extremes of its input ranges, I run the underlying analysis for many input combinations. Before I had this automation, that number of runs was too tedious to be practical.

If you sell a repeatable engineered product and you are paying for the same analysis on every order, a calculator may be the most useful thing I can build for you, because your staff can run it for each later order within its defined limits. I build these calculators as part of my [structural engineering services](/structural-engineering/).
