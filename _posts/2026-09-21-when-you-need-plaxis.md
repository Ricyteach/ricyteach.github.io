---
layout: article
title: "When a Project Needs PLAXIS"
description: "PLAXIS is a capable program that many geotechnical problems do not require. This article describes when established hand methods are appropriate, when soil-structure interaction requires finite element analysis, and why the engineer must justify the soil model and its parameters."
related:
  - "what-is-cande"
  - "ground-improvement"
service_page: "/geotechnical-fea/"
---

PLAXIS is a geotechnical finite element program that is available in 2D and 3D versions. It models soil as a continuous material with realistic stress-dependent behavior, together with the structures in and on the soil, the groundwater, and the sequence of construction. It is a capable program, and I use it regularly in my [geotechnical finite element work](/geotechnical-fea/). Many problems do not require it, and I tell a client when that is the case, because a full finite element analysis of a problem that does not require one increases the fee for an answer that a simpler method provides.

## Problems that do not need PLAXIS

Engineers have solved most routine geotechnical problems with closed-form methods, design charts, and limit-equilibrium analysis for decades, and those methods remain appropriate. The bearing capacity of a spread footing, the settlement of a simple foundation on reasonably uniform soil, and the stability of a straightforward slope can all be evaluated with established hand methods and dedicated slope-stability programs. For these problems, a finite element analysis adds cost and gives the engineer no better understanding than the established methods provide. When a design chart or an established hand method covers the problem, I use that method for the design.

## Problems that need PLAXIS

The cost of a PLAXIS analysis is justified when the problem includes interactions that simpler methods cannot represent accurately. The following kinds of problems meet that condition:

- Soil-structure interaction occurs in a deep excavation with bracing or tieback anchors, a tunnel, a complex retaining system, and an integral abutment. In each of these, the soil and the structure apply load to each other, and the result depends on their combined stiffness.
- Some designs are controlled by deformation. Limit-equilibrium analysis provides a factor of safety against failure, but it cannot predict how much the soil or the structure will move. When tolerable settlement or wall deflection controls the design, the engineer uses finite element analysis, because it computes displacements.
- Staged or time-dependent problems include an embankment built in lifts over soft ground, consolidation settlement that develops over months or years, and loads applied in a sequence that changes the result.
- A slope whose design is controlled by its deformation, or whose failure mechanism does not follow a slip surface that a limit-equilibrium search can find, requires a continuum analysis.

## The soil model and its parameters

A program of this kind produces a result and well-rendered graphics from any set of inputs, including inputs that the soil data do not justify. The quality of the analysis depends on the soil constitutive model and its parameters. A simple Mohr-Coulomb model is adequate for some problems and badly misleading for others, where a Hardening Soil model or another advanced formulation is needed to represent how stiffness changes with stress and strain. The engineering work consists of choosing the model and justifying the parameters, ideally against the actual soil data, before PLAXIS performs the calculation with those inputs.

## How PLAXIS relates to the other analysis programs

PLAXIS is a general-purpose geotechnical finite element program. [CANDE](/articles/what-is-cande/) is a specialized finite element program for buried structures. The two programs are based on the same physics. CANDE has historically been the program that most engineers use for buried structures, because the American Association of State Highway and Transportation Officials (AASHTO) mentions it by name in its bridge design specifications, and because it is free to use. PLAXIS is equally appropriate for a buried structure. Part of scoping a job is determining which program the problem requires. PLAXIS also complements the geotechnical work described in my earlier articles. I might model [improved ground](/articles/ground-improvement/) directly to predict its settlement, or run a continuum analysis to corroborate a [laterally loaded shaft](/articles/laterally-loaded-piles/) result in unusual soil.

If someone has told you that your project needs finite element geotechnical analysis, I recommend confirming that the project requires it. Some projects do require it, and for those projects the analysis is the right use of the budget. On other projects a design chart and a few hours of hand calculation are sufficient.
