---
layout: blog
title: "Fifty-one queries or six? How to read OpenAI's AI footprint numbers"
date: 2026-12-10
author: Luís Cruz
tags: [green software, AI, energy, water footprint, carbon accounting, transparency, measurement]
description: "OpenAI's new report on AI energy and water is a real step forward. Its headline chart uses the typical query, which undercounts totals. Here is how to read it."
image: /images/blog/openai-median-vs-mean.jpg
---
> Run your microwave for one minute and you have used the electricity of 51 ChatGPT queries. That is the picture in OpenAI's new report on AI energy and water, drawn as a neat chart of little squares next to a microwave, a coffee pot and a tumble dryer. It is also true that the same minute of microwave equals about 6 ChatGPT queries. Both numbers come from the same report, and both are correct. One describes a typical question. The other describes what questions actually add up to. Only one of them made it into the chart.

This is not a takedown. OpenAI's report is good news, and its chart is a useful lesson in how to read numbers like these. First, some credit.

## What OpenAI got right

The technical report, *Inference Water and Energy Use* by Steven Chun, Robert Donnelly, Ali Mohammad and Renaud Gaubert, estimates the electricity, water and emissions behind a ChatGPT or Codex query in July 2026.[^paper] It starts from monthly site-level energy reported by the cloud providers that host OpenAI's models, and allocates that energy to queries using a 0.1% sample of real traffic. Three choices stand out.

**The boundary is broad.** The estimate includes GPUs, but also CPUs, memory, networking, cooling, electrical losses, and the idle and spare machines that have to be kept running for a service of this size. Many per-query estimates count only the chip doing the work. This one counts the building around it.

**Emissions are location-based.** The headline carbon figures reflect the average emissions of the local grid in the hour each query ran, not what the accounts say after renewable energy certificates and contracts. The report notes that, for the Google sites in its sample, the market-based figure would be 89% lower, and it still leads with the less flattering one. We have [explained before](/blog/2026-10-12-big-tech-climate-claims-ai/#how-the-goalposts-moved) why that choice matters.

**Water is reported as consumption, direct and indirect.** The report counts water that evaporates or otherwise doesn't return to its source, not water that passes through and goes back. And it reports both the water used at the data centre and the water consumed by power plants to generate the electricity, as separate figures. Mistral's 2025 lifecycle analysis was broader, covering hardware and training too, but reported water as a single number.[^mistral]

Google's 2025 study put the median Gemini text prompt at 0.24 Wh and 0.26 mL of water, with a narrower boundary and text only.[^google] The figures aren't directly comparable, and the report says so. What matters is that another large provider has published measured figures, with a method you can read and argue with. That sets an expectation for everyone else, and it acknowledges that the problem is real.

## How to read AI footprint numbers

### Typical query, or total?

For each measure, OpenAI reports three numbers: the median, the mean and the 90th percentile.[^blog] For electricity, the median query used 0.33 Wh in July 2026. The 90th percentile was 2.7 Wh. The mean was 2.9 Wh.

Read that again: the mean is higher than the 90th percentile. That only happens when a small group of queries is enormous. The report attributes it to power users and long, demanding jobs, such as asking Codex to work through lab data. You can bound it with the published figures. Even if every query in the bottom 90% were as large as the percentiles allow, the top tenth of queries would still account for more than half of all the energy.

A quick sketch shows the shape. Most queries sit in a tall peak close to zero. A thin tail of a few huge ones stretches far to the right, and that tail drags the mean past the 90th percentile.

<figure class="figure mb-4 d-block">
  <img src="/images/blog/openai-query-energy-sketch.svg" alt="Hand-drawn sketch of a skewed distribution of energy per query. Most queries use little energy, so the curve peaks near zero, with a long thin tail of a few huge queries. The median is 0.33 Wh and the 90th percentile 2.7 Wh, while the mean, 2.9 Wh, sits beyond the 90th percentile." width="1200" height="520" loading="lazy" class="figure-img img-fluid rounded mb-1" />
  <figcaption class="figure-caption" style="font-size: 0.75rem;">A sketch, not data: the shape is illustrative. Only the median, 90th percentile and mean are OpenAI's figures.</figcaption>
</figure>

The median answers one question well: what does a typical question cost? The report argues it is the most representative number for most users, and for that question it is right. But the moment you compare with an appliance, a day of driving or a household, you are talking about many queries. Add up thousands of them and you get the long tail too. For totals, the mean is the number that adds up. Multiply the median by a query count and, for OpenAI's mix of queries, you will undercount by a factor of almost nine.

To be fair, OpenAI's own text gives both. The appliance comparisons give a minute of microwave as 51 median queries or about 6 average ones, and the same pattern holds for the coffee pot (364 or about 40) and the dryer (9,700 or about 1,100). The paper itself uses TV time for both the median and the mean. The science is careful. It is the big chart, the one designed to be shared, that shows the median alone.

Put the two side by side and the gap is hard to miss. Below, we redrew OpenAI's appliance chart in its own little squares, with the median on the left, in grey, and the mean on the right, in green. A load in an electric dryer takes 97 blocks of 100 median queries, but only 11 blocks of average ones. Same report, same dryer, a ninth of the queries.

<figure class="figure mb-4 d-block">
  <img src="/images/blog/openai-median-vs-mean.svg" alt="Block chart of appliances measured in ChatGPT queries, one small square per query. One minute of microwave equals 51 median queries or 6 average queries. A pot of coffee equals 364 median or 40 average. A load in an electric dryer equals 9,700 median or 1,100 average. For each appliance, median queries on the left in grey, average queries on the right in green." width="1200" height="1089" loading="lazy" class="figure-img img-fluid rounded mb-1" />
  <figcaption class="figure-caption" style="font-size: 0.75rem;">OpenAI's appliance comparison, redrawn with the median next to the mean. Data: OpenAI, How much water and electricity does AI use? (2026).</figcaption>
</figure>

There is a funny side to this. Every "thank you" you send ChatGPT is usually a short, cheap query. It adds almost nothing to the total, but in the median it counts as much as a long Codex job, and it pulls the median down. Want OpenAI's headline number to look even better? Be polite. ;)

### Consumed, or withdrawn?

The water comparisons on OpenAI's blog use a different pair: the median and the 90th percentile, never the mean. A 60 litre shower, they say, equals 30 million median queries, or 60,000 at the 90th percentile. For direct water the 90th percentile (1.0 mL) happens to sit almost on the mean (0.97 mL), so that second number is close to what the mean would give.

The median water figure deserves a closer look. It is 0.002 mL, about the size of a sesame seed. That means at least half of the queries in the sample ran at data centres that use almost no water for cooling. That's plausible, since newer AI sites increasingly use closed-loop cooling, which doesn't evaporate water. But it raises a question the report can't fully answer: how typical is that for OpenAI as a whole? The sample covers just over a quarter of OpenAI's inference capacity. The report says it matches the rest of the fleet on the measures checked, such as models, plans and accelerators, but cooling technology and climate aren't among them.[^paper] So the median tells you where the typical query in this sample happened to run, not what queries cost in water.

Then there is the comparison itself. Data centre water is counted as consumption: evaporated, gone from the local watershed. Most shower water goes down the drain to a treatment plant and is returned after treatment. It counts as a withdrawal, and typically only a small share of it is consumed. Comparing evaporated litres with litres that mostly come back understates the data centre side. The paper defines water consumption carefully. The blog's comparison doesn't keep to that definition.

### Direct, or indirect?

The shower comparison also uses only the water consumed at the data centre, as the blog itself notes. It leaves out the water consumed by power plants to make the electricity, and that is the larger share. For US sites, the paper finds the full water footprint is roughly 5 to 9 times larger once indirect water is included.

Here is the shower again with the mean. Using the mean direct water (0.97 mL), a 60 litre shower equals about 62,000 queries. Add the mean indirect water and it drops to between about 5,000 and 9,000, depending on how much reservoir evaporation you attribute to hydroelectric dams. This mixes a direct figure from sites worldwide with an indirect figure from US sites only, so treat it as an order of magnitude. The paper reports both versions (11 mL and 5.7 mL of indirect water per average query) and says the truth lies somewhere in between.

The paper also warns that direct and indirect water should not simply be added up, because they may come from entirely different watersheds. That is a fair point about local impact. But a comparison by volume with a shower has already set location aside. If you are going to compare litres, count all of them.

### What's outside the boundary?

Every footprint has a boundary, and this report is honest about its own. Leaving things out is normal. Forgetting what was left out is the risk:

- **Training.** For one recent flagship model, OpenAI estimates amortised pretraining at about 2.43 Wh per query, as of October 2026. That is almost as much as the mean inference figure, and more than seven times the median. The report advises against adding it, because the amortisation isn't finished: the figure falls as the model serves more queries. Fair enough, but a cost that is still being paid off is still a cost. Post-training and fine-tuning are not estimated at all.
- **Hardware and buildings.** No embodied impacts: manufacturing the chips and servers, building the data centres, or the devices at the user's end.
- **Most of the fleet.** The data covers just over a quarter of OpenAI's inference capacity, from three providers: Google Cloud, Azure and CoreWeave. As we saw with water, whether it represents the rest is checked on some measures but not all.
- **API traffic.** Excluded, because it has no clear notion of a user query.
- **One month.** It is a snapshot of July 2026, chosen based on the data the providers could supply.
- **Indirect water and emissions outside the US.** Only US sites were analysed for these.

Also worth knowing: only about a quarter of the water data (weighted by capacity) is site-specific; the rest are cloud-region averages, which the authors expect to overstate water at newer AI sites. And the external reviewer, Watershed, reviewed the methodology without access to the data or code. Careful estimates, then, not audited ones.

## The data exists

In the section on what the study measures, queries rather than communities, OpenAI explains why it can't say how any particular data centre affects local water or the local grid:

> "Because we've rented capacity rather than built our own, we don't have that data."

This is the weakest line in the piece. The whole study rests on monthly energy readings per data centre that Google Cloud, Azure and CoreWeave shared for this report, along with water figures that were site-specific for about a quarter of the capacity. Providers can clearly share data when a large customer asks. A site's total draw on the grid and on the local watershed, and OpenAI's share of it, is the same kind of data at a different level of aggregation.

OpenAI does commit to publishing actual water use for future data centres it owns and operates. That is welcome. But most AI today runs on rented capacity, and being a tenant cannot become the standard reason why the communities next door get no numbers.

## Better software did most of the work

One more result, the one we enjoyed most. Between March and July 2026, mean energy per query fell 27% and mean water at the data centre fell 49%, even though the average query used more tokens. OpenAI attributes most of the improvement to its software. The paper's evidence is that IT energy per query dropped by the same 27%, so the gain came from the servers, not the buildings around them, although that alone doesn't separate software from newer hardware. Water fell further than energy, which the paper suggests may come from how traffic was routed or from seasonal effects. Worth watching, since July was the lowest month of the five for both energy and water, and July is when evaporative cooling usually needs more water, not less.

In four months, the energy of an average query fell by more than a quarter, mostly through software. That is what green software looks like at scale. But per-query efficiency and total consumption are different stories. As OpenAI itself notes, total use can still grow as people use AI more, and we have [written about](/blog/2026-09-28-carbon-water-land-tradeoffs/) why efficiency alone rarely brings totals down.

## What to do with these numbers

If you are estimating the footprint of AI in your own organisation, this report is one of the most complete public references any AI lab has given you. Use it well.

**Use averages for totals.** If you know how many queries, or tokens, your teams or your product send, multiply by the mean, not the median. The median is for describing one typical query, nothing more. And remember the mean reflects OpenAI's overall mix: heavy agentic use will sit above it.

**Ask your providers.** OpenAI's cloud providers shared per-site energy data, and some per-site water data, with their customer. Your cloud and AI providers can do the same for you. Ask for energy, location-based emissions and water consumption, direct and indirect, for the services you use. The more customers ask, the less exceptional this report becomes.

**Keep what's outside the boundary on the table.** Report training and embodied impacts separately if they can't be measured precisely, but don't let them quietly fall out of the picture.

If you use AI coding agents, you can also start with your own numbers. Our open-source tool [pegada-code](/blog/2026-12-03-pegada-code-ai-coding-footprint/) estimates them, as ranges rather than single figures.

OpenAI has published something genuinely useful, and the paper behind it is careful. The chart that will travel furthest is the least careful part. Read the mean, read the boundary, and ask for the data. It turns out it exists.

There is more to say about what we actually know, and don't know, about AI's energy footprint. We have a paper on exactly that coming soon.

### A note on AI use

We used AI (Claude, through Claude Code) to help read the report, check the numbers, redraw the chart and refine drafts. The analysis and the conclusions are the author's, and so is the responsibility for any errors. We estimate the AI work used between 0.43 and 1.4 kWh of electricity (about 0.68 kWh in the mid scenario), corresponding to between 26 g and 1.0 kg CO2e (about 270 g in the mid scenario). The range is wide because the carbon intensity of the electricity behind the model is unknown. The estimate is based on token counts with our open-source tool [pegada](https://github.com/GreenSeal-dev/pegada-code).

[^paper]: Chun, S., Donnelly, R., Mohammad, A. and Gaubert, R. (2026), "Inference Water and Energy Use", OpenAI, 9 December 2026. [https://cdn.openai.com/pdf/inference-energy-and-water-use.pdf](https://cdn.openai.com/pdf/inference-energy-and-water-use.pdf)
[^blog]: OpenAI (2026), "How much water and electricity does AI use?", 9 December 2026. [https://openai.com/index/how-much-water-and-electricity-does-ai-use/](https://openai.com/index/how-much-water-and-electricity-does-ai-use/)
[^google]: Elsworth, C. et al. (2025), "Measuring the environmental impact of delivering AI at Google Scale", arXiv:2508.15734. [https://arxiv.org/abs/2508.15734](https://arxiv.org/abs/2508.15734)
[^mistral]: Mistral AI (2025), "Our contribution to a global environmental standard for AI", July 2025. [https://mistral.ai/news/our-contribution-to-a-global-environmental-standard-for-ai/](https://mistral.ai/news/our-contribution-to-a-global-environmental-standard-for-ai/)
