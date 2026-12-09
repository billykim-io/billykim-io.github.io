
---
layout: post
title: "Prediction Is Not Control"
author: Billy Kim
date: 2026-12-10
permalink: /posts/prediction-is-not-control/
tags: [physical-ai, robotics, control, world-models, tactile]
description: "A world model tells you what should happen. A controller decides what to do when it doesn't."
---

# Prediction Is Not Control

*By Billy Kim · December 2026 · Personal Research Notes*

> **TL;DR**
>
> - Prediction and control are fundamentally different problems.
> - In contact-rich tasks, friction, stiffness, and contact states are often hidden from cameras.
> - Humans use sensory feedback to continuously adjust their actions.
> - My hypothesis: the next major advance in physical intelligence will come from tighter integration of perception, prediction, action, and sensory feedback.

**Reading guide:** [Fact] = published finding. [My view] = personal interpretation. [Hypothesis] = untested claim.

---

## 0. The Key in the Dark

Try putting a key into a lock with the lights off.

You cannot see the keyhole. Yet, through subtle contact, resistance, pressure, and movement, you can often find the correct position.

You do not need a complete visual reconstruction of the lock or a fully specified trajectory.

You probe, feel, and correct.

You are not simply predicting the world. You are interrogating it through physical interaction.

Hold that picture. It is the central idea of this essay.

---

## 1. The Limits of Observation

Modern AI has demonstrated remarkable capabilities in language, visual recognition, and prediction.

Physical intelligence presents a different challenge.

The physical world is not merely something to observe. You push on it, and it pushes back.

Consider a simplified manipulation problem:

```text
s_t = (x_t, z_t)

x_t:
  Pose
  Geometry
  Position

z_t:
  Friction
  Stiffness
  Mass distribution
  Contact state

o_t = camera observation
```

Many variables that determine the success or failure of manipulation are not directly observable through cameras.

How slippery is a surface?

How much resistance does a connector produce?

How much pressure can an object tolerate before it breaks?

Some of these properties can be inferred visually. Others become observable only through interaction.

This is fundamentally a problem of partial observability.

**[Fact]** Classic precision-grip experiments demonstrated that humans adapt their grip forces to the friction of an object's surface. Tactile information plays an important role in this adaptation.

Reference: [Johansson & Westling, 1984](https://doi.org/10.1007/BF00237997).

**[My view]** Physical interaction is not merely the execution of an action. It is also a mechanism for acquiring information.

---

## 2. Prediction Versus Control

Consider two different computational objects:

```text
World model:

f(s_t, a_t) -> predicted next state

Controller:

pi(o_1:t) -> next action
```

A world model predicts the consequences of an action.

A controller determines what action to take given the available information and task objective.

A system may be good at prediction while still struggling with control.

Reality does not always follow the predicted trajectory.

**[Fact]** Human motor control involves internal models that predict the sensory consequences of movement. Prediction helps compensate for sensory delays and uncertainty.

Reference: [Wolpert et al., 1995](https://doi.org/10.1126/science.7569931).

However, prediction is only one component.

Optimal feedback control describes skilled movement in terms of correcting deviations that matter to the task while tolerating others.

Reference: [Todorov & Jordan, 2002](https://doi.org/10.1038/nn963).

A substantial part of physical skill lies in knowing how to respond when an action deviates from its intended outcome.

This also matters in robot learning.

In imitation learning, small errors can lead a policy into unfamiliar states, producing further errors. This is commonly discussed as covariate shift and compounding error.

Reference: [Ross et al., 2011](https://doi.org/10.48550/arXiv.1011.0686).

Research on robotic chopstick manipulation has also explored corrective training data, object-centric representations, and methods for improving robustness against such deviations.

Reference: [Ke et al., 2021](https://doi.org/10.1109/ICRA48506.2021.9561662).

**[My view]** A robot does not merely need to learn the successful trajectory. It also needs to learn how to recover when it moves away from that trajectory.

Prediction alone is not sufficient for reliable physical control.

This is not an argument against world models.

It is an argument for connecting predictive models with effective feedback and control mechanisms.

---

## 3. Intelligence Through Interaction

Humans do not learn physical skills exclusively by watching others.

We touch.

We fail.

We adjust.

We try again.

Consider learning to use chopsticks.

A beginner often watches the tips of the chopsticks carefully, consciously adjusting the position of each finger.

An experienced user can perform many of the same movements with considerably less conscious visual attention.

**[Fact]** Research on chopstick skill acquisition has reported changes in both task performance and visual strategies as participants developed proficiency.

Reference: [Bosch et al., 2018](https://doi.org/10.1038/s41598-018-32001-4).

**[My view]** This raises an interesting question about how humans redistribute their dependence on different sensory modalities during motor learning.

Proprioception, force perception, and tactile feedback may contribute to this process.

However, reduced visual attention alone does not establish the individual contribution of each sensory modality.

A conventional video dataset does not directly capture all of these internal sensory signals.

Repeated interaction allows an agent to learn not only what the world looks like, but also how the world responds to its actions.

These are different forms of knowledge.

---

## 4. What Should Robots Learn?

Should machines learn not only what the world looks like, but also how the world responds to their actions?

I believe this question has important implications for robotics research.

### Data

Collect action-consequence relationships, rather than observations alone.

### Sensing

Explore force, tactile, and proprioceptive information in tasks where contact is occluded, fast, or force-dependent.

### Coverage

Capture deviations, failures, and corrective actions, not only successful demonstrations.

### Evaluation

Evaluate the entire feedback loop, including recovery from unexpected perturbations.

First-attempt success is important, but so is the ability to recover when something goes wrong.

---

## 5. Beyond Vision Alone

Vision-heavy robotic systems can perform many manipulation tasks successfully.

The argument is not that vision is inadequate for every physical task.

Nor is it that tactile sensing always improves performance.

Research combining vision and touch has demonstrated benefits in certain grasping and regrasping settings.

Reference: [Calandra et al., 2018](https://doi.org/10.1109/LRA.2018.2852779).

The value of an additional sensory modality depends on the task, the available information, and the system architecture.

**[Hypothesis]** For contact-rich manipulation, tighter integration of perception, prediction, action, and sensory feedback may produce greater improvements in robustness than increasing model size or visual data alone.

This remains a hypothesis that requires controlled experimental validation.

---

## 6. A Closed-Loop Perspective

A simplified conceptual framework:

```text
       PERCEPTION
           |
           v
       PREDICTION
           |
           v
         ACTION
           |
           v
  PHYSICAL INTERACTION
           |
           v
    SENSORY FEEDBACK
           |
           v
      STATE UPDATE
           |
           v
       NEXT ACTION
           |
           +--> Repeat
```

The intelligence of the system should not be evaluated solely by the accuracy of its predictions.

It should also be evaluated by its ability to adapt its behavior when those predictions encounter physical reality.

---

## 7. What I Am Claiming

| Category | Position |
|---|---|
| Fact | Contact-critical variables are not always directly observable through vision. |
| Fact | Humans use sensory feedback to regulate physical interaction. |
| My view | Prediction alone is insufficient for reliable physical control. |
| Hypothesis | Richer sensory feedback and corrective data may improve robustness in contact-rich manipulation. |
| Not claiming | World models are a dead end, vision cannot handle contact tasks, or tactile sensing is always necessary. |

---

## 8. Closing Thoughts

I believe the next generation of physical intelligence will require a deeper integration of perception, prediction, action, and sensory feedback.

Not simply larger models.

Not simply more visual data.

Richer interaction with physical reality.

> **Prediction tells us what might happen.**
>
> **Interaction reveals what actually happens.**
>
> **Control determines what we do next.**

---

## References

1. Johansson, R. S., & Westling, G. (1984). Roles of glabrous skin receptors and sensorimotor memory in automatic control of precision grip when lifting rougher or more slippery objects. Experimental Brain Research. [DOI](https://doi.org/10.1007/BF00237997)

2. Johansson, R. S., & Flanagan, J. R. (2009). Coding and use of tactile signals from the fingertips in object manipulation tasks. Nature Reviews Neuroscience. [DOI](https://doi.org/10.1038/nrn2621)

3. Wolpert, D. M., Ghahramani, Z., & Jordan, M. I. (1995). An internal model for sensorimotor integration. Science. [DOI](https://doi.org/10.1126/science.7569931)

4. Todorov, E., & Jordan, M. I. (2002). Optimal feedback control as a theory of motor coordination. Nature Neuroscience. [DOI](https://doi.org/10.1038/nn963)

5. Ross, S., Gordon, G. J., & Bagnell, J. A. (2011). A reduction of imitation learning and structured prediction to no-regret online learning. AISTATS. [arXiv](https://arxiv.org/abs/1011.0686)

6. Ke, L., et al. (2021). Grasping with chopsticks: combating covariate shift in model-free imitation learning for fine manipulation. ICRA. [DOI](https://doi.org/10.1109/ICRA48506.2021.9561662)

7. Bosch, T. J., et al. (2018). Behavioral performance and visual strategies during skill acquisition using a novel tool use motor learning task. Scientific Reports. [DOI](https://doi.org/10.1038/s41598-018-32001-4)

8. Calandra, R., et al. (2018). More than a feeling: learning to grasp and regrasp using vision and touch. IEEE Robotics and Automation Letters. [DOI](https://doi.org/10.1109/LRA.2018.2852779)

---

*Next in this series: What Chopsticks Can Teach Us About Physical AI.*

---

## About the Author

Billy Kim is a Korean entrepreneur educated in Japan and a co-founder of Interact Robotics.

His interests include physical intelligence, robotics, cryptography, computer science, neuroscience, and emerging technologies.

[Personal Website](https://billykim-io.github.io/) | [GitHub](https://github.com/billykim-io) | [Interact Robotics](https://interact-robotics.com/)

*These are personal research reflections, not a formal scientific paper. All views expressed here are personal.*
