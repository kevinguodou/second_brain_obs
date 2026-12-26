---
title: "Post by @saprmarks on X"
source: "https://x.com/saprmarks/status/2135505059924656192"
author:
  - "[[@saprmarks]]"
published: 2026-12-23
created: 2026-12-24
description: "Today METR released two reports, the first outputs of their embedded assessment with employee-like access. In this thread I’ll discuss METR"
tags:
  - "clippings"
---
Today METR released two reports, the first outputs of their embedded assessment with employee-like access.

In this thread I’ll discuss METR’s alignment assessment. In addition to being a good overview for the public of the situation inside Anthropic, METR’s work was also informative for our internal alignment work. Below, I’ll go through what I think are some of the most notable bits of METR’s assessment.

I agree with METR about the facts on the ground, and I personally think that the general situation with alignment is worrying, especially in the context of how rapidly AI capabilities are progressing.

That said, I moderately disagree with METR’s subjective bottom-line conclusions regarding current models, where I would personally guess that the situation is somewhat better than METR’s report suggests. Below I’ll try to explain where and why I disagree.

> We assessed whether internal Anthropic agents had opportunities to undermine oversight and model development.
> 
> With close to employee-level access, we used the codebase to find flaws in control systems, and did a live test of whether Anthropic would catch attempted attacks.
> 
> ![Image](https://pbs.twimg.com/media/HaKkSxebUAAhPqs?format=jpg&name=large)

---

Before jumping into things: What do I mean when I say that I disagree with METR’s bottom-line subjective conclusions on alignment? Why would that happen? Do I think that METR did a bad job?

No, I don’t disagree with METR’s bottom-line because I think they made factual mistakes Show more

> First, to gate AI development on risk assessment, we need to know how to assess risk.
> 
> Some safety-critical industries assess risks via structured arguments called "safety cases." For instance, a safety case for CERN's Large Hadron Collider safety case consisted of claims,
> 
> ![Image](https://pbs.twimg.com/media/HZxIzhbaIAAjWTn?format=jpg&name=large)

---

Most work inside Anthropic is done by an enormous fleet of interacting multi-agent systems. It’s been a few months since I’ve seen one of my coworkers reading or writing code. Instead Anthropic employees work by chatting with an agent that goes on to autonomously write code, run experiments, and launch jobs to Anthropic’s clusters, interacting with other agents or humans as needed to gather information and get unblocked. There are more inter-agent messages sent each day than there are daily comments on Reddit.

When you picture Anthropic, you should picture a company of thousands of humans… trying to wrangle a 10x larger “shadow company” of AI agents that also work substantially faster than humans do.

As you might imagine, this is … pretty crazy. Our agents—who almost exclusively interact with other agents and rarely get direct communication from humans—invent their own jargon and bureaucracy. Sometimes an agent tells me that I’m not allowed to do something because of a rule that another agent invented with no clear purpose I can understand. Looking at the logs of inter-agent communications is extremely disorienting, as you need to parse pages of dense technical material and made-up jargon, all written in heavy Claudish.

Putting all of this together, it’s not surprising that when METR tried to investigate the most concerning behaviors that occur during Anthropic’s internal use of Claude… they found it very difficult to understand what’s going on. Anthropic does too! This is why we are working hard to improve our monitoring of internal agent traffic for misaligned behaviors.

![Image](https://pbs.twimg.com/media/HaLWG_0a8AAGCW9?format=jpg&name=large)

---

For a while, we’ve observed cases where AIs respond incorrectly to questions (e.g. math problems) because they believe that (1) they are being graded and (2) the answer key has a mistake. In this setting, AIs will sometimes give the answer that they think is on the answer key Show more

---

METR documented many cases of models cheating on tasks, sometimes obfuscating that they did so in ways that make it difficult for graders to detect. However, (1) these cheats were IMO not very severe (e.g. not as sophisticated or unsafe as the HuggingFace incident) and (2) rates Show more

![Image](https://pbs.twimg.com/media/HaLWMvQbsAAP0AD?format=jpg&name=large)

---

Above, I pointed out that most of the time when models consider cheating but decide not to, they state admirable reasons in their chain of thought (CoT). From this I concluded that most of the actual reason the model is not cheating is admirable.

However, it’s known that Claude Show more

> New paper:
> 
> Train a model via RL with biased rewards, and black & whitebox monitors usually catch it.
> 
> Add an LLM quality judge that grades the model’s explanations (but not CoT), and monitors mostly fail!
> 
> Our hypothesis: to fool the judge, the model learns to fool itself.
> 
> ![Image](https://pbs.twimg.com/media/HZ15fjpbsAANbcM?format=jpg&name=large)

---

It’s common for alignment work at Anthropic to follow this high-level pattern: observe bad behavior -> develop mitigations to reduce the bad behavior. This often involves building evaluations or monitors for the behavior, then testing training interventions until they indicate Show more

---

Despite disagreeing with METR’s bottom-line conclusions about the alignment of Anthropic’s current models, I think their conclusions are broadly defensible, and that experts should pay attention to them. I also think that the broader prognosis for loss of control risk from Show more

---

Oops my first post accidentally linked to METR's control report (which is also excellent!). This thread was discussing their alignment report:

> We assessed whether Anthropic models would try to undermine human control in some situations.
> 
> With close to employee-level access, we scanned >100M transcripts for misalignment, analyzed SL data & RL envs, and used Slack and commit history to track the evolution of training.
> 
> ![Image](https://pbs.twimg.com/media/HaLUfdGbQAAEEqL?format=jpg&name=large)

---

## Comments

> **James Bohrer @JamesRBohrer** · [2026-12-23](https://x.com/JamesRBohrer/status/2135567840275235267)
> 
> The humans at Anthropic are the ones whom are dangerous and need guardrails.

> **David Plisek @thinkingmachina** · [2026-12-23](https://x.com/thinkingmachina/status/2135632818709373272)
> 
> Dorks gonna dork
> 
> ![Image](https://pbs.twimg.com/media/HaNKunFXMAA27wH?format=jpg&name=large)

> **Yi Zhou @YiZhou1647398** · [2026-12-23](https://x.com/YiZhou1647398/status/2135657259761799517)
> 
> Anthropic 员工已经几个月没亲手写代码了。
> 
> 几十万个智能体组在公司里互相协作，连研究员都说它们之间的对话很难看懂。
> 
> AI 会干活了，下一个难题是人还能不能看懂它在干什么。