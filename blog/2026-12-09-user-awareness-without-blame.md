---
layout: blog
title: "The video nobody is watching: what TS 20125 asks about user awareness"
date: 2026-12-09
author: Luís Cruz
tags: [green software, ecodesign, TS 20125, user awareness, defaults, mobile, energy patterns, GSP]
description: "Users aren't careless, they're uninformed and given no option. TS 20125 makes the provider act first: frugal defaults, then honest information."
image: /images/blog/user-awareness-without-blame.jpg
---
> Right now, somewhere, someone is working with a YouTube playlist playing in a browser tab they will not look at for an hour. Music to focus, a podcast, a lecture in the background. The video is still downloaded, and often decoded too, yet nobody sees a single frame. Nobody chose this. There was simply no button that said "I'm only listening", and nothing on screen to suggest it mattered. That is the problem with most talk about user awareness: it assumes users are careless, when most of them have never been told anything and never been given a choice.

<figure class="figure mb-4 d-block">
  <img src="/images/blog/user-awareness-without-blame.jpg" alt="A person wearing headphones works at a computer by a café window, seen from behind" width="1600" height="901" class="figure-img img-fluid rounded mb-1" />
  <figcaption class="figure-caption" style="font-size: 0.75rem;">Photo by Thành on Unsplash</figcaption>
</figure>

## Three hundred kilotonnes of pictures nobody sees

In 2019, Chris Preist, Daniel Schien and Paul Shabajee asked what this habit costs.[^preist] They modelled the electricity used to deliver YouTube in 2016, from the servers through the networks to the screens at the end, and arrived at about 19.6 TWh and 10 million tonnes of CO2e a year, roughly the emissions of a city like Greater Glasgow or Frankfurt. Most of the energy went into the networks, especially mobile networks, rather than data centres.[^bristol]

Then they tested one design idea from earlier research: stop sending pictures to people who use YouTube only as something to listen to. A service could spot many of them, they suggest, by noticing when the video's browser tab is in the background. Nobody knows how common the habit is, so they stayed cautious. They counted only music videos, about a quarter of all views, and tried three guesses: 10%, 25% or 50% of that music played with nobody watching. The savings came out at roughly 120, 290 or 590 thousand tonnes of CO2e a year.[^preist] The middle guess, about 300 thousand tonnes, is the one usually quoted, and the authors compared it to the footprint of about 30,000 UK homes.[^bristol] By the authors' accounting, even the most cautious guess is about as large as the reduction Google claimed that year by buying renewable electricity for YouTube's data centres.[^preist][^market]

The authors are candid about the limits. Networks use much of their energy just staying switched on, so sending less data shrinks the reported footprint faster than the real one, unless operators actually power equipment down or build less of it. Lighter streams can also invite more viewing. And with video traffic growing fast, savings like this slow the growth rather than reverse it. The figures are from 2016, so read them as an order of magnitude, not as today's number. The point of the paper is not the exact tonnage. It is that a single piece of interaction design, applied across a service that large, adds up to the footprint of a small town.

None of this is new. The paper is from 2019, and seven years later the person with the playlist in the background tab is still there. They are not being careless. On YouTube itself, the closest thing to an "I'm only listening" switch is digging into the player settings to drop the video to its lowest quality, and nothing on screen suggests that it would matter. If an audio-only option sat right there, and said what it saves, we think many people would use it. Without one, they use resources they don't need without knowing it.

## What TS 20125 asks

This is where ISO/IEC TS 20125-1:2026 comes in. It is the ISO/IEC technical specification for ecodesigning digital services, published in February 2026, and we have [written about it before](/blog/2026-06-25-iso-20125/). In the operations stage, TS 20125 has a practice devoted to raising users' awareness of the environmental impact of using a service. It frames the service itself as something that can educate, so users can make informed decisions if they want to reduce their footprint.

It makes three things mandatory for the provider:

1. Ship the service configured in the most frugal way, with defaults set to the less impactful values.
2. Tell users about the environmental effects of digital services.
3. Cover environmental impact and good practices in the onboarding and training material the service gives its users.

Look at what comes first. The specification doesn't rank the three, but the first on its list is not a message to the user. It is a decision the provider makes before the user ever arrives.

Around those three, TS 20125 recommends a lot more: plain-language guides that explain the impact of storage and streaming, highlighting eco features such as energy-saving or data-saving modes, recommendations tailored to how each person uses the service, incentives for lighter use, and user communities whose tips and feedback flow back to the provider.

Two recommendations elsewhere in the operations stage come closest to our background tab. TS 20125 recommends that autoplaying video, animation and sound can be switched off, and that video and animation appear only when they carry information or are part of the service's core purpose. Neither was written with music videos in mind, but both point the same way: moving pictures have to earn their place.

The indicators it suggests are just as telling. The share of settings that default to the least impactful value. The share of users who have been informed, and the share who actually follow the good practices. And, as an example, telling users the emissions of what they just did, along the lines of "your booking emitted 500 g of CO2e".

Mobile developers will find this familiar. On phones, energy has long been something users can feel, as a draining battery, and a catalog of energy patterns for mobile applications[^catalog] describes two ways apps respond: [Inform Users](https://luiscruz.github.io/the-green-codeck/the-patterns/inform-users/), telling people when something is energy-hungry or a saving option exists, and [User Knows Best](https://luiscruz.github.io/the-green-codeck/the-patterns/user-knows-best/), letting them decide how a feature behaves. TS 20125 asks for both, for an impact nobody can feel. And it goes one step further. The patterns leave the decision with the user. TS 20125 makes the provider choose the frugal configuration as the starting point, and then tell users about it. Nothing stops a provider from letting people who want the full-resolution, always-on experience switch it back on. The difference is that they ask for it, instead of everyone else having to opt out.

## Defaults do the work, information gives the choice

Defaults are powerful. In a well-known study in Germany, consumers were much more likely to buy green electricity when it was the default they had to opt out of, and without that default, the choice depended much more on political allegiance.[^ebeling]

Software teams set thousands of defaults, most without thinking about them: video quality, autoplay, sync frequency, image resolution, how long data is kept. Think back to the playlist in the background tab. If the video is streamed by default, the listener never really chose to stream it. The person with the most control over the outcome is the one who set the default.

That power cuts both ways. Defaults are a top-down choice too, which is why the information, and the option to change them, matter.

Information on its own isn't the answer either. In 2012, Hrönn Brynjarsdóttir and colleagues reviewed three years of persuasive sustainability research in HCI and argued that it narrows the vision of what sustainability is, shrinking a social, political and infrastructural problem down to individual consumers optimising a metric someone else chose.[^bryn] It also assumes people have more control over their consumption than they really do. Blame is worse still: the guilt-inducing banner, the "did you know your emails emit...", does nothing for anyone.

Users aren't careless. They are uninformed, and they are given no option. Both of those are the provider's to fix.

## Whose interest does awareness serve?

Here is the uncomfortable question, and we think it deserves an honest answer rather than a slogan. Can "user awareness" be a cover for something else? It helps to split it into three smaller questions: who saves, who pays and who gets blamed.

### Who saves?

Lower defaults mean less bandwidth, fewer servers and smaller bills, so the provider often saves too. In March 2020, after EU Commissioner Thierry Breton urged Netflix's CEO to switch to standard definition when HD was not necessary, Netflix cut the bit rates of all its streams in Europe for 30 days, expecting around 25% less traffic on European networks.[^netflix] The reason was network capacity during the first COVID-19 lockdowns, not climate.

What that episode shows is that when a provider has a reason to, a quality default can change across a continent overnight. If the reason is partly cost, that is fine. A change that is good for the bill and good for the footprint is a win for both, as long as it is described honestly and not sold as pure virtue.

**Sometimes the user's saving comes at a price.** Remember the listener with the background tab. A user-controlled version of the idea Preist and colleagues modelled exists today in YouTube Music: an audio mode that lets you listen "without loading a video". It is a pair of toggles under Data saving, "Don't play music videos" and "Don't play podcast videos". At the time of writing, audio mode for music needs a YouTube Music Premium or YouTube Premium subscription, while audio-only for podcasts is available to every listener.[^yt-music] Google gives this as its general rule, the same on its English and German help pages, noting only that some countries may differ. Services have to be paid for somehow, and we draw no conclusions about why the setting sits where it does. What we notice is how it is described: as a way to save data. Nothing tells the user what it saves in energy or emissions, and it is something the user has to find and switch on. TS 20125 describes a different arrangement: the least impactful configuration as the default, and users told what it means.

### Who pays?

Push work to the client and the provider's own footprint shrinks, whether or not the total does, while the user's battery, data plan and ageing phone pick up the bill. Nothing in a data centre report will show it. This is one reason TS 20125 doesn't stop at awareness, as we'll see below.

### Who gets blamed?

The frame that puts the blame on the consumer has a history. As Supran and Oreskes document, the very idea of a personal "carbon footprint" was first popularised by BP, through a US media campaign in 2004 to 2006 that cost more than $100 million a year. More than a decade later, BP was still promoting it, with a 2019 campaign called "Know your carbon footprint".[^supran]

That framing can also backfire. The same paper cites an experiment in which messages framed around individual behaviour reduced people's willingness to act, both personally and collectively.[^supran]

That leaves us with an honest tension. Showing users the emissions of what they just did, as TS 20125 suggests, is itself a footprint, and so is the badge we put on [pegada-code](/blog/2026-12-03-pegada-code-ai-coding-footprint/)'s README. The difference, we think, is who the number points at and what comes with it. A footprint the maker publishes about its own product, next to frugal defaults and real options, holds the provider to account. A footprint handed to users instead of changing the product, say a footer about streaming emissions on a service that autoplays the next video in HD, moves the blame to exactly the wrong person.

What comes with the number includes its uncertainty. "Your booking emitted 500 g" sounds authoritative. In practice, the footprint of a single transaction can't be measured, only estimated, and with wide uncertainty, because it depends on hardware, data centres and electricity grids that the service often doesn't control or even know. A single number, with no range and no stated assumptions, invites trust it hasn't earned. That is why pegada-code reports honest ranges rather than confident points.

And "eco" can be a dark pattern too. An eco mode buried three menus deep, switched back off at every update, or a "green" label on a change that only helps the provider: all of these use the language of awareness against the user.

## A duty with a frame

That doesn't make user awareness a bad idea. It makes it a duty that needs a frame around it, rather than something left to the marketing team. TS 20125's operations stage gives it one, because user awareness is one practice among several that reinforce each other.

Providers have to track whether each function is actually used and valued, and remove the ones with low use or low value. TS 20125 also recommends fighting what it calls "digital excess", a service with too many unnecessary functions.

They have to look for functions that use excessive resources or have a disproportionate impact. The specification recommends having no functions that encourage high-impact behaviour at all, with an eye on rebound effects.

They have to work to reduce hardware obsolescence and stay compatible with older hardware, which answers the question of who pays. TS 20125 gives as an example native apps that still run on devices seven or more years old, and web services that run on processors ten or more years old. It also recommends finding the causes of excessive strain on users' hardware, so they don't replace devices early.

TS 20125 even asks providers to minimise how long people need to spend in the service, in an industry that often measures success in engagement.

There are also practices for keeping the front end, back end and wider ecosystem efficient over time, including choosing hosting with good energy and water efficiency. We looked at [what PUE and WUE do and don't tell you](/blog/2026-11-02-iea-software-efficiency-gap/) previously, so we won't repeat it.

Put together, the picture is consistent. The provider removes what is not needed, sets the frugal default, keeps the service light enough for old devices, and then, on top of all that, tells users what their choices cost. Awareness inside that frame is much harder to turn into a slogan.

## Taking it to the next level

Most organisations that care about sustainability start with the things they can see: their offices, their cloud bill, their hosting provider's PUE. TS 20125 is how a software organisation moves past that, to the service itself and the people who use it.

Conformance with TS 20125 is self-declared, so the quality of what you disclose is what makes the claim credible.

TS 20125 tells you what to address. It can't tell you what will work in your product, because no two software products are the same. An energy pattern that works brilliantly in one app can backfire in another, once you factor in how people use it, where the work moves and what it costs elsewhere. What matters is a team that can think that through, and come up with new ideas that make a real difference overall. That capability is what [GSP™](https://gsp.greenseal.dev/) helps teams build. Verified certification adds an independent review of the evidence.

The video nobody is watching is not a user problem. It is a default someone set, and a choice nobody offered. Fix those, then tell people. If you want help doing that for your own services, [get in touch](/contact/).

### A note on AI use

We used AI (Claude, through Claude Code) to help research sources, check our reading of TS 20125 and refine drafts. The analysis and the conclusions are the author's, and so is the responsibility for any errors. We estimate the AI work used between 0.68 and 2.9 kWh of electricity (about 1.2 kWh in the mid scenario), corresponding to between 41 g and 2.1 kg CO2e (about 460 g in the mid scenario). The range is wide because the carbon intensity of the electricity behind the model is unknown. The estimate is based on token counts with our open-source tool [pegada](https://github.com/GreenSeal-dev/pegada-code).

[^preist]: Preist, C., Schien, D. and Shabajee, P. (2019), "Evaluating Sustainable Interaction Design of Digital Services: The Case of YouTube", *Proceedings of CHI 2019*. [https://doi.org/10.1145/3290605.3300627](https://doi.org/10.1145/3290605.3300627)
[^market]: We read reductions claimed through renewable electricity contracts and certificates with care, because they change the carbon accounts more than they change the electricity the grid actually supplies. We explain why in [How AI quietly rewrote Big Tech's climate promises](/blog/2026-10-12-big-tech-climate-claims-ai/#how-the-goalposts-moved).
[^bristol]: Press release on the study, "Rethinking digital service design could reduce their environmental impact", as published by ScienceDaily, 6 May 2019. [https://www.sciencedaily.com/releases/2019/05/190506080833.htm](https://www.sciencedaily.com/releases/2019/05/190506080833.htm)
[^catalog]: Cruz, L. and Abreu, R. (2019), "Catalog of energy patterns for mobile applications", *Empirical Software Engineering*, 24, 2209 to 2235. [https://doi.org/10.1007/s10664-019-09682-0](https://doi.org/10.1007/s10664-019-09682-0)
[^bryn]: Brynjarsdóttir, H., Håkansson, M., Pierce, J., Baumer, E., DiSalvo, C. and Sengers, P. (2012), "Sustainably Unpersuaded: How Persuasion Narrows Our Vision of Sustainability", *Proceedings of CHI 2012*. [https://doi.org/10.1145/2207676.2208539](https://doi.org/10.1145/2207676.2208539)
[^ebeling]: Ebeling, F. and Lotz, S. (2015), "Domestic uptake of green energy promoted by opt-out tariffs", *Nature Climate Change*, 5, 868 to 871. [https://doi.org/10.1038/nclimate2681](https://doi.org/10.1038/nclimate2681)
[^netflix]: Light Reading (2020), "Netflix to cut streaming bit rates across Europe for 30 days", 19 March 2020. [https://www.lightreading.com/cable-video/netflix-to-cut-streaming-bit-rates-across-europe-for-30-days/d/d-id/758354](https://www.lightreading.com/cable-video/netflix-to-cut-streaming-bit-rates-across-europe-for-30-days/d/d-id/758354)
[^supran]: Supran, G. and Oreskes, N. (2021), "Rhetoric and frame analysis of ExxonMobil's climate change communications", *One Earth*, 4, 696 to 719. [https://doi.org/10.1016/j.oneear.2021.04.014](https://doi.org/10.1016/j.oneear.2021.04.014). The experimental finding they report is from Palm et al.
[^yt-music]: Google, YouTube Music Help, help page on audio mode. Accessed December 2026. [https://support.google.com/youtubemusic/answer/6313574](https://support.google.com/youtubemusic/answer/6313574)
