
---
layout: post
title: "The Bottleneck of Physical Intelligence"
author: Billy Kim
date: 2026-12-11
permalink: /posts/the-bottleneck-of-physical-intelligence/
tags: [physical-ai, robotics, world-models, scaling, tactile, control]
description: "Laws live in text. Parameters live in contact. Profile the bottleneck before you scale."
---

# The Bottleneck of Physical Intelligence

*By Billy Kim · December 2026 · Personal Research Notes*

> **TL;DR**
>
> - LLMs are great at connecting knowledge that already exists but sits in different places. Many breakthroughs work that way.
> - Robotics may be stuck on something else: **information that isn't in the data at all**, plus **loops that have to close in real time**.
> - Text knows the law of friction. It doesn't necessarily know the friction coefficient of the tofu in front of you right now.
> - Before you scale, profile. Ask which bottleneck you're hitting: missing knowledge, missing information, or missing control.
> - My hypothesis: the next big jump comes from models that learn more by interacting, not only models that know more.

**Reading guide:** [Fact] = published finding · [My view] = personal interpretation · [Hypothesis] = untested claim.

---

## 0. The Fish Oil Trick

In 1986, an information scientist named Don Swanson noticed something odd in the medical literature.

One set of papers said fish oil changes blood properties. A separate set said those same blood properties matter in Raynaud's syndrome.

He connected these findings and proposed fish oil as a treatment hypothesis.

Reference: [Swanson, 1986](https://doi.org/10.1353/pbm.1986.0087).

He didn't run an experiment. He connected two islands of existing knowledge.

Swanson called it *undiscovered public knowledge*.

**[My view]** That's roughly the superpower of LLMs: Swanson at scale.

Many breakthroughs aren't entirely new facts. They're links between facts that no human happened to hold in one head.

The question for this post:

**Is that the kind of problem robotics has?**

---

## 1. Three Ways to Be Stuck

When a robot fails at inserting a connector, picking up tofu with chopsticks, or lifting something fragile, it could be failing for at least three different reasons.

| Bottleneck | What's missing | What helps |
|---|---|---|
| Knowledge | Links between known ideas | Connect, reason, retrieve |
| Information | Information about the physical state | Sense more, interact more |
| Control | A sufficiently fast closed loop | Feedback, lower latency, reflexes |

These need different fixes.

If you're stuck on information, a model that knows more general knowledge may not save you.

It's the same as profiling code: there's no point optimizing the function that isn't on the hot path.

---

## 2. Laws Live in Text. Parameters Live in Contact.

Here's the core distinction:

- Understanding the physics of friction is not the same as measuring this friction, now.
- Knowing the definition of stiffness is not the same as sensing this resistance, now.
- Predicting contact is not the same as responding to it.

Philosophy has a famous version of this.

Mary, a scientist who knows every physical fact about color but has lived in a black-and-white room, sees red for the first time.

Does she learn something new?

Reference: [Jackson, 1982](https://doi.org/10.2307/2960077).

**[My view]** The robot version is less mystical, because robots don't necessarily need qualia.

They need information.

Text gives you type-level physics: the laws, the equations, and the general behavior of materials.

Control needs instance-specific physics: the friction coefficient of this oily dumpling, the stiffness of this particular connector latch, right now.

Consider the following simplified information-theoretic formulation:

```text
D   = training data
H_t = observation and action history
z_t = hidden physical state
a_t = model output

Data Processing Inequality:

I(z_t ; a_t) <= I(z_t ; D, H_t)
```

Under the assumption that the model output depends only on the training data and observation-action history, the output cannot contain more information about the hidden physical state than those inputs collectively provide.

Scaling helps a model use available information more effectively.

But scaling alone cannot guarantee access to information that is absent from its inputs.

A caveat, to be fair to video: video isn't empty of physics.

When an object slides, bends, or bounces, the frames carry evidence about friction and stiffness.

The real question is quantitative:

**How much of the hidden physical state that matters for your task does your data actually carry?**

For many contact-rich tasks, my hypothesis is that it carries less than we assume, because crucial events happen at contact patches where cameras are often occluded.

---

## 3. Interaction Can Recover the Missing Bits

Here's the encouraging part.

There is evidence that robots can infer hidden physical properties by acting and observing how their own bodies respond, even without cameras.

**[Fact]** Research on quadrupedal locomotion has demonstrated that policies using proprioceptive information can adapt to challenging terrain without relying on visual perception.

A robot can learn to respond to changes in terrain, contact, and external disturbances through its own movement history.

Reference: [Lee et al., 2020](https://doi.org/10.1126/scirobotics.abc5986).

**[Fact]** Rapid Motor Adaptation (RMA) explored a related approach using an online adaptation module.

A base policy is conditioned on a latent representation of environmental and robot properties, such as payload, friction, motor strength, and terrain.

An adaptation module estimates this representation from recent states and actions.

Reference: [Kumar et al., 2021](https://arxiv.org/abs/2107.04034).

**[My view]** We can interpret this as a bottleneck profiling framework.

```text
Condition A:
Policy without explicit adaptation

Condition B:
Policy with physical properties
inferred from interaction history

Condition C:
Policy given privileged information
about the physical environment
```

The performance difference between Conditions A and C can help estimate the value of additional physical information.

The difference between Conditions B and C can help assess how much of that information an adaptation mechanism is able to recover.

These comparisons require controlled experimental conditions.

The important point is that interaction itself can become a source of information.

A caveat: locomotion is not dexterous manipulation.

Manipulation often involves smaller contact patches, greater occlusion, and rapid changes in contact conditions.

Whether similar adaptation mechanisms can scale effectively to fingers, tools, and complex manipulation tasks remains an important research question.

---

## 4. And Then There's the Clock

Even with accurate information, a robot can still fail because of timing.

Slip, jamming, and crushing can unfold rapidly.

Humans handle many of these events through automatic grip corrections driven by tactile feedback.

Reference: [Johansson & Flanagan, 2009](https://doi.org/10.1038/nrn2621).

I covered this distinction in my previous post:

[Prediction Is Not Control](/posts/prediction-is-not-control/).

A better forecast may not help if the feedback loop that acts on physical reality is too slow or too coarse to catch the deviation.

```text
Perception
    |
    v
Prediction
    |
    v
Action
    |
    v
Physical Interaction
    |
    v
Sensory Feedback
    |
    v
State Estimation
    |
    v
Corrective Action
    |
    +----> Repeat
```

Physical intelligence is not only about what a system knows.

It is also about how quickly and effectively that knowledge can influence action.

---

## 5. A Bottleneck Profiler for Robot Learning

If this framing is useful, it should be testable.

Here's how I would diagnose a failing manipulation policy before deciding what to scale.

| Suspected bottleneck | Experimental intervention | Expected signature |
|---|---|---|
| Knowledge | Add richer language and task priors or a larger pretrained backbone while keeping sensing fixed | Improvements in instruction following and semantic generalization |
| Information | Provide privileged physical parameters in simulation or add force and tactile sensing on hardware | Improvements in contact-dependent tasks |
| Control | Sweep control frequency and latency or introduce a fast low-level feedback layer | Improvements in recovery from slip, impact, and other rapid events |

### Experiment A: Knowledge

Keep the physical sensing configuration fixed.

Increase the amount of semantic knowledge or the capacity of the pretrained model.

Evaluate generalization to new objects, instructions, and task combinations.

### Experiment B: Information

Keep the model architecture and control configuration as consistent as possible.

Compare different sensing configurations:

- Vision
- Vision and proprioception
- Vision and force feedback
- Vision, force, and tactile feedback

In simulation, privileged physical parameters can provide an additional reference condition.

Evaluate whether richer sensing improves contact-state estimation, task success, and recovery.

### Experiment C: Control

Keep the available sensory information fixed.

Vary control frequency, feedback latency, and the architecture of the low-level controller.

Evaluate performance during rapid contact events and unexpected perturbations.

**[My view]** The important question is not simply how much data a team can collect.

It is whether the data and architecture address the bottleneck that actually dominates the system's errors.

---

## 6. So Is Scaling Wrong?

No.

Scaling world models and vision-language-action models has demonstrated promising capabilities across many robotics tasks.

My claim is about what gets scaled.

### If the bottleneck is fragmented knowledge

Connecting knowledge, improving reasoning, and expanding pretrained representations may produce breakthroughs.

### If the bottleneck is missing physical information

We need data that contains the relevant information:

- Richer physical interaction
- Contact sensing
- Force and tactile measurements
- Proprioceptive history
- Action-consequence relationships
- Corrective demonstrations

### If the bottleneck is real-time control

Better prediction alone may not be enough.

We may need faster, tighter, and more adaptive feedback loops.

**[Hypothesis]** For contact-rich manipulation, the information and control bottlenecks may dominate more often than current data strategies assume.

If that's right, scaling interaction-rich data could outperform scaling observation-only data under comparable training conditions on contact-heavy tasks.

This hypothesis requires controlled experimental validation.

---

## 7. What I'm Claiming, and What I'm Not

| Category | Position |
|---|---|
| Fact | Breakthroughs can come from linking existing knowledge. |
| Fact | Robots can use proprioceptive history to adapt to changing physical environments. |
| My view | Robotics has information and control problems, not only a knowledge problem. |
| Hypothesis | Richer physical interaction and tighter feedback loops may be important drivers of the next major advances in robotics. |
| Not claiming | Scaling is wrong, video contains no physical information, or LLM-style knowledge is irrelevant to robots. |

These distinctions matter because different bottlenecks require different research strategies.

More knowledge is not necessarily more physical information.

More physical information is not necessarily better control.

And better prediction is not necessarily better action.

---

## 8. Closing

My hypothesis is that the next major breakthrough in robotics won't come simply from models that know more about the world.

It will come from models that learn more deeply by interacting with it.

> **The challenge of digital intelligence is understanding the world.**
>
> **The challenge of physical intelligence is understanding the world while acting within it.**

Laws live in text.

Parameters live in contact.

**Profile the bottleneck before you scale.**

---

## References

1. Swanson, D. R. (1986). Fish oil, Raynaud's syndrome, and undiscovered public knowledge. *Perspectives in Biology and Medicine*, 30(1). [DOI](https://doi.org/10.1353/pbm.1986.0087)

2. Jackson, F. (1982). Epiphenomenal qualia. *The Philosophical Quarterly*, 32(127). [DOI](https://doi.org/10.2307/2960077)

3. Lee, J., Hwangbo, J., Wellhausen, L., Koltun, V., & Hutter, M. (2020). Learning quadrupedal locomotion over challenging terrain. *Science Robotics*, 5(47). [DOI](https://doi.org/10.1126/scirobotics.abc5986)

4. Kumar, A., Fu, Z., Pathak, D., & Malik, J. (2021). RMA: Rapid motor adaptation for legged robots. [arXiv:2107.04034](https://arxiv.org/abs/2107.04034)

5. Johansson, R. S., & Flanagan, J. R. (2009). Coding and use of tactile signals from the fingertips in object manipulation tasks. *Nature Reviews Neuroscience*. [DOI](https://doi.org/10.1038/nrn2621)

---

*Reference verification note: The cited papers and their full experimental details have not been independently verified for this post.*

---

## Research Series

**Previous:** [Prediction Is Not Control](/posts/prediction-is-not-control/)

**Next:** What Chopsticks Can Teach Us About Physical AI.

---

## About the Author

Billy Kim is a Korean entrepreneur educated in Japan and a co-founder of Interact Robotics.

His interests include physical intelligence, robotics, cryptography, computer science, neuroscience, and emerging technologies.

[Personal Website](https://billykim-io.github.io/) | [GitHub](https://github.com/billykim-io) | [Interact Robotics](https://interact-robotics.com/)

*These are personal research reflections, not a formal scientific paper. All views expressed here are personal.*
