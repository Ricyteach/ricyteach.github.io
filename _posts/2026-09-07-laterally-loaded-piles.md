---
layout: article
title: "How a Pile Resists Lateral Load"
description: "Lateral load controls most sign and pole foundations. This article explains why hand calculations are insufficient, how LPile and GROUP solve the nonlinear beam-on-springs problem, and when each program is needed."
related:
  - "teaching-ai-file-formats"
  - "what-is-cande"
service_page: "/geotechnical-fea/"
---

A pile or a drilled shaft is a foundation element installed in the ground to reach firm material, and it has two functions. The first function is supporting vertical load, which is the function most people think of. The second function is resisting lateral load, and the lateral analysis is often the more difficult of the two. A tall sign on a single shaft, a sound wall, a traffic signal, a light pole, and a mast each apply relatively little vertical load to the foundation and a large horizontal force and overturning moment. For these structures, the governing design questions are whether the foundation will overturn and how far it will lean before it reaches that condition.

## Why a hand calculation is insufficient

Lateral pile behavior is difficult to analyze because the soil resistance is nonlinear and depends on how far the pile has already moved. When the shaft is pushed a small distance, the soil resists with a small pressure. When the shaft is pushed further, the resistance increases up to a limit, and beyond that limit the soil yields and provides no additional resistance. This relationship between soil pressure and pile deflection is called the p-y curve. It is different for soft clay, stiff clay, sand, and weak rock, and it changes with depth.

The accurate model is therefore a beam embedded in a series of nonlinear springs, each of which has its own force-deflection relationship. The pile bends, each spring resists according to how much it has deflected, and the solution is the deflected shape at which the pile and all of the springs are in equilibrium. This problem has no closed-form solution. Simplified rigid-pile methods such as the Broms method exist and are useful for checking the order of magnitude, but layered soils, flexible shafts, and combined axial and lateral loading require the full nonlinear solution.

## The two programs I use

Engineers solve this problem with software written specifically for it. For a single pile or shaft I use LPile, from Ensoft. LPile solves the nonlinear beam-on-springs system and reports deflection, bending moment, and shear along the full depth of the shaft. The p-y curves come from established models that are built into the program: the Matlock model for soft clay, the Reese models for stiff clay and for sand, and dedicated formulations for weak rock. The engineer selects the model for each soil from the soil report.

When piles are spaced closely in a group, a second effect appears. Each pile disturbs the soil that the adjacent piles depend on for support, so each pile in the group has less lateral resistance than an isolated pile. This reduction is represented with p-multipliers. GROUP, also from Ensoft, is the program written for this condition, and it analyzes all of the piles in the group together as one system. When the piles are closely spaced, I run GROUP instead of LPile so that the group reduction is included.

## An example: a pylon sign on a single drilled shaft

A pylon sign on a single drilled shaft is the clearest example. The wind load on the sign face, taken from ASCE 7, acts high above grade and produces a large overturning moment at the foundation. The axial load is negligible. The engineer takes the soil parameters from the geotechnical report, models the shaft in LPile, and determines the shaft depth and the reinforcement required so that the deflection stays within a tolerable limit and the concrete section, designed to ACI 318, has adequate bending capacity. For transportation structures, the loads and resistances are determined under AASHTO LRFD, and the underlying p-y method is the same. I have designed this kind of pylon foundation more than once, and the lateral analysis has almost always determined the shaft length and the reinforcement.

## How this article relates to my article on LPile input files

I have written before about [teaching a language model to generate LPile input files reliably](/articles/teaching-ai-file-formats/). That article described the LPile file format, and this article explains the engineering reason for running LPile. The automation produces the input file quickly, and the engineer selects the p-y models, accounts for group effects, and judges whether the result is physically believable. Lateral pile analysis is one part of a broader [geotechnical finite element practice](/geotechnical-fea/) that also covers soil-structure interaction for [buried structures](/articles/what-is-cande/) and continuum analysis for more complex site problems.
