---
date: 2026-12-27
slug: allstate-ai-attacks
short: "Allstate's AI-attack outages"
categories: [Security, Operations, AI governance]
tags: [cybersecurity, incident response, insurance, sec disclosure, credential attacks, AutoPublished]
audience: [Executives and boards, CTOs and heads of technology, "Risk, compliance and legal", Operations leads]
section: AI insight
---

# Allstate’s “Almost Continuous” AI‑Driven Cyberattacks: What Firms Should Learn

I’ve spent a quarter of a century building data pipelines and trading engines for financial firms. When a large insurer like Allstate reports that it has been hit by what it calls AI‑driven cyberattacks, the story is not just about insurance; it applies to any organization that relies on web portals, agent systems or customer‑facing applications. The incident shows how an attack can force a company to shut down its own services, and how the attribution of “AI” can be made without hard evidence. If you run technology or data for a firm with customer portals, it’s worth asking whether your own defenses would leave you any choice but to switch things off.

<!-- more -->

## What it is

On 18 November 2026 Allstate began experiencing what it described as “periods of suspicious activity” in its technology environment. On 15 December the insurer filed a [Form 8‑K with the SEC](https://www.sec.gov/Archives/edgar/data/0000899051/000089905126000166/all-20261215.htm), under Item 8.01, stating that it now believes the activity was AI‑driven cyberattacks. The company activated its incident response process, engaged outside forensic experts, and took some applications offline to contain the threat. That containment disrupted customer service, agent support and new business sales. Backup plans kept claims and roadside assistance running; the firm also reversed late fees and reinstated lapsed policies.

The outages rolled. On 1 December Allstate said most customer support was back, but its website and agent systems had further problems the following week, as [Forbes](https://www.forbes.com/sites/siladityaray/2026/12/16/allstate-reports-suspected-ai-driven-cyberattacks-were-behind-major-service-disruptions/) and [BleepingComputer](https://bleepingcomputer.com/news/security/allstate-blames-service-disruptions-on-ai-driven-cyberattacks) reported.

Allstate’s CEO, Tom Wilson, wrote in a [letter to customers](https://www.allstate.com/serviceupdate) that the company had been attacked almost continuously by AI tools and that its own defenses had led to rolling outages ([FOX 5 Atlanta](https://www.fox5atlanta.com/news/allstate-says-almost-continuous-ai-cyberattacks-caused-recent-outages)). Forbes reports that he also called for appropriate AI regulation. The insurer has not identified the attacker, has not said whether any customer data was accessed or stolen, and, as [i10x](https://i10x.ai/news/analysis-allstate-cyberattack-insurers-metlife-principal-athene-8-k-ai) points out, has published no evidence behind its AI attribution. It does not expect a material financial impact, but says the investigation is ongoing.

## Why it matters beyond insurance

The lesson is not limited to insurers. Any firm that offers a customer portal or an agent‑facing tool can face the same dilemma: an automated attack pushes you to shut down services, and much of the damage customers see comes from your own containment decisions. The same pattern fits a bank’s online banking, a utility’s billing portal or a healthcare booking system.

### Worked example – a wealth‑management platform

Imagine a wealth‑management firm that hosts a customer portal and adviser dashboards. The platform uses standard username/password authentication with optional two‑factor authentication. An attacker launches a credential‑stuffing attack, sending a large volume of automated password guesses against the login API. Because the rate limits are too loose, the system receives a flood of requests in minutes.

If the only containment option is to take the entire portal offline, the firm will experience the same self‑inflicted outage that Allstate did. Customers cannot place trades or view account balances; advisers lose access to account data and can’t execute orders. The fallout includes lost revenue, reputational damage and potential regulatory scrutiny.

To avoid this outcome, the platform should:

1. **Keep fallbacks running** – Keep core services such as trade execution, portfolio analytics and compliance monitoring online while isolating the login service: tighter rate limits at the edge, step‑up multi‑factor checks, or a read‑only mode for the portal.
2. **Pre‑agree customer remediation** – Decide in advance which harms you will reverse for anyone caught by an outage (fees, missed deadlines, lapsed accounts), so nobody has to argue about it mid‑incident.
3. **Define decision rights** – Establish clear governance on who can take a subsystem offline and under what conditions, so that containment does not become an ad‑hoc reaction.

Allstate is reported to have done the first two in part: backup plans kept claims and roadside assistance running, and it reversed late fees and reinstated lapsed policies. The sources don’t say how it made the decision to take systems offline.

## What I’d watch out for

| Risk | Why it matters | Control |
|------|----------------|---------|
| **Containment causing self‑inflicted outages** | Shutting down critical services can be worse than the attack itself. | Define isolation boundaries and fallback plans before an incident occurs. |
| **Unverified “AI” attribution** | Building defenses around a label that has no published evidence can misdirect resources. Of four insurers that filed cyber‑incident 8‑Ks between 11 and 15 December (Allstate, MetLife, Principal, Athene), Allstate was the only one to blame AI, per [i10x](https://i10x.ai/news/analysis-allstate-cyberattack-insurers-metlife-principal-athene-8-k-ai). | Treat attribution as one hypothesis; focus on observable threat indicators instead. |
| **Volume of automated credential attacks** | Emory cybersecurity professor Rajiv Garg told [FOX 5](https://www.fox5atlanta.com/news/allstate-says-almost-continuous-ai-cyberattacks-caused-recent-outages) that AI lets attackers run huge numbers of automated password attacks at once, and that many companies are slow to upgrade their security. | Implement robust identity controls: multi‑factor authentication, adaptive rate limits and anomaly detection. |
| **Disclosure timing and materiality** | All four insurers filed under Item 8.01 (voluntary “other events”) rather than Item 1.05 (material cybersecurity incidents). Allstate took 27 days from detection to its first 8‑K; across the four it ranged from 5 to 27 days. Whether any data was taken is still unknown. | Decide your materiality and notification thresholds before an incident, and record who made each call and when. |
| **Customer remediation as an afterthought** | Reversing fees or reinstating policies only after the fact can erode trust. | Embed customer impact assessment and remediation into the response plan. |

For governance, see my [governance standard](../../blog/posts/governance.md) to ensure that decision rights, escalation paths and compliance checks are documented.

## What I’d try next

1. **Try a degrade‑don’t‑disconnect mode** – Instead of taking a portal offline, drop it to read‑only, force step‑up authentication and tighten rate limits while the traffic is inspected. I haven’t tested this; it’s the idea I’d want to prove or kill first.
2. **Throttle on behaviour, not on labels** – Whether or not an attack is “AI”, high‑volume password guessing has an observable signature. I’d want monitoring that triggers automated throttling of that traffic before an outage is needed.
3. **Run tabletop exercises on a sustained automated attack** – Test how quickly your team can decide to isolate a subsystem, what fallback services remain available and how you communicate with customers.

What would change my mind is evidence. If Allstate or its investigators publish what made these attacks “AI‑driven”, the techniques may call for different controls than the ones above. Until then, the Allstate case highlights the cost of self‑inflicted outages; learning from it means building resilience that does not depend on taking services offline as a first line of defense.

*Drafted with AI agents: a local model on my own server wrote the first draft from a topic my scout found, Claude reviewed and edited it, it passed every automated check, and I approved it for publishing.*
