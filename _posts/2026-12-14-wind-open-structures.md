---
layout: article
title: "Wind Loads on Open Structures"
description: "Carports, canopies, sports netting, signs, and ground-mount racking are designed under wind provisions that most engineers use rarely. This article explains how the loading standard classifies an open structure and why uplift usually governs its design."
related:
  - "load-combinations"
  - "laterally-loaded-piles"
service_page: "/solar-racking/"
---

A carport consists of a roof on posts, and a shade canopy consists of a fabric panel on a frame. A sports netting system is a row of tall poles with a net between them, and a ground-mount solar array is a tilted plane of panels on a rack with open air above, below, and around it. Wind passes through, under, or around each of these structures, and wind is usually the load that governs its design.

The wind provisions most structural engineers use every day are written for enclosed buildings, which have walls, a roof, and a volume of air inside. Open structures are covered by different provisions in the same standard. An engineer who applies the enclosed building provisions to an open structure calculates incorrect wind loads.

## The first step is to classify the structure

The loading standard adopted by most building codes in the United States is ASCE 7, published by the American Society of Civil Engineers. The edition that applies to a project is the one adopted by the jurisdiction where the structure is built, and jurisdictions adopt new editions at different times. The wind procedures have changed between editions, including new provisions for solar arrays, so I establish the governing edition first.

For a building, the engineer first classifies the structure by its degree of enclosure. An enclosed building has walls with limited openings. A partially enclosed building has a large opening concentrated in one wall, which lets the wind pressurize the interior. An open building has walls that are mostly open on every side. The 2016 and later editions add a partially open category for buildings that meet none of the other three definitions. A carport or a pavilion with a roof and no walls is an open building, and its roof is treated as a free roof with its own set of coefficients.

Structures that are not buildings, such as freestanding signs, solid freestanding walls, open signs, lattice frameworks, and towers, are classified separately as other structures. The engineer designs them with force coefficients applied to their projected area, and the coefficients depend on the shape and proportions of the structure.

Applying enclosed building coefficients to an open structure produces incorrect wind loads. The error is unconservative for some members and conservative for others, and the engineer can determine which members are affected in each way only by performing the analysis for the correct category.

## Wind acts on both faces at once

On an enclosed building, the engineer computes the external pressure on the outer face of a wall or roof and the internal pressure on the inner face, and then combines them.

A canopy roof or a sign panel has two outside faces. Wind passes over and under a canopy at once, and the net pressure on the roof can act downward or upward depending on the wind direction, the roof slope, and what is beneath the roof. The coefficients for open structures are net coefficients that already include both faces. Adding an internal pressure to them, out of habit from enclosed buildings, applies a load that the standard does not require.

The standard also distinguishes between clear flow under a free roof and obstructed flow, where stored material or other objects block the space beneath the roof. A canopy over an empty slab and the same canopy over stacked material are therefore designed for different wind loads.

## Smaller areas are designed for higher pressure

Gusts are local, so a small area can experience a short, intense peak pressure that never acts on the whole structure at once.

For components and cladding, meaning the elements that receive the wind directly, the standard uses the effective wind area, which is approximately the area of the structure that loads a given element. A single purlin, a panel clamp, or a fastener has a small effective wind area and is designed for a higher pressure. Main frames and foundations are designed under the provisions for the main wind force resisting system, which give lower average pressures over the whole roof. The edges and corners of a free roof are also subject to higher pressure than its middle. Designing a clamp with the main frame pressures underestimates the load on the clamp, and designing the frame with the clamp pressures makes every member heavier than necessary.

## Solidity is the fraction of the outline that is solid

For a net, a lattice, or an open sign, the wind acts on the solid material only. The solidity ratio is the solid area divided by the gross area inside the outline. The force coefficient for an open sign or a lattice framework depends on its solidity and on whether its members are flat or rounded.

The engineer has to determine the solidity used in a calculation from the actual product. A windscreen, a banner, or a privacy screen attached to a net or a fence makes that area a solid panel, and the design has to include that condition if it can occur.

## Uplift usually governs light structures

A carport or a solar rack weighs very little compared with the wind force on it. When the net wind force acts upward, the self weight is the only gravity load counteracting it, and the load combinations in the standard count that weight at a reduced value for this check, as described in [Defining Load Cases and Load Combinations Before the Analysis](/articles/load-combinations/). On light open structures, the uplift combination with minimum dead load usually governs the design of the connections, the anchorage, and the foundation.

The foundation for an open structure is usually a pier or an embedded post with a small vertical load and a large overturning moment from wind. This is the lateral load condition described in my article on [laterally loaded piles](/articles/laterally-loaded-piles/). The depth of the pier is usually determined by the lateral resistance of the soil, by the allowable deflection at the top of the pier, and by the uplift that the pier has to resist.

## What this means for a fabricator or an installer

If you sell or install carports, canopies, netting, signs, or ground-mount racking, the wind calculation for your product should state which category of structure it assumes, which edition of the standard it follows, which flow condition and solidity it uses, and which load combination governs each element. I check those items first in any review of an open structure. Wind on open structures is part of my [solar racking engineering](/solar-racking/), which covers carports and ground-mount systems as well as rooftop arrays.
