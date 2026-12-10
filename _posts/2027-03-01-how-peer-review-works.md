---
layout: article
title: "What I Check When I Review Another Engineer's Design"
description: "This article describes the order in which I review a design, for people who are about to receive a review. It explains why I check the loads first, why most review comments are questions, and what I do when a package is unclear."
related:
  - "calculation-package"
  - "ai-checking-work"
service_page: "/structural-engineering/"
---

It is uncomfortable to receive a review of your engineering work. A person you have never met examines work you are responsible for, and the comments arrive as a list with little explanation of how the reviewer reached them. This article describes the order in which I perform a review and what I check at each step.

## I check the loads first

I check the load derivation before I look at anything else. If the loads are wrong, I usually stop the review at that point.

If the wind pressure is derived for the wrong exposure category, or the snow load omits drifting, or the seismic parameters were taken from the wrong site class, then every member check in the package, each a function of the load, is in error by the same proportion, even though each check was computed precisely. If I reviewed the member checks before the loads, I could spend the review verifying calculations that are based on an incorrect load.

The most consequential errors are also usually in the loads. An error in a member design tends to affect one location and to be modest in size. An error in a load affects the whole structure and can be large. Examples are an open structure assigned the pressure coefficients of an enclosed building, a roof designed for balanced snow with no drift case, and a foundation designed with strength level loads against an allowable bearing pressure. Findings of this kind require substantial redesign of the affected part of the structure.

## Whether the model represents the structure

Second, I check whether the analysis model represents the structure shown on the drawings.

I examine the model figures. I check whether the supports are the restraints that the connection details actually provide. A base plate with four anchors that is modeled as a fixed support may or may not be fixed, and the difference changes the moment distribution through the frame. I check whether members are modeled as continuous where the drawings show them spliced, and whether the model includes every element that will be built and excludes every element that will not.

At this step I also look for a structure analyzed in a convenient configuration that differs from the built configuration. Examples are a frame analyzed as a complete assembly although it is erected in stages, a member analyzed with lateral support that is installed later in the sequence, and a foundation analyzed with backfill on both sides when construction will place it on one side. In each of these examples, the analysis does not represent the configuration of the structure during construction.

If the package has no model figures, I cannot perform this step. That is the practical reason I [require model figures](/articles/calculation-package/) in the calculation packages I produce.

## The governing limit states

I examine the member checks only after these two steps. At this step I look mainly for checks that are missing, and I also check for errors in the checks that are present.

Arithmetic errors in a member check are rare in software output, and I find them easily when they occur. Missing limit states are common and difficult to find, because nothing in the package indicates that a check was not performed. The report for a cold-formed member that was checked for local buckling and not for distortional buckling appears complete. An anchorage checked for steel strength and not for concrete breakout shows a passing result. A beam checked for strength and not for deflection shows a passing strength check, although the beam may deflect more than is acceptable in service.

I therefore determine which limit states apply to each member, given its material and loading, and which of them appear in the package. I report as a finding each applicable limit state that the package omits.

## Agreement between the drawings and the calculations

The last technical step is to compare the drawings to the calculations. The reinforcement, the member sizes, the connection details, and the dimensions shown on the drawings are taken from the calculations, and the two documents often come to disagree during revisions.

This step is literal, tedious cross-referencing, and it is the step in which I use the [consistency checking tools](/articles/ai-checking-work/) I have written about, because a program checks every page of a hundred page package for contradictions with the same thoroughness. I treat every discrepancy the program reports as a question, and I do not report it as a finding until I have confirmed it. Most of the reported discrepancies are not errors. I report the ones that are errors as findings.

## What I do when something is unclear

Much of what I encounter in a review is neither clearly correct nor clearly incorrect. The package does not state what was assumed, and the result is consistent with two assumptions, one acceptable and one unacceptable.

I respond to that condition with a question, and for that reason most of my review comments are written as questions. A comment that asks what was assumed about the support condition at grid line four usually means that I cannot determine what was assumed and that I need to know before I can agree with the result.

A reviewer should not resolve an ambiguity by assuming the favorable interpretation and approving the work, and should not report the ambiguity as an error. I ask a question so that the designer can state the assumption and I can evaluate the result.

## How to receive a review

I offer two suggestions for receiving a review. I have been both the reviewer and the designer under review.

First, answer the question that was asked. A statement that the load is correct does not answer a comment that asks how the load was derived. The reviewer needs to see the derivation.

Second, treat a comment you disagree with as an indication that something in the package was unclear. If a competent reviewer read the package and reached the wrong conclusion about what you did, the package needs to state the approach more clearly. In some cases the right response is to explain why the approach is correct and to add to the package the sentence that would have prevented the question.

I perform independent reviews and peer reviews as a regular part of my [structural engineering services](/structural-engineering/), on small and large projects.
