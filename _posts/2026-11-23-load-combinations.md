---
layout: article
title: "Defining Load Cases and Load Combinations Before the Analysis"
description: "The engineer decides which load cases exist and how they are combined before the analysis runs. Errors in those decisions usually do not appear anywhere in the output."
related:
  - "where-is-the-neutral-axis"
  - "concrete-anchorage-failure-modes"
service_page: "/structural-engineering/"
---

The decisions that most often determine whether a structural analysis is correct are the decisions about which load cases exist and how they are combined. The engineer makes those decisions before the model runs, and they usually receive less attention than the modeling decisions about geometry, connections, element types, and soil springs.

A structural model computes member forces from the loads that the engineer applies. If the engineer applies the wrong set of loads, every result is wrong, and the program cannot detect the error because it has no information about which loads should have been applied.

## Strength design and allowable stress design use different combinations

The first decision is to establish which design method governs the project.

Strength design, also called load and resistance factor design, multiplies each load by a factor that reflects how much that load might exceed its nominal value, and compares the result to a reduced member capacity. Allowable stress design combines the loads at or near their nominal values and compares the result to a capacity divided by a safety factor. The two methods use different combinations and different factors, and they produce different governing cases.

If an engineer mixes the two methods, the results are incorrect even though their magnitudes may appear reasonable. A foundation designed with strength level loads against an allowable bearing pressure is oversized by roughly the load factor. A member checked with service loads against a factored capacity is unconservative by the same amount. Most projects have a structural design that uses one method and a geotechnical report that is written for the other, and both mistakes are easy to make on such a project.

## Dead load is favorable in some combinations and unfavorable in others

The most common error I see in load combinations is the treatment of dead load as a single fixed quantity.

When the governing effect is downward, more dead load increases the demand, and the combination applies a factor greater than one. When the governing effect is uplift or overturning, dead load resists the demand, and the combination applies a reduced factor because the structure may weigh less than the engineer assumed. A sign foundation, a canopy, a rooftop array, and a light pole base are all governed by the combination in which the dead load is minimized.

Dead load therefore needs both a maximum treatment and a minimum treatment, and the two treatments govern different members within the same structure. A model that is run with a single dead load case and a single factor gives correct results only for the members whose governing combination uses that dead load factor.

The same reasoning applies to lateral earth pressure and to groundwater. Soil that resists sliding on one side of a wall is favorable, and the engineer applies it at its minimum value. Soil that pushes the wall toward sliding is unfavorable, and the engineer applies it at its maximum value. The two cannot both be present at their extreme values, and the engineer has to judge which combinations are physically possible.

## Wind requires a set of cases

Wind loading in current practice is a set of cases that covers the directions from which the wind can blow, combined with an internal pressure that can act in either direction.

For an enclosed building, the engineer applies the internal pressure as a positive case and a negative case, and combines both with every wind direction. The governing case for a roof member under net uplift is generally wind in one direction combined with internal pressure that pushes outward. If the engineer omits one of the two internal pressure cases, the output gives no indication of the omission, and the result is unconservative for the members that the omitted case governs.

Directionality adds more cases. A rectangular structure has wind cases for each principal direction. For many structures the code also requires combinations with wind acting simultaneously along both axes at reduced magnitudes, which represents oblique wind. Open structures, a category that includes carports, canopies, and freestanding racking, use an entirely different set of pressure coefficients from enclosed buildings. An engineer who applies enclosed building coefficients to an open structure calculates incorrect loads, and the loads are too low for some members.

## Snow is rarely uniform

The balanced snow case is simple to apply and rarely governs the design. Drifted snow against a parapet or an adjacent taller structure, unbalanced snow on a gable or a curved roof, and sliding snow from an upper roof onto a lower roof all produce concentrated loads several times the balanced value over part of the span. A member designed for balanced snow alone can be substantially undersized at one end.

## The seismic load is assembled from several parts

The seismic load in a combination has a horizontal part and a vertical part. The horizontal part is the horizontal force from the analysis multiplied by a redundancy factor. The redundancy factor is 1.0 or 1.3, depending on the Seismic Design Category and on whether the loss of a single element of the lateral system would reduce the story strength by more than one third or create an extreme torsional irregularity. The vertical part is proportional to the design acceleration and the dead load, and the engineer applies it both upward and downward. An engineer who uses the horizontal force from the analysis output without the redundancy factor understates the horizontal part, and an engineer who omits the vertical part understates the total.

Separately, the code requires certain elements to be designed for an overstrength level force that is larger than the ordinary seismic force, because those elements are intended to remain elastic while the ductile elements yield. Collectors, some connections, and anchorage to concrete are frequently in that category. Using the ordinary seismic load where the overstrength load is required is a code compliance failure. The analysis output does not identify this error.

## Why these errors are not found in review

Every error described above produces a complete, internally consistent set of results. The model converges and produces plots and member check ratios that look correct. No part of the output states that the combination set was missing a case.

For that reason I treat the list of load combinations as a separate deliverable. I write it out explicitly and review it before I run the model. The first principles approach that I described in my earlier article on [locating the neutral axis](/articles/where-is-the-neutral-axis/) applies here as well: I establish exactly what I am asking the analysis to compute, and why, before I run it. I follow that practice on every project under my [structural engineering services](/structural-engineering/).
