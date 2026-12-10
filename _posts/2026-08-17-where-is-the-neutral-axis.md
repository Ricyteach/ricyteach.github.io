---
layout: article
title: "Where the Neutral Axis Is Located in a Cracked Concrete Beam"
description: "The neutral axis in a cracked reinforced concrete beam is the line of zero strain, and equilibrium determines its depth. This article explains why the depth of the cracked region does not enter the calculation."
related: []
service_page: "/structural-engineering/"
---

The location of the neutral axis in a cracked reinforced concrete beam confused me for years, and I have not seen it explained plainly. In the standard strength analysis of a reinforced concrete beam, the engineer draws the equivalent rectangular stress block at the top of the section, a single layer of steel in tension near the bottom, and a tall region of cracked concrete that carries no stress. The neutral axis is located below the bottom of that rectangular block. The block is a force-equivalent abstraction with depth a equal to beta-one times c, chosen so that its resultant matches the real compressive force. The depth of the block does not mark the boundary of the compressed material. The real compression zone extends down to the neutral axis, and the cracked, stressless region begins only below the neutral axis. The question that confused me was why the neutral axis is at that particular depth.

This article is written for the engineer who has had the same question and has accepted the formula without knowing why it gives that depth.

## The mistaken assumption behind the question

The neutral axis is defined as the line where the strain is zero. The confusion comes from treating it as the line where the stress is zero. In a single uniform material the two locations coincide, which is why the distinction is easy to overlook. In a section made of materials that behave differently, the two locations separate, and treating them separately resolves the question.

## Strain is linear and continuous through the section

The reliable fact in bending is that plane sections remain plane. The cross-section rotates about an axis, and the strain varies linearly from that axis. The strain is zero at the axis and increases in proportion to the distance from it, with compression on one side and tension on the other. That linear strain profile is continuous across the entire depth of the section. In the cracked concrete the stress is zero, and the strain profile remains linear and continuous through the cracked region.

In the cracked region, the strain has the value given by the linear profile, but the stress is zero, because cracked concrete cannot carry tension. The material is strained and develops no stress in response, and these two facts do not contradict each other. Strain is a geometric quantity and is continuous. Stress is the response of the material to strain, and cracked concrete in tension has no stress response.

<figure>
  <img src="/assets/img/na-diagram.svg" alt="Three-panel diagram of a cracked reinforced concrete section. Left: the cross-section with the compression zone shaded from the top fiber to the neutral axis and the cracked zone dashed below, steel bar at the bottom. Center: a single continuous straight strain line, zero at the neutral axis. Right: the equivalent rectangular stress block, which has depth a and stops above the neutral axis, with the actual compression zone continuing down to the neutral axis at depth c, and no stress in the cracked zone below." width="520" height="290">
  <figcaption>Left: cross-section with the compression zone (shaded) running from the top fiber to the neutral axis and the cracked zone (dashed) below. Center: strain profile, a single straight line, continuous through the full depth, zero only at the neutral axis. Right: stress diagram. The equivalent rectangular block has depth a and stops above the neutral axis. The actual compression zone continues to the neutral axis at depth c. The cracked zone below carries no stress, and the steel carries the tension.</figcaption>
</figure>

## Why the neutral axis is at that depth

The neutral axis is located at the depth that satisfies equilibrium: the total compression force above it must equal the total tension force below it. The concrete in compression supplies the compression force, and the steel supplies the tension force. The cracked concrete between them supplies no force in either direction, so it does not enter the force balance. When I write the equation that sets the total compression carried by the concrete equal to the tension in the steel and solve for the depth that satisfies it, the result is the bottom of the compression zone, which is the neutral axis.

## Where the same reasoning applies

This reasoning has uses beyond teaching. It has three parts: strain remains linear and continuous, stress follows the behavior of each material, and equilibrium locates the axis. An engineer needs the same three parts to analyze any section built from components that carry load differently. Composite and partially composite systems, mixed-material members, and any section in which one component takes compression and another takes tension across an interface all follow from the same first-principles reasoning. I use this kind of first-principles reasoning throughout my [structural engineering work](/structural-engineering/).
