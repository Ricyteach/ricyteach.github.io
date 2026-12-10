---
layout: article
title: "One Calculator for an Entire Product Line"
description: "A company that sells carports, racking, signs, or netting in many jurisdictions needs a design for every order. This article describes the input ranges the engineer has to set for a calculator that covers a whole product line, how the engineer validates it, and why it is built to reject some inputs."
related:
  - "calculator-as-deliverable"
  - "wind-open-structures"
service_page: "/solar-racking/"
---

A company that sells carports, solar racking, signs, or sports netting sells the same structural system many times with different dimensions and design loads. Every order has its own site, its own dimensions, and its own building department. Each order needs a design that is correct for that site and that the building department will accept.

The article [Sometimes the Calculator Is the Deliverable](/articles/calculator-as-deliverable/) described the general approach, in which the engineer does the engineering once, thoroughly, and builds it into a calculator that produces a correct design for any valid set of inputs. This article covers what that approach requires for an entire product line, where the inputs come from every jurisdiction in which the company sells. I have built calculators of this kind, including a sign foundation calculator for a sign company, with a continuous trench footing option alongside the drilled shaft, and a carport calculator with a standard drawing for a carport company.

## The input space is the product of two lists

The first list is the site conditions, and the second list is the configuration options the company offers. Every combination of a site and a configuration is a design that a user might request from the calculator.

The site conditions include the wind speed, the exposure category, which describes the roughness of the terrain upwind of the structure, the ground snow load, and the seismic parameters. Some products add the soil bearing pressure and the frost depth at the site. The configuration options include the span, the height, the bay count, the tilt angle, the panel or sign face size, the post size, and whatever accessories change the loads, such as a windscreen on a net or a solid end wall on a carport.

The code edition is one of the site conditions. Each jurisdiction adopts an edition of the building code and, through it, an edition of ASCE 7, the loading standard published by the American Society of Civil Engineers. Jurisdictions adopt new editions at different times, and the procedures differ between editions, including the wind provisions for open structures described in the article [Wind Loads on Open Structures](/articles/wind-open-structures/). If the calculator uses a single code edition for every order, its results are correct only in the jurisdictions that have adopted that edition. A product line calculator therefore has to take the edition as an input and apply the procedure for the edition selected. Local amendments, special wind regions, and local snow requirements are jurisdiction inputs of the same kind.

## Bounding each input

Each input has a range that the calculator is designed for, and the engineer decides each range. The wind speed range follows from the markets in which the company sells. The span range follows from the products the company builds. The soil bearing range follows from the soil conditions that the foundation design can address without a site investigation.

The bounds also have to cover combinations of inputs. A tall structure with a long span in the highest wind speed and the most open exposure might fall inside every individual range and still be a configuration the structural system cannot support. The engineer has to program the calculator to check for those combinations as well as the individual limits.

## Validating at the corners

A calculator is most likely to be wrong at the corners of its input space, where the governing check changes. At low wind speeds and heavy snow, a carport frame is governed by downward load on the beams. At high wind speeds in open terrain, the same frame is governed by uplift at the foundation. Between those two conditions the governing check changes from one to the other, and a mistake in either check affects the result only where that check governs.

Testing a calculator with typical inputs in the middle of the range tests only the checks that govern in that part of the range. For that reason, I concentrate the validation at the corners: the highest wind with the lowest dead load, the heaviest snow with the longest span, the tallest configuration with the weakest soil, and each code edition the calculator supports. At each corner, I compare the calculator result with an independent analysis built from first principles and confirm that the two results agree.

This is the same approach described in the article [Automating Anchor Checks Across Many Configurations](/articles/automating-anchor-checks/), where a sweep across embedment, edge distance, and anchor diameter shows where a design passes and how close it is to failing. Validating a product line calculator applies the same method to an input space with more dimensions. Analysis automation makes validation at this scale practical, since the independent models that check the corners can run as a batch that the engineer sets up and then reviews.

## Rejecting inputs outside the design envelope

If the calculator accepts any input, it will eventually produce a design for a case that the engineer did not consider, and the output will not show the user that the design is outside the checked range. For that reason, the engineer should build the calculator to reject inputs outside its envelope, which is the extent of what the engineer has checked and is professionally responsible for. The calculator should stop and state which input is out of range, and the company should then send the order to an engineer for an individual design.

## Who is responsible

A licensed engineer has to direct the building of the calculator, decide its bounds, build and review the independent analyses used to validate it, and accept professional responsibility for the designs it produces within its envelope. The engineer uses automation to perform the arithmetic and to run the validation batches, and the engineer decides which checks apply, which inputs are allowed, and whether the results agree.

Each design the calculator produces still has to be signed by an engineer licensed in the state where the structure is built. The engineer therefore issues a calculator only for the states where the signing engineer is licensed, and the signing engineer reviews each output before signing it.

I document each version of the calculator and do not change a version after it is issued. When a code edition changes, a product changes, or the company enters a new market, the calculator has to be updated, revalidated at its corners, and issued as a new version by the responsible engineer, and each design produced by the earlier version should remain traceable to that version.

If you sell carports, racking, signs, or netting into many jurisdictions and you are paying for the same analysis on every order, a calculator for the whole product line may be the more economical arrangement. That work is part of my [solar racking engineering](/solar-racking/) and extends to the other open structures described here.
