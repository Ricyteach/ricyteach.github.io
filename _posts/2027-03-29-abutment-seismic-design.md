---
layout: article
title: "Determining Whether a Bridge Abutment Needs Seismic Detailing"
description: "The first step is to establish which design framework governs, because the national bridge design specifications and California practice treat bridge abutments differently. This article covers yielding and nonyielding walls, where the Mononobe-Okabe method applies, and the conditions under which seismic earth pressure need not be computed."
related:
  - "load-combinations"
  - "ground-improvement"
service_page: "/geotechnical-fea/"
---

When someone asks me whether an abutment or a wingwall needs seismic detailing, I first have to establish which design framework governs the project. The requirements for a bridge abutment in a state that follows the bridge design specifications of the American Association of State Highway and Transportation Officials (AASHTO) differ from the requirements for a comparable structure in California. An engineer who designs under the wrong framework will produce a design that does not meet the requirements that govern the project.

I hold licenses in California and in states that follow the AASHTO specifications, and I establish the governing framework before I do anything else.

## The two frameworks take different approaches

The AASHTO bridge design specifications address seismic demand through an extreme event load combination, and the required level of analysis and detailing is scaled to the seismic hazard at the site. Structures in regions of low hazard have limited requirements, and the requirements increase with the design acceleration. For retaining structures and abutments, the AASHTO specifications address seismic earth pressure and provide conditions under which the engineer may neglect it.

California practice, through the seismic design criteria of the California Department of Transportation (Caltrans), approaches the abutment differently. The Caltrans criteria emphasize displacement capacity and the function of the abutment in the response of the whole bridge. A Caltrans abutment is expected to participate in the seismic response. The design relies on passive resistance from the backfill as the superstructure moves into it, on sacrificial elements that fail in a controlled way, and on a seat wide enough that the span does not lose support if the displacement exceeds the estimate. The two frameworks therefore lead to different drawings for the same bridge in the same soil.

## Yielding and nonyielding walls

Most of these requirements depend on whether the wall can move enough during an earthquake to relieve the soil pressure. A yielding wall can translate or rotate enough during the earthquake to mobilize an active state in the backfill. A free standing cantilever retaining wall can usually move that much. When the wall can move, the pressure of the soil behind it is partially relieved, and the seismic increment of earth pressure is moderate.

A nonyielding wall cannot move enough to relieve the pressure. An abutment restrained at the top by the superstructure, particularly an integral abutment, is a nonyielding wall. A wall braced by a slab is also a nonyielding wall. A wall that cannot deflect is subjected to substantially higher seismic pressure than a wall in the active case.

An incorrect classification is the most consequential error an engineer can make in this subject. An active pressure method applied to a restrained abutment underestimates the demand. A nonyielding solution applied to a wall that will clearly displace produces a costly structure designed for a condition that will not occur.

## Where the Mononobe-Okabe method applies and where it does not apply

The Mononobe-Okabe method is the classical approach to seismic earth pressure. It is a pseudo-static extension of Coulomb wedge theory, in which the engineer applies horizontal and vertical accelerations to the failing soil wedge and solves for the resulting thrust.

The assumptions of the method are restrictive, and the engineer should apply it only where they are met. It assumes that the wall moves enough to develop an active state, so it does not apply to a nonyielding abutment. It assumes cohesionless backfill, so it does not apply directly to a clay backfill. Clay is not a suitable backfill material in any case. It assumes that there is no water in the backfill. The solution also degenerates at high horizontal acceleration combined with a sloping backfill, where the geometry produces an infinite or undefined wedge. That result indicates that the pseudo-static idealization no longer represents the physical behavior, and the engineer should not adjust the inputs to obtain a finite solution.

The selection of the horizontal seismic coefficient is a separate decision. The coefficient is derived from the peak ground acceleration at the site. The specifications permit a reduced value where a limited amount of permanent wall displacement is acceptable, on the reasoning that a wall that moves an inch has relieved the load that a rigidly restrained wall would have to resist. The specifications permit the reduction. An engineer who uses the reduced coefficient accepts that the wall will displace and has to confirm that the displacement is acceptable for the structure above the wall.

## When the seismic earth pressure check is not required

Both frameworks include conditions under which a seismic earth pressure check is not required. The conditions generally combine a sufficiently low design acceleration with a wall that is free to displace without consequence. Many ordinary wingwalls in low hazard regions meet those conditions. Engineers nevertheless often compute seismic earth pressures for such walls, although the governing specification does not require the calculation.

I have deliberately not reproduced the numerical thresholds in this article. They differ between frameworks and change between editions, and the values that govern a project are those in the specification that the owner has adopted. An engineer should confirm whether the exemption applies before computing seismic earth pressures.

Two conditions remove the exemption even where the other conditions are met. First, a site classified as requiring a site specific response analysis, which includes sites with liquefiable soils, sensitive clays, or deep soft deposits, cannot use the simplified spectrum, and the seismic demand has to be taken from an actual site response study. Second, where the retained soil will liquefy, the engineer first has to evaluate whether the soil will support any load, and the earth pressure is a secondary question.

## The order I work in

I work in the following order. First, I establish the governing framework. Second, I classify the wall as yielding or nonyielding according to how the structure above it actually restrains it. Third, I check whether the exemption applies. Fourth, I confirm the site class and whether a site specific analysis is required. I compute seismic earth pressures only after these four steps.

That sequence is related to the point I made in my article on [load combinations](/articles/load-combinations/): the engineer makes the decisions that determine whether the analysis addresses the correct question before the analysis is run. The sequence is also related to [ground improvement](/articles/ground-improvement/), because for a site with liquefiable backfill or foundation soil, treating the soil is often more economical than designing the wall for the effects of liquefaction.

If you have an abutment, a wingwall, or a retaining structure and you are not certain whether seismic detailing is required, I can usually make that determination in a short engagement, and it is part of my [geotechnical services](/geotechnical-fea/).
