---
layout: article
title: "What a Shop Drawing Review Checks"
description: "A fabricator sends a submittal and asks a licensed engineer to review it. This article describes what that engagement covers, what responsibility it does not transfer, and the five findings that recur most often."
related:
  - "ai-checking-work"
  - "cold-formed-steel"
service_page: "/shop-drawing-review/"
---

A fabricator builds a product well, a general contractor or an owner asks for engineering confirmation, and the fabricator sends me a set of shop drawings. This is one of the most common engagements I take. It is also the engagement whose scope people misunderstand most often, and they misunderstand it in two opposite ways.

Some people believe that a review makes the reviewing engineer responsible for the assembly. Others believe that a review is a formality that produces a signature. Both beliefs cause problems later in the project, so this article sets out what the engagement covers.

## What the engagement is

A shop drawing review confirms that what the fabricator intends to build satisfies the governing code and agrees with the design intent for the project.

Both parts of that statement are necessary. The code part is objective: the assembly either has the capacity for the loads that apply to it or lacks that capacity. The design intent part depends on documents outside the submittal, which are the project drawings, the specification, and the assumptions that the engineer of record made when specifying the assembly.

The review does not transfer responsibility for the fabricator's means, methods, sequences, or field dimensions. It also does not make the reviewer the engineer of record for the structure to which the assembly attaches. These boundaries are standard across the industry, and I state them in writing in every review response.

## The order in which I check a submittal

**I check the loads first on every review.** If a load is wrong, every number calculated from it is wrong, so I confirm the loads before I review any member capacities. I establish which wind, snow, seismic, and live loads were applied, which site conditions and exposure they were derived from, and which code edition the authority having jurisdiction has adopted.

I find the largest errors in this step. An open structure analyzed with the pressure coefficients for an enclosed building has loads that are wrong by a substantial margin. A submittal prepared to a code edition that the jurisdiction has not adopted is likely to be rejected.

**I check the members and connections second.** I compare capacity against demand for each element shown, and I examine the connections at least as closely as the members. In my experience the members are usually adequate and most of the problems are in the connections.

**I check the load path out of the assembly third.** Every assembly delivers reactions into another element: a slab, a roof structure, a wall, or a foundation. A submittal that ends at the base plate covers only part of the load path. If the reactions exceed the capacity of the receiving structure, the installation is inadequate even when the assembly itself is adequate.

**I check internal consistency last.** I confirm that the sections agree with the plans, that the schedules agree with the details, and that the dimensions close. This is literal cross-referencing across a hundred pages, and it is the work I described in the article on [using artificial intelligence to check an engineer's work](/articles/ai-checking-work/). An artificial intelligence program applies the same comparison to every page of the submittal. I evaluate every discrepancy that it reports, and most of them prove to be harmless.

## The five findings that recur

**Member sizes that differ from the design.** The fabricator made a substitution for availability or cost, sometimes for good reason, and the submittal shows the substitute member without demonstrating that it is equivalent.

**Connections detailed differently than the design assumed.** The analysis assumed a moment connection and the detail shows a shear tab, or the reverse. This difference changes the distribution of forces through the whole assembly, and a reviewer finds it only by comparing the detail against the assumption used in the calculation.

**Missing bracing.** The member is adequate for the unbraced length used in the analysis, and the bracing that provides that unbraced length does not appear anywhere in the submittal.

**Welds that cannot be made in the position shown.** The detail is correct as drawn, and the welder cannot physically reach the joint once the assembly is erected in the intended sequence. I find this condition by reading the drawing the way a fabricator reads it.

**Dimensions that do not close.** The plan and the section disagree, or a string of dimensions does not sum to the overall dimension. This condition is usually harmless, but in some submittals it indicates a real geometry error.

Cold-formed steel members can show all five of these findings. Manufacturer capacity tables for [cold-formed sections](/articles/cold-formed-steel/) are correct for the conditions for which they were developed. Those conditions are frequently different from the span, loading, or end conditions on the project being reviewed, so I check those tables before I rely on them.

## What the review response requires

I sort the findings into two categories, and the category determines what the fabricator has to do with each finding.

**Items requiring resolution** are conditions for which I cannot conclude that the assembly is adequate. The fabricator should not proceed with work on those elements until the items are addressed. For each item I cite the drawing, the provision to which the item relates, and the action that would resolve it.

**Comments** are observations that do not affect adequacy. Examples are a dimension that should be clarified, a note that harmlessly contradicts another note, and a detail that would be easier to build a different way. I offer these observations, and the fabricator may adopt or disregard them.

When the fabricator has resolved the required items, I issue a stamped letter of review. When the items cannot be resolved within the current design, I tell the client that the submittal needs redesign. Redesign is a separate engagement, and I do not include it in a review.

If you have a submittal that needs engineering review, the scope, the deliverable, and what to send me are set out on my [shop drawing review page](/shop-drawing-review/).
