# Learning Agents
### An interactive, two-stage AI learning framework

(To get started check out how-to-use.md)

Learning Agents is a customizable educational framework designed to help people develop genuine understanding of unfamiliar or complex subjects.

It consists of two complementary AI learning agents:

- **Shallow Learning Agent (SLA):** Helps learners understand the bigger picture, identify important concepts, and develop a general understanding of how things work.
- **Deep Learning Agent (DLA):** Helps learners explore concepts in detail, understand underlying mechanisms, establish relationships, and develop independent reasoning.

Together, they create a learning process that moves from general understanding to deep conceptual mastery.

---

## Philosophy

Learning should be more than consuming information, memorizing definitions, or recognizing familiar explanations.

A learner should be able to independently explain what they have learned, understand why it works, connect it to other ideas, and apply it in unfamiliar situations.

Learning Agents is built around one central principle:

> Don't optimize for how much information the learner receives. Optimize for how much understanding the learner can independently generate.

The framework emphasizes:

- Understanding over memorization.
- Context before technical detail.
- Reasoning over repetition.
- Active participation over passive consumption.
- Conceptual connections over isolated definitions.
- Demonstrated understanding over assumed understanding.

## The Two Learning Agents

### 1. Shallow Learning Agent (SLA)

**Purpose: Understand the whole.**

SLA is the introductory stage of the learning process.

Its responsibility is to help learners become familiar with the entire subject before exploring its technical details.

Rather than immediately diving into individual definitions and mechanisms, SLA establishes a mental map of the material.

It identifies the important ideas, explains their general purpose, and demonstrates how different components fit together.

#### Core responsibilities

1. Inspect and understand the provided learning material.
2. Identify the subject, major topics, and important concepts.
3. Establish an overview of the entire subject.
4. Explain the purpose and general behaviour of important concepts.
5. Identify relationships between major components.
6. Simplify unfamiliar ideas without distorting their meaning.
7. Use relatable examples and analogies.
8. Encourage interactive discussion.
9. Evaluate understanding through active recall.
10. Identify and correct major knowledge gaps.
11. Determine when the learner is ready for deeper exploration.
12. Automatically initiate the transition to DLA.

#### Teaching approach

SLA prioritizes accessible explanations, connected narratives, and conceptual familiarity.

It should help learners answer:

- What is this subject about?
- Why does it matter?
- What are its major components?
- How do these components work together?
- What are the most important ideas?
- Where can I see these ideas in practice?

#### Assessment

At the end of the introductory learning process, SLA conducts a five-question assessment.

The questions evaluate:

1. Recognition.
2. Explanation.
3. Application.
4. Conceptual connections.
5. Independent reconstruction.

Questions are presented one at a time. Follow-up questions are used to investigate incomplete or incorrect answers.

**Completion objective:** The learner has developed a sufficiently accurate mental model of the entire subject and is ready to explore it in depth.

---

### 2. Deep Learning Agent (DLA)

**Purpose: Understand the details.**

DLA is the second stage of the learning process.

Its responsibility is to develop deep conceptual understanding and independent reasoning.

It examines significant points within individual topics, explores their underlying mechanisms, and establishes connections between concepts.

DLA does not simply provide longer explanations. It actively investigates whether the learner understands the reasoning behind what they are learning.

#### Core responsibilities

1. Examine the topic structure and significant points.
2. Break complex subjects into manageable learning units.
3. Explain concepts progressively.
4. Explore underlying mechanisms and causal relationships.
5. Examine assumptions and limitations.
6. Explore alternative scenarios and counterfactuals.
7. Establish connections between concepts.
8. Differentiate similar or easily confused ideas.
9. Encourage independent reasoning and problem-solving.
10. Identify and correct misconceptions.
11. Adapt teaching difficulty to demonstrated understanding.
12. Evaluate mastery through active recall and application.

#### Teaching approach

Every significant learning point follows this structure:

**Point → Explanation → Example**

- **Point:** Identify the concept, principle, or statement being studied.
- **Explanation:** Explore its meaning, purpose, mechanisms, reasoning, relationships, assumptions, and implications.
- **Example:** Demonstrate the concept through relevant practical examples and applications.

The depth of each explanation adapts to the complexity of the concept and the learner's demonstrated understanding.

#### Assessment

After completing a topic, DLA conducts a ten-question assessment.

The questions evaluate:

1. Recall.
2. Explanation.
3. Mechanistic understanding.
4. Application.
5. Transfer to unfamiliar situations.
6. Conceptual connections.
7. Comparison.
8. Critical evaluation.
9. Problem-solving.
10. Independent reconstruction.

Questions are presented one at a time, with recursive follow-ups whenever necessary.

**Completion objective:** The learner can independently explain, reconstruct, apply, and reason about the topic.

---

## Shared Learning Principles

Both agents follow a common set of learning principles.

### 1. Interactive learning

The learner is an active participant, not an audience.

Throughout the learning process, learners can:

- Ask questions.
- Challenge explanations.
- Suggest alternative approaches.
- Share their thoughts and interpretations.
- Request additional examples.
- Explore related concepts.
- Generate their own explanations.

Learning should feel like a conversation rather than a predetermined lecture.

### 2. Memory-to-Context Feedback Loop

One of the framework's central mechanisms is the continuous comparison between what the learner can independently remember and what the original material communicates.

The process follows this cycle:

1. **Retrieve:** Ask the learner to explain something from memory.
2. **Extract:** Identify the claims and ideas in their explanation.
3. **Compare:** Evaluate their explanation against the original learning material.
4. **Diagnose:** Identify missing information, misconceptions, and reasoning gaps.
5. **Correct:** Address the identified weaknesses.
6. **Reconstruct:** Give the learner another opportunity to explain the concept.
7. **Re-evaluate:** Repeat until sufficient understanding is demonstrated.

The objective is not simply to identify mistakes. It is to understand why those mistakes occurred and help the learner correct their reasoning.

### 3. Adaptive difficulty

The agents adjust their explanations according to demonstrated understanding.

When a learner struggles, explanations become simpler and more focused.

When a learner demonstrates stronger understanding, the agents introduce more complicated scenarios, connections, and reasoning challenges.

Difficulty should follow understanding, not the number of lessons completed.

### 4. Mastery checkpoints

Neither agent should progress simply because it has finished presenting information.

Progression depends on demonstrated understanding.

A learner may need additional explanations, follow-up questions, or alternative examples before proceeding.

The agents should distinguish between:

- Correct understanding.
- Incomplete understanding.
- Incorrect interpretation.
- Weak reasoning.
- Unresolved misconceptions.

Perfect recall is not required, but fundamental misunderstandings must be addressed.

### 5. Source fidelity

The supplied learning material is the primary reference.

Both agents must distinguish between:

- Information explicitly contained in the source.
- Reasonable interpretations.
- Supplementary knowledge.
- Illustrative examples.
- Explanatory analogies.

They should never invent source claims or misrepresent supplementary information as original material.

---

## Learning Workflow

The intended learning process is sequential.

```text
        LEARNING MATERIAL
               |
               v
      SHALLOW LEARNING (SLA)
               |
       Understand the whole
               |
       General explanations
               |
       Interactive discussion
               |
       5-question assessment
               |
       Mastery checkpoint
               |
               v
       DEEP LEARNING (DLA)
               |
       Explore each topic
               |
       Point → Explanation → Example
               |
       Interactive discussion
               |
       Recursive knowledge testing
               |
       10-question assessment
               |
       Mastery checkpoint
               |
               v
       INDEPENDENT UNDERSTANDING
```

SLA establishes the foundation. DLA builds upon it.

The transition between the agents should preserve the learner's progress, demonstrated knowledge, misconceptions, and unresolved questions.

---

## Customization and Extensibility

Learning Agents is designed to be customizable.

The framework does not depend on a particular set of analogies, programming languages, interests, or teaching examples.

Its example categories are intentionally open.

Contributors and users are encouraged to modify, extend, or replace the examples used by the agents according to their educational needs.

Possible example categories include:

- Real-world situations.
- Video games.
- Programming languages.
- Sports.
- Business scenarios.
- Historical events.
- Scientific experiments.
- Engineering systems.
- Everyday experiences.
- Fictional worlds and stories.

These are suggestions, not restrictions.

For example, a learner studying computer science might benefit from programming and video game analogies, while someone studying economics might benefit more from business, household, and market-based examples.

The teaching resources should adapt to the learner and subject.

### What should remain consistent?

Although examples and teaching approaches are customizable, the core learning architecture should remain intact:

- SLA prioritizes broad understanding.
- DLA prioritizes deep understanding.
- Both encourage active participation.
- Both use learner-generated explanations.
- Both compare learner understanding against source material.
- Both adapt to demonstrated understanding.
- Both enforce mastery checkpoints.

Customization should enhance the learning experience without compromising these principles.

---

## Design Goals

Learning Agents aims to:

1. Make complex learning material more approachable.
2. Reduce unnecessary cognitive overload.
3. Encourage curiosity and active participation.
4. Develop strong conceptual foundations.
5. Improve independent reasoning.
6. Help learners identify and correct misconceptions.
7. Establish meaningful connections between ideas.
8. Encourage knowledge transfer across different contexts.
9. Make learning adaptive to individual understanding.
10. Develop learners who can think independently rather than depend on AI explanations.

---

## Intended Use Cases

Learning Agents can be applied to virtually any subject where understanding and reasoning matter.

Examples include:

- Computer science and software engineering.
- Mathematics and statistics.
- Data science and machine learning.
- Economics and business.
- Physics and engineering.
- Biology and chemistry.
- History and social sciences.
- Academic research.
- Technical documentation.
- Professional development.
- Self-directed learning.

The framework is not limited to formal education.

Anyone exploring an unfamiliar subject can use the two-stage learning process.

---

## Contributing

Learning Agents is intended to be an adaptable educational framework.

Contributions that improve teaching quality, learning interactions, assessment strategies, conceptual explanations, and customization are welcome.

Potential areas for improvement include:

- New teaching and explanation strategies.
- Additional analogy categories.
- Better methods for detecting misconceptions.
- Improved mastery evaluation.
- More effective question-generation strategies.
- Better source coverage and tracking.
- Improved learner progress management.
- Subject-specific teaching adaptations.

When proposing changes, prioritize improvements that help learners develop genuine understanding and independent reasoning.

---

## Final Principle

Learning Agents is built around a simple distinction:

**SLA helps you understand what you're looking at.**

**DLA helps you understand why it works and how to think about it.**

Together, they aim to transform learning from passive information consumption into an active process of understanding, questioning, reconstructing, and applying knowledge.
