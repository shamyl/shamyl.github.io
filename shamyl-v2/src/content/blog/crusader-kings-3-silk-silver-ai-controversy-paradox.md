---
title: "When AI Writes Your DLC: What the Crusader Kings 3 Silk & Silver Controversy Reveals About Generative AI in Game Development"
date: 2026-12-23
description: "Paradox Interactive shipped AI-generated event text in the Crusader Kings 3 Silk & Silver DLC without disclosing it, triggering review bombing and mod developer protests. The controversy offers a case study in what happens when AI tools move from support to shipped content without adequate quality control."
tags: ["game-development", "generative-AI", "Crusader-Kings-3", "Paradox-Interactive", "AI-disclosure", "product-building"]
featured: true
seoTitle: "Crusader Kings 3 AI Controversy: What Paradox Got Wrong"
seoDescription: "Paradox shipped AI-generated text in the CK3 Silk & Silver DLC without disclosure, triggering review bombing and mod protests. What it reveals about generative AI in game development."
canonical: "https://shamylmansoor.com/blog/crusader-kings-3-silk-silver-ai-controversy-paradox/"
dateModified: "2026-12-23"
---

When Paradox Interactive released the Silk & Silver expansion for Crusader Kings 3 on November 17, 2026, players quickly noticed that something was wrong with the in-game event text. Dialogue felt generic, repetitive, and oddly structured — hallmarks of large language model output. After days of community pressure, Paradox confirmed that generative AI had been used to produce significant amounts of the DLC's event content. The backlash was immediate: Steam reviews for the DLC dropped to overwhelmingly negative, mod developers threatened to abandon the game, and Paradox's own employees reportedly told management that AI use had become mandatory. The episode is now one of the most visible case studies in what happens when AI tools move from supporting development to generating shipped player-facing content without adequate quality control.

## In Brief

- Paradox released the Silk & Silver DLC for Crusader Kings 3 on November 17, 2026, at $21.99 on Steam
- Players identified AI-generated event text, which the studio later confirmed
- The DLC's Steam reviews are 11% positive in the last 30 days (1,565 reviews), with 17% positive overall (1,624 reviews) — an "Overwhelmingly Negative" rating
- The base game's recent reviews dropped to 32% positive (4,646 reviews in 30 days), compared to 84% positive across all 54,191 lifetime reviews
- Game director Alexander Oltner apologized but framed the issue as quality control failure, not a tooling problem
- Paradox Development Studios head Thomas Johansson doubled down on AI use while promising Steam AI disclosures going forward
- Mod teams including Elder Kings and A Game of Thrones announced they would not support the DLC or future patches
- Polygon reported on December 18, 2026 that Paradox had made AI use mandatory for employees, with a slide stating the company would no longer accept "opting out, waiting it out, hoping AI goes away"

## What Actually Happened

The Silk & Silver expansion, released on November 17, 2026, added a new merchant government type, trading mechanics, and content centered on the Silk Road. According to the DLC's Steam page, it was developed by Paradox Development Studio, the internal team behind the Crusader Kings series.

Shortly after launch, players began posting screenshots of event text that exhibited characteristics typical of AI-generated writing: repetitive sentence structures, generic descriptions, and a tonal flatness inconsistent with the handcrafted narrative events that Crusader Kings 3 is known for. The game's event system — where randomized narrative vignettes present the player with choices that affect their character's story — is one of the franchise's core appeals. When that content feels machine-generated, it undermines the game's central promise.

Community pressure built across the Paradox forums, Reddit, and Steam reviews. On December 10, 2026, Paradox published the first of what would become multiple statements on the DLC's Steam announcements page. Game director Alexander Oltner acknowledged that event content in Silk & Silver was "well below our quality standards" and promised rewrites. A more detailed statement followed on December 15, 2026, in which Oltner explained that AI tools had been used during content authoring and that quality control processes had not been followed.

According to Polygon's reporting on December 22, 2026, Oltner argued that the problem was not the use of AI tools itself, but the failure to properly review and refine the output. He did not commit to reducing AI usage in future content.

A few days later, Thomas Johansson, head of Paradox Development Studios, released a separate statement acknowledging that bad content had shipped due to AI, but reaffirming the studio's commitment to using generative AI. He promised that Paradox would include Steam AI disclosures going forward. However, as Polygon noted, Paradox had already sold the DLC on Steam without disclosing its AI-generated content — the AI disclosure now visible on the Steam page was added after the controversy.

The Steam AI Generated Content Disclosure on the Silk & Silver page reads: "AI tools were used to support the development of this game. In all such cases, the final results reflect the creative vision and craft of our developers."

## How Paradox Actually Uses AI

The December 15 statement on the DLC's Steam page provided unusual transparency about how AI is used across Paradox Development Studio's workflows. The breakdown by discipline is worth examining because it reveals the spectrum between widely accepted and highly controversial AI use:

**Programming:** AI coding tools are used for code analysis, refactoring, and generation. The studio reports that these tools are "at least partially used for most aspects of our programming tasks," including investigating code paths and connecting them to Git history. All code still goes through peer review. The statement notes that faster code generation has enabled fixes and refactors that were previously considered too time-consuming.

**UX:** The UX team uses AI to add temporary code support for UI prototypes, allowing designers to build functional greybox interfaces before handing off to programmers. This reduces handoff cycles and enables earlier playtesting.

**Art:** AI has been used since 2024 to create synthetic reference photos for lighting, posture, and detail. A small percentage of art assets include AI-generated elements used as collage material. Artists also use AI coding agents to build custom tools like Photoshop and Blender plugins.

**QA:** AI helps manage bug databases — finding duplicates, tracing related issues, and understanding root causes. QA has built tools, including a "Currency Tracker" that visualizes in-game economic behavior, helping produce more actionable bug reports.

**Design:** AI is used for scripting support, enabling faster prototyping and playtesting. It also handles repetitive mass-content tasks like database work and content audits.

**Production:** AI tools collate project data into readable formats. Machine translation is used for early localization passes, with human translators reviewing all strings.

**Writing:** This is where the controversy lies. The statement acknowledges that AI was used to generate event text — the player-facing narrative content that is central to the Crusader Kings 3 experience. Oltner, who has written "hundreds if not thousands of events" over his decade with the franchise, admitted that the AI-generated content was not subjected to adequate review.

The distinction matters. Using AI for code analysis, bug tracking, or prototyping workflows is broadly accepted in software development. Using AI to generate the creative text that players pay to experience — and shipping it without disclosure or proper review — is where the studio crossed a line that its audience was not willing to accept.

## The Community Response

The reaction from Crusader Kings 3's community has been severe and multifaceted.

**Steam reviews:** The base game's recent reviews dropped to 32% positive (4,646 reviews in the last 30 days), compared to 84% positive across all 54,191 lifetime reviews. The Silk & Silver DLC fared worse: 11% positive in the last 30 days (1,565 reviews), with 17% positive overall (1,624 reviews). Steam classifies this as "Overwhelmingly Negative."

**Mod developers:** Several major mod teams responded with protests. The team behind A Game of Thrones, one of the most popular CK3 mods, stated they would maintain their existing policy of not using AI in mod development. The Elder Kings team, which creates an Elder Scrolls-inspired total conversion, went further — announcing they would not release new versions compatible with the game's future patches. In a statement, the Elder Kings team wrote: "Continuing to compatch to sloptent written by Claude, reviewed by Claude, and shipped by Claude is a genuine nightmare scenario when we want to focus on creating and improving content in the mod." The specific reference to Claude, Anthropic's AI assistant, suggests the modders identified the tool used to generate the shipped content.

**Employee reports:** According to Polygon's reporting on December 18, 2026, a recent company presentation at Paradox included a slide stating that the company would no longer accept: "Opting out. Waiting it out. Hoping AI goes away. Choosing not to build the skill." The report, originally published by Vertical Slice, claimed that Paradox had told employees that "refusing has consequences." Serge de Gosson de Varennes, VP of Data, Analytics & AI at Paradox Interactive, responded that the quote lacked context and that building AI skills was now a work expectation, not a threat.

## Why This Matters

The Silk & Silver controversy matters beyond Crusader Kings 3 for several reasons:

**Disclosure versus transparency.** Steam introduced AI content disclosure requirements in early 2024, requiring developers to declare any AI-generated content in their games. Paradox added the disclosure to the DLC's Steam page only after the community identified the AI-generated text. The studio sold the product for nearly a month without disclosure. This raises a question that regulators and platforms will increasingly face: what constitutes meaningful disclosure, and who enforces it?

**Tool versus output.** Paradox's statements consistently frame the issue as a quality control problem rather than a tooling problem. This framing implies that with better review processes, AI-generated content would be acceptable. Many players and modders disagree — they argue that AI-generated narrative content is fundamentally inferior because it lacks the intentionality, cultural awareness, and creative judgment that human writers bring. This is not a quality control debate; it is a debate about what kinds of creative work should be automated.

**The productivity trap.** The Polygon report about mandatory AI use at Paradox reveals a pattern that extends beyond one studio. When AI adoption becomes a corporate mandate rather than a team decision, the pressure to use AI tools can override individual judgment about when they are appropriate. For product teams, this is a cautionary tale about the difference between enabling AI use and requiring it.

**Community trust as a moat.** Crusader Kings 3 has built one of the most dedicated strategy game communities in the industry. The mod ecosystem — from A Game of Thrones to Elder Kings — extends the game's lifespan and value far beyond what Paradox alone produces. When that community loses trust in the studio's content quality, the damage compounds. Modders who stop updating their mods reduce the game's value. Players who review-bomb the base game discourage new purchases. The community is not just an audience; it is infrastructure.

## What the Data Says About AI in Game Development

The Crusader Kings 3 controversy aligns with broader industry data. According to the [2026 GDC State of the Game Industry survey](https://shamylmansoor.com/blog/generative-ai-game-development-gdc-survey-2026/), 40% of game industry professionals use generative AI tools, but only 6% use them for player-facing content. The most common use cases are research and brainstorming (73% of AI users), not generating shipped content. Meanwhile, 52% of industry professionals believe generative AI is having a negative impact on the industry — up from 30% the prior year.

Paradox's own AI usage breakdown largely fits this pattern: AI for code analysis, bug tracking, and prototyping is uncontroversial and widely practiced. The controversy is specifically about AI generating the creative text that players pay for — the 6% use case that the GDC survey shows most developers avoid.

Five days before the Silk & Silver DLC launched, game worker unions from Ireland, Spain, and Milan published a [joint manifesto](https://shamylmansoor.com/blog/unreal-engine-6-blueprints-removed-verse-ai-game-development/) warning that generative AI "is currently harming the games industry, its workers and the games they produce." The manifesto argued that AI creates unrealistic pressure on timescales and enables employers to abdicate responsibility for creative decisions. The CK3 controversy illustrates exactly these concerns.

## What This Means for Product Teams and Educators

For product builders, the Crusader Kings 3 episode offers several practical lessons:

**Separate internal tools from shipped output.** Using AI for code refactoring, bug analysis, or prototyping is categorically different from using AI to generate the product that customers receive. Teams that conflate these two use cases risk the kind of backlash Paradox experienced. A useful internal heuristic: if the customer can see it, read it, or hear it, a human should have written it — or at minimum, reviewed it so thoroughly that the AI's contribution is indistinguishable.

**Disclosure is not optional.** Even if platform requirements feel like bureaucracy, failing to disclose AI-generated content erodes trust in ways that are far more expensive than compliance. Paradox's post-controversy disclosure looked like damage control, not transparency.

**Mandates backfire.** When [AI coding tools become mandatory](https://shamylmansoor.com/blog/ai-coding-agent-hidden-costs-vibe-tax/) rather than optional, teams lose the ability to exercise judgment about when tools help and when they hurt. The [risk of developer skill atrophy](https://shamylmansoor.com/blog/ai-coding-tools-developer-skill-atrophy/) is real, but the more immediate risk is shipping work that no one on the team can fully stand behind.

For STEAM educators, the controversy is a teachable moment. Students learning game development — whether in [Godot](https://shamylmansoor.com/blog/godot-game-engine-steam-education/), Unreal, or any other engine — need to understand that AI tools can support their workflow without replacing the creative judgment that makes their work worth sharing. The difference between using AI to debug a script and using AI to write your game's story is the difference between a calculator and a ghostwriter.

## What to Watch Next

- Whether Paradox rewrites the AI-generated content in Silk & Silver to a standard the community accepts, and whether that restores review scores
- Whether other studios reconsider shipping AI-generated narrative content in the wake of this backlash
- How Steam and other platforms enforce AI disclosure requirements — currently, disclosure appears to be self-reported, with no verification mechanism
- Whether the modding community's protest spreads to other Paradox titles or other studios
- Whether regulatory bodies in the EU or UK treat non-disclosure of AI-generated content as a consumer protection issue

## Product Builder's Perspective

From a product-building perspective, the most striking aspect of this controversy is not that AI was used — it is that no one in the production chain stopped the content from shipping. Paradox's own statement acknowledges that quality control processes existed but were not followed. That is not a technology problem. It is an organizational problem.

When teams scale, the gap between the people who set policies and the people who execute them widens. AI tools accelerate production, but they also accelerate the rate at which under-reviewed content can reach customers. If your review processes were designed for human-authored content at human production speeds, they may not be adequate for AI-assisted production at machine speeds.

The lesson is not that AI should be banned from creative workflows. The lesson is that adopting AI tools without simultaneously upgrading quality control, disclosure practices, and community communication is a recipe for exactly this kind of failure. The technology moved faster than the processes, and the community noticed.

## Sources

- [Crusader Kings 3: Silk & Silver DLC on Steam](https://store.steampowered.com/app/4232910/Crusader_Kings_III_Silk__Silver/) — DLC page with AI disclosure, review data, and pricing
- [Crusader Kings 3 on Steam](https://store.steampowered.com/app/1158310/Crusader_Kings_III/) — Base game page with review data
- [Polygon: "Crusader Kings 3 fans in open revolt as studio embraces AI"](https://www.polygon.com/crusader-kings-3-ai-use-dlc-fan-outcry/) — Published December 22, 2026
- [Polygon: "Crusader Kings studio reportedly makes AI use mandatory for employees"](https://www.polygon.com/paradox-interactive-ai-use-mandatory/) — Published December 18, 2026
- [Paradox Development Studio statement on Silk & Silver and AI usage](https://store.steampowered.com/news/app/1158310/view/562549970963530218) — Steam announcement, December 15, 2026
- [Game Developer: "European Game Worker unions publish manifesto warning against unchecked AI usage"](https://www.gamedeveloper.com/production/europe-s-game-worker-unions-publish-a-manifesto-warning-against-unchecked-ai-usage) — Published November 17, 2026
- [2026 GDC State of the Game Industry report analysis](https://www.gamedeveloper.com/business/generative-ai-game-development-gdc-survey-2026) — Game Developer, November 12, 2026
