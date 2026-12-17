---
title: 'Gardening Week: Evergreen Engineering'
kind: blog
topic: product-engineering
subtopic: architecture
secondary_topics: []
summary: Sierra dedicates a "Gardening Week" between each 6-week milestone to pay
  down technical debt (finishing stalled migrations, removing dead code, upgrading
  dependencies, building internal tooling), modeled on VS Code's practice of spending
  the first week of every release cycle on tech debt.
triage: null
skip_reason: null
source: sierra
url: https://sierra.ai/blog/gardening-week-evergreen-engineering
author: Mihai Parparita
published: '2026-10-26'
fetched: '2026-12-17T06:07:47Z'
classifier: claude
taxonomy_rev: 2
words: 761
content_sha256: 108ec0692216645fa0e57a0244aefa040b921431b797345f8d11fd2a76d9f98e
---

# Gardening Week: Evergreen Engineering

# Gardening week: evergreen engineering

Advances in AI are often compared to the Internet in the mid-90s—another time products were created at breakneck speed. Back then, a whole new programming language was added in ten days ([more or less)](https://thehistoryoftheweb.com/the-10-day-programming-language-is-a-myth/), the security protocol that became the foundation of e-commerce was shipped in a [point release](http://blog.facilelogin.com/2014/10/brief-history-of-tls.html#:~:text=The%20very%20first%20deployment%20of%20SSL%202.0%20was%20in%20Netscape%20Navigator%201.1.), and Netscape Navigator and Internet Explorer, the leading browsers of the day, released updates so quickly that they were said to operate on “[Internet Time](https://www.amazon.com/Competing-Internet-Time-Netscape-Microsoft/dp/0684863456).”

What’s less often discussed are the side effects. The two browser codebases accrued so much technical debt that they were eventually abandoned. Netscape’s sudden death became [a cautionary tale](https://www.joelonsoftware.com/2000/04/06/things-you-should-never-do-part-i/) as did Internet Explorer’s more [gradual demise](https://learn.microsoft.com/en-us/lifecycle/faq/internet-explorer-microsoft-edge#is-internet-explorer-11-the-last-version-of-internet-explorer-); JavaScript’s growing pains created challenges across the industry; and all of the early cryptography systems underpinning e-commerce were superseded once [their vulnerabilities](https://www.rfc-editor.org/rfc/rfc6176) were [known](https://www.cisa.gov/news-events/alerts/2014/10/17/ssl-30-protocol-vulnerability-and-poodle-attack).

## Intensity and craftsmanship

Speed is incredibly important to Sierra, and intensity is one of our key values. We’ve scaled to hundreds of millions of interactions with our AI agents, added [multimodal voice support](https://www.cisa.gov/news-events/alerts/2014/10/17/ssl-30-protocol-vulnerability-and-poodle-attack), and launched hundreds of features in our Agent OS over the past year—but how do we avoid the cautionary tale of those internet-era technologies?

We want to maintain both the speed of development and the craftsmanship that ensures the long-term quality of our codebase. We’ve taken inspiration from Visual Studio Code, which has delivered [monthly releases](https://github.com/microsoft/vscode/wiki/Development-Process) for years while also adapting to [changing user behavior](https://code.visualstudio.com/docs/copilot/overview). This [presentation](https://youtu.be/PMCvTL_kscI?t=1776) describes their approach, including how they spend the first week of every new release fixing their tech debt.

We use 6-week milestones (named after mountains—we’re currently on Mont Blanc), where we focus on goals that create meaningful impact for our customers. As an experiment, we dedicated a Gardening Week between these milestones to longer-term engineering work. Here’s our manifesto:

### Take out a tree stump

Is there a nearly-complete migration? Use Gardening Week to finalize it, eliminating the complexity and overhead of maintaining dual code paths. If there’s prototype or entirely unreachable code you’re aware of, remove it to avoid having to keep or migrate it.

### Invest in your tool shed

Is there a tool you wish you had—something that could make investigations easier? Or a common workflow that’s too slow? Automation is key to scaling and Gardening Week is a great opportunity to update our dependencies, ensuring we don’t fall behind.

### Plant something new, see what grows

Is there an idea you have for the next milestone, or something new you’ve never had time to prototype? Gardening Week is your chance to see if it works.

### Pull out some weeds

Gardening Week is also a great time to fix annoying bugs that keep getting punted—or investigate a test flake, speed up our suite, or add coverage for something that’s broken.

### Add to the almanac

Is there a tool you use that you wish more people knew about? Do you often answer the same questions in the #eng-help Slack channel? Use Gardening Week to write or update a “Tidbits” document to share your knowledge.

## Lessons learned from our first gardening weeks

Sometimes, the excitement of this kind of [“Snow Leopard moment](https://512pixels.net/2015/04/the-snow-leopard-moment/)” isn’t matched by results—more urgent work takes over, or folks run out of steam once the easy stuff gets fixed. We fought that inertia by fostering a sense of camaraderie across the team, with nearly everyone in Core Engineering taking part to:

- Revamp monitoring and alerts for errors during conversation serving
- Improve the performance of knowledge base searches
- Enhance Slack workflows for code releases
- Introduce a new UI for profiling production servers
- Speed up GitHub checks, with important ones made required (unblocking auto-merging)
- Clean up unused models and migrate to more recent snapshots
- Create and test a new coding interview question
- Write documentation for norms when launching a new service
- Built an LLM-powered JSON Schema generation tool

Our first Gardening Week was a great prototype for everything that followed. We’ve since merged hundreds of PRs, and looking at gardening activity over time, it’s been great to see sustained interest during both the official period and in off-cycle activity.

![Gardening activity over time](https://sierra.ai/-/cdn/image?src=https%3A%2F%2Fcdn.sanity.io%2Fimages%2Fca4jck6w%2Fproduction%2Fa0d5974fe75c7f2d164668feabfa2ce18d85ef75-2400x1200.png&width=3840&quality=75)

## Cultivate code with us

Taking a week between milestone-focused work might seem like a luxury for a start-up. But at Sierra we value intensity and craftsmanship, so Gardening Week is an investment in the long-term quality of our software.

If you’re an engineer who loves to move fast and understands that today’s maintenance enables tomorrow’s innovations, grab your trowel and join us—we’re [hiring](https://sierra.ai/careers).
