---
layout: article
title: "Lateral Resistance of Piles in Closely Spaced Groups"
description: "A pile in a group resists less lateral load than the same pile standing alone, because the neighboring piles have already disturbed the soil that resists its movement. This article explains how p-multipliers represent that reduction and when a single pile analysis is no longer adequate."
related:
  - "laterally-loaded-piles"
  - "ground-improvement"
service_page: "/geotechnical-fea/"
---

In the article on [laterally loaded piles](/articles/laterally-loaded-piles/) I stated briefly that piles placed close together resist less load per pile than an isolated pile does, and that the effect is represented with p-multipliers. This article covers that subject in more detail, because the reduction is larger than most people expect and because the engineer has to judge whether it applies before setting up the analysis.

## Why close spacing reduces lateral resistance

A laterally loaded pile resists load by pushing on the soil in front of it. The soil resists, deflects, and eventually yields. The relationship between the lateral deflection of the pile and the resistance of the soil per unit length of pile is the p-y curve, which is the basic soil input to a lateral pile analysis.

A p-y curve for an isolated pile assumes that the soil in front of the pile is undisturbed and fully confined. When a second pile is located directly behind the first, in line with the direction of loading, the leading pile has already displaced and loosened the soil that the trailing pile pushes against. The trailing pile therefore develops less soil resistance at the same deflection, so it resists less load and deflects further.

The effect is usually called shadowing, because the trailing piles are located in the zone of disturbed soil behind the leading pile. Piles placed side by side, perpendicular to the direction of loading, interfere with each other much less, because neither pile pushes into soil that the other has displaced. For this reason the behavior of a pile group depends on the direction of loading relative to the group geometry, and a group can have substantially more lateral resistance in one direction than in the other.

## How p-multipliers represent the reduction

In practice, the engineer reduces the soil resistance for each pile by a factor applied to the p-y curve, called a p-multiplier. A leading row might use a value near 1.0, while each trailing row uses a smaller value, and the reduction increases as the spacing decreases. At wide spacing the p-multipliers approach 1.0 and the group behaves as a set of independent piles. At close spacing the trailing rows can lose a substantial fraction of their soil resistance.

The p-multipliers are empirical. They were derived from full scale and model testing, and they vary with soil type as well as with spacing and row position. Values are published in the literature and are built into the analysis software. The engineer should select the values deliberately for the soil and the spacing, and should review any default values that the program supplies before accepting them.

A p-multiplier reduces only the soil resistance, and the structural strength of the pile is unchanged. The reduced soil resistance changes how the load is distributed among the piles in the group and how far the group deflects.

## The effect of the pile cap

A single pile analysis calculates how one pile responds to a force and a moment applied at its head. A group analysis is a different problem, because the piles are connected by a cap, and the cap requires the displacements of the pile heads to be compatible with one another.

If the cap is rigid, every pile head moves with it. The cap translates and rotates as a unit, and each pile resists the load that corresponds to its own stiffness at that common displacement, so the stiffer piles resist more load. As the cap rotates, the piles further from the center of rotation develop larger axial forces. An overturning moment on the group therefore produces axial compression in the piles on one side and axial tension in the piles on the other, in addition to bending in each pile. That axial couple is frequently the main way a group resists overturning. A single pile model does not include the axial couple.

Pile head fixity has a larger effect in a group for the same reason. A pile rigidly connected to the cap develops a moment at its head, and a pile with a pinned connection does not. The connection type changes both the maximum moment in the pile and the stiffness with which the pile restrains the cap. Battered piles also affect the group response, because an inclined pile resists part of the lateral load as axial load, and a group with battered piles can be much stiffer laterally than the same group with vertical piles.

## When a single pile analysis is adequate

A single pile analysis is adequate when the foundation is one pile, and foundations of that kind are common. Sign foundations, light poles, sound wall posts, and many small structures are each supported on a single drilled shaft, and for those structures the single pile model represents the foundation completely.

A single pile analysis is also adequate when the piles are far enough apart that the interaction between them is negligible. In most guidance, that means a center to center spacing of roughly six pile diameters or more in the direction of loading, with a lower threshold for spacing perpendicular to the load. Beyond that spacing, the engineer can reasonably treat the piles as independent and divide the load among them. Helical piles placed along a foundation wall for [underpinning a house with helical piles](/articles/helical-piles/) are usually spaced far enough apart, and loaded mainly in compression, so that I design each one individually.

A single pile analysis is no longer adequate when the spacing is close, when the group is large enough that the trailing rows resist a significant share of the load, when the cap is stiff enough to redistribute load between piles of different stiffness, or when the design is controlled by a deflection limit. Of these four cases, the deflection case is the one engineers most often overlook, because the deflection of a group can be considerably larger than a single pile analysis predicts even when the load on every pile is well below its capacity.

## Group effects and the site investigation

Group effects depend on soil that pile installation has disturbed, and in that respect the subject is related to [ground improvement](/articles/ground-improvement/). Both subjects concern the condition of the soil after construction, which can differ from its condition in an undisturbed sample, and in both the analysis is reliable only when the soil parameters used as input represent that condition accurately.

For a pile group, the geotechnical report has to provide the soil stiffness parameters that the p-y curves are based on, in addition to the strength parameters. The engineer also has to ask whether the installation method will densify or loosen the soil between the piles. The engineer should include those questions in the scope of the site investigation before the analysis begins.

Pile group analysis is part of my [geotechnical finite element services](/geotechnical-fea/). I can usually tell a client whether a project needs a group analysis after a short conversation.
