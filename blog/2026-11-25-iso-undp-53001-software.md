---
layout: blog
title: "The UN's Sustainable Development Goals now have an ISO standard. Are software companies ready?"
date: 2026-11-25
author: Luís Cruz
tags: [ISO/UNDP 53001, SDGs, management systems, green software, AI, GSP]
description: "ISO/UNDP 53001 asks organisations to manage the impacts of their products across the value chain. For many software and AI companies the largest environmental impact is likely the product in use, and the sector has no agreed way to measure it yet."
image: /images/blog/iso-undp-53001-software.jpg
---

> ISO/UNDP 53001:2026 asks every organisation to manage the impacts of its products and services across the whole value chain, end users included. A textile brand implementing it can lean on decades of life cycle assessment. Many software and AI companies cannot yet say how much energy their product uses once customers run it, let alone set a target for it. The standard is not the problem, but the software and AI industry is far from being ready.

<figure class="figure mb-4 d-block">
  <img src="/images/blog/iso-undp-53001-software.jpg" alt="Hand-painted mural of the 17 Sustainable Development Goals on a community centre wall in Portsmouth, Dominica" class="figure-img img-fluid rounded mb-1" />
  <figcaption class="figure-caption" style="font-size: 0.75rem;">Photo by John Cameron</figcaption>
</figure>

The standard, *Management systems for United Nations Sustainable Development Goals (SDGs): Requirements*, is dated September 2026. It was prepared by ISO/PC 343 together with the United Nations Development Programme (UNDP) and builds on UNDP's SDG Impact Standards for Enterprises.[^53001] ISO and UNDP launched it at the ISO Annual Meeting, hosted by AFNOR in Paris from 28 September to 2 October 2026, presenting it as the world's first International Standard to advance action on the SDGs.[^launch]

It uses the same harmonized structure and Plan-Do-Check-Act cycle as ISO 9001, ISO 14001 and ISO/IEC 27001, so it fits management systems many companies already run. Adoption is voluntary, and organisations can choose independent certification, but it is not required.[^cert] We expect investors, customers and regulators to use 53001 as a reference for judging SDG claims.

## What it asks of software and AI companies

The standard applies to any organisation of any type or size. Software is not mentioned particularly, but that actually makes sense: the requirements land on a SaaS company exactly as they land on a car maker.

**Everything you make is in scope.** The standard asks you to consider all 17 SDGs, to treat climate change, gender equality and decent work as relevant, and at minimum to look at the impacts of your products, services, value chain and business model. The system covers everything within your control or influence, and the value chain, by the standard's definition, includes end users.

**Impacts are ranked by significance, across the life cycle.** To prioritise, you weigh the likelihood and severity of direct and indirect impacts across the value chain. Severity includes factors such as reach and how hard an impact is to reverse. Life cycle stages count, so adverse effects are not simply postponed.

**Targets need baselines and thresholds.** Every prioritised impact needs measurable targets, justified as ambitious, with a baseline, an acceptable threshold and the expected outcome of doing nothing. Without a local or internationally recognised threshold, the organisation sets its own.

**Missing data is no excuse.** Lack of knowledge or data is no reason to delay action. Proxy indicators, industry benchmarks and third-party data are acceptable while internal capability is built.

**Indicators should be shared ones.** The standard asks for commonly agreed, widely used indicators where possible, alongside internal ones, and a striving for results-based indicators.

### A worked example

Picture a B2B SaaS company with an AI assistant in its product, assessing its context and relevance for the first time. Office energy, travel and laptops come first. Then it follows the product. Every request runs on cloud infrastructure, every assistant answer is inference in someone else's data centre, every page moves data across networks and renders on customer devices, and a release that needs more memory can push those devices closer to replacement.

By significance, the product in use (cloud compute, inference, and its share of network and device impacts) will likely outweigh the offices. Likely, not certainly: the company has no product-level numbers yet, and the standard accepts that a first assessment rests largely on assumptions. Then comes the hard part: a baseline, threshold and target for that impact, and indicators others recognise. The company has a cloud bill, not energy per request, per feature or per inference.

The requirements on continual improvement sharpen the point: the improvement plan has to address data gaps for prioritised impacts and improve engagement with interested parties, to reduce the risk of overfocusing on changes to operations instead of changes to products, markets, strategy and business model. For a software company, the impact is in the product, not the office.

## What's missing

A car maker or textile company ranking its impacts can draw on established life cycle assessment methods, product footprint rules and supply chain monitoring.

Software has building blocks. [ISO/IEC TS 20125-1:2026](/blog/2026-06-25-iso-20125/) sets out ecodesign practices for digital services across their life cycle. The Green Software Foundation's [Software Carbon Intensity (SCI)](https://sci.greensoftware.foundation/) specification, also published as ISO/IEC 21031:2024, gives a method for expressing a system's carbon emissions per functional unit, but each team chooses its own functional unit and boundary, so scores are not comparable across companies. What is missing is the layer 53001 quietly assumes: agreed product-level indicators, so one company's energy per request means the same as another's; thresholds for a type of service; and everyday practices teams can follow to move those numbers. TS 20125 helps with the practices and suggests indicators to track them, but it does not set sector benchmarks or thresholds.

AI shows the gap most clearly. The standard mentions artificial intelligence twice: as an example of an external technological issue, and as an example of innovation next to efficiency gains and resource optimisation. Nowhere is AI treated as a product whose own resource use has to be managed. A company whose product *is* a model is on its own.

ISO and UNDP have said they will support implementation with partners, including through sector-specific guidance.[^sector] Software needs it urgently. Without it, every software company will invent its own indicators and thresholds, and the results will not be comparable.

## How GSP helps

[GSP™](https://gsp.greenseal.dev/) is the open standard for energy- and resource-efficient software that we maintain at GreenSeal.dev. It does not lead to 53001 certification, and the standard's social and governance requirements need their own work. What it covers is the part software companies are least equipped for: identifying, measuring and improving the environmental impact of their products. Here is how that maps onto what 53001 asks.

| 53001 asks you to | For a software or AI company, that means | What GSP has your teams do |
| --- | --- | --- |
| Know the impact of your products in use, across the value chain (4.1, 4.4) | The cloud compute, inference and data transfer your product causes, including at your hosting provider | Measure resource use per system and attribute it to components; monitor or estimate energy and carbon; assess hosting choices (Level 2) |
| Act now, with estimates if data is missing (6.2.1, 6.2.5) | Start with estimated energy and carbon rather than waiting for perfect metering | Estimation tools count as evidence; automated dashboards keep the numbers in view as they improve |
| Set baselines and ambitious targets (6.2.3) | A starting number for something like energy per request, and a target to move it | Measurements provide the baseline; environmental KPIs are set when a project starts (Level 2) |
| Choose between product options and document trade-offs (6.2.4) | A smaller model against a small loss in accuracy, or a feature against the storage it adds | Efficiency trade-offs are part of design decisions; each feature is checked for whether it is worth its resource cost (Level 2) |
| Consider the whole life cycle (6.2.2) | Including the end: data deletion, infrastructure shutdown, what happens to the hardware | Someone owns decommissioning, its footprint is estimated, and lessons are recorded (Level 2) |
| Improve the product, not only operations (10.1) | Changing what the software does, not just the office or the electricity contract | Cut unnecessary computation and data movement, optimise AI models, keep evidence of the gains |

Numbers in brackets are clause references for readers who have the standard. Each item in the last column is a [GSP practice](https://gsp.greenseal.dev/practices/).

Shared indicators and thresholds for software will take the whole sector to agree. Teams that already measure their systems, weigh efficiency in their decisions and keep evidence of their gains will be the ones ready to use them.

## Where to start

Read the [open GSP specification](https://github.com/GreenSeal-dev/gsp-certification) and check your teams against it. The free [self-assessment](https://gsp.greenseal.dev/self-assessment/), a lighter questionnaire separate from the Level 1 practices, gives a first picture in a few minutes. If you are implementing ISO/UNDP 53001 and want help with the software part, [get in touch](/contact/).

The standard has asked the right question. Software companies should be the ones ready to answer it.

### A note on AI use

We used AI (Claude, through Claude Code) to help with research, check references and refine drafts. The analysis and the conclusions are the author's, and so is the responsibility for any errors. We estimate the AI work used between 0.38 and 1.21 kWh of electricity, corresponding to between 23 and 870 g CO2e. The range is wide because the carbon intensity of the electricity behind the model is unknown. The estimate is based on token counts with our open-source tool [pegada](https://github.com/GreenSeal-dev/pegada-code).

[^53001]: ISO/UNDP 53001:2026, *Management systems for United Nations Sustainable Development Goals (SDGs): Requirements*, Foreword. Our analysis is based on a full reading of the standard's requirements clauses. [https://www.iso.org/standard/86672.html](https://www.iso.org/standard/86672.html)
[^launch]: ISO (2026), *ISO and UNDP launch world's first International Standard to advance action on the Sustainable Development Goals*, 28 September 2026. [https://www.iso.org/news/2026/09/iso-undp-53001](https://www.iso.org/news/2026/09/iso-undp-53001). Launch at the ISO Annual Meeting, hosted by AFNOR in Paris, also reported by Just Style, 30 September 2026: [https://www.just-style.com/news/iso-undp-standard-sdg/](https://www.just-style.com/news/iso-undp-standard-sdg/)
[^cert]: H. Clancy, *ISO adopts standard for managing SDG commitments*, Trellis, 28 September 2026: [https://trellis.net/article/iso-adopts-standard-for-managing-sdg-commitments/](https://trellis.net/article/iso-adopts-standard-for-managing-sdg-commitments/). DNV, *DNV certifies CTR to ISO/UNDP 53001*, 2 October 2026: [https://www.dnv.com/news/2026/dnv-certifies-ctr-iso-undp-53001/](https://www.dnv.com/news/2026/dnv-certifies-ctr-iso-undp-53001/)
[^sector]: Just Style, 30 September 2026, reporting the ISO and UNDP launch announcement: [https://www.just-style.com/news/iso-undp-standard-sdg/](https://www.just-style.com/news/iso-undp-standard-sdg/)
