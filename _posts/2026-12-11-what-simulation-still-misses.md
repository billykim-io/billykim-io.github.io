---
title: "What Simulation Still Misses in Physical AI"
date: 2026-12-11 00:00:00 +0900
categories: [Research, Physical AI]
tags: [robotics, real2sim2real, contact-intelligence, haptics, robot-learning]
description: "Notes on Real2Sim2Real, human manipulation skills, and learning transferable representations of physical contact."
---

I've been thinking about Real2Sim2Real recently, particularly in the context of scaling robotic manipulation data.

The economics behind it make a lot of sense. If we can reconstruct a real environment in simulation, train a policy through thousands of virtual interactions, and transfer it back to a physical robot, we can shift a significant portion of the cost of data collection from human labor to computation.

Research such as RialTo and IndustReal has already demonstrated the practical value of this approach. I expect simulation to become an increasingly important part of robot learning.

What interests me, however, is where this approach starts to become difficult.

## The world looks different when you touch it

Imagine picking up two objects that look almost identical. One is slightly softer than the other, or perhaps its surface is more slippery.

From a camera's perspective, there may be very little difference. From the perspective of a hand interacting with those objects, the difference can be substantial.

Similar movements may produce very different physical outcomes.

This becomes particularly important in tasks involving tools, mechanical assembly, deformable materials, and unfamiliar objects. Friction, stiffness, resistance, and local deformation all influence how an interaction unfolds, but they are not necessarily apparent from visual observations alone.

A simulator can reproduce these properties if they are modeled appropriately. The difficulty is identifying the relevant physical parameters in the first place and accounting for their variation in the real world.

A visually accurate reconstruction is therefore not necessarily a physically accurate one.

I think this distinction deserves more attention as Real2Sim2Real becomes a larger part of the robotics industry.

## What are we learning from human demonstrations?

Take something as ordinary as using chopsticks.

When picking up a piece of food, I don't consciously calculate the friction coefficient, estimate the object's stiffness, or solve an optimization problem for the appropriate gripping force.

I make contact, feel the resistance, and adjust.

If the food starts slipping, I change the pressure. If it is softer than expected, I reduce the force. These corrections happen continuously, often without conscious awareness.

A video recording captures much of the movement, but not necessarily the sensory information that caused each correction.

This is something I find particularly interesting about imitation learning.

When a robot learns from a human demonstration, how much of the underlying skill is actually being transferred? Is it learning a successful sequence of actions, or is it also learning how to respond when the physical conditions change?

The two are related, but they are not quite the same problem.

## Where simulation and VLA fit in

I don't think this is an argument against VLA or simulation.

Vision provides an enormous amount of useful information for manipulation. Simulation allows us to explore physical environments at a scale that would otherwise be prohibitively expensive.

Research such as FORGE and TacSL is also making progress in incorporating force feedback and tactile simulation into robot learning.

But there is still a considerable difference between performing a task under relatively well-characterized physical conditions and adapting to an unfamiliar contact situation.

Consider inserting an electrical connector. A robot may know where the connector is, how it should be oriented, and where it needs to go. Yet a slight misalignment can introduce resistance that requires an immediate correction.

At that moment, the relevant problem extends beyond perception and trajectory generation. It becomes a problem of physical state estimation and adaptive control.

The question, then, is how we can make these capabilities more transferable across tasks rather than engineering them independently for every new application.

## Pre-training physical experience

One of the research directions I'm interested in is the possibility of a pre-trained haptic model.

Most robotic tasks are different at the semantic level. Using a screwdriver, inserting a connector, and handling chopsticks have different objectives.

At the physical level, however, they may share certain underlying patterns of interaction: changes in resistance, transitions between contact states, incipient slip, and corrective responses to unexpected forces.

If some of these patterns are transferable, perhaps we don't need to learn every contact-rich task entirely from scratch.

A model pre-trained on diverse physical interactions could potentially learn representations that are useful across different manipulation tasks.

There are, of course, difficult questions here. Force and tactile measurements depend on the sensor, the robot's embodiment, contact geometry, and the way an action is executed. Learning a representation that remains useful across these variations is far from trivial.

Still, I think it is a direction worth exploring.

This is also why I'm interested in **Human Manipulation Skill Acquisition**. Skilled human behavior offers a rich source of examples of how sensory information and corrective actions are related in practice.

## Contact Intelligence

I've been using the term **Contact Intelligence** to describe this broader research interest.

For me, it refers to the ability to use information from physical contact to estimate what is happening and adapt behavior accordingly.

It doesn't need to replace VLA, world models, or simulation. In fact, I suspect its greatest value may come from complementing them.

A world model could benefit from better representations of contact. A simulator could benefit from empirical observations of physical interactions. A manipulation policy could benefit from previously learned relationships between sensory feedback and corrective behavior.

Whether a pre-trained haptic model can meaningfully support these capabilities remains an open research question.

As the industry focuses increasingly on the volume of robotic training data, I think we should also pay attention to the physical information contained within that data.

A million demonstrations of successful motion may be extremely valuable. But for certain tasks, understanding what happens when the motion does not go as expected may be just as important.

That is the part of robot learning I'm particularly interested in.

---

## Related Research Notes

- [Prediction Is Not Control](https://billykim-io.github.io/posts/prediction-is-not-control/)
- [The Bottleneck of Physical Intelligence](https://billykim-io.github.io/posts/the-bottleneck-of-physical-intelligence/)

## Further Reading

1. [RialTo — Reconciling Reality through Simulation: A Real-to-Sim-to-Real Approach for Robust Manipulation](https://arxiv.org/abs/2403.03949)

2. [IndustReal — Transferring Contact-Rich Assembly Tasks from Simulation to Reality](https://arxiv.org/abs/2305.17110)

3. [FORGE — Force-Guided Exploration for Robust Contact-Rich Manipulation under Uncertainty](https://arxiv.org/abs/2408.04587)

4. [DiffTactile — A Physics-based Differentiable Tactile Simulator for Contact-rich Robotic Manipulation](https://difftactile.github.io/)

5. [TacSL — A Library for Visuotactile Sensor Simulation and Learning](https://arxiv.org/abs/2408.06506)

---

*These notes reflect my personal research interests and perspectives on Physical AI.*

**Billy Kim**
