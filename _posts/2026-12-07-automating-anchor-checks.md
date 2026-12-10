---
layout: article
title: "Automating Anchor Checks Across Many Configurations"
description: "Anchor design is a short calculation that engineers repeat many times with different inputs, which makes it suitable for automation. This article describes what an embedment sweep or an edge distance study gives a contractor that a single check does not."
related:
  - "concrete-anchorage-failure-modes"
  - "calculator-as-deliverable"
service_page: "/sap2000-ai-automation/"
---

An earlier article described the failure modes that govern [anchorage to concrete](/articles/concrete-anchorage-failure-modes/). It explained that edge distance, spacing, and the cracked or uncracked state of the concrete usually have more effect on the result than the size of the anchor. Because the governing variables are geometric, a client usually needs to know which geometries are acceptable, and a single result for one geometry is rarely enough.

An anchorage check is a short calculation with many inputs, and an engineer repeats it many times with different values. Calculations of that kind are well suited to automation.

## What a single run provides

A conventional anchor check produces one demand to capacity ratio for one configuration and identifies the failure mode that governs. If the configuration fails, the check does not show which configuration would pass. The engineer changes an input and runs the check again, and engineers commonly do this two or three times and accept the first configuration that passes.

Two or three runs are enough to find a passing design, and a sweep of eighty runs also shows which variable the result is sensitive to, how much margin the passing configuration has, and how close the adjacent configurations are to failing.

## What a sweep contains

The most useful sweeps vary the quantities that a contractor can change on site.

An embedment sweep keeps the anchor pattern fixed and varies the depth, which shows the depth at which the governing mode changes from concrete breakout to steel failure. That depth is useful to know, because a design governed by steel behaves more predictably under overload than a design governed by breakout.

An edge distance study varies the position of the anchor pattern relative to the free edges. The result is usually a map with fairly sharp boundaries between three regions: a region where the anchorage has ample capacity, a narrow band where it is marginal, and a region where no reasonable anchor is adequate. A contractor can use that map far more easily than a single dimension that has to be achieved exactly.

A diameter comparison across a family of anchors at a fixed geometry frequently demonstrates the conclusion of the earlier article on anchorage failure modes directly. The demand to capacity ratio changes very little from one diameter to the next, because concrete breakout governs, and the breakout strength does not depend on the anchor diameter in tension and increases only slightly with diameter in shear.

## How a sweep changes the exchange with the contractor

Without a sweep, a contractor or a fabricator asks whether a configuration will work and I answer yes or no. The contractor then asks again three days later, when the condition in the field differs from the drawing. With a sweep, I give one answer in the form of a range: any anchor in this family at this embedment is adequate at any location that is at least a stated distance from an edge. I also state what happens if the contractor cannot achieve that distance.

A range is a more useful deliverable for the contractor and for me. It still applies when the actual edge distance is smaller than the dimension on the drawing. It does not require a new engagement each time a dimension changes, and it allows the contractor to determine whether a field condition is acceptable without sending me another question.

This is the same approach as the [parametric calculator](/articles/calculator-as-deliverable/) described in an earlier article, applied at a smaller scale and without developing a product. I perform the calculation once for a defined range of configurations, and the contractor can then check later field conditions against that range without a new calculation.

## A hazard in the automation itself

Automating this kind of check introduces a specific hazard, and I describe it here because it produces incorrect results without any error message.

In the anchor design software I use, the design code and the unit system are stored in a different part of the file from the geometry and the loads. A person working in the interface does not see that separation, because the interface keeps the two parts consistent. A program that generates the input files has no such safeguard. The program can write a file whose loads are in one unit system while the file declares another unit system, or a file whose geometry was set up under one design code while the file declares a different design code.

Neither condition produces an error message. Each produces a complete, professional-looking report whose results are wrong by some factor. A reviewer who does not already suspect the error is unlikely to find it. For that reason, my sweep generator writes the design code and the unit system explicitly into every file it produces. The first check I make on any new batch is that one configuration run through the automation matches the same configuration built by hand in the interface. If the two results disagree, I do not use any result from the batch.

That check takes ten minutes per batch, and I perform it on every batch before I use any result from the batch in a design that I sign. I use the script only to perform the arithmetic. I confirm that the arithmetic answers the correct question, review the results, and remain professionally responsible for them.

If you have a repeated anchorage condition, an equipment line that mounts to concrete in many configurations, or a design that keeps failing by a small margin, I can calculate the range of configurations that are acceptable for your condition. I do that work as part of my [analysis automation practice](/sap2000-ai-automation/).
