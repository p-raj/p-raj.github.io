---
layout: "reading"
title: "Documentation"
series: "Earlier notes"
topic: "Work and communication"
position: 23
---

## How do we keep documentation up to date?

- Reference
- How-tos
- Tutorial
- FAQ

[HN](https://news.ycombinator.com/item?id=21289832)

Developer documentation tools are amazing at stitching the documentation together. How can the same information be used for a product doc, a customer support reference, a sales or marketing doc?

- What would motivate everyone involved to keep the documentation up to date?
- Documentation as information.
- Documentation as a monitoring solution.

## Idea: Automatically document the code

- A Git commit keeps track of the changes made to the code.
- The commit message points to an issue.
- The issue has the problem description, root cause analysis, documentation and the decision.

Can we use this information to automatically publish release notes? Get engineering, product, customer success, sales and the customer on the same page.

## Developer Logs

A lot of remote teams are moving towards [asynchronous work](https://about.gitlab.com/company/culture/all-remote/asynchronous/), be it [meetings](https://buffer.com/resources/asynchronous-meetings/), stand-ups, onboarding or [kickoffs](https://www.loom.com/blog/asynchronous-meeting). It’s no silver bullet, but it makes a lot of sense when your team is spread across time zones.

Inspired by this, we’ve tried combining asynchronous stand-ups with a local Stack Overflow. We call it [Developer Logs](https://medium.com/aiincube-engineering/developer-logs-3535c67e7315).

## Project Progress-Bar

For every tech tutorial, I’d like to see a progress bar running parallel to the chapters. Ask the user a few questions and, depending on the answers, suggest which track to follow.

I am thinking of a tree-like structure. Connect the concepts to show which ones you need to understand before proceeding any further.

Click on a topic card and it expands to display a set of questions.

- Practical — Should you use a hash map to store integers?
- Definition — What’s a hash map?
- Programming — What would be the output of this code?

This way one can test one’s understanding of the programming language and the concepts while reading about them.
