---
layout: article
title: "What a Calculation Package Is For"
description: "A calculation package exists so that another engineer, a plan reviewer, or the author three years later can follow the reasoning and confirm it. A package that consists only of correct output tables can still fail review."
related:
  - "ai-checking-work"
  - "small-projects"
service_page: "/structural-engineering/"
---

A calculation package is an argument, addressed to a reader, that the structure is adequate. The engineer writes it so that a reader can follow the reasoning and check it. When a package is written only as a record that the work was done, plan reviewers often return it with comments stating that the reviewer cannot determine what was assumed.

I have written packages, reviewed other engineers' packages, and had my own packages returned with comments. Whether a package passes review depends on its organization to a greater degree than people expect, and the packages that pass review have a specific form.

## Who reads the package

A calculation package has three readers, and each reader has different questions.

The plan reviewer wants to confirm that the design satisfies the adopted code. The plan reviewer has limited time and no access to the model, looks for the loads, the governing checks, and the code references, and needs to find each one without reading the whole package.

Another engineer, reviewing for an owner or a lender, wants to know whether the analysis represents the real structure and whether the assumptions are defensible. That engineer will look at the model figures before the numbers.

The third reader is the author, three years later, when something on the project changes and someone asks whether the original design can accommodate the change. By that time the author has forgotten the details of the project and has only the package.

Any of those three readers can reject a package that contains correct engineering if the reader cannot follow the calculations.

## What belongs in it

**The package shows the load derivation.** The final loads alone are insufficient, because a reviewer cannot verify a number that appears without a derivation. The derivation includes the code and edition, the site parameters, the intermediate values, and the method by which each load was calculated. Reviewers read this section first, and it is the section that authors most often reduce to a summary table.

**The assumptions are written out as prose.** The package states what was assumed about support conditions, about the condition of existing material, about what the contractor will achieve in the field, and about which loads will and will not be present. I write the assumptions as ordinary sentences in plain language and list them together in one place. If the design depends on something that the reader would not guess, I state it in this section.

**The model figures show what was analyzed.** A screen capture of the actual model, with the supports, the members, and the applied loads visible, is more useful to a reviewer than pages of numeric output, because it is the only way to confirm that the analysis represents the structure on the drawings. Most of the serious errors I have found in other engineers' packages were visible in a model figure and were not visible in the results.

**The governing checks are identified as governing.** When a package contains every check performed and does not indicate which check controls, the reader has to determine the controlling check without help. I state which limit state governs, at which location, and with what margin.

**The references are to specific provisions.** I cite the section number of each provision that I check, because a reviewer cannot verify a general statement that the design complies with the applicable standard.

**The limitations are stated.** The package states what it does not cover, what remains the responsibility of others, and the conditions under which its conclusions cease to apply. This section protects every party to the project, and it is the section most often omitted from packages produced under schedule pressure.

## Why output tables alone fail

A package assembled from software output is a record of what the software computed. It contains no statement of the question that the analysis was meant to answer, and it presents every result with equal prominence. The reader has to reconstruct the engineering from the output.

A reviewer who has to infer the intent from the output takes one of two actions. The reviewer returns the package with comments asking for the content that should have been included, which costs a review cycle, or the reviewer approves the package without fully checking it. The second outcome is worse for every party, including the engineer who signed the package.

A written narrative placed in front of the calculations explains how the results answer the question, and it can be short. On a small job it can be two pages, and on the [small bounded work](/articles/small-projects/) I take on regularly it is often that length. The narrative states the question, the assumptions, the method, the answer, and the limits.

## The consistency problem

A package assembled over several weeks, through revisions, develops internal contradictions. A load that changed in the second week appears at its old value in an appendix. A member size that was increased is correct in the analysis and wrong in the summary. The code edition cited in one section differs from the edition used in another section.

These contradictions are clerical errors. A competent reviewer will find them, and finding them costs a review cycle and reduces the reviewer's confidence in the package. Checking a hundred page document against itself is [literal cross-referencing](/articles/ai-checking-work/), which software performs more reliably than a person reading the document. Of the checks that can be run before I issue a package, I consider this one the most valuable.

## The test I apply

Before I issue a package, I ask whether a competent engineer who has never seen the project could read it and arrive independently at the same conclusion without asking me anything.

If the answer is no, the package is incomplete, because a complete deliverable includes both the engineering and the information that another engineer needs in order to confirm the engineering.

I prepare packages that pass review, and I review other engineers' packages, as part of my [structural engineering services](/structural-engineering/).
