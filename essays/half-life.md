---
layout: "reading"
title: "The half-life of understanding"
series: "Essays"
topic: "Learning by building"
position: 7
---

The most dangerous form of ignorance is outdated knowledge.

How long before the author of a piece of software knows as little about it as somebody who joined the team yesterday?

Assuming he hasn’t been actively working on it, there are two things happening simultaneously.

- He is forgetting how the software works.
- The software is changing.

There’s an interesting third possibility. He remembers very clearly how a certain piece of software works, which, unfortunately for him, has been rewritten.

Would a new joinee, with no preconceived notions about the implementation, have an advantage here?

With multiple agents working on the same codebase, I am interested in knowing at what rate my understanding of the system deteriorates while I am actively working on it.

Eg. I ask an agent to change the behavior of a feature. I go through the changes, verify the behavior, all good. Another agent, working on some other feature, has changed the circumstances under which the first feature gets invoked.

I understand both the changes individually.

How do I go about identifying which of my earlier assumptions about the system I need to revisit?
