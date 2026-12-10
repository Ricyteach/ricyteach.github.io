---
layout: article
title: "What CANDE Is, and When You Need It"
description: "A plain explanation of what CANDE is, when buried pipe and culvert work needs soil-structure interaction analysis, and what the program does and does not do."
related: []
service_page: "/cande-buried-structures/"
---

A request for a "CANDE analysis" of a buried pipe or culvert is a request for a soil-structure interaction analysis performed in one particular finite element program.

## What CANDE is

CANDE stands for Culvert ANalysis and DEsign. It is a finite element program written specifically for buried structures: pipes, culverts, and arches with soil over and around them. The program was developed from work for the Federal Highway Administration, and it has been the standard program for soil-structure interaction analysis of buried structures for decades. Unlike general structural software, CANDE models the buried structure and the surrounding soil as a single system that acts together.

## Why a buried pipe behaves differently from a beam

The intuitive way to analyze a pipe is to treat it as a ring or a beam, apply a load to the top, and calculate the response. That approach ignores the support that the surrounding soil provides, so for a buried structure it gives a result that is either seriously wrong or extremely conservative.

When a flexible pipe deflects under load, it pushes outward against the soil at its sides, and that soil pushes back. That side support is often the largest source of the structure's capacity. A rigid pipe behaves in the opposite way. It attracts load because it is stiffer than the soil around it. In both cases the soil is part of the structural system, and for that reason CANDE models the soil and the structure together.

## Projects that need the analysis

You need this kind of analysis when the soil-structure interaction determines the result. In practice those cases are large-diameter culverts and pipes, deep fill heights, shallow cover under live load, unusual installation conditions, and any structure that is flexible enough to depend on side support. The analysis applies to corrugated metal, reinforced concrete, thermoplastic, and fiberglass pipe, and to metal and concrete arches.

You probably do not need it for a small-diameter pipe under modest cover in standard conditions. For that pipe, established tables and simpler methods are adequate, and a full finite element model is more analysis than the problem requires. If I review your project and find that a simpler method is adequate, I will tell you before you pay for the analysis.

## Capabilities and limits of the program

CANDE models construction in stages. It adds the soil in layers in the order in which the contractor places it, because a buried structure is loaded incrementally as the backfill is placed around it. It uses soil models that represent how soil stiffness changes with stress and confinement, and it calculates the deflections, thrusts, and moments in the structure under realistic conditions.

CANDE does not make engineering judgments. The engineer selects the soil properties, sets the installation assumptions, and interprets the results, and the accuracy of the analysis depends on those inputs and on that interpretation.

## Buried-structure work for smaller firms

I regularly do [buried-structure work](/cande-buried-structures/), and much of it comes from smaller firms that have an occasional culvert or pipe problem and no reason to keep a soil-structure interaction specialist on staff. If that describes your firm, I am glad to take on this work, including small jobs.

The manual part of preparing these models, which is assigning materials and construction steps to the elements of a mesh, became tedious enough that I eventually built my own preprocessor to do it. I describe that preprocessor in [a separate article](/articles/cande-editor/).
