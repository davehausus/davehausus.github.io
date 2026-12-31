---
title: Motion
description: The principles, language, behaviors, and implementation standards that govern motion across the Nomo Smart Care experience.
sidebar:
  order: 0
---

Motion is an integral part of the Nomo Smart Care product experience. It helps communicate system behavior, make interactions understandable, provide feedback, and support continuity across connected devices and digital interfaces.

Part V establishes the principles and implementation framework that govern how motion behaves across the Nomo ecosystem. It connects the experience strategy and interaction model to a consistent, purposeful, and technically maintainable motion language.

Rather than treating animation as a decorative layer, this section defines motion as a functional component of the product experience, shaped by user needs, interaction context, system states, accessibility, and technical constraints.

## Purpose

Establish a coherent motion framework that translates the Nomo experience principles into observable interface behaviors.

The framework should ensure that motion:

- Communicates meaningful changes in interface and system states.
- Provides clear feedback in response to user interactions.
- Supports orientation, continuity, and comprehension.
- Reinforces the relationship between connected devices and digital interfaces.
- Respects user attention, cognitive load, and accessibility needs.
- Remains consistent and maintainable across product surfaces.

## Structure

Part V is organized into five chapters, progressing from foundational principles to practical implementation.

### 21. Motion philosophy

Establishes the rationale, principles, and experience objectives behind motion in the Nomo ecosystem.

Defines why motion exists, what it should communicate, and how it contributes to a more understandable, reassuring, and coherent care experience.

### 22. Motion language

Defines the expressive and behavioral characteristics of Nomo motion.

Establishes how movement communicates meaning through qualities such as timing, rhythm, continuity, spatial relationships, transitions, and visual feedback.

### 23. Motion tokens

Translates the motion language into reusable design parameters and implementation references.

Establishes the foundational values and conventions required to maintain consistency across animations, interactions, and interface components.

### 24. Behavioral motion patterns

Documents recurring motion behaviors associated with product interactions, experience states, and system feedback.

Defines how motion responds to changes in context, user actions, notifications, and system conditions, connecting the experience model to observable interface behavior.

### 25. Rive implementation

Establishes the technical principles and implementation practices for creating, integrating, and maintaining interactive motion using Rive.

Covers the relationship between motion specifications, state machines, data binding, reusable assets, and implementation across supported product surfaces.

## Relationship to the experience system

Motion is not an independent visual layer. It is an output of the broader Nomo Experience Engine.

Its behavior should derive from the relationship between:

- **Human experience state:** The user's situation, needs, and experience context.
- **Conversation state:** The current stage and context of the interaction.
- **System state:** The operational condition of the product and connected ecosystem.
- **Component state:** The immediate state and behavior of individual interface elements.

These layers inform how motion communicates changes, provides feedback, and supports interaction.

## Scope and application

The motion framework should account for the different surfaces and interaction contexts within the Nomo ecosystem, including:

- Mobile application interfaces.
- Nomo Hub and its LED ring feedback.
- Connected hardware interactions and status communication.
- Notifications, reminders, and caregiver interactions.
- Interface transitions and component-level feedback.

Specific motion behaviors, implementation details, and technical constraints should be documented within their respective chapters rather than duplicated here.

## Guiding principle

**Motion should make the experience easier to understand, not harder to follow.**

Every movement should have a recognizable purpose, an appropriate context, and a meaningful relationship to the state or interaction it represents.
